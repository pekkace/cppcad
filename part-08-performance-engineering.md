---
---
# Part 8 — Performance Engineering

## Why this part exists

Allegro loads boards with tens of thousands of nets, hundreds of thousands of geometric primitives, and design rules that must be re-checked continuously as an engineer drags a trace across the canvas. None of that is optional complexity — it is the job. A DRC engine that takes eight seconds to react to a single move, or a canvas that stutters when the user pans, does not just feel slow; it makes the tool unusable for the workflows PCB designers actually run (interactive routing, real-time clearance checking, live cross-probing between schematic and layout).

Performance engineering is not separate from "writing correct C++" — it's understanding *how* correct code executes on real hardware: where the data lives, how the CPU predicts what it will do next, and what every abstraction actually costs at the scale your data reaches. This chapter covers the mental models and techniques that matter most for CAD-scale geometry and rule-checking code. Move semantics were introduced in Part 4 as an ownership topic; here we revisit them through a performance lens. The full threading model is Part 9's territory — this chapter only covers what you need before you get there.

---

## 1. Cache locality: the single biggest lever you have

Modern CPUs are fast; RAM is comparatively glacial. A cache miss that goes all the way to main memory can cost 200+ cycles, while an L1 hit costs about 4. The gap between "your data is in cache" and "your data is not" often dwarfs every algorithmic micro-optimization you might make.

The CPU doesn't fetch one byte at a time — it fetches a **cache line**, typically 64 bytes, as a unit. If your next several accesses land inside that same line, they're essentially free. If they don't, you pay the full memory-latency tax on every one.

### Array-of-Structs (AoS) vs Struct-of-Arrays (SoA)

Consider a geometry primitive used throughout the layout engine:

```cpp
// Array-of-Structs (AoS) — natural OOP layout
struct Shape {
    double x, y;          // position
    double width, height; // bounding box
    LayerId layer;
    NetId net;
    bool selected;
    bool locked;
    // ... 40 more bytes of metadata
};

std::vector<Shape> shapes; // 50,000 elements
```

If a DRC pass only needs `x`, `y`, `width`, `height` for a bounding-box overlap sweep, iterating `shapes` still drags the *entire* struct through cache per element — metadata you don't need is evicting geometry you do. If `Shape` is 96 bytes, a 64-byte cache line holds well under one full object, so almost every access misses.

Struct-of-Arrays flips the layout:

```cpp
// Struct-of-Arrays (SoA) — one contiguous array per field
struct ShapeSet {
    std::vector<double> x, y, width, height;
    std::vector<LayerId> layer;
    std::vector<NetId> net;
    std::vector<bool> selected, locked;
};
```

Now a bounding-box sweep touches four tightly packed `double` arrays. Eight `x` values fit in a single 64-byte cache line, so the CPU streams through them with near-perfect prefetching. The DRC hot loop no longer pays for metadata it isn't using.

