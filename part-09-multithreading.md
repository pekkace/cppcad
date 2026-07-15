---
---
# Part 9 — Multithreading in Modern C++

## Why this part exists

Picture the interaction a PCB designer has with Allegro a hundred times a day: they nudge a trace, and they expect the canvas to keep tracking the mouse at 60 frames per second. Meanwhile, somewhere in the background, a Design Rule Check (DRC) pass wants to re-evaluate clearances across a board with 30,000 nets, and an autorouter pass might be crunching through a maze search that takes several seconds. If any of that work runs on the UI thread, the application freezes — the cursor stutters, menus stop responding, and the tool feels broken even though it's technically still "working."

The fix is multithreading: push the expensive, non-interactive computation onto a background thread so the UI thread stays free to paint frames and handle input. That sounds simple. It is not. The moment two threads can touch the same data at the same time, you've opened the door to an entire category of bugs — data races, deadlocks, and undefined behavior — that don't show up in a debugger the way a null pointer dereference does. A race condition might run correctly ten thousand times in a row on your machine and then corrupt a customer's board database once, in the field, in a way nobody can reproduce.

This chapter builds up the `std::` threading toolkit from first principles: threads, mutexes, the RAII lock wrappers, condition variables, futures/promises/async, and atomics. Throughout, we'll use one running example — a background thread that runs DRC on a board and safely hands violations back to the UI thread — to keep the concepts grounded in the kind of problem you'll actually encounter on this team. Debugging tools for concurrency (ThreadSanitizer and friends) are previewed here and covered in depth in Part 10.

---

## 1. `std::thread`: creating and managing threads

`std::thread` (header `<thread>`) launches a new OS thread that starts running immediately — there's no separate "start" call. The constructor takes a callable (function pointer, lambda, functor) plus arguments to forward to it.

```cpp
#include <thread>
#include <iostream>
#include <vector>

struct DrcViolation {
    int netId;
    double clearanceMm;
    std::string ruleName;
};

// A (simplified, self-contained) DRC pass over a read-only board snapshot.
std::vector<DrcViolation> runDrcPass(int boardRevision) {
    std::vector<DrcViolation> violations;
    // ... expensive clearance/geometry checks would go here ...
    if (boardRevision % 2 == 0) {
        violations.push_back({42, 0.08, "MinClearance"});
    }
    return violations;
}

void backgroundDrcEntry(int revision) {
    auto violations = runDrcPass(revision);
    std::cout << "DRC found " << violations.size() << " violation(s)\n";
}

int main() {
    std::thread drcThread(backgroundDrcEntry, 7); // starts running now
    // ... UI thread keeps handling input/paint events here ...
    drcThread.join(); // block until the DRC thread finishes
}
```

A few things to notice:

- Arguments are **copied or moved** into internal storage for the new thread, not passed by reference by default — even if the target function's parameter is a reference, you must wrap the argument in `std::ref`/`std::cref` to get reference semantics. Passing a reference to a local variable without `std::ref` silently copies instead, which is usually what you want (it avoids a dangling reference if the caller's stack frame exits first).
- Every `std::thread` object that represents a running thread must be **either `join()`ed or `detach()`ed** before its destructor runs, or the program calls `std::terminate()`. This is one of the sharpest edges in the API — it's easy to construct a `std::thread`, take an early-return exit path (e.g., an exception), and never reach the `join()` call.

  ```cpp
  void doWork() {
      std::thread t(backgroundDrcEntry, 7);
      riskyOperation(); // throws! t.join() below is never reached.
      t.join();
  } // ~thread() runs during stack unwinding while t is still joinable -> std::terminate()
  ```

- `join()` blocks the calling thread until the target finishes. `detach()` severs the connection entirely — the thread keeps running independently, and you lose the ability to wait for it or observe its completion. Detached threads are occasionally appropriate for true fire-and-forget background work (e.g., flushing a telemetry buffer at shutdown), but in application code they're usually a smell: you've given up the ability to know when the work is done, to propagate its exceptions, or to guarantee it isn't still touching memory that's about to be freed. Prefer `join()`, and reach for `detach()` only with a specific, documented reason.

