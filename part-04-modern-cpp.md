---
---
# Part 4 — Modern C++ for Large Enterprise Applications

> Scope note: This chapter assumes you can already read C++ — you know what a class is, you've written loops and functions, and you've used `std::vector` at least once. Our goal here is to take you from "I can write C++" to "I can write and review Modern C++ (C++17/C++20) the way it is written in a large, long-lived, multi-million-line enterprise codebase" — the kind of codebase a CAD/EDA platform like Allegro represents. Everywhere you see a claim about "how Allegro likely does X," treat it as an illustrative, plausible pattern for a system of this size and age, not a verified fact about Cadence's actual source. The point is to build the right mental model, not to memorize trivia about a codebase you don't have access to.

Large C++ codebases live for decades. Code you write during your internship may still be running, unmodified, in production builds ten years from now — sitting underneath a PCB layout engine that someone is using to route a five-hundred-dollar board for a satellite. That reality shapes everything in this chapter: enterprise C++ style favors predictability, safety, and maintainability over cleverness. Modern C++ (C++17 and C++20) gives us tools to write code that is simultaneously *safer* and *faster* than the C++98/03 idioms it replaces — but only if you understand the tools deeply enough to use them correctly under deadline pressure.

---

## Table of Contents

1. Object Lifetime
2. RAII (Resource Acquisition Is Initialization)
3. Copy Semantics
4. Move Semantics
5. Rule of Five
6. Rule of Zero
7. Templates
8. STL Containers Overview
9. Iterators
10. Smart Pointers
11. Inheritance
12. Polymorphism
13. Virtual Dispatch
14. Composition (and Composition over Inheritance)
15. `constexpr` and Compile-Time Values
16. Lambdas
17. Concepts (C++20)
18. Ranges (C++20)
19. Memory Allocation (new/delete, placement new, stack vs. heap)
20. Custom Allocators
21. Containers Revisited — Complexity and Tradeoffs
22. Thread Safety Basics
23. Const Correctness
24. Exception Safety
25. Compile-Time Programming (Templates + `constexpr` + Concepts)
26. Design Patterns in Enterprise C++
27. Chapter Self-Check Questions

---

## 1. Object Lifetime

**Explanation**

Every object in C++ has a *lifetime*: it begins when construction completes and ends when destruction begins. Between those two events, the object is valid — you may call member functions on it, read and write its state, and pass references or pointers to it. Outside that window, any use is undefined behavior (UB), even if the memory "looks fine."

Lifetime is distinct from *scope*. A local variable's scope ends at the closing brace, and (barring `std::move` shenanigans) its lifetime ends there too — but a `std::unique_ptr` returned from a factory function has a lifetime that can vastly outlive the scope in which it was created. Understanding lifetime means being able to answer, for any object, "who is responsible for ending this, and when?" at every point in the program.

In enterprise codebases, lifetime bugs (use-after-free, dangling references, double-free) are historically the single largest source of security vulnerabilities and crash reports. Modern C++ style is largely an organized campaign against these bugs: RAII, smart pointers, and value semantics all exist to make lifetime *obvious from the type*, rather than something you have to trace through the whole program to verify.

**Code**

```cpp
#include <memory>
#include <string>

class NetSegment {
public:
    explicit NetSegment(std::string name) : name_(std::move(name)) {}
    const std::string& name() const { return name_; }
private:
    std::string name_;
};

const std::string& dangerous_example() {
    NetSegment local_segment("GND");      // lifetime begins here
    return local_segment.name();          // returns a reference into local_segment
}                                          // local_segment's lifetime ends here —
                                           // the returned reference now dangles!

std::unique_ptr<NetSegment> safe_example() {
    // The object's lifetime is now tied to the unique_ptr, which the caller owns.
    return std::make_unique<NetSegment>("VCC");
}
```

**Pitfalls**

- Returning a reference or pointer to a local (stack) variable, or to a temporary.
- Storing a reference/pointer as a class member without confirming the referent outlives the class instance.
- Using an object after it has been moved-from as if it still holds its old value (moved-from objects are valid but *unspecified*).
- Iterator/reference invalidation: many container operations (e.g., `vector::push_back` triggering reallocation) silently end the lifetime of previously-valid references and iterators.
- Static initialization order fiasco: relying on the construction order of `static`/global objects defined in different translation units.

**Best practices**

- Prefer value semantics and smart pointers over raw owning pointers so lifetime is encoded in the type system.
- When a function returns something "by reference," document (or better, enforce via types like `std::string_view` with clear ownership comments) whose lifetime backs it.
- Run under AddressSanitizer / a debug STL regularly — lifetime bugs are exactly what these tools are built to catch.
- Treat "moved-from" objects as write-only until reassigned or destroyed.
- Avoid function-local `static` objects with complex, order-dependent initialization across translation units; prefer the "construct-on-first-use" idiom if you must.

**Common Cadence/Allegro usage**

In a CAD platform, the board database (nets, shapes, vias, layers, components) forms a large object graph with cross-references — a via belongs to a net, a net has a list of connected pins, a pin belongs to a component instance. In a codebase like Allegro's, you would plausibly see strict conventions about who *owns* each node in that graph (usually the database/document object) versus who merely *observes* it (UI panels, DRC engines, netlist exporters) via non-owning pointers or IDs. Getting this ownership model wrong is exactly the kind of bug that produces a crash three clicks after a "successful" board edit — so lifetime discipline tends to be treated as a first-class design concern, not an afterthought.

---

## 2. RAII (Resource Acquisition Is Initialization)

**Explanation**

RAII binds a resource's lifetime to an object's lifetime. Acquire the resource in the constructor; release it in the destructor. Because C++ guarantees destructors run when an object goes out of scope — including during stack unwinding from an exception — RAII gives you deterministic, exception-safe cleanup without a `finally` block. RAII is not just for memory: it applies equally to file handles, mutex locks, database transactions, network sockets, and — very relevant to a CAD tool — "begin/end" bracketed operations like undo transactions or batch geometry updates.

**Code**

```cpp
#include <mutex>
#include <stdexcept>

class UndoTransaction {
public:
    explicit UndoTransaction(Database& db) : db_(db) {
        db_.beginTransaction();
    }
    ~UndoTransaction() {
        if (!committed_) {
            db_.rollbackTransaction();   // safety net if an exception unwinds through here
        }
    }
    void commit() {
        db_.commitTransaction();
        committed_ = true;
    }

    UndoTransaction(const UndoTransaction&) = delete;
    UndoTransaction& operator=(const UndoTransaction&) = delete;

private:
    Database& db_;
    bool committed_ = false;
};

void moveComponent(Database& db, ComponentId id, Point newLocation) {
    UndoTransaction txn(db);          // resource acquired: an open transaction
    db.setComponentLocation(id, newLocation);
    if (!db.isLocationLegal(id)) {
        throw std::runtime_error("Illegal placement"); // txn destructor rolls back automatically
    }
    txn.commit();                     // resource released cleanly on success
}                                     // txn destructor runs here regardless of path taken
```

**Pitfalls**

- Forgetting to disable copy (or defining copy incorrectly) on an RAII type, leading to double-release of the underlying resource.
- Doing meaningful work in a destructor that can throw — destructors should be `noexcept` (implicitly are, by default) and must not let exceptions escape.
- Manually calling "release" logic *and* relying on the destructor, causing double-free/double-unlock.
- Wrapping a resource but forgetting an early-return or exception path that skips release when RAII isn't actually used consistently.

**Best practices**

- Every raw resource handle (file descriptor, lock, transaction, GPU handle) should be wrapped in exactly one RAII type before it's used elsewhere in the codebase.
- Use standard RAII wrappers where they exist: `std::lock_guard`/`std::unique_lock` for mutexes, `std::unique_ptr`/`std::shared_ptr` for memory, `std::fstream` for files.
- Keep RAII types small and single-purpose ("owns one thing") rather than bundling unrelated cleanup into one class.
- Make RAII types move-only (Rule of Five, see §5) unless a resource genuinely supports safe sharing.

**Common Cadence/Allegro usage**

Undo/redo is a defining feature of interactive CAD tools, and RAII maps onto it almost perfectly: a "start undo group" / "close undo group" pair is naturally expressed as a stack-allocated guard object, so that any early return or thrown exception during a complex edit (e.g., "auto-route this net") still leaves the undo stack in a consistent state. Similarly, batch geometry operations often need to suspend expensive incremental updates (like DRC re-checking or screen redraws) during a multi-step edit and resume them afterward — a `ScopedUpdateSuspender`-style RAII guard is a very plausible pattern for that in a codebase of this kind.

---

## 3. Copy Semantics

**Explanation**

Copying an object produces a second, independent object with equivalent value. The compiler synthesizes a copy constructor and copy-assignment operator by default, member-wise copying each field. That default is correct for types made entirely of value members (ints, strings, vectors of values) but *wrong* for types that manage a raw resource (a raw pointer, a file handle) unless you define copy explicitly to do a deep copy — otherwise two objects end up pointing at the same resource, and whichever is destroyed first invalidates the other.

**Code**

```cpp
#include <cstring>
#include <memory>

class PolygonBuffer {
public:
    PolygonBuffer(const double* points, std::size_t count)
        : count_(count), data_(std::make_unique<double[]>(count)) {
        std::memcpy(data_.get(), points, count * sizeof(double));
    }

    // Explicit deep copy — the default member-wise copy of a unique_ptr
    // would not compile (unique_ptr is move-only), which is exactly the
    // kind of compiler-enforced safety net you want here.
    PolygonBuffer(const PolygonBuffer& other)
        : count_(other.count_), data_(std::make_unique<double[]>(other.count_)) {
        std::memcpy(data_.get(), other.data_.get(), count_ * sizeof(double));
    }

    PolygonBuffer& operator=(const PolygonBuffer& other) {
        if (this != &other) {
            auto newData = std::make_unique<double[]>(other.count_);
            std::memcpy(newData.get(), other.data_.get(), other.count_ * sizeof(double));
            data_ = std::move(newData);
            count_ = other.count_;
        }
        return *this;
    }

private:
    std::size_t count_;
    std::unique_ptr<double[]> data_;
};
```

**Pitfalls**

- Relying on the compiler-generated (shallow, member-wise) copy for a class holding a raw owning pointer — this is the classic "double free" bug.
- Forgetting the self-assignment check (`if (this != &other)`) in a hand-written copy-assignment operator that releases-then-acquires resources.
- Accidentally copying expensive objects (e.g., large `std::vector<Point>` geometry buffers) by value in a function parameter instead of taking a `const&`.
- Copying polymorphic objects through a base-class pointer/reference, causing "slicing" (see §12).

**Best practices**

- Default to `const T&` (or, increasingly, pass-by-value + move for sink parameters) rather than copying large objects implicitly.
- If a type shouldn't be copied at all (e.g., it wraps a unique OS handle), delete the copy operations explicitly: `T(const T&) = delete;`.
- Prefer `= default` for copy operations whenever member-wise copy is actually correct — don't hand-write what the compiler already does right.
- Mark single-argument constructors `explicit` to avoid accidental implicit conversions masquerading as copies.

**Common Cadence/Allegro usage**

Geometry primitives (a `Point`, a `Rect`, a small `Polygon` with a handful of vertices) are natural value types and are plausibly copied freely and cheaply throughout a layout engine — copying a `Point` is copying two doubles. Heavier objects like an entire footprint definition, a full net's routing history, or a technology-file rule set are the kind of thing you'd expect a large CAD codebase to make deliberately non-copyable (or copyable only via an explicit `clone()`), specifically to stop accidental expensive or semantically-wrong copies of "big" domain objects from creeping into hot paths.