**Rule of thumb:** use AoS when you typically touch *most* fields of an object together (e.g., rendering a single selected shape's full properties in a UI panel). Use SoA when a hot loop touches a *narrow slice* of fields across *many* objects (e.g., a DRC pass, a bulk transform, a spatial index build). CAD codebases often end up hybrid: AoS for the "object model" that the UI and undo/redo system reason about, with SoA extraction for hot numerical passes.

### Vectors vs linked structures

A linked list of geometry objects (`next` pointers scattered across the heap, each node a separate allocation) is close to a worst case for cache behavior: each `->next` dereference is a pointer chase to an unpredictable address, so the prefetcher can't help, and each node may be the only useful data in the cache line it drags in.

```cpp
// Bad for hot iteration: 50,000 heap-allocated nodes, no locality
struct GeoNode { Shape s; GeoNode* next; };
GeoNode* head = ...;
for (GeoNode* n = head; n; n = n->next) process(n->s); // pointer chase every step

// Good: contiguous storage, sequential access, hardware prefetcher loves this
std::vector<Shape> shapes; // reserved up front
for (auto& s : shapes) process(s);
```

Walking `std::vector<Shape>` over 50,000 shapes can be an order of magnitude faster than walking an equivalent linked list, purely from cache effects — same O(n) complexity, wildly different wall-clock time. **Why this matters for CAD software:** this is exactly the shape of a full-board DRC pass, a "select all on layer" query, or bulk net-highlighting. Prefer `std::vector` as the default geometry container; reach for node-based structures (trees, graphs) only when the pointer structure *is* the algorithm, e.g., a BVH or R-tree — and even then, keep nodes contiguous where possible (an array-backed tree beats a heap of individually-`new`'d nodes).

---

## 2. Branch prediction

Every `if`, loop condition, and `switch` is a branch. Modern CPUs execute speculatively: they *predict* which way a branch will go and keep executing down that path, committing results once the branch resolves. A correct prediction is essentially free. A wrong one forces a pipeline flush and restart — roughly 10-20 cycles on typical desktop hardware. Paid every iteration of a tight loop over tens of thousands of shapes, that penalty adds up fast.

Predictors are good at *consistent* patterns (a loop that always takes the same branch) and *regular* patterns (alternating predictably). They struggle with **data-dependent, unpredictable branches** — which is exactly what geometry and DRC code is full of:

```cpp
// Unpredictable: whether a shape overlaps the query region depends on
// the data, not on loop structure — the branch predictor has no
// consistent pattern to learn.
for (auto& shape : shapes) {
    if (overlaps(shape.bbox, queryRegion)) {
        violations.push_back(check(shape));
    }
}
```

If roughly half of shapes overlap and half don't, in no particular order, the predictor is essentially guessing, and you pay a misprediction penalty on close to half your iterations.

### Branchless techniques (conceptual)

You don't need to hand-write assembly to benefit from this — but it helps to recognize the shape of the fix:

- **Sort or bucket data by the predicate first.** If you can group shapes by layer or by "candidate for this rule" before the hot loop, the branch inside the loop becomes consistent (all-true or all-false runs), which the predictor handles well.
- **Replace a branch with arithmetic** where the compiler can't already do it for you:
  ```cpp
  // Branchy
  int clamped = (v < 0) ? 0 : v;

  // Branchless (compilers usually generate this automatically for
  // trivial cases like this one — but the technique generalizes to
  // cases the compiler won't catch)
  int clamped = v & ~(v >> 31); // for signed 32-bit v
  ```
  In practice, prefer `std::clamp`/`std::max` and trust the optimizer for simple cases; reserve manual branchless tricks for profiler-identified hot spots where the predicate is genuinely unpredictable.
- **Use lookup tables** to replace a chain of `if`/`else` classifying a value into a small number of categories.

The honest guidance: don't pre-emptively de-branch your DRC code. Write clear branchy code first, profile, and only if a profiler confirms poor prediction (via hardware counters — see the profiling section) should you restructure the data or the branch. Misapplied branchless code is a readability tax with no payoff.

---

## 3. Inlining

A function call has overhead: pushing arguments, jumping, maintaining a stack frame, jumping back. For a large function called occasionally, that's noise. For a tiny function — `Point::distanceSquared()`, an accessor, an operator overload — called millions of times inside a DRC inner loop, the call overhead can rival the cost of the work itself, and it blocks other optimizations (the compiler can't constant-fold or vectorize across an opaque call boundary).

**Inlining** eliminates the call by substituting the function body directly at the call site.

### The `inline` keyword doesn't mean what it sounds like

In modern C++, `inline` does **not** force the compiler to inline a function. Its actual job is to relax the One Definition Rule so a function can be defined identically in multiple translation units (e.g., a header included everywhere) without violating ODR at link time. Whether a call is actually inlined is a compiler heuristic based on function size, call frequency, and optimization level — it happens routinely for functions *not* marked `inline`, and is routinely skipped for functions that are.

```cpp
// This is a hint about linkage, not a command to inline.
inline double distanceSquared(const Point& a, const Point& b) {
    double dx = a.x - b.x, dy = a.y - b.y;
    return dx * dx + dy * dy;
}
```

Small, hot, simple functions like this are excellent inlining candidates and compilers usually inline them without being asked, provided the definition is visible at the call site (which is *why* such functions live in headers).

### When inlining hurts

Inlining trades call overhead for code size. Aggressively inlining large functions bloats the binary, increasing instruction-cache pressure — a bigger instruction footprint can make *everything* slower by evicting other hot code from the I-cache. This is a real failure mode in large CAD codebases with big, "just in case" inlined member functions in widely-included headers. Trust the compiler's cost model; force `noinline`/`always_inline` only after profiling shows the heuristic guessed wrong.

### Link-Time Optimization (LTO)

Normally the compiler can only inline across calls within the same translation unit (`.cpp` file), because that's the unit it sees at once. A call from `drc_engine.cpp` into a function defined in `geometry.cpp` is, by default, a real, non-inlinable call — the compiler doesn't have both bodies in view simultaneously. **LTO** defers optimization to link time, when the linker has visibility across the whole program and can inline across those boundaries. It costs build time — sometimes substantially — in exchange for runtime performance, which is why it's typically enabled for release builds and disabled for day-to-day development. An "LTO" or "whole program optimization" release flag in a build system is doing exactly this.

---

## 4. Move semantics, revisited for performance

Part 4 covered move semantics as an ownership mechanism. Here's the performance framing: a **copy** of a large container duplicates every byte and performs a fresh heap allocation; a **move** just steals the internal pointer/size/capacity, leaving the source valid-but-empty. For a `Polygon` backed by `std::vector<Point>` with thousands of vertices, that's the difference between an O(n) memcpy-and-allocate and an O(1) pointer swap.

```cpp
// Before: Polygon taken by value, then copied again into the container.
// Two full copies of potentially thousands of Point objects.
void addToLayer(Polygon polygon, Layer& layer) {
    layer.polygons.push_back(polygon); // copy #2 (polygon is an lvalue here)
}
Polygon p = buildOutline(shapePoints); // copy #1 into the parameter
addToLayer(p, activeLayer);

// After: pass by const& to avoid the parameter copy, move into storage
// to avoid the container copy.
void addToLayer(const Polygon& polygon, Layer& layer) {
    layer.polygons.push_back(polygon); // still a copy — polygon is const&
}
// ...or, if the caller no longer needs p:
void addToLayer(Polygon polygon, Layer& layer) {   // take by value...
    layer.polygons.push_back(std::move(polygon));  // ...then move, not copy
}
addToLayer(std::move(p), activeLayer); // caller signals p is disposable
```

The "take by value + move" pattern is the idiomatic way to write a function that sometimes needs to store its argument: one move for rvalue callers (cheap), one copy for lvalue callers who still need their object afterward (necessary anyway) — never both.

**Why this matters for CAD software:** geometry objects (`Polygon`, `Path`, `Net`, bounding-volume trees) are frequently large, heap-backed containers. Passing them by value through several layers of a call chain — a common accident during refactoring — silently turns an O(1) operation into O(n) at every layer, and it's invisible in review unless you're specifically looking for it. Default to `const&` for read-only access, take-by-value-then-move when a function needs ownership. Profile before assuming a hot path is copy-free — copies hide well behind clean-looking code.

---

## 5. Memory pools (arena/pool allocation)

Interactive editing is a high-churn workload: dragging a trace, nudging a via, or running a "clean up my routing" pass can create and destroy thousands of small geometry objects — temporary bounding boxes, candidate DRC violation records, spatial-index nodes rebuilt as the layout changes — many times per second.

`malloc`/`new` and `free`/`delete` are general-purpose allocators. They must handle arbitrary sizes, lifetimes, and thread-safety, which means bookkeeping overhead (metadata per allocation, free-list traversal, sometimes lock contention) on *every call*. Paid once, that's negligible. Paid tens of thousands of times a second during an interactive drag, it becomes measurable frame-time cost — and it fragments the heap over a long editing session, degrading both allocator speed and cache locality for everything else.

A **memory pool** (or arena) preallocates a large contiguous block up front and hands out chunks from it with essentially no per-allocation bookkeeping. Deallocation is often either a no-op (for objects with a well-defined batch lifetime, like "all the temporaries used during this DRC pass") or a simple free-list push.

```cpp
// Conceptual sketch of a fixed-size pool for a high-churn primitive.
// Real implementations add alignment handling, growth, and debug checks.
class ViaEditPool {
public:
    explicit ViaEditPool(size_t capacity)
        : storage_(capacity), freeList_() {
        for (size_t i = storage_.size(); i-- > 0; )
            freeList_.push_back(&storage_[i]);
    }

    ViaTemp* acquire() {
        if (freeList_.empty()) throw std::bad_alloc{};
        ViaTemp* p = freeList_.back();
        freeList_.pop_back();
        return p;
    }
    void release(ViaTemp* p) { freeList_.push_back(p); }

private:
    std::vector<ViaTemp> storage_;
    std::vector<ViaTemp*> freeList_;
};
```

Acquire/release here are both O(1) with no syscall, no lock (if the pool is thread-local), and no fragmentation risk — the whole pool lives in one contiguous block, a cache-locality win on top of the allocation-speed win.

**Why this matters for CAD software:** an arena scoped to "one DRC pass" or "one drag-edit gesture" is a natural fit — allocate freely during the operation, then reset the entire arena in O(1) instead of freeing thousands of objects individually. This pattern (sometimes called a "frame allocator" in game engines) applies directly to Allegro-style interactive editing loops.

---

## 6. Allocators, and `std::pmr`

The pool above is a hand-rolled special case of a more general idea: the **allocator** is a pluggable strategy for where an object's memory comes from, decoupled from the container using it. Standard containers have always been allocator-aware (`std::vector<T, Alloc>`), but pre-C++17 custom allocators were painful — the allocator type leaked into the container's *type*, so a `vector` using a pool allocator and one using the default allocator were different, incompatible types.

**C++17's `std::pmr`** (polymorphic memory resources, `<memory_resource>`) fixes the ergonomics: the allocation *strategy* becomes a runtime polymorphic object (a `memory_resource`), not a compile-time template parameter, so `std::pmr::vector<Point>` is a single concrete type regardless of what's backing it.

```cpp
#include <memory_resource>
#include <vector>

// A monotonic buffer resource: bump-pointer allocation from a fixed
// stack buffer, falling back to the default allocator only on overflow.
// Ideal for a short-lived, high-churn scope like one DRC pass.
void runClearanceCheck(const std::vector<Shape>& shapes) {
    std::array<std::byte, 64 * 1024> buffer;
    std::pmr::monotonic_buffer_resource pool{buffer.data(), buffer.size()};

    std::pmr::vector<Violation> violations{&pool}; // allocates from `pool`
    for (auto& s : shapes) {
        if (auto v = checkAgainstNeighbors(s)) violations.push_back(*v);
    }
    report(violations);
} // `pool` and everything allocated from it is torn down together, fast
```

This is essentially the arena idea from the previous section, expressed with a standard, composable interface that any `std::pmr`-aware container understands — pool-allocation speed without hand-rolling a container.

**Why this matters for CAD software:** scoped hot operations (one DRC pass, one net-highlight query, one auto-router iteration) that allocate many short-lived small objects are exactly `std::pmr`'s sweet spot. Reach for it once profiling has identified allocation churn as the bottleneck — not as a default everywhere, since `pmr` containers add indirection and are easy to misuse if the underlying buffer's lifetime isn't managed carefully (a `monotonic_buffer_resource` on the stack must outlive every container built from it).

---

## 7. Profiling: measure before you optimize

The single most important rule in this chapter: **do not optimize what you have not measured.** Intuition about where time goes in a large, unfamiliar codebase is wrong astonishingly often — the actual bottleneck is frequently a "boring" spot (a logging call left in a hot loop, an accidental O(n²) from a linear search inside a loop, a copy hiding behind an innocuous signature) rather than the algorithm you assumed was slow.

### Sampling vs instrumenting profilers

- **Sampling profilers** (Visual Studio's CPU Usage tool, Linux `perf`, VTune) periodically interrupt the program and record the call stack. Over thousands of samples this builds a statistical picture of where time is spent, with low enough overhead to profile close to production-realistic conditions. This is almost always where you should start.
- **Instrumenting profilers** insert timing code at function entry/exit to get exact call counts and cumulative times per function. More precise for call-graph shape, but the instrumentation overhead itself can distort timing for very small, very hot functions — you can end up "measuring the ruler."

A practical workflow: use the Visual Studio CPU Usage profiler (sampling) for a first pass to find the hot 10% of code, then add targeted manual timers (`std::chrono::steady_clock`, or a scoped RAII timer) around a specific suspect function for repeatable before/after measurement. On Linux, `perf record` + `perf report`, or a flame-graph generator, plays the same role.

### Reading a flame graph

A flame graph turns thousands of stack samples into one picture: the x-axis is (typically alphabetically sorted, *not* time-ordered) samples, the y-axis is stack depth, and each box is a function — its **width is proportional to the time it was on-CPU** across all samples, either itself or via its children.

```
        ┌───────────────────────────────────────────────────┐
   4    │              checkClearance()  (very hot)          │
        ├───────────────────────────────────────────────────┤
   3    │   overlaps()      │       spatialQuery()            │
        ├───────────────────┼─────────────┬───────────────────┤
   2    │  bboxTest()       │ nodeVisit()  │   nodeVisit()      │
        ├────────────────────┴─────────────┴───────────────────┤
   1    │                    runDrcPass()                        │
        ├─────────────────────────────────────────────────────┤
   0    │                        main()                          │
        └─────────────────────────────────────────────────────┘
   wide box = lots of samples landed here = hot path — investigate first
```

The box you want is the **widest box near the top of a tall stack** — a specific, narrow function consuming a lot of time directly, which is usually your best optimization target. A "flat and wide everywhere" profile with no single dominant box is a different problem entirely.

### Hot path vs death-by-a-thousand-cuts

Two different profiler pictures call for different responses:

- **A hot path**: one or a few functions dominate (wide, tall boxes). Fix: targeted optimization of that specific function/algorithm — often the highest-leverage work you'll do all week.
- **Death by a thousand cuts**: no single function stands out; time is spread evenly across hundreds of small call sites. This usually isn't a "make this loop faster" problem — it's symptomatic of systemic overhead (excessive small allocations, virtual dispatch in a hot path, logging left on by default, debug checks compiled into release). The fix is architectural (pooling, reducing indirection, build-flag review), not a single micro-optimization.

Profile again after every change. It's common to "fix" the profiled bottleneck only to reveal a second one that was previously hidden behind it — normal and expected, not a sign you did something wrong.

---

## 8. False sharing

This one is subtle and shows up specifically in multithreaded code, so it's worth understanding before Part 9's full treatment. Cache coherency between cores operates at the granularity of a whole cache line, not individual bytes. If two threads on two different cores write to two *different* variables that happen to live in the *same* cache line, the coherency protocol treats it as contention: every write from one core invalidates the other core's cached copy of that line, forcing a reload — even though the threads never touch each other's actual data.

```
   Thread A's counter          Thread B's counter
        │                            │
        ▼                            ▼
   ┌─────────┬─────────┬ ... ┬─────────┬─────────┐
   │ counterA│ counterB│  ... same 64-byte cache line ...│
   └─────────┴─────────┴ ... ┴─────────┴─────────┘
   Core 0 writes counterA → invalidates Core 1's cached line
   Core 1 writes counterB → invalidates Core 0's cached line
   Result: constant cross-core cache-line ping-pong, despite
   the two threads logically never sharing data.
```

A classic trigger: a small array of per-thread counters, e.g. `std::atomic<int> perThreadViolationCount[numThreads];`, used by worker threads running parallel DRC checks on different board regions. The counters are logically independent, but if packed tightly in an array, adjacent counters share cache lines, and every increment from every thread contends with its neighbors — multithreaded code can end up *slower* than single-threaded, purely from this effect, despite doing zero "wrong" logical work.

**Fix: padding/alignment** so each thread's hot data occupies its own cache line:

```cpp
// Before: false sharing — 8 ints of 4 bytes each pack into one 64-byte
// cache line, so all 8 threads contend on every increment.
std::atomic<int> perThreadCount[8];

// After: pad each entry out to a full cache line (C++17's
// std::hardware_destructive_interference_size gives the platform's
// cache-line size where available).
struct alignas(64) PaddedCounter {
    std::atomic<int> value{0};
    // remaining bytes in the 64-byte line are unused padding
};
std::vector<PaddedCounter> perThreadCount(8);
```

**Why this matters for CAD software:** as Allegro parallelizes DRC, spatial-index construction, or auto-routing across cores (Part 9), any per-thread scratch state — counters, partial result buffers, small work-stealing queues — is a false-sharing candidate if laid out as a tight array. The algorithm is correct and the parallelism is real, but performance is still bad, and it's invisible unless you know to look for it (a flame graph shows time in atomic/cache-coherency traffic, not an obvious "bug").

---

## 9. SIMD (vectorization)

A scalar CPU instruction operates on one value at a time. **SIMD** (Single Instruction, Multiple Data) instructions operate on several values packed into one wide register simultaneously — e.g., four `double`s or eight `float`s in one instruction on common x86-64 hardware (SSE/AVX). For data-parallel, uniform work — "apply this same transform to every point in this array" — SIMD can offer a large throughput improvement for the same instruction count.

Two ways to get it:

- **Auto-vectorization**: the compiler recognizes a loop is safe and profitable to vectorize and emits SIMD instructions on its own, at sufficient optimization levels (`-O2`/`-O3`, or `/O2` with vectorization flags on MSVC). This works best on simple loops over contiguous data with no aliasing ambiguity, no data-dependent branches, and no opaque function calls — another reason SoA layouts and flat loops matter: they're what the auto-vectorizer can actually work with.
- **Intrinsics**: hand-written, compiler-specific functions (e.g., `_mm256_add_pd`) that map close to 1:1 to SIMD instructions, giving explicit control when auto-vectorization fails to kick in.

```cpp
// A loop shaped for auto-vectorization: contiguous SoA data, no
// branches, no aliasing ambiguity (restrict-qualified in practice).
void applyTranslation(std::vector<double>& xs, std::vector<double>& ys,
                       double dx, double dy) {
    const size_t n = xs.size();
    for (size_t i = 0; i < n; ++i) {
        xs[i] += dx; // compiler can plausibly emit this as 4-wide SIMD adds
        ys[i] += dy;
    }
}
```

Compare this to the same operation over an AoS `std::vector<Shape>` with a `bool selected` flag interleaved between the coordinates: the branch and non-contiguous layout both make auto-vectorization far less likely to trigger — SIMD-friendliness is another reason SoA layouts pay off in geometry-heavy code.

**Why this matters for CAD software:** bulk geometric transforms (move/rotate/scale a selection of thousands of shapes), bounding-box recomputation, and coordinate-system conversions (design units to display pixels during a redraw) are textbook data-parallel operations. Don't reach for intrinsics first — write simple, flat, branch-free loops over contiguous SoA data, check with the compiler's vectorization report (`/Qvec-report` on MSVC, `-fopt-info-vec` on GCC/Clang) whether auto-vectorization fired, and only escalate to intrinsics for a profiler-confirmed hot loop the compiler won't vectorize on its own.

---

## 10. Multithreading — a performance-lens preview

Multithreading is a lever for **throughput**, not a free win, and it's covered in full in Part 9 (thread pools, synchronization primitives, task-based parallelism, concurrency pitfalls specific to a shared design database). From a pure performance-engineering standpoint, keep two things in mind heading into that material:

1. Parallelism only helps the portion of work that's actually parallelizable — precisely what Amdahl's Law (next section) quantifies. Throwing threads at a DRC pass that spends most of its time in one unavoidably sequential step (e.g., loading and indexing the board before checks can start) yields disappointing speedups no matter how many cores you use.
2. Naively parallelized code can be *slower* than single-threaded code if it introduces lock contention or false sharing (section 8) that outweighs the benefit of more cores. More threads is not automatically more performance — only if the workload is genuinely independent and shared-state overhead stays low.

---

## 11. Scalability: algorithmic vs hardware

There are two independent axes of "does this scale," and confusing them is a common and expensive mistake:

- **Algorithmic scalability**: how does runtime grow as input size *n* grows? This is Big-O, and it's a property of the algorithm, not the machine.
- **Hardware scalability**: given a fixed algorithm, how does runtime improve as you throw more cores/memory/faster storage at it?

More hardware cannot fix a bad algorithm's growth rate — it can only shift the constant. A **DRC pass that does naive O(n²) pairwise clearance checks** across every pair of nets on a 50,000-net board performs on the order of 1.25 billion checks. Doubling the core count roughly halves that fixed 1.25 billion — unusably slow becomes still-unusably-slow-but-half-as-much. Replacing the naive scan with a **spatial index** (a grid, quadtree, or R-tree that answers "what's near this shape" in roughly O(log n)) turns the same pass into roughly O(n log n) — tens of millions of checks instead of over a billion, achievable on a *single* core, a gap no amount of additional hardware could close by parallelizing the O(n²) version.

### Amdahl's Law

Amdahl's Law formalizes the ceiling on speedup from parallelizing part of a program. If a fraction *p* of the total runtime is parallelizable (and the rest, `1 - p`, is inherently sequential), the maximum possible speedup with *N* processors is:

```
Speedup(N) = 1 / ( (1 - p) + p/N )
```

As *N → ∞*, speedup approaches `1 / (1 - p)` — a hard ceiling set entirely by the sequential fraction. If only 75% of your DRC pass is parallelizable (the per-region checks) and 25% is inherently sequential (loading the board, building the initial spatial index, merging results), even infinite cores cap speedup at `1 / 0.25 = 4×`. A 16-core machine gets you *nowhere near* 16× — maybe 3.5-3.8× in practice — and that gap is not a bug, it's math.

**Why this matters for CAD software:** this directly answers "why doesn't a 16-core workstation make our O(n²) algorithm fast" — it doesn't, because algorithmic complexity dominates at scale in a way hardware parallelism structurally cannot undo, and Amdahl's Law caps even the parallel portion's payoff. The right sequence: fix the algorithm's asymptotic behavior first, *then* parallelize what's left. Parallelizing a fundamentally bad algorithm is optimizing the wrong variable.

---

## 12. Optimization strategy: the discipline

Pulling the whole chapter together, the discipline looks like this:

1. **Know your data scale before you write the algorithm.** A board with 200 nets and one with 50,000 nets are different engineering problems. Code that's "fine" at prototype scale can be catastrophic at production scale if its complexity class is wrong — not something you can profile your way out of after the fact if the data structure itself is the bottleneck.
2. **Don't prematurely optimize — but don't confuse "premature" with "foundational."** Micro-optimizing a cold path nobody will notice, before measuring anything, is a waste of time. Choosing O(n²) over O(n log n) for a routine you know will run on 50,000-element inputs "because we'll optimize later" is deferred debt with compounding interest — later is when board sizes have grown and the fix requires more surgery, not less.
3. **Profile first, always.** Use a sampling profiler to find the actual hot path before touching code. Intuition is frequently wrong, and "obviously slow-looking" code is often not where the time goes.
4. **Fix the actual bottleneck, not the one you assumed.** If the flame graph says the time is in a spatial-index rebuild, don't spend the afternoon hand-optimizing an unrelated string-formatting function nearby.
5. **Measure again after the fix.** Confirm the change moved the needle, and check whether it exposed a new bottleneck now that the old one is gone.
6. **Prefer the algorithmic fix over the micro-optimization when both are available.** A better data structure or complexity class usually beats hand-tuned instruction-level tricks by a wide margin, and is usually more maintainable too.
7. **Only reach for pools/`pmr`/SIMD/intrinsics/manual branchless code once profiling has implicated that layer.** These are precision tools for a confirmed bottleneck, not defaults to sprinkle across a codebase — misapplied, they add complexity for zero measured benefit.

---

## Common performance pitfalls in CAD-style geometry code

| Symptom | Root cause | Fix |
|---|---|---|
| Full-board DRC pass gets dramatically slower as board size grows, worse than linearly | O(n²) pairwise checks (every net checked against every other net) | Spatial index (grid/quadtree/R-tree) to query nearby geometry in ~O(log n); reduces the whole pass to ~O(n log n) |
| Canvas stutters or freezes during mouse drag | Full-canvas redraw triggered on every mouse-move event, redrawing geometry that hasn't changed | Dirty-rect/incremental redraw: track only the invalidated region and repaint just that area, or defer to the next vsync/frame boundary |
| Iterating all shapes is slow even though the loop body is trivial | Array-of-Structs layout drags unused fields through cache; or a linked-list of heap nodes prevents prefetching | Struct-of-Arrays for hot numeric passes; contiguous `std::vector` instead of node-based lists for hot iteration |
| Function that "just forwards an object" is a measurable hot spot | Geometry object (`Polygon`, `Path`) passed/returned by value, copied at every call-chain layer | Pass by `const&` for read-only use; take-by-value-then-`std::move` when ownership transfer is needed |
| Interactive editing (drag/nudge) causes visible frame hitches | `malloc`/`free` churn from creating/destroying many small temporary geometry objects every frame | Arena/pool allocator scoped to the edit gesture, or `std::pmr` with a `monotonic_buffer_resource` |
| Parallel DRC across cores is barely faster than single-threaded, or slower | False sharing — per-thread counters/results packed into the same cache line | Pad per-thread state to a full cache line (`alignas(64)`, `std::hardware_destructive_interference_size`) |
| 16-core machine doesn't meaningfully speed up a "parallelized" report generation | Sequential fraction dominates (Amdahl's Law), or the underlying algorithm is still O(n²)/O(n³) regardless of thread count | Fix algorithmic complexity first; parallelize only the genuinely independent, already-efficient portion |
| Debug build is fast enough, release build regression report shows it's slow at scale | Testing/prototyping only ever used small sample boards, so a bad complexity class went unnoticed | Test and profile against production-representative data volumes (tens of thousands of nets/shapes), not toy inputs |
| A "hot" loop over `std::vector<Shape>` won't auto-vectorize | Branch inside the loop body, or AoS layout with non-contiguous relevant fields | Hoist branch-independent work out, sort/bucket by predicate first, or restructure to SoA for the numeric-only pass |
| Repeated `push_back` on a `std::vector` in a hot path is slower than expected | No `reserve()`, so the vector reallocates and copies/moves its contents repeatedly (geometric growth still means O(log n) reallocations, each O(current size)) | `vec.reserve(expectedCount)` up front when the final size is knowable |

### Bonus before/after: `reserve()` to avoid reallocation churn

```cpp
// Before: unknown final size, vector reallocates (and moves/copies
// every existing element) roughly every time it outgrows its capacity.
std::vector<Point> outline;
for (auto& seg : pathSegments) {
    outline.push_back(seg.start);
    outline.push_back(seg.end);
}

// After: size is knowable in advance — reserve once, zero reallocations.
std::vector<Point> outline;
outline.reserve(pathSegments.size() * 2);
for (auto& seg : pathSegments) {
    outline.push_back(seg.start);
    outline.push_back(seg.end);
}
```

For a path with a few thousand segments rebuilt on every edit during interactive routing, this alone can remove a visible chunk of per-frame allocation cost — a one-line fix, but only findable by first noticing (via profiling) that vector growth was showing up as a hot spot.

---

## Summary

Performance in a CAD platform like Allegro is not about clever tricks sprinkled everywhere — it's knowing where your data actually lives (cache locality), what the hardware is good and bad at predicting (branches), what your abstractions actually cost at scale (copies, allocation, virtual calls), and having the discipline to measure before and after every change. The biggest wins almost always come from getting the *algorithmic complexity* right for your actual data scale (tens of thousands of shapes and nets, not toy unit-test inputs) and from cache-friendly, contiguous data layouts. Pools, `pmr`, SIMD, and false-sharing-aware padding are real, valuable tools — but they're precision instruments for a bottleneck a profiler has already pointed you at, not a checklist to apply blindly. Part 9 picks up multithreading in full detail, building directly on the false-sharing and Amdahl's Law groundwork laid here.