### The RAII wrapper: don't leave joins to chance

Because `std::thread` isn't automatically joined, the idiomatic fix is the same one you saw for locks and file handles in Part 4: wrap it in an RAII type whose destructor does the joining for you.

```cpp
#include <thread>
#include <utility>

class JoiningThread {
public:
    template <typename Fn, typename... Args>
    explicit JoiningThread(Fn&& fn, Args&&... args)
        : thread_(std::forward<Fn>(fn), std::forward<Args>(args)...) {}

    JoiningThread(JoiningThread&&) noexcept = default;
    JoiningThread& operator=(JoiningThread&&) noexcept = default;
    JoiningThread(const JoiningThread&) = delete;
    JoiningThread& operator=(const JoiningThread&) = delete;

    ~JoiningThread() {
        if (thread_.joinable()) thread_.join();
    }

private:
    std::thread thread_;
};

void doWorkSafely() {
    JoiningThread t(backgroundDrcEntry, 7);
    riskyOperation(); // may throw
} // t's destructor joins the DRC thread even during stack unwinding
```

If you're building against C++20, the standard library gives you this for free: `std::jthread` joins automatically in its destructor *and* carries a built-in cooperative cancellation mechanism (`std::stop_token`) so a background pass can be asked to wind down early — handy for "user canceled the DRC run." On C++17 codebases (much of Allegro's core still targets 17 in places), the hand-rolled wrapper above is the standard pattern you'll see in review.

**Pitfall checklist for `std::thread`:**
- Forgetting `join()`/`detach()` before the object is destroyed → `std::terminate()`.
- Passing a reference to a local without `std::ref` and expecting aliasing — you get a copy.
- Passing a reference to a local *with* `std::ref`, but the local goes out of scope before the thread runs (e.g., in a detached thread) → dangling reference, undefined behavior.
- Assuming thread creation is cheap. It isn't free — for short-lived, frequent work, a thread pool (Part 8 territory for the performance angle) beats spinning up a fresh OS thread per task.

---

## 2. `std::mutex`: protecting shared state

A **mutex** (mutual exclusion object) guarantees that only one thread at a time can hold it. It doesn't protect *code* — it protects *data*. The convention is: every piece of shared, mutable state has an associated mutex, and every access to that state (read or write) happens while holding that mutex.

```cpp
#include <mutex>
#include <vector>

class ViolationLog {
public:
    void add(DrcViolation v) {
        std::lock_guard<std::mutex> lock(mutex_); // critical section begins
        violations_.push_back(std::move(v));
    } // lock released here

    std::vector<DrcViolation> snapshot() const {
        std::lock_guard<std::mutex> lock(mutex_);
        return violations_; // copy out while protected
    }

private:
    mutable std::mutex mutex_;
    std::vector<DrcViolation> violations_;
};
```

The region between locking and unlocking is the **critical section** — keep it as small as possible. Only the operations that actually touch shared state belong inside it; expensive computation that doesn't touch shared data should happen *outside* the lock so other threads aren't blocked waiting on unrelated work.

Calling `.lock()` and `.unlock()` directly is possible but discouraged in application code, because any exception or early return between them skips the `unlock()` — exactly the same problem as `std::thread`'s missing join. That's what the next two sections solve.

---

## 3. `std::lock_guard`: the simple RAII lock

`std::lock_guard` is the minimal RAII wrapper: it locks a mutex in its constructor and unlocks it in its destructor, full stop. No manual unlock, no transfer of ownership, no deferred locking.

```cpp
void recordViolation(ViolationLog& log, DrcViolation v) {
    std::lock_guard<std::mutex> lock(logMutex); // locked
    sharedViolations.push_back(std::move(v));
}   // unlocked automatically, even if push_back throws
```