---

## 4. Move Semantics

**Explanation**

Move semantics (introduced in C++11) let you *transfer* ownership of a resource from one object to another instead of duplicating it. A move constructor/assignment "steals" the internal state of the source (e.g., a pointer and a size) and leaves the source in a valid-but-unspecified (typically empty) state. This turns what used to be an O(n) deep copy into an O(1) pointer swap for resource-owning types like `std::vector`, `std::string`, and `std::unique_ptr`.

The key vocabulary: an *lvalue* is (roughly) anything with a name/address you can take again later; an *rvalue* is a temporary. `T&&` is an rvalue reference — it binds to rvalues (and to lvalues explicitly cast via `std::move`). `std::move(x)` doesn't move anything itself; it's just a cast that says "treat `x` as an rvalue," permitting the compiler to select a move overload.

**Code**

```cpp
#include <utility>
#include <vector>

class GeometryBuffer {
public:
    GeometryBuffer(std::size_t n) : size_(n), data_(new double[n]) {}

    // Move constructor: steal the pointer, null out the source.
    GeometryBuffer(GeometryBuffer&& other) noexcept
        : size_(other.size_), data_(other.data_) {
        other.size_ = 0;
        other.data_ = nullptr;
    }

    // Move assignment
    GeometryBuffer& operator=(GeometryBuffer&& other) noexcept {
        if (this != &other) {
            delete[] data_;
            data_ = other.data_;
            size_ = other.size_;
            other.data_ = nullptr;
            other.size_ = 0;
        }
        return *this;
    }

    ~GeometryBuffer() { delete[] data_; }

    GeometryBuffer(const GeometryBuffer&) = delete;
    GeometryBuffer& operator=(const GeometryBuffer&) = delete;

private:
    std::size_t size_;
    double* data_;
};

std::vector<GeometryBuffer> loadBuffers() {
    std::vector<GeometryBuffer> buffers;
    buffers.push_back(GeometryBuffer(1024));   // temporary -> moved into the vector, not copied
    return buffers;                            // NRVO/move on return, no deep copy
}
```

**Pitfalls**

- Forgetting `noexcept` on move constructors — `std::vector` will silently fall back to *copying* elements during reallocation instead of moving them if the move constructor isn't marked `noexcept` (because it must offer the strong exception guarantee).
- Using an object after `std::move(obj)` as though it still holds meaningful data.
- Writing a move constructor that forgets to leave the source in a destructible, safe state (e.g., forgetting to null out a stolen pointer, causing double-free).
- Calling `std::move` on a `const` object — it silently degrades to a copy, since you can't move out of `const`.
- Overusing `std::move` on values already about to be returned/passed, which can defeat NRVO/copy elision.

**Best practices**

- Always mark move constructors/assignment `noexcept` when the operations genuinely cannot throw (usually true for pointer-stealing moves).
- Let `std::move` mark *intent to transfer ownership*, not "make this faster" — apply it specifically where you're sure the source's value is no longer needed.
- Prefer `= default` for move operations when all members are themselves cheaply movable (vectors, strings, smart pointers).
- Don't `std::move` a local variable being returned — the compiler already applies move (or full elision) automatically in that case, and explicit `std::move` can actually *block* copy elision.

**Common Cadence/Allegro usage**

Large geometry containers (polygon vertex lists, net routing paths, DRC violation lists) are exactly the kind of object where move semantics pay off: passing a freshly-computed routing result out of a router function, or shuffling large collections of shapes between processing stages of a design-rule check, becomes an O(1) transfer instead of an O(n) deep copy. In a codebase that predates C++11, you'd historically see this worked around with manual "swap" functions or output parameters; modern Allegro-style code plausibly leans on move semantics (and guaranteed copy elision in C++17) to get the same efficiency with far less boilerplate.

---

## 5. Rule of Five

**Explanation**

If a class needs to define *any one* of: destructor, copy constructor, copy-assignment operator, move constructor, or move-assignment operator, it almost always needs to define (or explicitly `= default`/`= delete`) *all five*. This is the "Rule of Five" (an extension of the older "Rule of Three," which predates move semantics). The reasoning: if you need a custom destructor, it's because your class manages a resource — and the compiler-generated copy/move operations, which just do member-wise copy/move, are almost certainly wrong for that resource unless you say otherwise.

```mermaid
classDiagram
    class ResourceOwner {
        -Handle* handle_
        +ResourceOwner(Handle*)
        +~ResourceOwner()
        +ResourceOwner(const ResourceOwner&)
        +ResourceOwner& operator=(const ResourceOwner&)
        +ResourceOwner(ResourceOwner&&) noexcept
        +ResourceOwner& operator=(ResourceOwner&&) noexcept
    }
    note for ResourceOwner "Defines a destructor, so it must also\ndefine or explicitly delete all four\ncopy/move operations (Rule of Five)."
```

**Code**

```cpp
class FileHandleOwner {
public:
    explicit FileHandleOwner(const char* path) : fd_(openFile(path)) {}

    ~FileHandleOwner() { if (fd_ != InvalidFd) closeFile(fd_); }                 // 1. destructor

    FileHandleOwner(const FileHandleOwner&) = delete;                           // 2. copy ctor
    FileHandleOwner& operator=(const FileHandleOwner&) = delete;                // 3. copy assign

    FileHandleOwner(FileHandleOwner&& other) noexcept                          // 4. move ctor
        : fd_(other.fd_) { other.fd_ = InvalidFd; }

    FileHandleOwner& operator=(FileHandleOwner&& other) noexcept {             // 5. move assign
        if (this != &other) {
            if (fd_ != InvalidFd) closeFile(fd_);
            fd_ = other.fd_;
            other.fd_ = InvalidFd;
        }
        return *this;
    }

private:
    static constexpr int InvalidFd = -1;
    int fd_;
};
```

**Pitfalls**

- Defining only a destructor and leaving the compiler to generate copy operations — this compiles silently and produces a double-free/use-after-free at runtime.
- Declaring a destructor, which *disables* the compiler's implicit generation of move operations — the class then silently falls back to (expensive, and possibly wrong) copy operations wherever a move was expected, with no compile error.
- Inconsistent behavior between copy and move variants (e.g., move "forgets" to reset a field that the destructor depends on).

**Best practices**