Use `lock_guard` whenever you want the lock held for exactly the lifetime of a scope and nothing fancier. It's the cheapest of the three wrappers and should be your default.

---

## 4. `std::unique_lock`: flexible, deferred, and movable

`std::unique_lock` does everything `lock_guard` does, plus: it can be constructed *without* immediately locking (`std::defer_lock`), unlocked and relocked manually within its lifetime, and moved between scopes/containers. That flexibility costs a little extra bookkeeping overhead (it internally tracks whether it currently owns the lock), which is why it isn't the default choice.

```cpp
#include <mutex>

std::mutex m;

void example() {
    std::unique_lock<std::mutex> lock(m, std::defer_lock); // not locked yet
    // ... do some setup that doesn't need the lock ...
    lock.lock();          // lock now
    // ... critical section ...
    lock.unlock();        // manually release early
    // ... do more work, unprotected, before the lock's scope ends ...
} // destructor is a no-op here since we already unlocked
```

The place you *must* use `unique_lock` rather than `lock_guard` is alongside `std::condition_variable`: the condition variable's `wait()` needs to unlock the mutex while the thread sleeps and relock it before returning, and only `unique_lock` exposes the lock/unlock interface that requires.

### Comparison table

| Wrapper | Typical use case | Manual unlock mid-scope? | Multiple mutexes at once? | Relative overhead |
|---|---|---|---|---|
| `std::lock_guard` | Simple "lock for this scope" critical section | No | No (one mutex per guard) | Lowest |
| `std::unique_lock` | Deferred/conditional locking, use with `condition_variable`, need to unlock before scope ends | Yes | No (one mutex per lock, but movable) | Small extra bookkeeping cost |
| `std::scoped_lock` | Locking **two or more** mutexes together, deadlock-free | No | Yes — its whole purpose | Comparable to `lock_guard` per mutex |

Rule of thumb: reach for `lock_guard` by default, `unique_lock` when you need condition variables or manual unlock, and `scoped_lock` (covered in the deadlocks section below) the moment more than one mutex is involved.

---

## 5. `std::condition_variable`: producer/consumer coordination

A mutex alone answers "can I touch this data right now?" It doesn't answer "should I wake up and check?" That's the job of `std::condition_variable` (header `<condition_variable>`): it lets a thread sleep efficiently until another thread signals that something worth checking has changed, without busy-polling.

The classic use case is a producer/consumer queue — exactly the shape of handing DRC violations from a background worker to the UI thread for display.

```cpp
#include <condition_variable>
#include <mutex>
#include <queue>
#include <thread>
#include <optional>

class ViolationQueue {
public:
    void push(DrcViolation v) {
        {
            std::lock_guard<std::mutex> lock(mutex_);
            queue_.push(std::move(v));
        } // unlock before notifying: avoids waking a thread that immediately blocks
        cv_.notify_one();
    }

    // Blocks until an item is available or the queue is closed.
    std::optional<DrcViolation> pop() {
        std::unique_lock<std::mutex> lock(mutex_);
        cv_.wait(lock, [this] { return !queue_.empty() || closed_; });
        // predicate true => we own the lock again here
        if (queue_.empty()) return std::nullopt; // closed and drained
        DrcViolation v = std::move(queue_.front());
        queue_.pop();
        return v;
    }

    void close() {
        {
            std::lock_guard<std::mutex> lock(mutex_);
            closed_ = true;
        }
        cv_.notify_all();
    }

private:
    std::mutex mutex_;
    std::condition_variable cv_;
    std::queue<DrcViolation> queue_;
    bool closed_ = false;
};

// Producer: the background DRC thread
void drcWorker(ViolationQueue& q, int boardRevision) {
    for (auto& v : runDrcPass(boardRevision)) {
        q.push(std::move(v));
    }
    q.close();
}

// Consumer: the UI thread's message pump would call this incrementally;
// shown here as a simple draining loop for illustration.
void uiConsume(ViolationQueue& q) {
    while (auto v = q.pop()) {
        std::cout << "UI: displaying violation on net " << v->netId << "\n";
    }
}
```

Two details matter enormously here:

1. **Always use the predicate form of `wait`** — `cv_.wait(lock, predicate)` — rather than the bare `cv_.wait(lock)`. `condition_variable::notify_one()`/`notify_all()` can, in rare cases, wake a waiting thread even though nothing relevant actually changed (a **spurious wakeup**), and on top of that, with multiple consumers, a thread can wake up, find another consumer already grabbed the item, and need to go back to sleep. The predicate-taking overload is exactly equivalent to `while (!predicate()) wait(lock);` — it re-checks the condition in a loop and only returns once it's actually true, so both spurious wakeups and "stolen" notifications are handled correctly for free.
2. **Release the mutex before calling `notify_one`/`notify_all` where practical** (as `push()` does above with the extra scope block). It's not incorrect to notify while still holding the lock, but it can cause the woken thread to immediately block again on the mutex you're still holding — an unnecessary context switch. Not a correctness bug, but worth knowing.

---

## 6. `std::future` and `std::promise`: results across threads

A **promise** is the "write" end of a one-shot channel; a **future** is the "read" end. The producing thread calls `promise.set_value(...)` exactly once; the consuming thread calls `future.get()`, which blocks until a value is available and then returns it (or rethrows an exception, if the promise was satisfied via `set_exception`).

```cpp
#include <future>
#include <thread>

std::vector<DrcViolation> runDrcAsync(int revision, std::promise<std::vector<DrcViolation>> resultPromise) {
    try {
        auto violations = runDrcPass(revision);
        resultPromise.set_value(violations);
        return violations;
    } catch (...) {
        resultPromise.set_exception(std::current_exception());
        throw;
    }
}

void example() {
    std::promise<std::vector<DrcViolation>> promise;
    std::future<std::vector<DrcViolation>> future = promise.get_future();

    std::thread worker(runDrcAsync, 7, std::move(promise));

    // UI thread keeps painting frames here...

    std::vector<DrcViolation> violations = future.get(); // blocks until ready
    worker.join();
}
```

`future.get()` can only be called **once** — the future is consumed by the call. Calling it twice throws `std::future_error`. If you need multiple readers of the same result, `std::shared_future` (obtained via `future.share()`) supports that.

### `std::async`: skip the plumbing

Manually wiring a `promise`/`future` pair through a `std::thread` is exactly the boilerplate `std::async` exists to remove. `std::async(policy, fn, args...)` runs `fn` and returns a `std::future` for its result directly — no promise object, no explicit thread management.

```cpp
#include <future>

void example() {
    std::future<std::vector<DrcViolation>> future =
        std::async(std::launch::async, runDrcPass, 7);

    // UI thread keeps painting frames here...

    std::vector<DrcViolation> violations = future.get(); // blocks until ready
}
```

The **launch policy** matters more than it looks like it should:

- `std::launch::async` — guarantees the task runs on a new thread, immediately.
- `std::launch::deferred` — the task does **not** run until `.get()` (or `.wait()`) is called, and then it runs synchronously, on the calling thread, at that point. No concurrency actually happens.
- The default, `std::launch::async | std::launch::deferred` (i.e., calling `std::async` with no explicit policy), lets the implementation choose *either* — and it's legal for it to always choose `deferred`, meaning your "background" work silently runs synchronously and blocks the UI thread exactly where you didn't want it to.

**Always pass `std::launch::async` explicitly** when the entire point is to offload work to another thread. Relying on the default policy for a DRC-in-the-background pattern is a real, easy-to-miss bug: it compiles, it runs, and it "works" in the sense of producing correct violations — it just doesn't give you the responsiveness you built the whole mechanism for.