- Treat "I need a custom destructor" as a trigger to immediately write out all five special members, even if some are just `= delete`.
- Prefer the Rule of Zero (§6) so you rarely have to hand-write the Rule of Five at all.
- Use `= default` liberally to be explicit about intent even when the compiler's behavior is already correct — it documents to future readers and to the compiler ("I thought about this") that the choice was deliberate.
- Static-assert or unit-test move semantics for performance-critical types (e.g., assert a move doesn't allocate) if it matters for hot paths.

**Common Cadence/Allegro usage**

Anywhere a class in a large CAD engine wraps a raw resource directly — a native graphics context handle, a legacy C library's opaque struct pointer, a memory-mapped file for a large design database — you would expect the surrounding C++ wrapper class to follow the Rule of Five explicitly, precisely because getting it wrong causes intermittent, hard-to-reproduce crashes when, say, an undo/redo operation copies or moves a data structure that was assumed "cheap" to duplicate.

---

## 6. Rule of Zero

**Explanation**

The Rule of Zero says: *design your classes so they don't need to declare any of the five special member functions at all.* Instead of a class directly owning a raw resource, it should own the resource *through* a type that already manages that resource correctly — `std::vector`, `std::string`, `std::unique_ptr`, `std::shared_ptr`. If every member of your class already has correct copy/move/destroy behavior, the compiler-generated special members (all defaulted) are correct too, and you write zero boilerplate. This is the modern, preferred counterpart to the Rule of Five: Rule of Five is what you do when you *are* the resource-owning wrapper; Rule of Zero is what everyone building on top of that wrapper should do.

**Code**

```cpp
#include <memory>
#include <string>
#include <vector>

// No destructor, no copy/move operations declared here at all.
// Every member already manages its own lifetime correctly, so the
// compiler-generated special members are all correct "for free."
class Footprint {
public:
    Footprint(std::string name, std::vector<Point> outline)
        : name_(std::move(name)), outline_(std::move(outline)) {}

private:
    std::string name_;
    std::vector<Point> outline_;
    std::unique_ptr<FootprintMetadata> metadata_;   // owns its resource correctly already
};
```

**Pitfalls**

- Adding a raw pointer member "just this once" to an otherwise Rule-of-Zero class, quietly reintroducing all the Rule of Five hazards.
- Believing Rule of Zero means "never write a destructor anywhere" — someone still has to write the resource-owning wrapper at the bottom of the stack.
- Mixing manual resource management (`new`/`delete`) with RAII members in the same class, defeating the exception safety the RAII members were providing.

**Best practices**

- Default to composing existing RAII types (`vector`, `string`, `unique_ptr`, `shared_ptr`, `optional`) rather than manually managing resources in every new class.
- If you find yourself writing a destructor for a "business logic" class (as opposed to a small low-level wrapper), that's a signal to refactor — extract the resource-owning piece into its own small Rule-of-Five type.
- Reserve hand-written Rule of Five implementations for a small number of clearly-identified "leaf" wrapper classes at the bottom of your dependency graph.

**Common Cadence/Allegro usage**

The vast majority of domain classes in a mature CAD codebase — a `Component`, a `Net`, a `DesignRule`, a `Layer` — should plausibly be Rule-of-Zero types built out of `std::string`, `std::vector`, and smart pointers to lower-level resources. The Rule-of-Five wrapper classes tend to be concentrated in a small, well-reviewed set of "infrastructure" headers (e.g., wrappers around a graphics library handle, a database file mapping, or an inter-process communication channel) rather than scattered throughout the application logic — which is exactly the ratio you want in a codebase this size, since every hand-written Rule of Five implementation is a place a subtle bug can hide.

---

## 7. Templates

**Explanation**

Templates give you compile-time generic programming: write an algorithm or data structure once, parameterized over a type (or a value, or a template itself), and the compiler generates a specialized version for each concrete type you actually use — with zero runtime overhead compared to writing it by hand for each type. Templates are how `std::vector<T>`, `std::sort`, and virtually the entire STL are implemented. Class templates, function templates, variable templates, and (since C++17) *class template argument deduction* (CTAD, letting you write `std::pair p{1, "x"};` without spelling out template arguments) are all part of the toolkit.

**Code**

```cpp
#include <type_traits>

// Function template with a simple SFINAE-style constraint (pre-Concepts style).
template <typename T>
std::enable_if_t<std::is_arithmetic_v<T>, T>
clamp(T value, T lo, T hi) {
    return value < lo ? lo : (value > hi ? hi : value);
}

// Class template: a fixed-capacity bounding box that works for any coordinate type.
template <typename CoordType>
class BoundingBox {
public:
    BoundingBox(CoordType minX, CoordType minY, CoordType maxX, CoordType maxY)
        : minX_(minX), minY_(minY), maxX_(maxX), maxY_(maxY) {}

    CoordType width()  const { return maxX_ - minX_; }
    CoordType height() const { return maxY_ - minY_; }

    bool contains(CoordType x, CoordType y) const {
        return x >= minX_ && x <= maxX_ && y >= minY_ && y <= maxY_;
    }

private:
    CoordType minX_, minY_, maxX_, maxY_;
};

// CTAD (C++17): no need to write BoundingBox<double> explicitly.
BoundingBox boardOutline{0.0, 0.0, 100.0, 75.0};
BoundingBox gridCell{0, 0, 10, 10};   // BoundingBox<int>
```

**Pitfalls**

- Cryptic, page-long compiler error messages when a template is misused — historically one of the biggest usability problems with templates (Concepts, §17, exist largely to fix this).
- Code bloat: every distinct template instantiation generates its own machine code ("template bloat"), which can hurt compile times and binary size if overused for very large classes.
- Accidentally requiring more from a type than intended (e.g., using `operator<` inside a template that should only require equality), which only surfaces when someone instantiates it with an incompatible type.
- Mixing declaration and definition across `.h`/`.cpp` in the traditional way, which does not work for templates without explicit instantiation — templates are usually implemented entirely in headers.

**Best practices**

- Constrain template parameters with `concepts` (C++20) or at minimum `static_assert`/SFINAE so misuse fails with a clear message at the point of instantiation.
- Keep template implementations in headers (or `.hpp`/`.tpp` includes), and be deliberate about explicit instantiation for large templates used with a known, fixed set of types, to control compile time and binary size.
- Prefer function templates over macros for generic, type-safe code — templates respect scoping and type checking; macros don't.
- Document the requirements a template places on its type parameter, even (especially) before you had Concepts to enforce them.

**Common Cadence/Allegro usage**

A CAD engine that supports both integer (database-unit) and floating-point (real-world-unit) coordinate systems is a natural fit for templated geometry primitives — a `Point<T>`/`Rect<T>`-style template lets the same bounding-box, intersection, and distance code serve both without duplication or virtual-call overhead. Generic container/algorithm templates (e.g., a spatial index or an object pool, discussed later) are also prime candidates, since they need to work uniformly across many different geometry and database object types used throughout a layout tool.

---

## 8. STL Containers Overview

**Explanation**

The Standard Template Library's containers are the workhorses of everyday C++. Picking the right one is a real engineering decision — it affects cache behavior, algorithmic complexity, and iterator/reference stability. Broadly: *sequence containers* (`vector`, `deque`, `list`, `array`) store elements in a defined order you control; *associative containers* (`map`, `set`, `multimap`, `multiset`) keep elements sorted by key using a tree (usually red-black); *unordered associative containers* (`unordered_map`, `unordered_set`) use hashing for average O(1) lookup at the cost of no ordering guarantee.

**Code**

```cpp
#include <vector>
#include <deque>
#include <map>
#include <unordered_map>
#include <set>
#include <string>

std::vector<Point> polygonVertices;                    // contiguous, ordered, fast iteration
std::deque<Command> undoHistory;                        // fast push/pop at both ends
std::map<NetId, Net> netsByIdSorted;                     // sorted iteration order, O(log n) lookup
std::unordered_map<std::string, LayerId> layerNameIndex; // average O(1) name -> id lookup
std::set<ComponentId> selectedComponents;                // sorted unique set, O(log n)

undoHistory.push_back(Command{});
layerNameIndex.emplace("TOP_COPPER", LayerId{2});

if (auto it = layerNameIndex.find("TOP_COPPER"); it != layerNameIndex.end()) {
    // structured binding + init-statement (C++17) keeps `it` scoped to this block
    LayerId id = it->second;
}
```

**Decision table**

| Container | Underlying structure | Ordering | Lookup | Insert/erase (typical) | Iterator/ref stability | Use when |
|---|---|---|---|---|---|---|
| `std::vector` | Contiguous array | Insertion order | O(n) by value, O(1) by index | Amortized O(1) at back, O(n) elsewhere | Invalidated by reallocation/insert/erase | Default choice; cache-friendly iteration; random access |
| `std::deque` | Chunked array (blocks) | Insertion order | O(1) by index | O(1) at both ends, O(n) in middle | Refs stable across push front/back; iterators not | Need fast push/pop at *both* ends (e.g., undo/redo history) |
| `std::list` | Doubly-linked nodes | Insertion order | O(n) | O(1) given an iterator | Very stable (only erased element's iterator dies) | Frequent mid-sequence insert/erase with existing iterators; rare in practice |
| `std::array<T,N>` | Fixed-size contiguous | Insertion order | O(1) by index | N/A (fixed size) | Stable | Compile-time-known fixed-size buffers |
| `std::map` | Red-black tree | Sorted by key | O(log n) | O(log n) | Very stable (only erased element dies) | Need sorted iteration or ordered range queries |
| `std::unordered_map` | Hash table + buckets | Unspecified | Average O(1), worst O(n) | Average O(1) | Refs stable; iterators invalidated by rehash | Fast key lookup, don't care about order |
| `std::set` / `std::unordered_set` | Tree / hash table | Sorted / unspecified | O(log n) / O(1) avg | O(log n) / O(1) avg | Same as map variants | Unique-element membership tests |
| `std::multimap`/`multiset` | Red-black tree | Sorted, duplicates allowed | O(log n) | O(log n) | Stable | Sorted collection permitting duplicate keys |

**Pitfalls**

- Defaulting to `std::map` out of habit when `std::unordered_map` would be both faster and sufficient (no ordering requirement).
- Storing raw pointers/iterators into a `std::vector` across a `push_back`/`insert` that can reallocate, causing dangling references.
- Using `std::list` for "frequent insertion" without measuring — its poor cache locality often makes it slower than `vector` even for workloads that look like a textbook case for linked lists.
- Calling `unordered_map::operator[]` when you meant `find` — `operator[]` default-constructs and inserts a missing key, silently growing the container.
- Iterating and erasing from a container in the same loop using the pre-C++11 pattern incorrectly (forgetting to reassign the iterator from `erase`'s return value).

**Best practices**

- Default to `std::vector` unless you have a specific, measured reason to use something else — it is almost always the fastest container to iterate due to cache locality.
- Choose `unordered_map`/`unordered_set` for lookup-heavy workloads with no ordering requirement; choose `map`/`set` when you need sorted iteration or range queries (`lower_bound`/`upper_bound`).
- Reserve capacity (`vector::reserve`) up front when the final size is known or estimable, to avoid repeated reallocation.
- Use the container's `erase(it)` return value (the iterator to the next element) when erasing during iteration, or use `std::erase_if` (C++20) for containers that support it.
- Benchmark before switching container types for performance reasons — Big-O intuition and real-world cache behavior frequently disagree at the sizes typical of GUI-scale application data.

**Common Cadence/Allegro usage**

A schematic or layout database plausibly indexes objects several different ways simultaneously: `unordered_map<ComponentId, Component*>` for O(1) lookup by ID during interactive editing, alongside a spatial index (not a plain STL container, but conceptually similar to a `map` keyed by region) for "what's under the cursor" hit-testing, and perhaps a `vector<ShapeId>` per layer for fast, cache-friendly full-layer redraw traversal. Undo/redo history is a natural fit for `std::deque` (push new commands at the back, pop old ones off the front once a history limit is reached) or a fixed-capacity ring buffer built on similar principles.

---

## 9. Iterators

**Explanation**

An iterator is a generalized pointer: an object that supports (at minimum) dereferencing (`*it`) and advancing (`++it`), letting generic algorithms (`std::sort`, `std::find`, range-`for`) walk any container the same way regardless of its internal structure. The STL categorizes iterators by capability — input, output, forward, bidirectional, random-access, contiguous (C++20) — and algorithms are written against the *weakest* category they actually need, so `std::find` works on a `list` while `std::sort` requires random access and thus only works on containers like `vector` and `deque`.

**Code**

```cpp
#include <algorithm>
#include <vector>
#include <iterator>

std::vector<Via> vias = loadVias();

// Range-based for (C++11+): the idiomatic default for "just visit every element."
for (const Via& v : vias) {
    process(v);
}

// Explicit iterator use: needed when you must erase, insert, or track position.
for (auto it = vias.begin(); it != vias.end(); ) {
    if (it->isOrphaned()) {
        it = vias.erase(it);     // erase returns the next valid iterator
    } else {
        ++it;
    }
}

// Algorithms + iterators compose without caring about the container's internals.
auto firstBlind = std::find_if(vias.begin(), vias.end(),
                                [](const Via& v) { return v.type() == ViaType::Blind; });
if (firstBlind != vias.end()) {
    // found one
}

// C++20: erase_if replaces the manual loop above for many containers.
// std::erase_if(vias, [](const Via& v) { return v.isOrphaned(); });
```

**Pitfalls**

- Dereferencing `end()` — it is a valid iterator value for comparison but never for dereferencing.
- Using an iterator after the container it points into has been modified in a way that invalidates it (see the container table in §8 and §21).
- Mixing iterators from two different container instances (even of the same type) in one algorithm call.
- Forgetting that erasing from `std::vector`/`std::deque` invalidates iterators *from the erasure point onward*, not just the erased element's iterator.

**Best practices**

- Prefer range-based `for` and STL algorithms (`std::find_if`, `std::transform`, `std::accumulate`, ranges — §18) over hand-written iterator loops when you don't need the iterator itself.
- When you do need explicit iterators (erasing, multi-container algorithms), always reassign from mutating operations' return values rather than assuming the old iterator is still valid.
- Use `auto` for iterator types — the real type names (e.g., `std::unordered_map<std::string, Layer>::iterator`) are unwieldy and add no clarity.
- Prefer `const_iterator` (or iterate over `const` containers/`std::as_const`) when you don't need to mutate elements, to make intent explicit and catch accidental mutation at compile time.

**Common Cadence/Allegro usage**

Traversal of design-database collections — "for every shape on this layer," "for every pin on this net" — is one of the most common code shapes in a layout tool, and it's exactly what range-based `for` and STL algorithms are built for. Custom iterator types are also plausible where the underlying storage isn't a plain STL container — e.g., iterating "all shapes touching this bounding box" over a spatial index — implemented so that the custom iterator still satisfies the standard iterator interface and can be used with existing STL algorithms.

---

## 10. Smart Pointers

**Explanation**

Smart pointers are RAII wrappers around raw pointers that automate ownership and destruction. `std::unique_ptr<T>` expresses *exclusive* ownership — exactly one owner, no runtime overhead beyond a raw pointer, move-only. `std::shared_ptr<T>` expresses *shared* ownership via atomic reference counting — the object is destroyed when the last `shared_ptr` to it is destroyed. `std::weak_ptr<T>` is a *non-owning* observer of a `shared_ptr`-managed object, used to break reference cycles and to safely check "is this object still alive?" without extending its lifetime.

**Code**

```cpp
#include <memory>
#include <vector>

class Shape { public: virtual ~Shape() = default; virtual void draw() const = 0; };
class Polygon : public Shape { public: void draw() const override { /* ... */ } };

// unique_ptr: sole ownership, transferred via move.
std::unique_ptr<Shape> makeShape() {
    return std::make_unique<Polygon>();
}

// shared_ptr: multiple owners, e.g., a shape referenced both by a layer's
// draw list and by a selection set.
class Layer {
public:
    void add(std::shared_ptr<Shape> s) { shapes_.push_back(std::move(s)); }
private:
    std::vector<std::shared_ptr<Shape>> shapes_;
};

// weak_ptr: a non-owning "last selected shape" cache that must not keep
// a deleted shape alive, and must be checkable for staleness.
class SelectionTracker {
public:
    void setLastSelected(std::shared_ptr<Shape> s) { lastSelected_ = s; }
    void highlightIfAlive() {
        if (auto shape = lastSelected_.lock()) {  // promote weak_ptr -> shared_ptr safely
            shape->draw();
        }
        // else: the shape was deleted elsewhere; nothing to do, no dangling access.
    }
private:
    std::weak_ptr<Shape> lastSelected_;
};
```

**Comparison table**

| | `std::unique_ptr<T>` | `std::shared_ptr<T>` | `std::weak_ptr<T>` |
|---|---|---|---|
| Ownership | Exclusive | Shared (ref-counted) | None (observer only) |
| Copyable? | No (move-only) | Yes (atomic refcount bump) | Yes |
| Overhead vs. raw pointer | None (same size, no refcount) | Control block + atomic ops | Control block reference |
| Typical use | Default choice for owned heap objects | Object genuinely has multiple simultaneous owners | Breaking cycles; caches; observers that must not extend lifetime |
| Thread-safety of refcount | N/A | Refcount ops are atomic (thread-safe); the *pointee* is not automatically thread-safe | Same refcount safety as `shared_ptr` |
| Risk | Dangling if misused after `release()` | Reference cycles leak memory; refcounting overhead | Must `lock()` before use; `lock()` can return empty |

**Pitfalls**

- Defaulting to `shared_ptr` "to be safe" everywhere — this hides true ownership, adds atomic refcounting overhead, and risks reference cycles (`A` holds `shared_ptr<B>`, `B` holds `shared_ptr<A>`: neither is ever freed).
- Constructing a `shared_ptr` from a raw pointer twice (`std::shared_ptr<T> a(rawPtr); std::shared_ptr<T> b(rawPtr);`) — this creates two independent control blocks, and the object gets double-deleted.
- Calling `.get()` on a smart pointer and letting the raw pointer outlive the smart pointer, or worse, `delete`-ing it manually.
- Using `weak_ptr` without checking `lock()`'s result for null.
- Passing `shared_ptr` by value into functions that don't need shared ownership, causing needless atomic refcount churn.

**Best practices**

- Default to `std::unique_ptr` for owned heap allocations; reach for `shared_ptr` only when shared ownership is a real requirement of the design, not a way to avoid thinking about lifetime.
- Always create `shared_ptr`s via `std::make_shared` (single allocation for object + control block, and exception-safe) rather than `shared_ptr<T>(new T(...))`.
- Pass smart pointers by `const&` when a function only needs to *observe* the pointee, and by raw pointer/reference when the function doesn't participate in ownership at all — reserve passing the smart pointer itself (by value or `&&`) for functions that actually take or share ownership.
- Use `weak_ptr` deliberately to break cycles in observer-style or parent/child relationships.

**Common Cadence/Allegro usage**

A board database's ownership graph is a plausible textbook case for this trio: the document/database owns each geometry object via `unique_ptr` (or an internal handle system with equivalent semantics); UI elements like a "properties panel" or a "selection highlight" hold non-owning observation of the currently-selected object (a raw pointer/ID or a `weak_ptr` if the object happens to be `shared_ptr`-managed) so that closing or deleting the object elsewhere never leaves the panel pointing at freed memory. `shared_ptr` would be a reasonable fit for objects genuinely referenced from multiple independent subsystems at once — e.g., a shared symbol/footprint definition referenced by many placed component instances.

---

## 11. Inheritance

**Explanation**

Inheritance lets a derived class reuse and specialize a base class's interface and implementation. Public inheritance (`class Derived : public Base`) models an "is-a" relationship and is the only form used routinely in idiomatic modern C++ for polymorphism; `protected`/`private` inheritance ("is-implemented-in-terms-of") exist but are rare and usually better expressed via composition. A base class intended for polymorphic use should declare a `virtual` destructor — otherwise deleting a derived object through a base pointer is undefined behavior.

**Code**

```cpp
class Shape {
public:
    virtual ~Shape() = default;               // virtual destructor: mandatory for polymorphic bases
    virtual double area() const = 0;
    virtual void draw() const = 0;
};

class Rectangle : public Shape {
public:
    Rectangle(double w, double h) : width_(w), height_(h) {}
    double area() const override { return width_ * height_; }
    void draw() const override { /* render rectangle */ }
private:
    double width_, height_;
};

class Via : public Shape {
public:
    explicit Via(double diameter) : diameter_(diameter) {}
    double area() const override { return 3.14159265358979 * (diameter_ / 2) * (diameter_ / 2); }
    void draw() const override { /* render circular pad */ }
private:
    double diameter_;
};
```

**Pitfalls**

- Omitting `virtual` on a base class destructor when the class is used polymorphically — deleting through a `Shape*` that actually points to a `Rectangle` then only runs `~Shape()`, leaking `Rectangle`'s resources.
- Deep inheritance hierarchies (four, five, six levels) that become impossible to reason about — "fragile base class" problems compound with depth.
- Multiple inheritance combining two classes with state, leading to ambiguity and the "diamond problem" (mitigated but not eliminated by `virtual` inheritance).
- Inheriting purely for code reuse when there is no real "is-a" relationship — this is precisely what composition is for (§14).
- Forgetting `override` on derived overrides, which means a signature mismatch (e.g., a `const` mismatch) silently creates a *new*, unrelated virtual function instead of a compile error.

**Best practices**

- Always mark polymorphic base destructors `virtual` (or, if the base is never deleted through a base pointer, mark it `protected` and non-virtual and document why).
- Always use `override` on every derived override — let the compiler catch signature mismatches for you.
- Prefer shallow hierarchies (often just "abstract interface + concrete implementations," one level deep).
- Consider marking classes not designed for further derivation as `final`.
- Favor composition over inheritance (§14) whenever the relationship isn't a clean, stable "is-a."

**Common Cadence/Allegro usage**

A `Shape`/`Object` inheritance hierarchy — with concrete leaves like `Line`, `Arc`, `Polygon`, `Via`, `Text`, `ComponentInstance` — is close to the canonical textbook example of polymorphic inheritance, and is a very plausible backbone for how a layout engine models "anything that can be drawn, hit-tested, and included in DRC" across a large, varied design database.

---

## 12. Polymorphism

**Explanation**

Polymorphism means code written against a base type can operate correctly on any derived type, without knowing which concrete type it's dealing with. C++ supports it in two main flavors: *runtime (dynamic) polymorphism* via virtual functions and base-class pointers/references, and *compile-time (static) polymorphism* via templates (each instantiation is specialized, resolved at compile time, with no virtual-call overhead). Both matter in enterprise C++: dynamic polymorphism gives you runtime flexibility (heterogeneous collections, plugin-style extensibility); static polymorphism gives you zero-overhead genericity when the set of types is known at compile time.

**Code**

```cpp
#include <memory>
#include <vector>

// Runtime polymorphism: a heterogeneous collection processed uniformly.
void drawAll(const std::vector<std::unique_ptr<Shape>>& shapes) {
    for (const auto& shape : shapes) {
        shape->draw();     // dispatches to Rectangle::draw, Via::draw, etc. at runtime
    }
}

// Compile-time polymorphism: no virtual call, fully resolved and (often) inlined
// at compile time — the tradeoff is that T must be known at the call site.
template <typename ShapeT>
double totalAreaOf(const std::vector<ShapeT>& shapes) {
    double sum = 0.0;
    for (const auto& s : shapes) sum += s.area();
    return sum;
}
```

**Pitfalls**

- Object slicing: assigning a derived object to a base-by-value variable/parameter strips the derived part, silently losing polymorphic behavior (`Shape s = Rectangle(3,4);` — `s` is just a `Shape`, not a `Rectangle`, and any virtual call on `s` uses `Shape`'s behavior).
- Assuming dynamic and static polymorphism are interchangeable — templates require the concrete type at compile time, so you can't put arbitrary derived-type objects into one `std::vector<ShapeT>` and expect heterogeneity.
- Reaching for runtime polymorphism (virtual dispatch) where compile-time polymorphism (templates) would avoid the indirection cost entirely, in genuinely hot, type-known-at-compile-time code paths.

**Best practices**

- Pass/store polymorphic objects through pointers or references (usually smart pointers), never by value, to avoid slicing.
- Reserve dynamic polymorphism for genuine runtime variability (heterogeneous collections, plugin interfaces); use templates/generics when the concrete types are known at compile time and performance matters.
- Keep virtual interfaces small and stable — every virtual function is part of a contract that all current and future derived classes must honor.

**Common Cadence/Allegro usage**

A layout engine's main object model plausibly uses dynamic polymorphism (a `Shape`/`Object` hierarchy behind smart pointers) because the actual mix of shape types on a board is determined at *runtime*, by whatever the designer drew. Lower-level, performance-critical geometry math (bulk vertex transforms, distance calculations) is a more plausible candidate for compile-time polymorphism via templates, since the coordinate type or a small fixed set of geometry kernels may be known at compile time and virtual-call overhead would be wasteful in a tight inner loop run millions of times during DRC.

---

## 13. Virtual Dispatch

**Explanation**

Virtual dispatch is the *mechanism* behind runtime polymorphism. Each polymorphic class has (conceptually) a hidden pointer to a vtable — an array of function pointers, one per virtual function, filled in per concrete type. Calling a virtual function through a base pointer/reference indirects through the object's vtable pointer to find the correct override, resolved at runtime based on the object's *actual* dynamic type, not its static (declared) type. This costs one extra pointer indirection per call compared to a normal (non-virtual) function call, and generally defeats inlining, which is the performance tradeoff you accept in exchange for runtime extensibility.

**Code**

```cpp
class Shape {
public:
    virtual ~Shape() = default;
    virtual double area() const = 0;         // pure virtual: no default implementation
    virtual double perimeter() const { return 0.0; }  // virtual with a default
};

class Circle : public Shape {
public:
    explicit Circle(double r) : radius_(r) {}
    double area() const override { return 3.14159265358979 * radius_ * radius_; }
    double perimeter() const override { return 2 * 3.14159265358979 * radius_; }
private:
    double radius_;
};

void report(const Shape& s) {
    // Resolved at runtime via s's vtable, regardless of the static type "Shape&".
    printf("area=%f perimeter=%f\n", s.area(), s.perimeter());
}
```

**Pitfalls**

- Calling virtual functions from a constructor or destructor: the vtable in use during construction/destruction corresponds to the *currently constructing/destructing* class, not the most-derived type — so this never dispatches to an overridden version in a derived class, which surprises almost everyone the first time they hit it.
- Assuming virtual calls are "free" — in extremely hot inner loops (millions of calls per frame/analysis pass), the indirection and lost inlining opportunities are measurable.
- Forgetting `override`, silently creating a sibling function instead of an override (see §11).
- Slicing (§12) silently discarding the vtable pointer along with the rest of the derived object's identity.

**Best practices**

- Never call virtual functions from constructors/destructors expecting derived behavior; if you need "virtual-like" behavior during construction, use a two-phase init pattern or a factory function instead.
- Mark leaf classes (or specific overrides) `final` where you know no further derivation is needed — this can let the compiler devirtualize (call directly, sometimes inline) in some cases.
- Measure before "optimizing away" virtual dispatch — it is rarely the actual bottleneck outside of extremely tight loops, and premature devirtualization often costs more in design flexibility than it saves in runtime.

**Common Cadence/Allegro usage**

Rendering/traversal code that walks a large, heterogeneous set of design objects and calls something like `object->draw(context)` or `object->hitTest(point)` is a natural home for virtual dispatch — the whole point is that the traversal code doesn't need to know or care what concrete shape it's looking at. In numerically tight inner loops — bulk coordinate transforms across thousands of vertices during a zoom/pan redraw, for instance — you would more plausibly expect that hot path to be refactored to avoid per-vertex virtual calls (e.g., batching by concrete type first, or using a template/data-oriented approach) precisely because that's where the per-call vtable overhead would actually show up in a profiler.

---

## 14. Composition (and Composition over Inheritance)

**Explanation**

Composition builds objects out of other objects as *members* ("has-a") rather than through inheritance ("is-a"). "Prefer composition over inheritance" is one of the most consistently repeated pieces of advice in enterprise C++ style guides (and the broader OO community) because inheritance couples the derived class to the base class's implementation details across time — every change to the base risks breaking every derived class, forever, even ones the base author never anticipated. Composition, by contrast, only couples through an explicit interface, is more flexible at runtime (you can swap out a composed component), and avoids fragile deep hierarchies entirely.

**Code**

```cpp
#include <memory>
#include <vector>

// Instead of Router : public PathFinder, public CostModel, ... (fragile,
// forces a fixed "is-a" relationship for things that are really
// interchangeable strategies), compose the behaviors as members.
class PathFinder {
public:
    virtual ~PathFinder() = default;
    virtual std::vector<Point> findPath(Point from, Point to) const = 0;
};

class AStarPathFinder : public PathFinder {
public:
    std::vector<Point> findPath(Point from, Point to) const override { /* ... */ return {}; }
};

class AutoRouter {
public:
    explicit AutoRouter(std::unique_ptr<PathFinder> finder) : finder_(std::move(finder)) {}

    std::vector<Point> route(Point start, Point end) const {
        return finder_->findPath(start, end);   // delegates, doesn't inherit
    }

private:
    std::unique_ptr<PathFinder> finder_;   // "has-a" PathFinder
};
```

**Pitfalls**

- Using inheritance purely to reuse a handful of utility functions from an unrelated class — a strong "code smell" indicating composition (or a free function) would fit better.
- Overusing composition-with-many-tiny-interfaces to the point that simply understanding what an object does requires chasing five layers of forwarding calls.
- Deep composition chains without clear ownership can create their own lifetime-tracking difficulty, even without inheritance's specific problems.

**Best practices**

- Ask "is a `Rectangle` truly a `Shape`, or does a `Router` merely *use* a `PathFinder`?" — the answer usually settles inheritance vs. composition immediately.
- Use inheritance for genuine interface polymorphism (abstract base + interchangeable concrete implementations, as in §11–13); use composition for everything else, including most "reuse" scenarios.
- Compose behavior through small, focused interfaces (the Strategy pattern, §26, is composition applied deliberately) rather than one large do-everything base class.

**Common Cadence/Allegro usage**

A component placement/routing engine composed of interchangeable strategy objects (a path-finding algorithm, a design-rule checker, a cost model) is a very plausible design in a CAD tool that needs to support multiple routing algorithms or multiple technology rule sets without hard-coding a fixed inheritance hierarchy per combination. Composition is also how you'd expect cross-cutting concerns — logging, undo tracking, licensing/feature-gating checks — to be layered onto domain objects, since those concerns aren't "is-a" relationships to the domain object at all.

---

## 15. `constexpr` and Compile-Time Values

**Explanation**

`constexpr` marks a value or function as *evaluable at compile time* (and usable in compile-time-only contexts like array bounds and template arguments), while still being perfectly usable at runtime if compile-time evaluation isn't possible for a particular call (e.g., the arguments aren't themselves compile-time constants). This differs from `const`, which only promises "won't be modified after initialization" — a `const` variable can still be initialized from a runtime value. C++17 added `if constexpr`, which discards the untaken branch of a conditional *at compile time* inside a template, letting you write single functions that branch on compile-time type properties without needing separate overloads or specializations. C++20 further extends `constexpr` to cover more of the standard library and adds `consteval` for functions that must *always* run at compile time.

**Code**

```cpp
#include <type_traits>

constexpr double pi = 3.14159265358979;

constexpr double circleArea(double radius) {
    return pi * radius * radius;
}

// Usable at compile time...
constexpr double smallPadArea = circleArea(0.5);
static_assert(smallPadArea > 0.0);

// ...or at runtime, if the argument isn't known until then.
double runtimeArea(double userRadius) {
    return circleArea(userRadius);
}

// if constexpr (C++17): branch resolved at compile time per instantiation,
// no runtime cost and no need for the untaken branch to even compile for
// types where it wouldn't make sense.
template <typename T>
auto scale(const T& value, double factor) {
    if constexpr (std::is_arithmetic_v<T>) {
        return value * factor;
    } else {
        return value.scaled(factor);   // e.g., a Point/Polygon with a scaled() method
    }
}
```

**Pitfalls**

- Assuming `constexpr` *forces* compile-time evaluation — it only *permits* it; a `constexpr` function called with runtime-only arguments simply runs at runtime like a normal function.
- Writing overly complex `constexpr` functions that are technically legal but make debugging painful (compile-time errors inside deeply recursive `constexpr` evaluation can be hard to read).
- Confusing `const` and `constexpr` — using `const` where compile-time evaluation was actually the goal, then being surprised it doesn't work in a `template <int N>` context.
- Forgetting `if constexpr` inside a template means *both* branches must still be valid syntax (though only one is instantiated) — wildly different types can still trip subtle issues.

**Best practices**

- Use `constexpr` for genuinely compile-time-computable constants and small pure functions (math helpers, lookup table generation) — it moves work from runtime to compile time for free when possible.
- Reach for `if constexpr` in templates instead of tag dispatch or SFINAE overload sets when you just need "different code per type," it's far more readable.
- Use `consteval` (C++20) when a function must *never* be allowed to run at runtime (e.g., a compile-time-only string-hashing utility).
- Don't over-invest in `constexpr` "cleverness" for values that aren't actually on a hot compile-time or runtime path — clarity first.

**Common Cadence/Allegro usage**

Compile-time constants for unit conversions (database units per mil/mm), fixed lookup tables (e.g., default layer stack presets), and small geometry helper functions are natural `constexpr` candidates in a CAD codebase, letting the compiler fold known-at-compile-time computations away entirely. `if constexpr` is plausibly useful in templated geometry code that needs to special-case integer vs. floating-point coordinate types (e.g., rounding behavior) without duplicating the surrounding algorithm.

---

## 16. Lambdas

**Explanation**

A lambda expression creates an unnamed function object (a "closure") inline, optionally *capturing* variables from its enclosing scope. Lambdas are the backbone of modern STL algorithm usage, callback-based APIs (UI event handlers, asynchronous completion callbacks), and increasingly, ordinary local helper logic that doesn't deserve a named function. Captures can be by value (`[x]`, copies `x` at lambda-creation time), by reference (`[&x]`, refers to the live `x` — dangerous if the lambda outlives `x`), or a mix (`[x, &y]`), plus C++14's init-captures (`[z = compute()]`) for capturing a computed or moved-in value under a new name. `mutable` allows a by-value-captured lambda to modify its own copy. Since C++14, lambda parameters can be `auto` ("generic lambdas"), effectively making the lambda a template.

**Code**

```cpp
#include <algorithm>
#include <vector>
#include <numeric>

std::vector<Component> components = loadComponents();

// Capture by value, read-only use — the common, safest default.
double thresholdArea = 25.0;
auto isLarge = [thresholdArea](const Component& c) {
    return c.footprintArea() > thresholdArea;
};
auto count = std::count_if(components.begin(), components.end(), isLarge);

// Init-capture (C++14) to move an expensive-to-copy resource into the lambda.
auto logger = std::make_unique<Logger>();
auto onError = [log = std::move(logger)](const std::string& msg) {
    log->write(msg);
};

// mutable: lambda mutates its own by-value-captured copy, not the original.
auto counter = [count = 0]() mutable {
    return ++count;
};
counter(); counter();          // returns 1, then 2
// the original 'count' variable outside is untouched (there wasn't one — this is
// a captured copy that exists only inside the lambda's closure)

// Generic lambda (C++14): auto parameters make this usable with any comparable type.
auto byName = [](const auto& a, const auto& b) { return a.name() < b.name(); };
std::sort(components.begin(), components.end(), byName);
```

**Pitfalls**

- Capturing by reference (`[&]`) in a lambda that is stored and invoked later (e.g., as an async callback), after the referenced local variable has gone out of scope — a classic dangling-reference bug.
- Default captures (`[=]` or `[&]`) that silently capture *more* than intended, obscuring what the lambda actually depends on and making review harder.
- Forgetting `mutable` when trying to modify a by-value capture, or being surprised that `mutable` doesn't affect the *original* variable, only the lambda's internal copy.
- Overusing large, multi-statement lambdas inline where a named function (with a name that documents intent) would be far more readable.

**Best practices**

- Prefer explicit captures (`[x]`, `[&y]`, `[x, &y]`) over default captures (`[=]`, `[&]`) so every dependency is visible at the call site.
- Be especially careful with `[&]` captures in any lambda whose lifetime might outlive the current scope (stored in a `std::function`, posted to a task queue, used as an async callback).
- Use init-captures to move (not copy) expensive-to-copy or move-only resources into a lambda.
- Extract a lambda into a named function (or a named local `auto` variable, at minimum) once its body grows past a few lines or it's reused in more than one place.

**Common Cadence/Allegro usage**
UI code (button click handlers, "on selection changed" callbacks) and STL-algorithm-heavy geometry/database queries ("find all vias on this layer with diameter > X") are two very plausible everyday homes for lambdas in a CAD application — the former as event-driven callbacks, the latter as compact, inline predicates passed to `std::find_if`/`std::count_if`/ranges algorithms (§18) over design database collections.

---

## 17. Concepts (C++20)

**Explanation**

Concepts let you name and enforce compile-time requirements on template parameters directly in the language, replacing the older SFINAE/`enable_if` idioms with something both more expressive and far more readable — both in the template's definition and, crucially, in the compiler error you get when a type doesn't satisfy the requirement. A `concept` is a named, compile-time predicate over one or more types; a `requires` clause attaches that predicate to a template; `requires` expressions let you describe ad-hoc requirements ("must support `operator+`", "must have a `.area()` member returning something convertible to `double`") inline.

**Code**

```cpp
#include <concepts>

template <typename T>
concept Shape2D = requires(const T& shape) {
    { shape.area() } -> std::convertible_to<double>;
    { shape.perimeter() } -> std::convertible_to<double>;
};

// The constraint reads almost like a function signature, and a caller who
// passes a type without area()/perimeter() gets a short, specific error
// pointing at exactly which requirement failed — not a wall of template noise.
template <Shape2D T>
double areaToPerimeterRatio(const T& shape) {
    return shape.area() / shape.perimeter();
}

// Standard concepts compose naturally with `auto` and function templates.
template <std::integral T>
T gridSnap(T value, T gridSize) {
    return (value / gridSize) * gridSize;
}
```

**Pitfalls**

- Writing a `concept` that's too permissive (checks only that an expression compiles, not that it means the right thing), giving a false sense of safety.
- Forgetting that concepts constrain the *interface* a type must provide, not its *semantics* — a type can satisfy `Shape2D` above with an `area()` that returns nonsense; concepts don't (and can't fully) check behavioral correctness.
- Retrofitting concepts everywhere reflexively, even onto templates that only ever see one or two concrete types in practice, adding ceremony without payoff.

**Best practices**

- Prefer standard library concepts (`std::integral`, `std::copyable`, `std::invocable`, etc.) over hand-rolled ones whenever they express what you need.
- Name concepts after the *capability* they express (`Shape2D`, `Drawable`, `Serializable`) so constrained template signatures read like documentation.
- Use concepts at public template API boundaries especially — that's where good error messages matter most for other engineers (and your future self) calling into your code.
- Migrate old SFINAE-based (`enable_if`) template constraints to concepts where practical during any C++20 modernization work — the improvement in error-message quality alone is usually worth it.

**Common Cadence/Allegro usage**

A generic geometry-algorithm layer (bounding-box computation, intersection tests, spatial-index insertion) that needs to work across several coordinate/shape representations is a plausible place to define a `concept` like `Shape2D` or `HasBoundingBox`, so that a single template algorithm can be written once and used across the whole shape hierarchy, with clear compiler errors if a new shape type is ever added without the required interface.

---

## 18. Ranges (C++20)

**Explanation**

The Ranges library generalizes the "iterator pair" (`begin()`/`end()`) idiom into a single `range` concept, and lets algorithms operate directly on whole containers instead of needing a `begin()`/`end()` pair spelled out every time. Its headline feature for everyday code is *range adaptors* — composable, lazily-evaluated views like `std::views::filter` and `std::views::transform` that can be chained with the pipe operator (`|`), evaluated only as the resulting range is actually iterated, without allocating an intermediate container at each step.

**Code**

```cpp
#include <ranges>
#include <vector>
#include <algorithm>

std::vector<Component> components = loadComponents();

namespace views = std::views;

// Traditional STL algorithm on a whole container (C++20 range-based overload,
// no need to spell out .begin()/.end()):
auto it = std::ranges::find_if(components,
                                [](const Component& c) { return c.isLocked(); });

// Composable, lazy view pipeline: filter then transform, evaluated on demand,
// no intermediate vectors allocated for the filtered or transformed steps.
auto largeFootprintNames =
    components
    | views::filter([](const Component& c) { return c.footprintArea() > 25.0; })
    | views::transform([](const Component& c) { return c.refDes(); });

for (const auto& refDes : largeFootprintNames) {
    // refDes computed lazily, one element at a time, as this loop pulls values
    log(refDes);
}
```

**Pitfalls**

- Holding onto a view that references a temporary or a container that gets destroyed/modified before the view is consumed — views are lazy and non-owning, so they're just as susceptible to dangling as iterators/references.
- Assuming a pipeline is "free" — laziness avoids intermediate allocations, but re-iterating a view re-runs the whole pipeline each time; cache the result (e.g., into a `vector`) if you need it multiple times.
- Overusing deeply chained view pipelines to the point of hurting readability or compile times — clarity still wins over cleverness.

**Best practices**

- Use `std::ranges` algorithms in place of the classic `<algorithm>` + `.begin()`/`.end()` pairing for new C++20 code — less boilerplate, fewer mismatched-iterator bugs.
- Reach for `views::filter`/`views::transform`-style pipelines when you'd otherwise write a manual loop building up an intermediate vector just to filter/map, especially when the input is large and you don't need the full transformed collection materialized at once.
- Materialize (`std::ranges::to<std::vector>` in C++23, or an explicit loop/`std::ranges::copy` in C++20) a view into a concrete container if you need to store or repeatedly access the results.
- Keep pipelines short and named in intermediate `auto` variables when they get complex, rather than one giant chained expression.

**Common Cadence/Allegro usage**

Interactive queries like "all selected components with a footprint area above X, sorted by reference designator" map naturally onto a filter+transform+sort range pipeline over the in-memory design database, and the laziness matters in exactly the way you'd want in a responsive UI — you only pay for the elements you actually end up displaying or processing, rather than eagerly building an intermediate collection for every intermediate step of a multi-stage query.

---

## 19. Memory Allocation (new/delete, Placement New, Stack vs. Heap)

**Explanation**

The stack holds function-local objects with automatic storage duration — allocation/deallocation is just adjusting a stack pointer, extremely fast, and fully automatic (no explicit call needed). The heap (free store) holds objects with dynamic storage duration, allocated via `new`/`std::make_unique`/`std::make_shared` and freed via `delete` or automatically by RAII wrappers; heap allocation is meaningfully slower (involves the allocator, possibly a syscall) and requires explicit lifetime management if you're not using RAII. `placement new` constructs an object *at a specific, already-allocated memory address* rather than allocating fresh storage — it separates "allocate raw bytes" from "construct an object in those bytes," which is the foundation that custom allocators, object pools, and containers like `std::vector` are built on internally.

**Code**

```cpp
#include <new>
#include <memory>
#include <cstddef>

void stackVsHeap() {
    Point localPoint{1.0, 2.0};                      // stack: freed automatically at scope exit
    auto heapPoint = std::make_unique<Point>(3.0, 4.0); // heap: freed when heapPoint's lifetime ends
}

// Placement new: construct an object in caller-supplied storage without
// allocating. This is the low-level building block that std::vector,
// arena allocators, and object pools use internally.
void placementNewExample() {
    alignas(Point) std::byte buffer[sizeof(Point)];   // raw, uninitialized storage
    Point* p = new (buffer) Point(5.0, 6.0);          // construct IN buffer, no allocation
    p->translate(1.0, 1.0);
    p->~Point();                                       // must call the destructor explicitly —
                                                          // there is no matching "delete" for
                                                          // placement new; it never allocated.
}
```

**Pitfalls**

- Mismatched `new`/`delete` forms: `delete` on a `new[]` array (or vice versa) is undefined behavior; always pair `new`↔`delete` and `new[]`↔`delete[]`.
- Forgetting to explicitly call the destructor on a placement-new'd object — since there's no corresponding `delete` to do it for you.
- Manual `new`/`delete` mixed with exceptions: an exception thrown between a `new` and its matching `delete` leaks the object — this is precisely the problem RAII/smart pointers solve.
- Excessive small heap allocations in a hot loop (e.g., `new`-ing a small geometry object per iteration) causing allocator overhead and cache-unfriendly, scattered memory — a strong signal for a pool/arena allocator (§20).
- Returning a pointer/reference to a stack-allocated object after the function returns (object lifetime, §1, revisited).

**Best practices**

- Default to stack allocation for anything with a bounded, known-at-compile-time-ish lifetime that doesn't need to outlive its scope — it's faster and automatically safe.
- Use `std::make_unique`/`std::make_shared` instead of raw `new` for heap allocation in ordinary code — essentially never write a bare `new` paired with manual `delete` in modern application code.
- Reserve placement new for genuinely low-level scenarios: custom allocators, object pools, or interfacing with pre-allocated buffers (e.g., shared memory, hardware buffers) — not everyday object construction.
- Prefer `std::byte` and `alignas` for raw storage buffers over `char` arrays, to make intent and alignment explicit.

**Common Cadence/Allegro usage**

Everyday domain objects (a `Point`, a temporary calculation result, a short-lived iterator state) plausibly live on the stack throughout a layout engine's algorithms, while longer-lived, database-owned objects (components, nets, persisted geometry) live on the heap, typically behind smart pointers. Placement new specifically becomes relevant only in the lower-level infrastructure — e.g., inside a custom pool allocator that pre-allocates a large block of memory for many same-sized geometry objects and constructs them in-place as needed (see next section), rather than something an application-level engineer would write directly very often.

---

## 20. Custom Allocators

**Explanation**

The general-purpose heap allocator (`malloc`/`new`) is built to handle arbitrary-sized allocations safely and correctly under many threads, which means it pays overhead (bookkeeping, locking, fragmentation-avoidance) that a specific, narrow use case often doesn't need. A *custom allocator* — commonly an **arena** (a.k.a. bump/linear allocator: hand out sequential chunks from a pre-reserved block, and free everything at once when the arena is destroyed) or a **pool** (pre-allocate storage for many same-sized objects, and maintain a free-list of returned slots for O(1) reuse) — trades that generality for speed and predictability in a specific, high-frequency allocation pattern.

**Code**

```cpp
#include <vector>
#include <cstddef>
#include <new>

// A simple fixed-size pool allocator for same-sized geometry objects
// (e.g., Point, small fixed-vertex-count Polygon nodes) allocated and
// freed at high frequency during interactive editing or DRC sweeps.
template <typename T>
class ObjectPool {
public:
    explicit ObjectPool(std::size_t initialCapacity) {
        expand(initialCapacity);
    }

    template <typename... Args>
    T* create(Args&&... args) {
        if (freeList_.empty()) {
            expand(capacity_ == 0 ? 64 : capacity_);   // grow geometrically
        }
        T* slot = freeList_.back();
        freeList_.pop_back();
        return new (slot) T(std::forward<Args>(args)...);   // placement new into pooled storage
    }

    void destroy(T* obj) {
        obj->~T();                 // explicit destructor call — no delete, storage stays pooled
        freeList_.push_back(obj);  // return the slot to the free list for reuse
    }

private:
    void expand(std::size_t count) {
        auto block = std::make_unique<std::byte[]>(count * sizeof(T));
        for (std::size_t i = 0; i < count; ++i) {
            freeList_.push_back(reinterpret_cast<T*>(block.get() + i * sizeof(T)));
        }
        capacity_ += count;
        blocks_.push_back(std::move(block));   // keep the backing storage alive
    }

    std::size_t capacity_ = 0;
    std::vector<T*> freeList_;
    std::vector<std::unique_ptr<std::byte[]>> blocks_;
};
```

**Pitfalls**

- Reaching for a custom allocator before profiling shows the general-purpose allocator is actually a bottleneck — this is a classic premature optimization trap.
- Forgetting that pooled/arena-allocated objects need explicit destructor calls (they were placement-new'd, so there is no automatic `delete`); leaking non-trivial member resources if `destroy()` isn't called.
- Arena allocators that free "everything at once" being misused for objects with genuinely independent, staggered lifetimes — an arena is only appropriate when the whole batch really can be discarded together.
- Thread-safety: a naive pool/arena free-list is not thread-safe by default; concurrent access needs its own synchronization strategy (tie-in to §22).
- Alignment bugs when hand-rolling pool storage (forgetting `alignas`), producing subtle, hard-to-reproduce crashes only on certain platforms/types.

**Best practices**

- Profile first — only introduce a custom allocator once general-purpose allocation is a measured bottleneck for a specific, high-frequency pattern.
- Keep custom allocators narrowly scoped to the specific object type/pattern they were designed for; don't generalize prematurely into a "universal" allocator.
- Prefer well-tested existing solutions (e.g., a monotonic/arena allocator adaptor for `std::pmr` containers, C++17's Polymorphic Memory Resources) over hand-rolling allocator internals when the standard library's tools already fit.
- Document lifetime rules clearly for pool-managed objects — callers must not `delete` them directly, and must go through the pool's `destroy()`.

**Common Cadence/Allegro usage**

This is one of the clearest places where CAD-scale performance requirements diverge from typical business-application C++: a design with hundreds of thousands of shapes, vias, and net segments — created and destroyed rapidly during interactive editing, auto-routing, or a full-board DRC sweep — is exactly the profile where a per-shape or per-net pool/arena allocator plausibly pays for itself, by turning millions of small general-purpose heap allocations into fast, cache-friendly, pre-reserved slot reuse. This is speculative regarding Allegro specifically, but it is a well-established pattern in performance-sensitive CAD/EDA and game-engine-style C++ systems that manage huge numbers of small, short-lived, same-sized objects.

---

## 21. Containers Revisited — Complexity and Tradeoffs

**Explanation**

Beyond "which container has which Big-O," the practical decision in a large codebase is dominated by *cache behavior* and *reference/iterator stability*, because real hardware punishes pointer-chasing far more than asymptotic complexity alone would suggest. **Contiguous** containers (`vector`, `array`, `deque`'s per-chunk storage) keep elements physically adjacent in memory, so sequential access is cache-friendly and fast even when the "textbook" complexity looks worse than a node-based alternative. **Node-based** containers (`list`, `map`, `set`, and the bucket chains inside `unordered_map`/`unordered_set`) allocate each element (or bucket entry) separately, giving strong reference/iterator stability guarantees (a reference to an element stays valid across insufficient/erase of *other* elements) at the cost of scattered memory and extra pointer indirection on every traversal step.

**Code**

```cpp
#include <vector>
#include <list>
#include <chrono>

// Contiguous: fast to iterate, but references/iterators can be invalidated
// by any operation that reallocates (push_back beyond capacity, insert, etc.)
std::vector<Shape> contiguousShapes;
contiguousShapes.reserve(10000);          // avoid repeated reallocation up front

// Node-based: slower to iterate (pointer chasing, poor cache locality),
// but a Shape* obtained now stays valid even if other Shapes are inserted
// or erased elsewhere in the list.
std::list<Shape> nodeBasedShapes;
Shape* stableRef = &nodeBasedShapes.emplace_back(/* ... */);
nodeBasedShapes.emplace_front(/* ... */);  // stableRef is still valid — a list
                                             // guarantee that vector cannot make
```

**Complexity and stability cheat sheet**

| Operation | `vector` | `deque` | `list` | `map`/`set` | `unordered_map`/`set` |
|---|---|---|---|---|---|
| Random access | O(1) | O(1) | O(n) | N/A (key lookup: O(log n)) | N/A (key lookup: avg O(1)) |
| Push/pop back | Amortized O(1) | O(1) | O(1) | — | — |
| Push/pop front | O(n) | O(1) | O(1) | — | — |
| Insert/erase middle | O(n) | O(n) | O(1)* | O(log n) | O(1) avg |
| Memory layout | Contiguous | Chunked-contiguous | Scattered nodes | Scattered nodes | Bucketed, scattered |
| Iterator stability | Weak | Moderate | Strong | Strong | Moderate (rehash invalidates iterators, not refs) |

*O(1) given an existing iterator to the position; finding that position is still O(n) for `list`.

**Pitfalls**

- Choosing `std::list` for "O(1) insertion" without accounting for the fact that finding *where* to insert is usually O(n) anyway, and that the constant-factor cache penalty often makes a `vector` with occasional O(n) shifting faster in practice at realistic sizes.
- Assuming `unordered_map`'s "O(1) average" holds under adversarial or pathological key distributions without a reasonable hash function — worst case degrades to O(n).
- Iterating a node-based container in a tight hot loop where the pointer-chasing cache misses dominate runtime, without ever profiling to notice.
- Ignoring `reserve()` for `vector`/`unordered_map` when the eventual size is knowable, leading to repeated reallocation/rehash during bulk-load.

**Best practices**

- Measure at realistic data sizes before choosing a node-based container for its asymptotic complexity alone — contiguous containers win more often than intuition suggests.
- Use `reserve()` aggressively when bulk-loading data of known or estimable size into `vector` or `unordered_map`.
- Reach for node-based containers specifically when you need iterator/reference *stability* across insertions/erasures elsewhere in the container — that guarantee, not raw insertion speed, is `list`'s actual unique selling point.
- Consider a sorted `vector` (with `std::lower_bound`) as a cache-friendlier alternative to `std::map` for read-mostly, infrequently-modified associative data.

**Common Cadence/Allegro usage**

Bulk operations over a design's full shape set — a full-board DRC pass, a global redraw, exporting a netlist — plausibly favor contiguous storage (vectors of shapes, grouped by layer or type) purely for cache-friendly traversal at scale, while interactive structures that need stable references across frequent, scattered single-object inserts/deletes (an active undo/redo command list; a live "objects currently selected" set that other code holds pointers into) more plausibly lean on node-based or hash-based containers where that stability guarantee matters more than raw iteration throughput.

---

## 22. Thread Safety Basics

**Explanation**

Thread safety means a piece of code behaves correctly when multiple threads execute it concurrently, without external synchronization introducing data races (two threads accessing the same memory, at least one writing, without synchronization — undefined behavior in C++, full stop, not just "risky"). The STL containers themselves give a useful baseline guarantee: **concurrent reads of the same container are safe**, but **any concurrent write requires external synchronization**, and even "one thread writes, other threads only read, at the same time" is a data race unless synchronized. This chapter only scratches the surface — the full treatment of concurrency, threading models, and synchronization primitives used across a large multi-threaded CAD engine is deferred to Part 9 of this handbook, which covers concurrency in depth.

**Code**

```cpp
#include <mutex>
#include <shared_mutex>
#include <unordered_map>
#include <string>

class ThreadSafeLayerIndex {
public:
    void add(const std::string& name, LayerId id) {
        std::unique_lock lock(mutex_);         // exclusive: writers block everyone
        index_[name] = id;
    }

    std::optional<LayerId> find(const std::string& name) const {
        std::shared_lock lock(mutex_);          // shared: many readers can proceed together
        if (auto it = index_.find(name); it != index_.end()) {
            return it->second;
        }
        return std::nullopt;
    }

private:
    mutable std::shared_mutex mutex_;           // 'mutable': lockable even in a const method
    std::unordered_map<std::string, LayerId> index_;
};
```

**Pitfalls**

- Assuming `shared_ptr`'s atomic refcounting makes the *pointee* thread-safe — it only protects the reference count itself; concurrent access to the pointed-to object's data still needs its own synchronization.
- Reading and writing the same STL container from different threads without any lock "because it's just a quick read," which is still a data race if another thread might be writing concurrently.
- Holding a lock longer than necessary (e.g., across an expensive computation or a call back into user code), serializing work that didn't need to be serialized and risking deadlock if that callback re-enters the same lock.
- Copy-pasting single-threaded RAII/lifetime patterns into multithreaded code without reconsidering whether an object can now be destroyed on one thread while still in use on another.

**Best practices**

- Default assumption for any shared, mutable state touched from more than one thread: it needs explicit synchronization (a mutex, an atomic, or a lock-free/immutable design) — never assume "it'll probably be fine."
- Prefer `std::shared_mutex`/`std::shared_lock` for read-heavy, write-light shared data structures, to let concurrent reads proceed without serializing.
- Keep critical sections (the code between lock and unlock) as small as possible, and never call unknown/user-supplied code while holding a lock unless you've specifically verified reentrancy is safe.
- Prefer immutable/value-semantic data handed off between threads over shared mutable state whenever a design permits it — no synchronization needed for data nobody mutates.
- Full concurrency patterns (thread pools, task queues, lock-free structures, the specific threading model used across a large interactive application) are covered in depth in Part 9 — treat this section as the vocabulary you need to follow that discussion, not the complete picture.

**Common Cadence/Allegro usage**

A large interactive CAD application plausibly runs background work — DRC sweeps, auto-routing, file I/O/parsing, thumbnail generation — on worker threads while the main UI thread stays responsive, which means the shared design database needs a clear, deliberate concurrency story: some subsystems might use fine-grained locking (as sketched above), others might snapshot/copy data for background threads to work on independently, and others might restrict all database mutation to the UI thread while background threads only ever read consistent, published snapshots. The right answer varies by subsystem, which is exactly why Part 9 treats this topic on its own.

---

## 23. Const Correctness

**Explanation**

`const` is a compile-time promise: "this won't be modified through this particular name/reference/pointer." Const correctness — consistently marking member functions, parameters, and variables `const` wherever they don't need to mutate anything — turns a whole class of accidental-mutation bugs into compile errors, and communicates intent to every future reader (and to the compiler, which can sometimes use `const` for optimization). A `const` member function promises not to modify the object's observable state (except through `mutable` members, typically reserved for internal caching/synchronization details that don't affect observable state).

**Code**

```cpp
#include <string>
#include <vector>

class Component {
public:
    Component(std::string refDes, double x, double y)
        : refDes_(std::move(refDes)), x_(x), y_(y) {}

    // const: this function promises not to modify the Component.
    const std::string& refDes() const { return refDes_; }
    double x() const { return x_; }
    double y() const { return y_; }

    void moveTo(double newX, double newY) {   // non-const: this one does mutate
        x_ = newX;
        y_ = newY;
    }

private:
    std::string refDes_;
    double x_, y_;
};

// Taking components by const& signals "read-only access, no ownership taken."
void printReport(const std::vector<Component>& components) {
    for (const Component& c : components) {
        printf("%s at (%f, %f)\n", c.refDes().c_str(), c.x(), c.y());
    }
    // components.push_back(...);   // would not compile — the parameter is const
}
```

**Pitfalls**

- Forgetting `const` on accessor/getter member functions, which then can't be called on a `const Component&`, forcing unnecessary non-const parameters/copies throughout calling code.
- Using `const_cast` to strip `const` and mutate something anyway — almost always a sign of a design problem (a function that shouldn't be `const`, or a caller that shouldn't have a `const` reference in the first place) rather than a legitimate tool.
- Overusing `mutable` to sneak real, observable mutation past a `const` promise, breaking the guarantee callers rely on.
- Inconsistent const-correctness across an API (some getters `const`, others not, with no principled reason), which erodes trust in the `const` markers throughout the whole codebase.

**Best practices**

- Mark every member function `const` unless it genuinely needs to mutate observable state — make this the default, not an afterthought.
- Take parameters by `const&` (or `const T*`) whenever a function only needs to read, not own or mutate.
- Reserve `mutable` strictly for implementation-detail state that doesn't affect the object's logical/observable value (caching, lazy computation results, internal synchronization primitives).
- Treat needing `const_cast` as a design smell worth stopping to reconsider, not a quick fix to reach for.

**Common Cadence/Allegro usage**

Query-style operations across the design database — "get this component's location," "get this net's connected pins," "compute this shape's bounding box" — are naturally `const` member functions, and a codebase this size plausibly relies heavily on const-correctness specifically so that read-only subsystems (rendering, DRC analysis, reporting/export) can be handed `const` references or `const` pointers into the live database and trusted, at compile time, not to mutate design data they were only supposed to observe.

---

## 24. Exception Safety

**Explanation**

Exception safety describes what guarantee a piece of code offers about program state *if* an exception is thrown partway through. The standard taxonomy has four levels, from weakest to strongest:

| Guarantee | Promise | Example |
|---|---|---|
| No guarantee | Anything can happen on exception — leaks, corrupted state | Legacy/unaudited code; avoid writing new code at this level |
| Basic guarantee | No leaks; object left in *some* valid (but unspecified) state | Most well-written RAII code gets this "for free" |
| Strong guarantee | Operation either fully succeeds or has *no effect at all* (commit-or-rollback) | `vector::push_back` (rolls back if the element's copy/move throws, per the standard's requirements) |
| Nothrow / no-throw guarantee | Operation is guaranteed never to throw at all | Move constructors marked `noexcept`; destructors |

Enterprise C++ style generally requires *at least* the basic guarantee everywhere, aims for the strong guarantee on operations that mutate shared/important state (so a failed edit doesn't leave a design half-modified), and marks destructors and moves `noexcept` to get the nothrow guarantee where the standard library depends on it (as seen in §4).

**Code**

```cpp
#include <vector>
#include <stdexcept>
#include <utility>

class NetList {
public:
    // Strong guarantee: build the new state fully off to the side, and only
    // commit (swap) once we know nothing can fail. If validateNet() throws,
    // 'nets_' is completely untouched — as if this call never happened.
    void addNetValidated(Net newNet) {
        std::vector<Net> updated = nets_;      // work on a copy
        validateNet(newNet);                    // may throw
        updated.push_back(std::move(newNet));   // may throw (basic guarantee from vector itself)
        nets_ = std::move(updated);             // noexcept: commit only after everything succeeded
    }

private:
    void validateNet(const Net& net) const {
        if (net.name().empty()) {
            throw std::invalid_argument("Net name cannot be empty");
        }
    }

    std::vector<Net> nets_;
};
```

**Pitfalls**

- Leaving shared state partially updated when an exception is thrown mid-operation (no guarantee at all) — the classic bug the strong guarantee exists to prevent.
- Throwing from a destructor or a `noexcept`-marked function — the former risks `std::terminate` if it happens during stack unwinding from another exception; the latter calls `std::terminate` immediately.
- Assuming "I used RAII, so I automatically have the strong guarantee" — RAII reliably gets you the *basic* guarantee (no leaks); the strong guarantee (no partial effects) requires deliberate design, like the copy-and-swap approach above.
- Catching exceptions overly broadly (`catch (...)`) and silently swallowing them, hiding real bugs and leaving the system in a state nobody accounted for.

**Best practices**

- Default target: basic guarantee everywhere (achieved largely automatically by consistent RAII usage), strong guarantee for operations on important shared/persistent state (database mutations, file writes, undo-tracked edits).
- Mark functions `noexcept` when they truly cannot throw — this is both documentation and, for move operations specifically, unlocks real optimizations in STL containers (§4).
- Use copy-and-swap / build-then-commit patterns to upgrade an operation from basic to strong guarantee when it matters.
- Never let a destructor throw; if cleanup code can fail, log/report the failure instead of propagating an exception out of a destructor.

**Common Cadence/Allegro usage**

Design database mutations that are visible to undo/redo — moving a component, deleting a net, editing a rule — are exactly the operations where you'd want at least the strong exception guarantee: if validation fails partway through a complex, multi-step edit (say, a "push and shove" routing move that touches several nets), the design should plausibly end up either fully updated or completely unchanged, never silently half-modified, since a half-modified board is a correctness and data-integrity problem, not just a cosmetic one.

---

## 25. Compile-Time Programming (Templates + `constexpr` + Concepts)

**Explanation**

Modern C++ blurs the line between "compile time" and "runtime" more than any earlier version of the language. Templates generate code per type at compile time; `constexpr`/`consteval` evaluate values and even fairly complex logic at compile time; concepts constrain *which* types are even allowed to reach that compile-time machinery, with readable errors when they don't. Used together, these let you push correctness checks and even computation as early as possible in the development cycle — a bug caught at compile time is categorically cheaper than the same bug caught at runtime (or worse, in the field).

**Code**

```cpp
#include <concepts>
#include <array>

// A concept constraining inputs to this compile-time computation.
template <typename T>
concept Numeric = std::integral<T> || std::floating_point<T>;

// A constexpr function, only callable with Numeric types, usable to build a
// compile-time lookup table (a std::array sized and filled entirely at
// compile time, with zero runtime initialization cost).
template <Numeric T>
constexpr T square(T x) { return x * x; }

template <Numeric T, std::size_t N>
constexpr std::array<T, N> buildSquareTable() {
    std::array<T, N> table{};
    for (std::size_t i = 0; i < N; ++i) {
        table[i] = square(static_cast<T>(i));
    }
    return table;
}

constexpr auto squareTable = buildSquareTable<int, 16>();
static_assert(squareTable[4] == 16);   // verified entirely at compile time
```

**Pitfalls**

- Chasing compile-time cleverness for its own sake, at the cost of compile times and readability, when a simple runtime function would have been perfectly fast enough.
- Compile-time errors from deep template/`constexpr` machinery can still be hard to read even with concepts helping — don't assume concepts make *all* template errors trivially clear, especially several layers deep.
- Treating "it compiles" as "it's correct" — compile-time checks catch type/interface mismatches, not logic errors.

**Best practices**

- Reach for this trio specifically when you want either (a) zero-runtime-cost genericity, or (b) to move a genuinely expensive or error-prone computation/check from runtime to compile time (lookup tables, unit-safety checks, protocol/format validation).
- Keep the "compile-time surface" of your code as small and well-documented as practical — most application code should stay ordinary and runtime-oriented; reserve heavy compile-time machinery for infrastructure/library-style code used broadly.
- Use `static_assert` liberally alongside `constexpr` computations to turn compile-time invariants into compile-time-verified facts.

**Common Cadence/Allegro usage**

Compile-time-generated lookup tables (trig tables for common angle snaps, unit-conversion factors, default technology presets) and compile-time unit-safety wrappers (a `constexpr`-friendly strong type distinguishing "database units" from "millimeters" so they can't be accidentally mixed, with conversions resolved and validated at compile time where possible) are the kind of infrastructure-layer feature where this trio would plausibly appear in a large CAD codebase, even though most day-to-day application/domain logic in such a system stays comfortably ordinary, runtime C++.

---

## 26. Design Patterns Commonly Used in Enterprise C++

**Explanation**

Design patterns are named, reusable solutions to recurring design problems — a shared vocabulary that lets engineers say "just make it a Strategy" instead of re-explaining the whole idea every time. Modern C++ implements classic (Gang-of-Four style) patterns somewhat differently than Java/C++98 tutorials typically show: smart pointers replace raw-pointer ownership, `std::function`/lambdas often replace small single-method interface classes, and templates/concepts sometimes replace runtime polymorphism entirely for compile-time-known cases. The patterns below are the ones most likely to show up repeatedly in a large interactive CAD/EDA-style application.

```mermaid
flowchart LR
    A[Factory] -->|creates| B[Shape / Object hierarchy]
    C[Observer] -->|notifies| D[UI panels, DRC listeners]
    E[Command] -->|encapsulates| F[Undo / Redo stack]
    G[Visitor] -->|traverses| B
    H[Pimpl] -->|hides| I[Internal representation across DLL boundary]
    J[Strategy] -->|swaps| K[Routing / placement algorithm]
```

**Code** (Command pattern applied to undo/redo, and Pimpl applied to a class exposed across a library boundary — two of the patterns most central to a CAD application's architecture)

```cpp
#include <memory>
#include <vector>
#include <string>

// --- Command pattern: every undoable user action is an object. ---
class Command {
public:
    virtual ~Command() = default;
    virtual void execute() = 0;
    virtual void undo() = 0;
};

class MoveComponentCommand : public Command {
public:
    MoveComponentCommand(Database& db, ComponentId id, Point from, Point to)
        : db_(db), id_(id), from_(from), to_(to) {}
    void execute() override { db_.setComponentLocation(id_, to_); }
    void undo() override { db_.setComponentLocation(id_, from_); }
private:
    Database& db_;
    ComponentId id_;
    Point from_, to_;
};

class UndoStack {
public:
    void doCommand(std::unique_ptr<Command> cmd) {
        cmd->execute();
        redoStack_.clear();
        undoStack_.push_back(std::move(cmd));
    }
    void undo() {
        if (undoStack_.empty()) return;
        auto cmd = std::move(undoStack_.back());
        undoStack_.pop_back();
        cmd->undo();
        redoStack_.push_back(std::move(cmd));
    }
private:
    std::vector<std::unique_ptr<Command>> undoStack_;
    std::vector<std::unique_ptr<Command>> redoStack_;
};

// --- Pimpl idiom: hide implementation details / reduce compile coupling
// across a shared-library (DLL/.so) boundary. ---
// Header (exported):
class LayoutEngine {
public:
    LayoutEngine();
    ~LayoutEngine();
    void route(NetId net);
private:
    class Impl;                       // incomplete type in the header —
    std::unique_ptr<Impl> impl_;      // callers never see Impl's internals or
};                                    // its #includes, and the ABI stays stable
                                       // across internal implementation changes.
```

**Pattern-to-use-case table**

| Pattern | Core idea | Typical EDA/CAD-style use case (illustrative) |
|---|---|---|
| Factory | Centralize object creation, decoupling callers from concrete types | Creating the right `Shape` subclass (`Line`, `Arc`, `Via`, ...) from a serialized design file record |
| Observer | Subscribers are notified when subject state changes | UI panels and DRC engines reacting to design database changes (selection, edits) without tight coupling |
| Command | Encapsulate an action (and its inverse) as an object | Undo/redo stack for every user edit — move, delete, route, rule change |
| Visitor | Add new operations over a fixed object hierarchy without modifying the hierarchy | Running a new kind of analysis (e.g., export, DRC check, area report) over the existing `Shape`/`Object` hierarchy |
| Pimpl | Hide a class's implementation behind an opaque pointer | Reducing compile-time coupling and preserving binary/ABI stability across a DLL/shared-library boundary between application modules |
| Strategy | Make an algorithm swappable behind a common interface | Interchangeable routing algorithms, cost models, or design-rule-check implementations selected at runtime |

**Pitfalls**

- Applying a pattern because it's "the textbook answer" rather than because the codebase's actual problem calls for it — patterns are tools, not goals; over-patterned code is often harder to follow than straightforward code would have been.
- Implementing Observer with raw pointers to subscribers, risking dangling-pointer notification if a subscriber is destroyed without unsubscribing (prefer `weak_ptr`-based or explicit unsubscribe-in-destructor designs).
- Command objects that don't fully capture the state needed to undo (e.g., forgetting to snapshot values that other concurrent edits might have changed), producing incorrect undo behavior.
- Visitor hierarchies that must be updated every time a new concrete type is added to the visited hierarchy — a real maintenance cost worth weighing against alternatives (e.g., virtual functions directly on the hierarchy) when the hierarchy changes often but the operations don't.
- Pimpl overhead (an extra heap allocation and indirection per object) applied indiscriminately to small, performance-critical classes where it isn't warranted.

**Best practices**

- Choose a pattern by naming the actual problem first ("I need swappable algorithms" → Strategy; "I need undo" → Command) rather than pattern-matching backward from a pattern you like.
- Prefer smart pointers and standard library facilities (`std::function`, `std::variant`, ranges) over hand-rolled Gang-of-Four boilerplate wherever they capture the same idea more simply.
- Reserve Pimpl for genuine ABI/compile-firewall needs (public library headers, DLL boundaries, headers included very widely) — it has a real runtime and complexity cost that isn't worth paying for purely internal classes.
- Keep Visitor hierarchies and Command objects unit-tested specifically around the "undo restores exact prior state" and "new type is handled by every visitor" invariants, since both are easy to silently break during later changes.

**Common Cadence/Allegro usage**

Undo/redo (Command) and a polymorphic object hierarchy traversed by many independent operations — rendering, DRC, export, reporting (Visitor, or virtual dispatch directly) — are close to unavoidable architectural features of any serious interactive CAD tool, and are exactly the kind of thing you'd expect to find, in some form, throughout a platform like Allegro. Pimpl is a very plausible fit anywhere Allegro exposes a stable public/plugin API surface while its internal representations keep evolving underneath — again, illustrative reasoning based on how large, long-lived C++ platforms with plugin/API surfaces are typically built, not a confirmed detail of Cadence's actual source.

---

## Chapter Self-Check Questions

Use these to test your own understanding before moving on. Full interview-style question banks with answers are covered separately in Part 15 — this list is just a self-check, not a study guide.

1. What is the difference between an object's *scope* and its *lifetime*? Give an example where they differ.
2. Why must a move constructor typically be marked `noexcept` for `std::vector` to take advantage of it during reallocation?
3. A class defines a custom destructor but relies on the compiler-generated copy constructor. What can go wrong, and why?
4. When would you choose `std::unordered_map` over `std::map`, and vice versa? What changes if you need range queries?
5. Explain the difference between `std::unique_ptr`, `std::shared_ptr`, and `std::weak_ptr` in terms of ownership, and describe a scenario where using `shared_ptr` everywhere would cause a real bug.
6. Why must a base class intended for polymorphic deletion declare a `virtual` destructor?
7. What is "object slicing," and how do you prevent it?
8. Describe the difference between the basic, strong, and nothrow exception safety guarantees, and give an example of code providing each.
9. What problem do C++20 concepts solve that pre-C++20 SFINAE/`enable_if` techniques handled more awkwardly?
10. When would a custom arena or pool allocator be justified over the default heap allocator, and what has to be true about the allocation pattern for it to actually help?