### Sequence diagram: UI thread handing off DRC work

```mermaid
sequenceDiagram
    participant UI as UI Thread
    participant Snap as Board Snapshot
    participant DRC as Background DRC Thread
    participant Fut as std::future

    UI->>Snap: build read-only snapshot of current board state
    UI->>DRC: std::async(launch::async, runDrcPass, snapshot)
    DRC-->>Fut: promise bound internally to future
    UI->>UI: continue handling input, repaint frames
    par DRC runs concurrently
        DRC->>DRC: evaluate clearances, spacing, connectivity
    and UI stays responsive
        UI->>UI: pump events, render at 60fps
    end
    DRC->>Fut: set_value(violations)
    UI->>Fut: future.get() (called once work is expected to be done,
    Note right of UI: e.g. on a timer or when future.wait_for() reports ready
    Fut-->>UI: std::vector<DrcViolation>
    UI->>UI: apply violation markers to canvas, safely on UI thread
```

Notice the design choice baked into this diagram: the DRC thread operates on a **snapshot** of the board, not the live, mutable board object the UI thread might be editing concurrently. We'll come back to why that matters in the deadlocks/race-conditions sections below — it's the crux of why background-thread patterns are safe where "just multithread the whole board database" is not.

A practical tip: don't naively block the UI thread on `future.get()` — that defeats the purpose. Poll with `future.wait_for(std::chrono::milliseconds(0))` on a UI timer/idle callback, and only call `.get()` once `wait_for` reports `std::future_status::ready`.

---

## 7. Atomics: when a mutex is more than you need

For a single flag, counter, or pointer, locking a full mutex for every read and write can be heavier machinery than the problem requires. `std::atomic<T>` (header `<atomic>`) gives you indivisible reads, writes, and read-modify-write operations on a single variable without an explicit lock.

```cpp
#include <atomic>
#include <thread>

std::atomic<bool> drcCancelRequested{false};
std::atomic<int>  violationsFound{0};

void drcWorker() {
    for (auto& v : candidateChecks()) {
        if (drcCancelRequested.load()) break; // cheap, safe check from another thread
        if (isViolation(v)) {
            violationsFound.fetch_add(1, std::memory_order_relaxed);
        }
    }
}

void cancelButtonClicked() {
    drcCancelRequested.store(true); // safe, no mutex needed
}
```

A `std::atomic<int>`'s `fetch_add` is a single indivisible increment — no two threads can interleave and lose an update the way plain `int counter; counter++;` would under concurrent access (that `++` is a read, an add, and a write as three separate steps, and two threads doing it "simultaneously" can both read the same old value and both write back the same incremented result, silently dropping one increment).

**When to reach for `std::atomic`:** a single scalar (bool flag, counter, pointer) with simple operations — load, store, increment, compare-and-swap. **When to stay with a mutex:** anything involving more than one piece of state that must change together consistently (e.g., "add to this vector *and* update this count together") — that's a multi-step invariant, and atomics only protect single operations, not sequences of them. Reaching for `std::atomic<SomeBigStruct>` or trying to hand-roll a lock-free data structure "for performance" is a common intern mistake; it's very easy to build something that compiles, appears to work in casual testing, and is subtly broken under real contention. Default to a mutex for anything beyond a single scalar, and only drop to atomics after profiling shows the mutex is actually the bottleneck.

### Memory ordering, briefly

Every atomic operation takes an optional `std::memory_order` argument. The default — used implicitly if you don't specify one, as in `drcCancelRequested.load()` above — is `std::memory_order_seq_cst` (**sequential consistency**): every thread observes all atomic operations across all threads in a single, globally agreed-upon order. It's the easiest model to reason about because it matches how you already think about concurrent code intuitively, and it's what you get "for free" by just calling `.load()`/`.store()`/`.fetch_add()` with no extra argument.

The relaxed orderings (`memory_order_relaxed`, and the acquire/release pair `memory_order_acquire`/`memory_order_release`) exist because sequential consistency requires the hardware to insert synchronization that isn't free on every architecture — on some platforms, relaxed or acquire/release atomics can be measurably cheaper. Acquire/release, at a conceptual level, guarantees ordering only between a specific release-store on one thread and the matching acquire-load that observes it (a "this write happens-before that read, and everything before the write is visible after the read" guarantee) — without insisting on one global order among *all* threads' operations, which is what makes it cheaper and also what makes it much easier to get subtly wrong.

**The guidance for this codebase: default to `memory_order_seq_cst` (i.e., don't pass a memory order argument at all) unless you have measured a specific, real performance problem and understand the acquire/release tradeoffs well enough to justify it in code review.** Hand-tuned memory ordering is one of the few areas of C++ where "clever" code is reliably worse than boring code — the class of bugs it introduces (a write that's visible to one thread but not another, in an order that depends on the target CPU architecture) can be effectively unreproducible on your dev machine and still real on a customer's.

---

## 8. Deadlocks

A **deadlock** happens when two or more threads are each waiting for a resource the other holds, and neither can proceed. The classic recipe requires four conditions simultaneously (Coffman conditions): mutual exclusion, hold-and-wait, no preemption, and circular wait. In practice, the one you have direct control over as a C++ developer is **circular wait**, and the fix is **lock ordering discipline**: if your code ever needs to hold two mutexes at once, always acquire them in the same global order, everywhere in the codebase.

Here's the classic bug — two threads locking the same pair of mutexes in opposite order:

```cpp
std::mutex boardMutex;
std::mutex logMutex;

// Thread A
void applyEdit() {
    std::lock_guard<std::mutex> lock1(boardMutex);
    // ... 
    std::lock_guard<std::mutex> lock2(logMutex); // waits for logMutex
    // ...
}

// Thread B
void flushLog() {
    std::lock_guard<std::mutex> lock1(logMutex);
    // ...
    std::lock_guard<std::mutex> lock2(boardMutex); // waits for boardMutex
    // ...
}
```

If Thread A grabs `boardMutex` right as Thread B grabs `logMutex`, each then blocks forever waiting for the mutex the other is holding. No crash, no error message — just two threads (and, transitively, an application) that stop responding.

The standard library gives you a way to sidestep the ordering problem entirely when you must lock multiple mutexes at once: `std::scoped_lock` (C++17), or the older function-based `std::lock`. Both use a deadlock-avoidance algorithm internally to acquire all the mutexes together, regardless of the order you list them in.

```cpp
void applyEditSafely() {
    std::scoped_lock lock(boardMutex, logMutex); // acquires both, deadlock-free,
                                                   // regardless of call-site order
    // ...
}

void flushLogSafely() {
    std::scoped_lock lock(logMutex, boardMutex); // fine even though the order is reversed
    // ...
}
```

**Practical guidance:**
- Prefer designs where **no thread ever needs to hold two locks at once**. This is by far the most reliable fix — it doesn't just avoid deadlock, it makes the whole system easier to reason about.
- When you genuinely need two or more, use `std::scoped_lock` (or `std::lock` on pre-C++17 code) rather than nesting `lock_guard`s in a hand-chosen order — it removes an entire class of bug from the table instead of relying on every future maintainer remembering and following a convention.
- Keep critical sections short so the *window* during which a deadlock could occur is small, even if you can't eliminate multi-lock code entirely.
- Never call code you don't control (a virtual function, a callback, a signal handler) while holding a lock unless you're certain it won't try to reacquire the same mutex — that's a **self-deadlock**, and it's a common way third-party or plugin callback code silently locks up a host application.

---

## 9. Race conditions and undefined behavior

A **data race** is a specific, formally-defined condition in the C++ standard: two threads access the same memory location, at least one access is a write, and there is no synchronization establishing an ordering between them. The standard doesn't say "this produces a wrong answer" — it says a program containing a data race has **undefined behavior**, full stop. That's a stronger statement than it sounds: the compiler is licensed to assume data races don't happen, and optimizations built on that assumption can produce results far stranger than a stale value — reordered stores, torn reads of multi-word values, or code paths that appear to execute in an order that shouldn't be possible from reading the source.

```cpp
// Data race: two threads write violationCount with no synchronization
int violationCount = 0;

void workerA() { violationCount++; }  // read-modify-write, unsynchronized
void workerB() { violationCount++; }  // same

// Fix: either a mutex around both increments, or std::atomic<int>
```

It's worth distinguishing **data races** (the formal, always-UB kind above) from **race conditions** more broadly, which is the informal term for "the outcome of the program depends on timing/interleaving in a way you didn't intend." Not every race condition is a data race — you can have a *logical* race with no UB at all (e.g., two properly-synchronized operations that happen in a valid but unintended order, producing a wrong-but-well-defined result). And not every concurrent access without a lock is harmful: a **benign race** is when multiple threads read the same value without synchronization and nobody writes it during that window — e.g., reading an immutable configuration constant that was fully initialized before any threads were spawned. Be careful with the word "benign," though — it requires the write to have *definitely* completed and be *visible* to the reading thread before the race window, which itself is a happens-before guarantee that needs to come from somewhere (thread creation, a lock, an atomic). "It's probably fine because writes are fast" is not a synchronization strategy; it's a bet, and the house (your CPU's out-of-order execution and the compiler's optimizer) always wins eventually.

The genuinely dangerous part of data races is that they very often **do not manifest reliably**. A race can pass a million test runs on your workstation and then corrupt the board database once a month for a customer running on a different CPU, under different load, with a different compiler's optimization decisions. You cannot reliably find races by testing and observation alone — you need tooling built to detect the *possibility* of a race, not just its occasional symptom. **ThreadSanitizer** (`-fsanitize=thread`) instruments every memory access and lock operation at compile time and reports a race the first time it observes one at runtime, even if that particular run happened not to produce an externally-visible wrong answer. It is, practically speaking, mandatory for any code you're not 100% certain is race-free — Part 10 covers ThreadSanitizer and the rest of the debugging toolchain (along with AddressSanitizer, UBSan, and friends) in detail; the short version for this chapter is: **if you write multithreaded code, run it under ThreadSanitizer before you trust it, every time.**

---

## 10. Debugging concurrent code — and why "just lock everything" isn't the strategy

Concurrency bugs resist the debugging instincts you've built up for single-threaded code. Stepping through with a debugger changes the timing and can make a race disappear entirely (a "Heisenbug"); print statements have the same effect; "it worked when I tested it" carries much less evidence than it does for sequential code. The practical strategies that actually work:

1. **Minimize shared mutable state.** The number of ways two threads can race is roughly proportional to the amount of state they both touch. Every piece of data that *doesn't* need to be shared is a bug category you've eliminated entirely, not just mitigated.
2. **Keep critical sections small and simple.** A lock held around ten lines of straightforward field updates is easy to audit. A lock held around a call into fifty lines of code that itself calls other functions is not — and it's exactly where accidental reentrancy, self-deadlock, or an unexpectedly long hold time (blocking every other thread) tends to hide.
3. **Prefer message-passing and immutable data over shared mutable state.** The producer/consumer queue in Section 5 is this principle in code: instead of the DRC thread reaching into a shared, live violation list that the UI thread might read at the same moment, the DRC thread *hands off* ownership of each completed violation through a synchronized channel. Once handed off, nobody else touches it — there's no window for a race, because there's no *shared, mutable* window at all. Immutable data (the board snapshot in Section 6) is race-proof by construction: if nothing can write to it, there's nothing to race over.
4. **Use tools, not intuition, to verify correctness.** Run concurrent code paths under ThreadSanitizer as a standard part of testing, not an occasional exercise. Treat "I reasoned through the interleavings and I'm confident it's correct" as a hypothesis to be checked by tooling, not a conclusion — professional concurrency engineers get this wrong regularly, and the whole point of the tooling in Part 10 is that human reasoning about interleavings doesn't scale past a handful of operations.

### Why this shapes how CAD applications approach threading

This is a good moment to zoom out to general software-engineering wisdom, not a specific claim about any one codebase: interactive CAD applications have historically been *conservative* about multithreading their core document model — the live, in-memory graph of nets, components, traces, and vias that represents the board being edited. There are structural reasons this caution is well-founded, not just habit:

- **The board is a large, deeply-interconnected mutable object graph.** A single edit (moving a component) can cascade into ratsnest updates, connectivity recalculation, and DRC invalidation across many related objects. Locking "the board" coarsely (one big mutex) serializes everything and defeats the purpose of threading; locking it finely (per-object or per-subsystem) multiplies the deadlock-ordering and race-surface problems from Sections 8-9 across thousands of interrelated objects.
- **Rendering and UI toolkits are typically single-threaded by contract.** Most UI frameworks require that widgets and canvases only be touched from the thread that created them ("UI thread affinity"). Handing a background thread direct write access to objects the renderer reads every frame is a recipe for tearing and races unless every single read path is also synchronized — which tends to erase the performance benefit you were chasing in the first place.
- **Undo/redo makes the problem worse, not better.** An undo system typically needs a consistent, orderable history of state transitions. If two threads can mutate the live document concurrently, "what does undo even mean" stops having an obvious answer — was the DRC thread's read included in the undo boundary or not? Getting this right for arbitrary concurrent mutation is a substantially harder problem than getting it right for a strictly single-writer document.

The pattern this chapter has been building toward — **compute on a read-only snapshot or a copy, and hand results back through a synchronized channel (a future, or a producer/consumer queue) rather than mutating the live document from a background thread** — sidesteps all three problems at once. The background DRC or autorouter thread never needs a lock on the live board at all, because it isn't touching the live board; it's touching an immutable copy that can't race with anything. The UI thread, which *does* own the live document and the renderer, is the only thread that ever applies results to it, and it does so at a moment of its own choosing (next idle frame, next event loop tick) rather than being interrupted mid-edit by another thread's write. This is a narrower, easier-to-verify contract than "any thread can touch anything at any time with the right lock held," and narrower contracts are exactly what let you sleep at night about code you can't feasibly test every interleaving of.

---

## Summary

- `std::thread` starts running immediately; you must `join()` or `detach()` before destruction, so wrap it in an RAII type (or use C++20's `std::jthread`).
- A mutex protects *data*, not code. Keep critical sections small.
- `lock_guard` is the simple default; `unique_lock` adds deferred/manual unlocking and is required for `condition_variable`; `scoped_lock` locks multiple mutexes together, deadlock-free.
- `condition_variable::wait` should always take a predicate to guard against spurious wakeups and stolen notifications.
- `future`/`promise` move a one-shot result across threads; `std::async(std::launch::async, ...)` is the convenient wrapper — always pass the policy explicitly.
- `std::atomic` is for single scalars with simple operations; default to `memory_order_seq_cst` unless you've measured a need for weaker ordering and understand the tradeoffs.
- Avoid deadlocks by minimizing multi-lock code and using `scoped_lock`/`std::lock` when you can't.
- Data races are undefined behavior, not just "wrong answers" — verify concurrent code with ThreadSanitizer (Part 10), not intuition or testing alone.
- When in doubt, prefer computing on an immutable snapshot and handing results back through a synchronized channel over sharing live, mutable state across threads — it's a narrower, more verifiable contract, and it's why background-worker patterns are so much more common in interactive applications than "multithread the whole document."
