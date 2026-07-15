---
---
# Part 15 — Practice

This chapter is a self-test bank. It does not teach new concepts — it exercises everything from Parts 1-14 in a dense, scannable, question-and-answer format. Work through it however suits you: front to back before your first week ends, or dip into one section at a time as you reach the corresponding material elsewhere in the handbook. Every item has a complete answer; none of this is meant to be a mystery you have to go look up elsewhere.

## Table of Contents

| Section | Contents | Count |
|---|---|---|
| 1 | C++ Interview Questions | Q1-Q100 (100) |
| 2 | Debugging Exercises | DE1-DE50 (50) |
| 3 | Computational Geometry Problems | CG1-CG30 (30) |
| 4 | PCB Design Questions | PCB1-PCB20 (20) |
| 5 | Allegro Architecture Questions | ARCH1-ARCH20 (20) |
| 6 | Realistic Internship Tasks | TASK1-TASK10 (10) |

Section 1 sub-ranges: 1.1 Fundamentals (Q1-Q15) · 1.2 Object Lifetime & RAII (Q16-Q30) · 1.3 Templates & Generic Programming (Q31-Q45) · 1.4 STL & Containers (Q46-Q60) · 1.5 Smart Pointers & Memory (Q61-Q70) · 1.6 Polymorphism & OOP (Q71-Q80) · 1.7 Concurrency (Q81-Q90) · 1.8 Modern C++17/20 (Q91-Q100).

---

# Section 1: 100 C++ Interview Questions

## 1.1 Fundamentals (Q1-Q15)

**Q1. What's the difference between a declaration and a definition?**
Answer: A declaration introduces a name and its type to the compiler (`int f(int);`, `extern int x;`) without allocating storage or providing a body. A definition does that *and* provides the storage/body (`int f(int x) { return x+1; }`, `int x;`). A translation unit can declare something any number of times but define it at most once (see Q9).

**Q2. What is undefined behavior (UB)? Give an example.**
Answer: UB is behavior the C++ standard places no requirements on at all — the compiler is free to assume it never happens, and may generate code that does anything, including something that looks correct until a compiler upgrade or optimization level change. Example: signed integer overflow (`INT_MAX + 1`), dereferencing a null pointer, or reading an uninitialized variable. UB is not "probably crashes" — it is "the compiler may assume this branch is unreachable," which is often worse than a crash.

**Q3. What is the difference between `struct` and `class` in C++?**
Answer: Functionally nothing except two defaults: `struct` members and base classes default to `public`, `class` defaults to `private`. Convention (not the compiler) usually reserves `struct` for passive data aggregates and `class` for types with invariants and behavior.

**Q4. What does `static` mean in each of these contexts: a local variable, a free function, a class member?**
Answer: On a local variable, it means the variable is initialized once and persists across calls (function-local statics, thread-safe since C++11 — see Q90). On a free function or namespace-scope variable, it gives internal linkage (not visible outside the translation unit). On a class member, it means the member belongs to the class itself, not to any one instance (one shared copy/one callable without an object).

**Q5. Difference between `#define` and `const`/`constexpr` for defining a constant?**
Answer: `#define` is a textual substitution performed by the preprocessor before the compiler ever sees types — no type checking, no scoping, and it can silently break code with weird token-pasting side effects. `const`/`constexpr` are real, typed, scoped C++ entities the compiler and debugger both understand; `constexpr` additionally guarantees compile-time evaluability where used in a constant context. Prefer `constexpr` for any true numeric constant.

**Q6. Explain pass-by-value vs. pass-by-reference vs. pass-by-pointer.**
Answer: By value copies the argument into the parameter (cheap for small types, expensive for large ones unless moved). By reference (`T&`) binds the parameter directly to the caller's object — no copy, and the function can modify the original unless it's `const T&`. By pointer (`T*`) passes an address, requires the caller to take an address explicitly, and the parameter can be null (a reference can't be, by contract) — pointers are the right choice when "no object" is a legitimate case to express.

**Q7. How does a reference differ from a pointer, mechanically and semantically?**
Answer: A reference must be bound at initialization and can never be rebound to refer to something else, and it can never be null (by language contract — you *can* construct UB that violates this with tricks, but it's not supported behavior). A pointer can be reassigned, can be null, and supports pointer arithmetic. Under the hood, a reference is usually implemented as a pointer, but the language forbids you from treating it like one.

**Q8. What does `inline` actually do in modern C++?**
Answer: It no longer means "the compiler will inline this call" (compilers decide that heuristically regardless of the keyword). Its real, load-bearing meaning today is a linkage relaxation: it permits a function or variable to be defined identically in multiple translation units (e.g., a function body in a header included everywhere) without violating the One Definition Rule, as long as every definition is token-identical.

**Q9. What is the One Definition Rule (ODR)?**
Answer: Within a program, every non-inline function, object, or template specialization must have exactly one definition; violating it (e.g., defining the same non-inline function in two `.cpp` files) is a linker error or, worse, silent UB if the linker doesn't catch it (e.g., differing inline definitions across translation units). It's why header-only definitions need `inline` or need to live only inside class bodies (implicitly inline).

**Q10. What's the difference between `.` and `->`?**
Answer: `.` accesses a member through an object or reference directly. `->` accesses a member through a pointer, and is shorthand for `(*ptr).member`. `operator->` can also be user-overloaded (smart pointers do this), in which case it's chained until a raw pointer is reached.

**Q11. What is name mangling, and why does it happen?**
Answer: Because C++ supports overloading, namespaces, and templates, the linker needs distinct symbol names for functions that share a source-level name but differ in signature. The compiler encodes the function's namespace, name, and parameter types into a unique mangled symbol name. It's why mixing C and C++ objects requires `extern "C"` (Q14) — C has no mangling, so C++ must suppress its own to link against C symbols.

**Q12. Explain stack vs. heap allocation.**
Answer: Stack allocation (automatic storage) is managed by simple pointer bump/pop on function entry/exit — extremely fast, but lifetime is tied to scope and size must generally be known at compile time (or bounded, e.g. via `alloca`, which is discouraged). Heap allocation (`new`/`malloc`) is managed by a general-purpose allocator, is slower and can fragment, but the object's lifetime is independent of any particular scope — it lives until explicitly freed (ideally via RAII, Q16).

**Q13. What is `#pragma once` / a header guard, and why is it needed?**
Answer: Headers can be `#include`d into the same translation unit multiple times (directly or transitively through other headers). Without protection, that reprocesses class/type definitions twice, violating ODR-adjacent rules and producing "redefinition" errors. A header guard (`#ifndef FOO_H / #define FOO_H / ... / #endif`) or the non-standard-but-universally-supported `#pragma once` ensures the header's contents are only seen once per translation unit.

**Q14. What does `extern "C"` do?**
Answer: It tells the C++ compiler to use C linkage (no name mangling, C calling conventions) for the enclosed declarations, which is required when C++ code needs to call, or be called by, C code or a C-ABI shared library — the two languages' object files can then link against each other correctly.

**Q15. Explain lvalue vs. rvalue.**
Answer: An lvalue refers to a persistent object with identity (an address you could take) — a named variable, a dereferenced pointer. An rvalue is a temporary that has no persistent identity beyond the current expression — a literal, the result of `a + b`, a function return by value. This distinction is the entire basis for move semantics (Q21-22): an rvalue is "about to be destroyed anyway," so it's safe to cannibalize its resources instead of copying them.

## 1.2 Object Lifetime & RAII (Q16-Q30)

**Q16. What is RAII?**
Answer: Resource Acquisition Is Initialization — tie a resource's lifetime (memory, a file handle, a mutex lock, a database transaction) to the lifetime of a stack-allocated object. The constructor acquires the resource; the destructor releases it, guaranteed to run on every exit path (normal return, early return, or exception unwinding). `std::unique_ptr`, `std::lock_guard`, and `std::fstream` are all RAII wrappers.

**Q17. What's the construction/destruction order for a derived object with base classes and members?**
Answer: Construction: base classes first (in declaration order if multiple), then members (in declaration order, *not* initializer-list order), then the derived class's own constructor body. Destruction is the exact reverse: derived destructor body, then members (reverse declaration order), then bases (reverse declaration order).

**Q18. What happens if a destructor throws?**
Answer: If the destructor throws while the stack is already unwinding due to another active exception, `std::terminate()` is called immediately — you cannot have two exceptions in flight at once. Because of this, destructors are implicitly `noexcept` by default in modern C++, and throwing from one is almost always a design mistake (see DE46).

**Q19. Why must a base class destructor be virtual if the class is used polymorphically?**
Answer: If you `delete` a derived object through a `Base*` and `~Base()` is not virtual, only `~Base()` runs — the derived part of the object is never destroyed, leaking any resources it owned. Marking `~Base()` virtual ensures the most-derived destructor runs first via the vtable, then the chain unwinds correctly up to the base.

**Q20. State the Rule of Three/Five/Zero.**
Answer: Rule of Three (pre-C++11): if you need a custom destructor, copy constructor, or copy-assignment operator, you almost certainly need all three (typically because the class manages a raw resource). Rule of Five extends this with move constructor and move-assignment once C++11 added move semantics. Rule of Zero: design classes to *not* need any of the five by delegating resource ownership entirely to RAII members (`std::vector`, `std::unique_ptr`) — the compiler-generated special members then do the right thing automatically, which is the preferred modern default.

**Q21. What is a move constructor, and when does the compiler pick it over the copy constructor?**
Answer: A move constructor (`T(T&& other)`) transfers ownership of `other`'s resources into the new object (e.g., steals a pointer and nulls it out in `other`) instead of duplicating them. Overload resolution picks it whenever the source expression is an rvalue — a temporary, or an lvalue explicitly cast via `std::move`.

**Q22. Does `std::move` move anything?**
Answer: No — `std::move` is purely a cast to an rvalue reference (`static_cast<T&&>(x)`); it performs no operation itself. It's a signal to overload resolution that "this object may be pillaged," and it's up to whichever move constructor/assignment operator subsequently binds to that rvalue reference to actually do the moving.

**Q23. How can returning a local variable by reference create a dangling reference?**
Answer:
```cpp
const std::string& badRef() {
    std::string local = "temp";
    return local;   // local is destroyed when the function returns
}
```
`local` is destroyed at the end of the function's scope, so the returned reference refers to freed stack memory the instant the caller receives it — any use is UB. Return by value (relying on move/copy elision, Q24) instead.

**Q24. When does copy elision (RVO/NRVO) happen?**
Answer: Return Value Optimization elides the copy/move entirely when a function returns a temporary constructed directly in the return statement (`return T(args);`) — since C++17 this is *mandatory*, not just permitted. Named RVO (returning a named local variable) is still only an optional-but-almost-always-performed optimization, not guaranteed by the standard, though every major compiler does it at -O1 and above.

**Q25. Deep copy vs. shallow copy — what's the difference?**
Answer: A shallow copy duplicates an object's fields as-is, including pointer *values* — so a raw-pointer member ends up pointed at by both the original and the copy, and destroying either frees memory the other still references (a double-free risk). A deep copy duplicates the pointed-to resource itself, giving each object independent ownership. The compiler-generated copy constructor performs a shallow (memberwise) copy by default, which is exactly why raw-resource-owning classes need custom copy semantics (Q20).

**Q26. What is object slicing?**
Answer: When a derived object is copied (or passed/returned) by value into a base-typed object, only the base-class portion is copied — the derived-specific data and vtable are "sliced off." The result behaves as a plain base object, silently losing polymorphic behavior (see DE39).

**Q27. What state is a moved-from object guaranteed to be in?**
Answer: The standard only guarantees a moved-from standard-library object is in a "valid but unspecified state" — you may not assume anything about its *value*, but you may safely call any operation that doesn't require a specific value (destruction, assignment of a new value, or, for containers, calling `.clear()`/checking `.empty()` if the type documents that). Reading a moved-from `std::string`'s content, for example, is legal but its value is unspecified.

**Q28. What is lifetime extension, and when does it apply to temporaries?**
Answer: Binding a temporary to a `const T&` (or, since C++11, `T&&`) at the point of declaration extends the temporary's lifetime to match the reference's scope, instead of destroying it at the end of the full expression. This does *not* propagate through function calls — a function that returns a `const T&` bound internally to a temporary does not extend that temporary's lifetime for the caller (a classic dangling-reference trap).

**Q29. What's the difference between placement `new` and ordinary `new`?**
Answer: Ordinary `new` both allocates memory *and* constructs an object in it. Placement new (`new (ptr) T(args)`) only runs the constructor, targeting memory you already own (e.g., from a custom allocator or object pool) — no allocation happens. The object built with placement new must be destroyed explicitly by calling its destructor directly (`obj->~T();`), since there's no matching `delete` to do it.

**Q30. Why is calling a virtual function from a constructor dangerous?**
Answer: During base-class construction, the derived part of the object doesn't exist yet, so the object's dynamic type is still the base class — a "virtual" call from the base constructor resolves to the base class's override, not the derived override you probably expected, even if a derived instance is what's ultimately being built. The same applies in reverse during destructors.

## 1.3 Templates & Generic Programming (Q31-Q45)

**Q31. What is template instantiation, and when does it happen?**
Answer: A template is a blueprint; instantiation is the compiler generating actual code for a specific set of template arguments the first time that specialization is used. This happens at compile time, per translation unit that uses it — which is why identical instantiations across multiple `.cpp` files are typically deduplicated by the linker (COMDAT folding) rather than causing ODR errors.

**Q32. Function template vs. an ordinary overloaded function — what's the practical difference?**
Answer: A function template lets the compiler generate one implementation per distinct type used at a call site, from a single generic definition — no duplicated source. An overload set requires a hand-written definition per accepted type. Overload resolution considers both together, generally preferring a non-template exact match over a template instantiation when both are viable.

**Q33. What is SFINAE?**
Answer: "Substitution Failure Is Not An Error" — when the compiler substitutes template arguments into a candidate's signature during overload resolution and that substitution produces an ill-formed type/expression, that candidate is silently removed from the overload set rather than causing a hard compile error, as long as the failure occurs in the "immediate context." It's the classical (pre-Concepts) mechanism for conditionally enabling/disabling template overloads based on type traits.

**Q34. What is a variadic template? Show a simple fold example.**
Answer: A variadic template accepts an arbitrary number of template arguments via a parameter pack (`typename... Args`). C++17 fold expressions let you collapse a pack with an operator directly:
```cpp
template <typename... Args>
auto sum(Args... args) { return (args + ...); }   // unary right fold
```
`sum(1, 2, 3)` expands to `(1 + (2 + 3))`.

**Q35. Template specialization vs. overloading — how do they differ?**
Answer: Overloading picks among distinct function templates/functions based on argument types during overload resolution. Specialization (full or partial) provides an alternate *implementation* for the same template name when specific template arguments match, without introducing a new overload — the template's interface stays the same, only the generated code differs for that case (e.g., `std::vector<bool>`'s partial specialization).

**Q36. What is CRTP (Curiously Recurring Template Pattern)?**
Answer: A base class templated on its own derived class (`class Derived : public Base<Derived>`), letting the base call derived-class methods at compile time (via `static_cast<Derived*>(this)->method()`) instead of through a vtable — "static polymorphism." It gives interface-like reuse with zero virtual-dispatch overhead, at the cost of losing runtime polymorphism (you can't store a heterogeneous collection of `Base<X>*` and `Base<Y>*` behind one pointer type the way you can with virtual inheritance).

**Q37. `auto` type deduction vs. template argument deduction — same rules?**
Answer: Almost identical, with one notable difference: `auto x = {1, 2, 3};` deduces `std::initializer_list<int>`, while the equivalent template parameter deduction from a braced-init-list does not deduce at all (it's a non-deduced context) unless the parameter is specifically typed as `std::initializer_list<T>`. Otherwise both strip top-level references/const the same way unless the declared type itself is a reference (`auto&`, `T&`).

**Q38. `typename` vs. `class` in a template parameter list — any difference?**
Answer: None whatsoever in `template <typename T>` vs `template <class T>` — they're fully interchangeable there, purely stylistic. `typename` has a *second*, non-interchangeable meaning: disambiguating a dependent name as a type inside a template body (Q41), where `class` cannot be substituted.

**Q39. What is a non-type template parameter?**
Answer: A template parameter that's a compile-time *value* rather than a type — an integer, an enum, a pointer/reference with static storage duration, or (since C++20) certain literal class types. `std::array<int, 10>` uses `10` as a non-type parameter; the size becomes part of the type itself, enabling compile-time bounds and zero-overhead fixed storage.

**Q40. Explain `std::enable_if`.**
Answer: `std::enable_if<Condition, T>::type` is `T` if `Condition` is true and otherwise has no `::type` member at all — substituting it into a template's signature (return type or a defaulted template parameter) triggers SFINAE removal of that overload when the condition is false. It's the classic pre-Concepts idiom for "only participate in overload resolution if this trait holds," e.g. `enable_if_t<std::is_integral_v<T>>`.

**Q41. What is two-phase lookup, and why do dependent names sometimes need `typename`/`template`?**
Answer: Templates are checked in two phases: once at definition time (non-dependent names resolved immediately) and once at instantiation time (names depending on template parameters resolved per instantiation). Because the compiler can't know, before instantiation, whether a dependent name like `T::Value` is a type or a value/member, you must disambiguate explicitly with `typename T::Value` (type) or `obj.template method<Arg>()` (dependent member is itself a template) wherever the grammar would otherwise be ambiguous.

**Q42. What is a template template parameter?**
Answer: A template parameter that is itself a template, not a type or value — used when a generic component needs to be parameterized by "which container template to use," e.g. `template <template <typename, typename> class Container, typename T> class Wrapper { Container<T, std::allocator<T>> data_; };`. It's a niche but occasionally necessary tool for genuinely container-agnostic generic code.

**Q43. How do C++20 Concepts improve on raw SFINAE?**
Answer: Concepts let you name and check a constraint directly (`template <std::integral T> T add(T a, T b);` or `requires std::integral<T>`) instead of encoding it as a convoluted `enable_if`/trait expression buried in the signature. The immediate, readable payoff is error messages: a concept violation produces "constraint not satisfied: T must be integral," while the equivalent SFINAE failure typically produces a page of unrelated template-substitution noise.

**Q44. What is explicit template instantiation, and when is it useful?**
Answer: `template class MyTemplate<int>;` in a `.cpp` file forces the compiler to generate and emit that specific instantiation's code in that translation unit, rather than waiting for (and duplicating across) every translation unit that happens to use it. It's used to move template code out of headers for a small, known, closed set of instantiations — reducing build time and letting you hide the template's implementation from consumers (a form of the pimpl-adjacent compile-firewall pattern from Part 5).

**Q45. Why are templates usually defined entirely in headers?**
Answer: The compiler needs the full template definition available at the point of instantiation to generate code for whatever specific types are used — and it can't know in advance which types callers in other translation units will use. Splitting a template's declaration and definition across a header/`.cpp` pair (as with ordinary functions) only works if you also explicitly instantiate every needed specialization in that `.cpp` (Q44); otherwise, other translation units get link errors for undefined references.

## 1.4 STL & Containers (Q46-Q60)

**Q46. `vector` vs. `list` vs. `deque` — when do you reach for each?**
Answer: `vector`: default choice — contiguous storage, best cache locality, O(1) amortized push_back, O(n) insert/erase in the middle. `list`: doubly-linked, O(1) insert/erase anywhere given an iterator, but poor cache locality and higher per-element overhead — rarely the right default. `deque`: contiguous-ish chunks supporting O(1) push at *both* ends, without `vector`'s "everything invalidates and moves" behavior on front insertion — good for queues/sliding windows.

**Q47. What does `vector::reserve` do, and why does it matter for performance?**
Answer: It pre-allocates capacity for at least N elements without changing `size()`, so subsequent `push_back` calls up to that capacity don't trigger reallocation (and the accompanying move/copy of every existing element plus iterator invalidation). Reserving up front when the final size is roughly known avoids the geometric-growth reallocation sequence (typically doubling) that a naive loop of unreserved `push_back` calls pays for.

**Q48. How does `unordered_map` achieve O(1) average lookup, and what causes the worst case?**
Answer: It hashes the key to select a bucket, then does a short linear scan within that bucket for an exact match — average case is O(1) when keys spread evenly across buckets. Worst case degrades to O(n) if the hash function collides many keys into the same bucket (a poor hash, or adversarial input designed to collide), turning every lookup into a linear scan of one giant bucket (see Part 7 §7.13).

**Q49. `map` vs. `unordered_map` — what are the real trade-offs?**
Answer: `map` (typically a red-black tree) gives O(log n) operations but keeps keys in sorted order, supports ordered traversal and range queries (`lower_bound`/`upper_bound`), and has stable iterators under insertion. `unordered_map` gives average O(1) but no ordering guarantee, and iterators can be invalidated by rehashing on insert. Choose `map` when you need ordering or worst-case guarantees; `unordered_map` when you need raw lookup speed and don't care about order.

**Q50. What is iterator invalidation? Give a `vector` example.**
Answer: An operation on a container can render existing iterators/references/pointers into it invalid (undefined to dereference). Classic example: `push_back` beyond current capacity reallocates the entire backing array, invalidating *every* iterator, pointer, and reference into the vector, not just ones "at" the inserted position — a copy of an iterator taken before the call becomes a dangling access if used afterward.

**Q51. `std::array` vs. a raw C array vs. `std::vector` — differences?**
Answer: A raw C array decays to a pointer when passed around, losing its size information. `std::array<T, N>` is a fixed-size, stack-allocated (when a local) wrapper that retains its size as part of the type, supports `.size()`, iterators, and bounds-checked `.at()`, with zero overhead versus a raw array. `std::vector<T>` adds dynamic, heap-backed resizing — use `array` when the size is fixed and known at compile time, `vector` when it isn't.

**Q52. What are structured bindings good for when iterating a `map`?**
Answer: They let you destructure a `std::pair<const Key, Value>` directly in a range-for without manually naming `.first`/`.second`:
```cpp
for (const auto& [name, net] : netsByName) { /* use name, net directly */ }
```
This is purely a readability win (C++17) — no different semantics or performance from the equivalent `.first`/`.second` access.

**Q53. What does `emplace_back` do differently from `push_back`?**
Answer: `push_back` takes a fully-constructed object (or one to move/copy in). `emplace_back` forwards its arguments directly to the element type's constructor, constructing the new element **in place** inside the container's storage — avoiding a separate temporary-object construction plus a move/copy. For types with expensive or nontrivial constructors, this can meaningfully reduce work, though for simple types the difference is often negligible or even absent after optimization.

**Q54. `std::set` vs. `std::unordered_set` — same trade-off as `map`/`unordered_map`?**
Answer: Yes, identically: `set` is an ordered, O(log n) balanced-tree structure supporting sorted iteration and range queries; `unordered_set` is a hash table with average O(1) membership tests but no ordering and possible rehash-driven iterator invalidation.

**Q55. How do you safely erase elements from a `vector` while iterating it?**
Answer: Use the erase-remove idiom — `std::remove_if` partitions "keep" elements to the front and returns an iterator to the new logical end (it does not resize the container), then `vector::erase` actually shrinks the container to that new end:
```cpp
v.erase(std::remove_if(v.begin(), v.end(), pred), v.end());
```
Calling `erase` directly inside a manual loop, one element at a time without correctly reassigning the loop iterator to `erase`'s return value, is a classic invalidation bug (see DE9).

**Q56. What's the complexity of `deque` random access vs. insertion at the ends?**
Answer: Random access (`operator[]`) is O(1), same as `vector`, though with a small extra indirection since a `deque` is internally a sequence of fixed-size chunks rather than one contiguous block. Insertion/removal at either the front or back is O(1) amortized — the key advantage over `vector`, which is only O(1) amortized at the *back*.

**Q57. `stack`, `queue`, and `priority_queue` — what are they, structurally?**
Answer: All three are container *adapters* — thin interfaces restricting access patterns over an underlying container (`deque` by default for `stack`/`queue`, `vector` by default for `priority_queue`), not independent data structures themselves. `stack` exposes LIFO push/pop/top; `queue` exposes FIFO push/pop/front/back; `priority_queue` keeps the underlying container heap-ordered (via `std::push_heap`/`pop_heap` internally) so `top()` is always the largest (or, with a custom comparator, smallest) element.

**Q58. What is small string optimization (SSO)?**
Answer: Most `std::string` implementations store short strings (commonly up to 15-22 bytes, implementation-defined) directly inline inside the `string` object itself, avoiding a separate heap allocation entirely. Only once a string exceeds that inline capacity does it fall back to heap allocation, like a normal dynamic buffer. This is why short strings are cheap to copy/construct in practice despite `string`'s value semantics.

**Q59. What is `std::span` (C++20), and why use it?**
Answer: `std::span<T>` is a lightweight, non-owning view over a contiguous sequence (a pointer + a size), similar in spirit to `string_view` but generic over any element type. It lets a function accept "a contiguous range of T" — whether backed by a `std::vector`, a `std::array`, or a raw array — through one uniform parameter type, without forcing a copy or committing to a specific container type at the call site.

**Q60. `std::sort` vs. `std::stable_sort` — what's the actual difference?**
Answer: Both are typically O(n log n) average, but `stable_sort` additionally guarantees that elements comparing equal retain their original relative order — `sort` makes no such guarantee (it's typically introsort: quicksort + heapsort fallback + insertion sort for small ranges, none of which are stable). `stable_sort` needs O(n) extra space to guarantee both stability and O(n log n) worst case (merge-sort-based); without extra memory available it falls back toward O(n (log n)^2).

## 1.5 Smart Pointers & Memory (Q61-Q70)

**Q61. `unique_ptr` vs. `shared_ptr` vs. `weak_ptr` — summarize each.**
Answer: `unique_ptr` expresses sole ownership — exactly one owner, non-copyable, movable, zero overhead versus a raw pointer. `shared_ptr` expresses shared ownership via atomic reference counting — the object is destroyed when the last `shared_ptr` to it is destroyed. `weak_ptr` observes a `shared_ptr`-managed object *without* contributing to its reference count, letting you check whether it's still alive (`lock()`) without keeping it alive yourself — the standard fix for reference cycles (Q63).

**Q62. How does `shared_ptr`'s control block work, and what does it cost?**
Answer: Alongside the managed object, `shared_ptr` allocates (or, with `make_shared`, co-allocates) a control block holding the strong reference count, the weak reference count, and the deleter. Every copy increments the strong count atomically, every destruction decrements it atomically; the managed object is destroyed when the strong count hits zero, but the control block itself survives until the weak count also hits zero. The atomic increment/decrement is real, measurable overhead versus `unique_ptr` or a raw pointer, especially under contention — don't reach for `shared_ptr` by default when ownership is actually singular.

**Q63. What's `weak_ptr` for? Give a cycle example.**
Answer: Two objects each holding a `shared_ptr` to the other form a cycle — neither's strong count ever reaches zero, so neither is ever destroyed, a `shared_ptr`-flavored memory leak. Breaking the cycle by making one direction a `weak_ptr` (commonly a "child points back to parent" relationship) lets the parent's destruction proceed normally once external strong references drop, since the child no longer keeps the parent's count elevated.

**Q64. When should you use `make_unique`/`make_shared` instead of `new`?**
Answer: Essentially always, for two reasons: exception safety (a bare `new` in a function-call argument list can leak if a sibling argument's evaluation throws before the resulting pointer is captured by a smart pointer constructor — the "unspecified evaluation order" hazard) and, for `make_shared` specifically, a single combined heap allocation for the object and its control block instead of two separate allocations, which is both faster and more cache-friendly.

**Q65. What is a custom deleter, and when do you need one?**
Answer: Both `unique_ptr` and `shared_ptr` accept an optional deleter — a callable invoked instead of `delete` when the pointer's lifetime ends. Needed whenever the resource isn't freed with plain `delete`: a `FILE*` needs `fclose`, a platform handle needs `CloseHandle`, a pooled/arena object needs to be returned to its pool rather than freed to the heap.

**Q66. What is the `shared_ptr` aliasing constructor?**
Answer: `shared_ptr<U>(sp, ptr)` constructs a new `shared_ptr` that shares ownership (and reference count) with `sp`, but whose `get()`/`operator->` returns the unrelated pointer `ptr` — useful for returning a `shared_ptr` to a *member* of an object while keeping the whole object alive, e.g. handing out a `shared_ptr<Pad>` that internally keeps its owning `ComponentInstance` alive via the aliased control block.

**Q67. Memory leak vs. dangling pointer — what's the conceptual difference?**
Answer: A leak is memory that's still allocated but unreachable — every pointer to it is gone, so it can never be freed, but accessing it isn't the problem (you *can't* access it anymore). A dangling pointer is the opposite failure mode: the memory has already been freed, but a pointer/reference to it still exists and gets *used*, which is undefined behavior (use-after-free). Leaks waste memory; dangling pointers corrupt program state.

**Q68. Why is constructing two independent `shared_ptr`s from the same raw pointer a bug?**
Answer:
```cpp
Via* raw = new Via();
std::shared_ptr<Via> a(raw);
std::shared_ptr<Via> b(raw);   // bug: separate control block, separate refcount
```
Each `shared_ptr` constructed directly from a raw pointer gets its *own* control block with its own independent refcount starting at 1 — neither knows about the other. When `a` goes out of scope its count hits zero and it deletes `raw`; when `b` later goes out of scope, it deletes the same already-freed pointer again (double-free). Always construct one `shared_ptr` from the raw pointer and copy *that*, or better, use `make_shared` from the start.

**Q69. What does the `unique_ptr<T[]>` array specialization do differently?**
Answer: `unique_ptr<T[]>` calls `delete[]` instead of `delete` on destruction (matching an underlying `new T[n]` allocation) and provides `operator[]` for element access instead of `operator*`/`operator->`. Using the non-array `unique_ptr<T>` to own an array-allocated pointer is UB (mismatched `new[]`/`delete`, see DE32) — the array specialization exists specifically to get this right.

**Q70. Is `shared_ptr` thread-safe?**
Answer: Partially, and it's a common source of confusion: the *control block's* reference-count increments/decrements are atomic, so multiple threads can safely copy/destroy their own `shared_ptr` instances to the same object concurrently. But the *pointed-to object itself* gets no automatic synchronization — concurrent reads/writes to the managed object through those `shared_ptr`s still need their own mutex/atomic protection, and mutating the *same `shared_ptr` instance* concurrently (as opposed to separate copies) is also not safe without external synchronization.

## 1.6 Polymorphism & OOP (Q71-Q80)

**Q71. What is a vtable, and how does dynamic dispatch work mechanically?**
Answer: Each polymorphic class has a compiler-generated table of function pointers (the vtable), one entry per virtual function, pointing at the most-derived override. Every object of a polymorphic type carries a hidden pointer (the vptr) to its class's vtable, set by the constructor. A virtual call through a base pointer/reference indirects through the object's vptr to find the correct override at runtime — one extra pointer dereference and an indirect call versus a direct (non-virtual) call.

**Q72. What's the gotcha with default arguments on virtual functions?**
Answer: Default argument values are resolved statically, based on the *static* (declared) type of the expression at the call site — not the dynamic type — while the function body that actually runs is chosen dynamically via the vtable. So calling a virtual function with a default argument through a base pointer uses the *base* class's default, even if the dynamically-dispatched override is the derived class's, which may have declared a different default. Avoid giving virtual functions default arguments; it's a well-known trap.

**Q73. What is the diamond problem, and how does virtual inheritance address it?**
Answer: If `D` inherits from both `B1` and `B2`, and both `B1` and `B2` inherit from a common `A`, a plain (non-virtual) inheritance chain gives `D` two separate `A` subobjects — ambiguous member access and duplicated state. Declaring `B1`/`B2` as `virtual` bases of `A` (`class B1 : virtual public A`) collapses them back into a single shared `A` subobject in `D`, resolving the ambiguity at the cost of extra indirection and more complex construction-order rules (the most-derived class becomes responsible for initializing the virtual base directly).

**Q74. What is a pure virtual function, and what does it make the class?**
Answer: `virtual void foo() = 0;` declares a pure virtual function — one with no implementation required in that class (though it *may* still have one, callable via explicit qualification). Any class with at least one pure virtual function is abstract: it cannot be instantiated directly, only used as a base for a class that overrides every pure virtual function.

**Q75. What do `override` and `final` do?**
Answer: `override` on a derived method tells the compiler "this is meant to override a base virtual function" — the compiler then verifies a matching virtual function actually exists in a base class, catching silent bugs like a mismatched signature that would otherwise just declare an unrelated new overload instead of overriding. `final` on a virtual function forbids any further override in classes derived from this one; on a class itself, it forbids further derivation entirely.

**Q76. Why is "prefer composition over inheritance" common advice?**
Answer: Inheritance creates a tight, often brittle coupling — a derived class depends on its base's implementation details, not just its interface, and changes to the base can silently break derived classes ("fragile base class" problem). Composition (a class *holding* another object, exposing only the interface it chooses) is more flexible, easier to change independently, and avoids accidentally inheriting behavior you didn't want. Inheritance is the right tool specifically for genuine is-a relationships needing polymorphic substitutability — not as a default code-reuse mechanism.

**Q77. What is a covariant return type?**
Answer: An overriding virtual function is allowed to return a more-derived pointer/reference type than the base declaration, as long as it's a pointer/reference to a type derived from the base's return type — e.g., `Base* Base::clone()` overridden as `Derived* Derived::clone()`. Callers through a `Base*` still see `Base*`, but callers who know they have a `Derived&` get the more specific type without an explicit cast.

**Q78. Static polymorphism (templates/CRTP) vs. dynamic polymorphism (virtual functions) — trade-offs?**
Answer: Dynamic polymorphism resolves which function runs at *runtime* via the vtable, enabling heterogeneous collections (`std::vector<Base*>`) and behavior selectable at runtime, at the cost of an indirect call and a vtable-pointer per object. Static polymorphism resolves everything at *compile time* (templates, CRTP), giving the optimizer full visibility to inline — typically faster — but every concrete type combination is a separate compiled instantiation, and you lose the ability to store genuinely mixed types behind one interface pointer.

**Q79. What happens if you call a virtual function inside a destructor?**
Answer: Symmetric to Q30's constructor case: once a class's own destructor body begins running, that object's dynamic type is "downgraded" back to that class (any more-derived parts have already been destroyed) — a "virtual" call inside `~Base()` calls `Base`'s own override, never a derived class's, even if the object was originally constructed as a derived type.

**Q80. What is the Non-Virtual Interface (NVI) idiom, and why use it?**
Answer: Make the public interface non-virtual (ordinary public methods), and have those public methods call `private` or `protected` virtual methods internally to do the actual customizable work: `void run() { doRun(); } private: virtual void doRun() = 0;`. This lets the base class enforce invariants (logging, locking, pre/post-condition checks) around every call uniformly, since derived classes can only customize the virtual "hook," not bypass the wrapping logic in the public entry point.

## 1.7 Concurrency (Q81-Q90)

**Q81. What's the difference between joining and detaching a `std::thread`?**
Answer: `join()` blocks the calling thread until the target thread finishes, after which the `std::thread` object no longer represents a running thread. `detach()` severs the `std::thread` object from the underlying OS thread, letting it run independently in the background with no further way to wait on or communicate its completion via that object. A `std::thread` that's still joinable (neither joined nor detached) when its destructor runs calls `std::terminate()` — every code path must join or detach it.

**Q82. Give an example of a race condition and its fix with a mutex.**
Answer:
```cpp
int counter = 0;
void increment() { ++counter; }   // read-modify-write: NOT atomic
```
Two threads calling `increment()` concurrently can interleave their read/modify/write steps, losing an increment — a data race, which is undefined behavior in C++, not just "a wrong answer." Fix: guard the shared state with a mutex (`std::lock_guard<std::mutex> lock(m); ++counter;`) or replace `counter` with `std::atomic<int>`.

**Q83. What is a deadlock, and give a two-mutex example?**
Answer: A deadlock is a cycle of threads each waiting on a resource held by another thread in the cycle, so none can ever proceed. Classic example: thread A locks `mutexX` then tries to lock `mutexY`; thread B locks `mutexY` then tries to lock `mutexX` — if both threads get their first lock before either attempts the second, neither can ever get it, permanently. The standard fix is a consistent global lock-acquisition order across all call sites, or `std::lock`/`std::scoped_lock` (Q84).

**Q84. How do `std::lock`/`std::scoped_lock` avoid the deadlock in Q83?**
Answer: `std::scoped_lock lock(mutexX, mutexY);` (or the older `std::lock(mutexX, mutexY)` paired with `std::adopt_lock`) locks multiple mutexes together using a deadlock-avoidance algorithm internally, guaranteeing that regardless of which order different threads pass the *same set* of mutexes in, the combined acquisition never deadlocks — it's not "lock in a fixed order," it's "acquire both-or-neither atomically with respect to other such combined acquisitions."

**Q85. `std::atomic` vs. `std::mutex` — when do you reach for which?**
Answer: `std::atomic<T>` is appropriate for simple, single-variable updates (a counter, a flag, a pointer swap) where lock-free hardware instructions can do the whole read-modify-write in one indivisible step, typically with lower overhead than a mutex under light contention. `std::mutex` is necessary once you need to protect an *invariant spanning multiple pieces of state* (updating two related fields together) — no combination of individually-atomic operations can make a multi-field update atomic as a whole.

**Q86. Briefly explain `memory_order_relaxed`, `acquire`/`release`, and `seq_cst`.**
Answer: `relaxed` guarantees only the atomicity of the individual operation itself, with no ordering guarantees relative to other memory operations — usable for things like independent counters where you don't need synchronization, only atomicity. `acquire`/`release` form a pairing: a `release` store makes all of that thread's prior writes visible to any thread that later does an `acquire` load of the same variable — the standard building block for hand-rolled lock-free publishing. `seq_cst` (the default) additionally guarantees a single global total order of all seq_cst operations across all threads — the strongest, easiest to reason about, and most expensive ordering.

**Q87. Why must `condition_variable::wait` always be called in a loop checking a predicate?**
Answer: Because of spurious wakeups (the OS is permitted to wake a waiting thread without any corresponding `notify`) and, separately, because multiple threads can race to consume the same notification, `wait` must re-check the actual condition after waking, not assume the wakeup means the condition is now true:
```cpp
std::unique_lock<std::mutex> lock(m);
cv.wait(lock, [] { return dataReady; });   // re-checks predicate on every wakeup
```
The predicate-overload form of `wait` does this loop for you automatically.

**Q88. What is false sharing?**
Answer: Two logically-independent variables that happen to sit on the same CPU cache line get invalidated and re-fetched across cores every time *either* is written, even though the threads writing them never touch each other's data — a pure hardware-cache side effect, not a correctness bug, but a severe, often surprising performance cliff. Fixed by padding/aligning hot per-thread data to separate cache lines (commonly 64 bytes) so unrelated variables written by different threads never share a line.

**Q89. What do `std::async` and `std::future` give you?**
Answer: `std::async(func, args...)` runs `func` (potentially on a separate thread, depending on launch policy) and immediately returns a `std::future<ReturnType>` — a handle you can later call `.get()` on to block until the result is ready and retrieve it (or rethrow an exception the task threw). It's a higher-level alternative to manually managing a `std::thread` plus your own synchronization for a single "compute this and give me the result later" task.

**Q90. Is Meyer's singleton (a function-local `static`) thread-safe? Why?**
Answer: Yes, since C++11 the standard guarantees that initialization of a function-local `static` variable is thread-safe — if multiple threads reach the declaration concurrently for the first time, exactly one performs the initialization while the others block until it completes, with no extra locking code required from you:
```cpp
Logger& Logger::instance() {
    static Logger inst;   // thread-safe init, guaranteed by the standard since C++11
    return inst;
}
```
Pre-C++11 compilers/standards gave no such guarantee, which is why older "double-checked locking" singleton patterns exist in legacy code.

## 1.8 Modern C++17/20 (Q91-Q100)

**Q91. What are structured bindings, and what can they destructure?**
Answer: `auto [a, b] = pair;` (or `tie`-like destructuring for tuples, `std::pair`, aggregates/plain structs, and arrays) binds names directly to each element/member in one declaration, avoiding manual `.first`/`.second`/`std::get<N>` access. Under the hood it introduces a hidden unnamed variable and the bound names are references/aliases into it.

**Q92. What does `if constexpr` do, and how does it differ from a runtime `if`?**
Answer: `if constexpr (condition)` (condition must be a compile-time constant) discards the untaken branch *entirely* during compilation for that instantiation — it doesn't just skip executing it, it doesn't even need to compile successfully for types where it would be ill-formed. This is what makes writing a single template function that behaves differently, including calling type-specific-only operations, per type practical without SFINAE gymnastics:
```cpp
template <typename T>
void process(T v) {
    if constexpr (std::is_pointer_v<T>) { /* pointer-only code, never compiled for non-pointers */ }
    else { /* value code */ }
}
```

**Q93. `constexpr` function vs. `consteval` function — what's the difference?**
Answer: A `constexpr` function *can* be evaluated at compile time when all its inputs are compile-time constants, but it's also allowed to run at ordinary runtime with runtime arguments — the compiler chooses. A `consteval` function (C++20) *must* be evaluated at compile time for every call — calling it with a non-compile-time-constant argument is a hard compile error, useful when you want to guarantee something (e.g., a hashed string literal) can never sneak through as a runtime computation.

**Q94. Show a simple C++20 concept and how it constrains a template.**
Answer:
```cpp
template <typename T>
concept Numeric = std::is_arithmetic_v<T>;

template <Numeric T>
T clampPositive(T v) { return v < T{0} ? T{0} : v; }
```
`clampPositive` now only accepts arithmetic types; calling it with, say, a `std::string` fails overload resolution with a clear "constraints not satisfied" diagnostic instead of a deep, generic template-substitution error.

**Q95. What do C++20 ranges give you over classic iterator-pair algorithms?**
Answer: Ranges let algorithms take a whole range object directly (`std::ranges::sort(v)`) instead of an iterator pair (`std::sort(v.begin(), v.end())`), and support lazy, composable pipelines via range adaptors (`v | std::views::filter(pred) | std::views::transform(fn)`) that don't allocate intermediate containers — each adaptor is evaluated on demand as the final range is consumed, closer to a functional-style data pipeline than eagerly-materialized STL algorithm chains.

**Q96. What is `std::optional`, and what problem does it solve?**
Answer: `std::optional<T>` represents "a `T`, or nothing" without resorting to a sentinel value (`-1`, `nullptr` for a non-pointer type) or a separate out-parameter bool. It makes "this function might not have an answer" part of the *type system* — callers must explicitly check `has_value()`/`operator bool` (or use `.value_or(default)`) before accessing the contained value, which the compiler can help enforce far better than a documented-but-unchecked sentinel convention.

**Q97. What are `std::variant` and `std::visit` for?**
Answer: `std::variant<A, B, C>` is a type-safe tagged union — it holds exactly one of its listed alternative types at a time, and unlike a C `union`, it knows which one and destroys/constructs correctly on assignment. `std::visit(visitor, variant)` dispatches to the correct overload/lambda for whichever alternative is currently active, giving you compile-time-checked exhaustive handling (a visitor missing a case for one alternative type is a compile error, not a silent runtime gap) instead of manual tag-checking and casting.

**Q98. What's the dangling-reference pitfall with `std::string_view`?**
Answer: `string_view` is a non-owning view (pointer + length) into someone else's character data — it does not extend or guarantee the lifetime of what it points at. Returning a `string_view` into a local `std::string`, or constructing one from a temporary (`std::string_view sv = someFunctionReturningString();`), leaves it dangling the instant the underlying string is destroyed — a very easy trap since the code compiles cleanly and *looks* like it should just work.

**Q99. What does the C++20 three-way comparison operator (`<=>`, the "spaceship operator") give you?**
Answer: Defaulting `auto operator<=>(const T&) const = default;` on a class asks the compiler to generate a memberwise three-way comparison (and, together with `operator==`, all six relational operators `<, <=, >, >=, ==, !=`) automatically, in declaration order — replacing what used to require hand-writing up to six separate comparison operators (or five plus `==`) with one line.

**Q100. Give a one-paragraph mental model for C++20 coroutines (`co_await`/`co_yield`/`co_return`).**
Answer: A coroutine is a function whose execution state (local variables, current suspension point) can be paused and later resumed instead of running to completion in one go — the compiler transforms it into a heap-allocated state machine behind the scenes. `co_yield` suspends and produces one value at a time (a lazily-generated sequence, e.g. iterating net objects one at a time without materializing them all up front); `co_await` suspends until some asynchronous operation (an I/O completion, a future) is ready, letting you write what reads like sequential blocking code that's actually non-blocking underneath; `co_return` completes the coroutine. The standard library provides the low-level machinery (promise types, awaitables) but, notably, no ready-made generator/task types — those typically come from a support library layered on top.

---

# Section 2: 50 Debugging Exercises

## 2.1 Use-After-Free & Dangling References (DE1-DE8)

**DE1.** Symptom: intermittent crash, worse under load.
```cpp
Via* via = board.createVia();
board.deleteVia(via);
via->diameter = 20;   // via was already deleted
```
What's wrong / Fix: classic use-after-free — `via` still points at freed memory after `deleteVia`. Null it out immediately after deletion, or better, don't keep a raw pointer across the delete call at all; wrap ownership in a smart pointer/handle that can't be used post-deletion, and run under ASan to catch the next one automatically.

**DE2.** Symptom: garbage values read from a "successfully returned" reference.
```cpp
const Trace& Board::findByName(const std::string& name) {
    Trace t = lookupCopy(name);
    return t;   // t is destroyed when the function returns
}
```
What's wrong / Fix: returns a reference to a local that's destroyed on function exit. Return by value (`Trace`) and rely on move/copy elision, or return a reference/pointer into storage the caller already owns (e.g., `const Trace&` into a container the `Board` itself owns, not a fresh local).

**DE3.** Symptom: pointer to a vector element becomes garbage after an unrelated insert elsewhere.
```cpp
Pad* p = &pads[3];
pads.push_back(newPad);   // may reallocate the whole backing array
p->x = 10;                // p may now be dangling
```
What's wrong / Fix: `push_back` can trigger reallocation, invalidating every pointer/iterator/reference into the vector, not just ones "near" the insertion. If you need a stable address across insertions, use `std::deque` (stable references except at the point of insertion/removal) or store indices instead of raw pointers and re-look-up when needed.

**DE4.** Symptom: crash inside an unrelated dialog after closing a different one.
```cpp
class ViaEditDialog {
    ViaEditDialog(Document* doc) { doc->addChangeListener(this); }
    ~ViaEditDialog() { /* forgot: doc->removeChangeListener(this); */ }
};
```
What's wrong / Fix: the document keeps calling back into a destroyed dialog object (use-after-free through the listener callback). Unregister every listener in the destructor, or use a `weak_ptr`-based subscription so the document can detect the dialog is gone instead of calling into freed memory.

**DE5.** Symptom: garbage output, works "by accident" in debug builds.
```cpp
int* makeCoords() {
    int coords[2] = {10, 20};
    return coords;   // pointer to a stack array that's about to be destroyed
}
```
What's wrong / Fix: returns a pointer to a local array that ceases to exist the moment the function returns. Return a `std::array<int,2>` or `std::vector<int>` by value, or take an output parameter the caller owns.

**DE6.** Symptom: crash on the first access after a scope exits.
```cpp
std::vector<Trace>::iterator it;
{
    std::vector<Trace> localTraces = loadTraces();
    it = localTraces.begin();
}   // localTraces destroyed here
*it;   // dangling iterator
```
What's wrong / Fix: the iterator outlives the container it points into. Keep the container alive at least as long as any iterator derived from it — don't let it fall out of scope while iterators to it are still in use elsewhere.

**DE7.** Symptom: intermittent wrong behavior only after certain refactors.
```cpp
std::unique_ptr<Board> board = loadBoard();
process(std::move(board));
board->netCount();   // board is moved-from; unspecified/likely-null state
```
What's wrong / Fix: `unique_ptr` after being moved-from is (for the unique_ptr itself) guaranteed empty/null — dereferencing it is UB. Never use a `unique_ptr` after `std::move`-ing it into something else; if you still need the pointer, keep a raw observing pointer/reference before the move, not the smart pointer itself.

**DE8.** Symptom: crash on a background timer firing after the owning window closed.
```cpp
void Panel::startAutoSave() {
    int interval = 30;
    timer_.setCallback([&interval]() { doSave(interval); });  // captures by reference
}
```
What's wrong / Fix: the lambda captures `interval` (and implicitly, in real code, likely `this`) by reference, but `interval` is a local that's destroyed once `startAutoSave` returns — the timer callback fires later against a dangling reference. Capture by value for anything whose lifetime doesn't clearly outlive the callback, and if `this` must be captured, ensure the panel's lifetime is guaranteed to outlive every possible callback invocation (or capture a `weak_ptr` and check it inside the callback).

## 2.2 Iterator Invalidation (DE9-DE14)

**DE9.** Symptom: crash or skipped elements when removing DRC-violating shapes.
```cpp
for (auto it = shapes.begin(); it != shapes.end(); ++it) {
    if (it->isViolation()) shapes.erase(it);   // it is now invalid; ++it next iteration is UB
}
```
What's wrong / Fix: `vector::erase` invalidates the erased iterator and everything after it; incrementing it next loop iteration is undefined. Reassign the iterator from `erase`'s return value: `it = shapes.erase(it);` and skip the `++it` on that branch (or use `std::remove_if` + `erase`, DE13's cousin, which is cleaner overall).

**DE10.** Symptom: a "current trace" pointer captured before a loop goes stale mid-loop.
```cpp
Trace* firstTrace = &traces[0];
for (auto& t : newTraces) traces.push_back(t);   // may reallocate
firstTrace->width = 0.2;   // dangling if reallocation happened
```
What's wrong / Fix: same root cause as DE3 — any pointer/reference taken into a vector before a `push_back` loop can dangle after reallocation. Re-fetch the pointer (`&traces[0]`) after the loop completes, or store an index instead of a pointer.

**DE11.** Symptom: pre-C++11-style code crashes when ported without adjustment.
```cpp
for (auto it = netMap.begin(); it != netMap.end(); ++it) {
    if (shouldRemove(it->second)) netMap.erase(it++);  // looks right but check operator order
}
```
What's wrong / Fix: this specific idiom (`erase(it++)`) is actually *correct* for associative containers — the postfix `++` evaluates and copies `it` for use in the argument *before* the original `it` is invalidated by `erase`. The real bug this pattern guards against is writing `netMap.erase(it); ++it;` instead — erasing first, then incrementing the now-invalidated iterator, which is UB. Preferred modern form: `it = netMap.erase(it);` inside the loop condition, avoiding the pre/post-increment subtlety entirely.

**DE12.** Symptom: undefined/crashing behavior modifying a container mid-range-for.
```cpp
for (auto& via : vias) {
    if (via.isOrphaned()) vias.push_back(replacementVia());  // modifies vias while iterating it
}
```
What's wrong / Fix: mutating a container (especially in a way that can reallocate) while a range-based for loop holds live iterators into it is undefined behavior — the range-for's hidden `begin()`/`end()` iterators can be invalidated mid-loop. Collect the needed changes into a separate list during iteration, then apply them after the loop finishes.

**DE13.** Symptom: crash specifically on large designs, never on small test boards.
```cpp
for (auto it = padIndex.begin(); it != padIndex.end(); ++it) {
    padIndex["derived_" + it->first] = compute(it->second);   // insert while iterating
}
```
What's wrong / Fix: inserting into an `unordered_map` can trigger a rehash, which invalidates all iterators (though, notably, not references/pointers to the elements themselves for `unordered_map` specifically — only iterators). Small test boards happen to stay under the rehash threshold; large ones don't. Collect new entries in a separate container during iteration and merge them in afterward.

**DE14.** Symptom: "removed" shapes still show up in a later pass.
```cpp
std::remove_if(shapes.begin(), shapes.end(), isStale);
// missing: shapes.erase(...) — remove_if alone does not shrink the container
```
What's wrong / Fix: `remove_if` only *rearranges* elements (moving "keep" elements to the front) and returns a new logical end — it never actually shrinks the container, so the "removed" elements are still physically present past the returned iterator. You must always pair it with `.erase()`: `shapes.erase(std::remove_if(shapes.begin(), shapes.end(), isStale), shapes.end());`.

## 2.3 Off-by-One & Bounds (DE15-DE19)

**DE15.** Symptom: crash or garbage read on the last iteration.
```cpp
for (size_t i = 0; i <= pads.size(); ++i) { use(pads[i]); }   // i == size() is out of bounds
```
What's wrong / Fix: `<=` allows `i` to reach `pads.size()`, one past the last valid index (`0` to `size()-1`). Use `<`, or better, a range-based for loop that removes the possibility of this class of bug entirely.

**DE16.** Symptom: truncated or garbage-appended net name.
```cpp
std::string suffix = netName.substr(prefix.size(), netName.size());  // length arg wrong
```
What's wrong / Fix: `substr(pos, count)`'s second argument is a *count* of characters, not an end position — passing `netName.size()` as the count (instead of `netName.size() - prefix.size()`) happens to work here only because `substr` clamps an over-long count to "rest of string," but it's fragile/confusing. Prefer `substr(prefix.size())` (omit count entirely to mean "to the end") for clarity and correctness.

**DE17.** Symptom: heap corruption several allocations later.
```cpp
char name[8];
strcpy(name, "DDR4_CLK");   // 8 chars + null terminator = 9 bytes into an 8-byte buffer
```
What's wrong / Fix: classic off-by-one buffer overrun — the buffer needs room for the null terminator too, and this string doesn't fit at all regardless. Size the buffer to the actual maximum plus one, or (much better) don't use fixed C buffers for this at all — use `std::string`.

**DE18.** Symptom: massive out-of-bounds read, crash far from the actual bug.
```cpp
for (size_t i = pads.size() - 1; i >= 0; --i) { use(pads[i]); }  // i is size_t: never < 0
```
What's wrong / Fix: `size_t` is unsigned, so `i >= 0` is always true — when `i` reaches 0 and decrements again, it wraps around to a huge positive value instead of going negative, turning this into a near-infinite out-of-bounds loop. Iterate with a signed index, or restructure as `for (size_t i = pads.size(); i-- > 0;)`, which correctly terminates.

**DE19.** Symptom: binary search occasionally misses an element that's actually present.
```cpp
int binarySearch(const std::vector<int>& v, int target) {
    int lo = 0, hi = v.size();          // hi should be v.size() - 1, or loop condition must match
    while (lo < hi) {
        int mid = (lo + hi) / 2;
        if (v[mid] == target) return mid;
        else if (v[mid] < target) lo = mid + 1;
        else hi = mid;                  // fine *if* hi is exclusive throughout — easy to get inconsistent
    }
    return -1;
}
```
What's wrong / Fix: the specific bug pattern to watch for is mixing an inclusive (`hi = v.size() - 1`) and exclusive (`hi = v.size()`) convention for the upper bound inconsistently between the initialization and the loop body's narrowing steps — one branch treats `hi` as "last valid index" and another treats it as "one past the end." Pick one convention and use it consistently (or just use `std::binary_search`/`std::lower_bound` from `<algorithm>`, which get this right for you).

## 2.4 Concurrency Bugs (DE20-DE26)

**DE20.** Symptom: DRC violation counter is sometimes lower than the actual number of violations logged.
```cpp
int violationCount = 0;
// called concurrently from multiple worker threads
void reportViolation() { ++violationCount; }
```
What's wrong / Fix: `++violationCount` is a read-modify-write with no synchronization — a textbook data race, and lost updates under concurrent access. Fix: `std::atomic<int> violationCount{0};` (sufficient here since it's a single independent counter), or a mutex if it needs to be updated alongside other related state.

**DE21.** Symptom: the app hangs, 0% CPU, two worker threads never return.
```cpp
// Thread 1
std::lock_guard<std::mutex> lockA(mutexA);
std::lock_guard<std::mutex> lockB(mutexB);
// Thread 2
std::lock_guard<std::mutex> lockB(mutexB);
std::lock_guard<std::mutex> lockA(mutexA);
```
What's wrong / Fix: classic lock-order-inversion deadlock (Q83) — each thread holds one lock while waiting on the other. Fix: always acquire both locks with `std::scoped_lock lock(mutexA, mutexB);` in both threads, which uses a deadlock-avoidance algorithm regardless of argument order, instead of nesting two separate `lock_guard`s.

**DE22.** Symptom: torn/inconsistent reads of a shared board summary struct.
```cpp
struct Summary { int netCount; int viaCount; };
Summary g_summary;   // writer thread updates both fields; reader thread reads both, unguarded
```
What's wrong / Fix: even if each individual field write were atomic, reading two related fields without synchronization can observe a torn state (one field updated, the other not yet) — a multi-field invariant needs a mutex, not per-field atomics. Guard both the writer and reader with the same mutex, or publish a whole new `Summary` value atomically via a `shared_ptr<const Summary>` swap.

**DE23.** Symptom: hang on the very first DRC run, every time.
```cpp
std::mutex m;
void outer() { std::lock_guard<std::mutex> l(m); inner(); }
void inner() { std::lock_guard<std::mutex> l(m); /* ... */ }  // same non-recursive mutex, already held
```
What's wrong / Fix: locking a plain `std::mutex` a second time on the same thread that already holds it is undefined behavior (typically an immediate self-deadlock). Either restructure so `inner()` doesn't re-lock (extract the locked and unlocked logic into separate functions), or, if genuinely unavoidable, use `std::recursive_mutex` — though a redesign that avoids needing recursive locking at all is usually the better fix.

**DE24.** Symptom: a worker thread waits forever even though the work was already signaled ready.
```cpp
// Producer
dataReady = true;
cv.notify_one();
// Consumer (runs first, before producer, in this ordering)
std::unique_lock<std::mutex> lock(m);
cv.wait(lock);   // no predicate — misses a notification that already happened
```
What's wrong / Fix: if the producer's `notify_one()` happens before the consumer even starts waiting, that notification is lost — `wait` without a predicate has no way to know the condition became true earlier. Always use the predicate overload (`cv.wait(lock, [] { return dataReady; });`), which checks the actual condition state first before blocking, closing the race window.

**DE25.** Symptom: a background-thread "cancel" flag is sometimes not seen by the worker loop.
```cpp
bool cancelled = false;   // written by UI thread, read by worker thread, no synchronization
void worker() { while (!cancelled) { doWork(); } }
```
What's wrong / Fix: an unsynchronized `bool` shared across threads is a data race — technically UB, and in practice the compiler may cache the read in a register and never observe the other thread's write at all, hanging forever. Use `std::atomic<bool>` instead; even `memory_order_relaxed` is sufficient here since it's a single independent flag with no other state to order against.

**DE26.** Symptom: a "correct" multi-threaded net-highlight pass runs *slower* with more threads, not faster.
```cpp
struct alignas(1) Counters { int perThread[8]; };  // adjacent counters share cache lines
Counters c;
// thread i increments c.perThread[i] in a tight loop, no logical sharing at all
```
What's wrong / Fix: this isn't a correctness bug — it's false sharing (Q88): the `int` counters for different threads sit on the same 64-byte cache line, so every thread's write invalidates the line for every other thread, causing constant cross-core cache traffic despite no logical data dependency between them. Fix: pad each thread's counter to its own cache line, e.g. `struct alignas(64) PaddedCounter { int value; };` and use an array of those instead of a tightly packed array of plain `int`.

## 2.5 Memory Leaks & Double-Free (DE27-DE32)

**DE27.** Symptom: memory grows specifically on the error path, never on success.
```cpp
void loadFootprint(const std::string& path) {
    Footprint* fp = new Footprint();
    fp->load(path);
    if (!fp->isValid()) throw std::runtime_error("bad footprint");  // fp leaks here
    registry.add(fp);
}
```
What's wrong / Fix: the exception path skips the code that would have handed `fp` off to the registry (or freed it), leaking it every time loading fails. Wrap `fp` in a `std::unique_ptr<Footprint>` immediately after allocation, and only `.release()` it into the registry on the success path — the exception path then cleans up automatically via RAII.

**DE28.** Symptom: heap corruption, `_CrtIsValidHeapPointer` assertion or ASan double-free report.
```cpp
void cleanup(Via* via) { delete via; }
void Board::removeVia(Via* via) {
    cleanup(via);
    delete via;   // deleted again
}
```
What's wrong / Fix: `via` is deleted twice — once inside `cleanup`, once again in `removeVia`. Delete exactly once, in exactly one clearly-designated owner; better yet, make ownership unambiguous by passing/holding a `std::unique_ptr<Via>` so a second `delete` isn't even syntactically possible.

**DE29.** Symptom: slow memory growth proportional to how many times a dialog is reopened.
```cpp
void MainWindow::openViaDialog() {
    currentDialog_ = new ViaDialog();   // overwrites previous pointer without deleting it
    currentDialog_->show();
}
```
What's wrong / Fix: each call overwrites `currentDialog_` with a new allocation without freeing whatever it previously pointed to — every reopen leaks the prior dialog. Delete the old one first (or, better, store it in a `std::unique_ptr<ViaDialog>` and just assign a new one — the old one is freed automatically by the assignment).

**DE30.** Symptom: two related objects never get destroyed even after all external references are dropped.
```cpp
struct Net;
struct Trace { std::shared_ptr<Net> ownerNet; };
struct Net   { std::vector<std::shared_ptr<Trace>> traces; };  // Net -> Trace -> Net cycle
```
What's wrong / Fix: `Net` holds `shared_ptr`s to its `Trace`s, and each `Trace` holds a `shared_ptr` back to its owning `Net` — a reference cycle, so neither's strong count ever reaches zero even once nothing outside the cycle references them. Break the cycle by making one direction (typically the "child points back to parent," here `Trace::ownerNet`) a `std::weak_ptr` instead.

**DE31.** Symptom: intermittent leak that only shows up on a specific validation-failure input.
```cpp
Board* load(const std::string& path) {
    Board* b = new Board();
    if (!parseHeader(path, b)) return nullptr;   // b leaks on this early return
    parseBody(path, b);
    return b;
}
```
What's wrong / Fix: the early-return-on-failure path abandons `b` without freeing it. Use RAII (`std::unique_ptr<Board>`, `.release()` only on the success path) so every return path — including ones added later by someone who doesn't remember this rule — cleans up correctly by default.

**DE32.** Symptom: heap corruption specifically for array-allocated members.
```cpp
double* widths = new double[layerCount];
// ...
delete widths;   // should be delete[]
```
What's wrong / Fix: mismatching `new[]`/`delete` (or `new`/`delete[]`) is undefined behavior — the allocator's array bookkeeping (element count, etc.) isn't read/freed the way it was written. Always pair `new[]` with `delete[]`; better still, replace the raw array with `std::vector<double>` or `std::unique_ptr<double[]>` so the correct deallocation is automatic and can't be mismatched.

## 2.6 Integer & Floating-Point Bugs (DE33-DE38)

**DE33.** Symptom: a coordinate accumulation loop produces nonsensical negative results on very large boards.
```cpp
int totalLengthUm = 0;   // micrometers; can overflow on a board with enough long traces
for (auto& t : traces) totalLengthUm += t.lengthUm();
```
What's wrong / Fix: signed integer overflow is undefined behavior in C++ (not wraparound-guaranteed, unlike unsigned) — on a sufficiently large/dense board this silently produces garbage (or, under UB-exploiting optimization, something even stranger). Use a wide-enough type (`int64_t`, or better, a floating-point/fixed-point accumulator matching what the rest of the geometry pipeline uses) and consider `-fsanitize=undefined` in CI to catch this class of bug automatically.

**DE34.** Symptom: a "remaining pads" count wraps to a huge number instead of going negative.
```cpp
size_t remaining = totalPads - placedPads;   // both size_t; if placedPads > totalPads, wraps around
```
What's wrong / Fix: unsigned subtraction that would mathematically go negative instead wraps around to a huge positive value (well-defined per the standard for unsigned types, but almost never what you actually want here). Guard against the underflow explicitly (`placedPads <= totalPads ? totalPads - placedPads : 0`), or use a signed type if negative intermediate values are logically meaningful.

**DE35.** Symptom: a length-matching check fails intermittently for traces that are visually identical length.
```cpp
if (traceA.length() == traceB.length()) { /* considered "matched" */ }
```
What's wrong / Fix: comparing floating-point values for exact equality is fragile — two logically-equal lengths computed via slightly different paths (different vertex order, different accumulated rounding) can differ in the last bit or two. Compare against a tolerance instead: `std::abs(traceA.length() - traceB.length()) < epsilon`, with `epsilon` chosen relative to the actual working units (see Part 6's floating-point pitfall callouts).

**DE36.** Symptom: a percentage-complete progress bar is always stuck at 0% until the very end.
```cpp
int percent = completedSteps / totalSteps * 100;   // integer division truncates before the *100
```
What's wrong / Fix: `completedSteps / totalSteps` performs integer division and truncates to 0 whenever `completedSteps < totalSteps` (the overwhelmingly common case), *before* the multiply by 100 has a chance to matter. Reorder to multiply first (`completedSteps * 100 / totalSteps`, watching for overflow on the intermediate product) or cast to floating point before dividing.

**DE37.** Symptom: compiler warning ignored, comparison "always true" in a bounds check.
```cpp
int index = getUserIndex();       // may be negative
size_t count = pads.size();
if (index < count) { use(pads[index]); }   // int compared against size_t
```
What's wrong / Fix: comparing a signed `int` against an unsigned `size_t` implicitly converts the `int` to unsigned first — a negative `index` becomes a huge positive number, so the "safety check" `index < count` can pass for a negative index that's actually wildly out of bounds. Validate `index >= 0` explicitly before the comparison, or keep both operands the same signedness throughout (e.g., use `ptrdiff_t`/`int64_t` consistently for indices that can be negative).

**DE38.** Symptom: a via diameter silently rounds down when loaded from a newer file format.
```cpp
double diameterMm = 0.254;   // read from a high-precision field
float storedDiameter = diameterMm;   // narrowing conversion, silent precision loss
```
What's wrong / Fix: an implicit narrowing conversion from `double` to `float` silently drops precision — usually harmless for display, but can accumulate into real DRC-relevant error across many geometric operations chained together. Use brace initialization (`float storedDiameter{diameterMm};`) which makes narrowing conversions a compile error, forcing an explicit, deliberate cast if truncation really is intended.

## 2.7 Object Semantics: Slicing, Self-Assignment, Uninitialized State (DE39-DE44)

**DE39.** Symptom: a `DifferentialTrace` passed through a generic function loses its extra fields and starts behaving like a plain `Trace`.
```cpp
void logTrace(Trace t) { /* ... */ }   // by value
DifferentialTrace dt = makeDiffTrace();
logTrace(dt);   // dt is sliced down to its Trace base subobject
```
What's wrong / Fix: passing a derived object by value into a base-typed parameter copies only the base subobject — the derived-specific fields (and vtable pointer) are sliced off. Take the parameter by reference or pointer to the base (`const Trace&`/`const Trace*`) so no copy — and no slicing — happens.

**DE40.** Symptom: a component's own footprint disappears/corrupts when it's "assigned to itself" via an aliased pointer.
```cpp
Component& Component::operator=(const Component& other) {
    delete footprint_;
    footprint_ = new Footprint(*other.footprint_);   // if &other == this, footprint_ was just deleted!
    return *this;
}
```
What's wrong / Fix: with no self-assignment check, `c = c;` (or `*ptrA = *ptrB` where both point at the same object) deletes `footprint_` and then immediately reads from `other.footprint_`, which is the same now-freed pointer — use-after-free. Add an explicit self-assignment guard (`if (this == &other) return *this;`), or better, implement assignment via the copy-and-swap idiom, which is self-assignment-safe by construction without an explicit check.

**DE41.** Symptom: a newly-created via sometimes reports a random, nonsensical layer index.
```cpp
class Via {
    int fromLayer_;   // never initialized in the default constructor
public:
    Via() {}   // fromLayer_ left with indeterminate value
};
```
What's wrong / Fix: `fromLayer_` has no member-initializer and isn't set in the constructor body, so it holds whatever garbage bit pattern happened to be in that memory — reading it is UB, and in practice produces a plausible-looking but wrong value. Always initialize every member, ideally via in-class default member initializers (`int fromLayer_ = 0;`) or a constructor initializer list, so there's no path to an uninitialized field.

**DE42.** Symptom: crash after copying a `Board`, tracing back to a double-free.
```cpp
class LayerBuffer {
    double* data_;
public:
    LayerBuffer(size_t n) : data_(new double[n]) {}
    ~LayerBuffer() { delete[] data_; }
    // no user-declared copy constructor/assignment — compiler generates shallow-copy versions
};
```
What's wrong / Fix: the implicitly-generated copy constructor performs a shallow (pointer-value) copy of `data_`, so two `LayerBuffer`s end up pointing at the same heap array — both destructors then free it, the second one a double-free. Either implement a proper deep-copying copy constructor/assignment operator (Rule of Three/Five, Q20), or replace the raw pointer with `std::vector<double>`, which makes the correct deep-copy semantics automatic (Rule of Zero).

**DE43.** Symptom: an object's state looks fine before a move-assignment but wrong afterward, only for self-move.
```cpp
Board& Board::operator=(Board&& other) noexcept {
    delete[] geometryBuffer_;
    geometryBuffer_ = other.geometryBuffer_;
    other.geometryBuffer_ = nullptr;   // if &other == this, we just nulled out our own buffer after freeing it
    return *this;
}
```
What's wrong / Fix: move-assignment to self (`b = std::move(b);`, unusual but not impossible, e.g. via an alias/reference) deletes `geometryBuffer_` and then reads/writes through `other`, which is the same object — the buffer is now both freed and (incorrectly) considered "moved out." Add a self-move guard (`if (this == &other) return *this;`) for move-assignment operators that manage raw resources directly, exactly as with copy-assignment.

**DE44.** Symptom: a DRC rule's "is enabled" branch is sometimes taken when it shouldn't be, non-deterministically.
```cpp
bool enabled;   // local, uninitialized
if (userConfig.hasOverride()) enabled = userConfig.getOverride();
if (enabled) runCheck();   // enabled may never have been set on this path
```
What's wrong / Fix: if `hasOverride()` is false, `enabled` is never assigned, so reading it in the `if (enabled)` check reads indeterminate stack garbage — UB, and in practice "sometimes true, sometimes false" depending on whatever happened to be on the stack before. Always give `enabled` an explicit initial value (`bool enabled = false;`) at declaration.

## 2.8 Exception Safety (DE45-DE50)

**DE45.** Symptom: a resource leaks specifically when construction of a *later* member throws.
```cpp
class Router {
    FileHandle* logFile_;
    ExpensiveSolver solver_;   // if this constructor throws, logFile_ already leaked
public:
    Router() : logFile_(new FileHandle("route.log")), solver_(/* may throw */) {}
    ~Router() { delete logFile_; }
};
```
What's wrong / Fix: if `solver_`'s constructor throws, `Router`'s constructor never completes, so `~Router()` never runs — `logFile_`, already successfully allocated, leaks. Wrap `logFile_` in a `std::unique_ptr<FileHandle>` member instead of a raw pointer; then if a later member's constructor throws, the already-constructed `unique_ptr` member is unwound and destroyed correctly regardless (each fully-constructed member's destructor runs during the partial unwind).

**DE46.** Symptom: `std::terminate()` called, program aborts with no useful message during error handling.
```cpp
class Transaction {
public:
    ~Transaction() {
        if (!committed_) rollback();   // rollback() can throw on I/O failure
    }
};
```
What's wrong / Fix: if `~Transaction()` runs during stack unwinding for *another* already-in-flight exception, and `rollback()` throws a second exception, the program calls `std::terminate()` immediately — you cannot propagate two simultaneous exceptions. Wrap the body in a `try { rollback(); } catch (...) { /* log and swallow, or std::terminate deliberately with a clear message */ }` inside the destructor — destructors should never let exceptions escape.

**DE47.** Symptom: a failed operation leaves an object in a half-updated, inconsistent state instead of either fully succeeding or fully rolling back.
```cpp
void Board::replaceNetList(std::vector<Net> newNets) {
    nets_.clear();                          // old data is gone
    for (auto& n : newNets) validate(n);    // if this throws partway through, nets_ is now empty, not restored
    nets_ = std::move(newNets);
}
```
What's wrong / Fix: this provides no exception guarantee at all — a validation failure partway through leaves `nets_` cleared with nothing to replace it, a worse state than either the old or new data. Validate everything *before* mutating any committed state (`for (auto& n : newNets) validate(n);` first, *then* `nets_ = std::move(newNets);`), giving at least the strong exception guarantee: either the whole operation succeeds, or `nets_` is left exactly as it was.

**DE48.** Symptom: a custom exception's extra diagnostic fields are missing by the time the `catch` block runs.
```cpp
class DrcException : public std::exception { public: std::string violationDetail; };
try {
    throw DrcException{"clearance violated near U3"};
} catch (std::exception e) {          // caught BY VALUE, as the base type
    log(e.what());                    // violationDetail is inaccessible — sliced away
}
```
What's wrong / Fix: catching by value slices the exception object down to the base `std::exception` subobject, exactly like Q26/DE39's object slicing, losing `DrcException`'s extra field entirely. Always catch exceptions by reference (`catch (const std::exception& e)` or, to keep the derived type, `catch (const DrcException& e)`), never by value.

**DE49.** Symptom: a mutex stays locked forever after an exception during a critical section.
```cpp
void updateNet(std::mutex& m, Net& net) {
    m.lock();
    net.recompute();     // if this throws, m.unlock() below is skipped
    m.unlock();
}
```
What's wrong / Fix: manual `lock()`/`unlock()` pairs are not exception-safe — an exception thrown between them skips the unlock, leaving the mutex permanently locked and every future locker deadlocked. Use `std::lock_guard`/`std::scoped_lock`/`std::unique_lock` instead, whose destructors unlock unconditionally during stack unwinding, exception or not — this is exactly the RAII pattern from Q16 applied to locking.

**DE50.** Symptom: `std::terminate()` on a code path that "should never throw," crashing the whole application instead of just failing one operation.
```cpp
double computeArea(const Polygon& p) noexcept {
    return geom::area(p);   // area() can throw std::bad_alloc internally in rare cases
}
```
What's wrong / Fix: if a function marked `noexcept` throws anyway (directly or by calling something that can throw), `std::terminate()` is called immediately at the point the exception would propagate out of the `noexcept` function — the entire process aborts, which is far more severe than letting the exception propagate normally would have been. Only mark a function `noexcept` once you've verified (not assumed) that everything it calls truly cannot throw, or explicitly catch and handle/convert exceptions at the `noexcept` boundary.

---

# Section 3: 30 Computational Geometry Problems

## 3.1 Vectors & Transforms (CG1-CG3)

**CG1.** A footprint must be rotated 90° about its own local origin and then placed at board position `(120mm, 45mm)`. Given the composed matrix approach from Part 6 §2-3, what's the correct composition order, and what visible bug results if you get it backwards?
Approach: compose `T(position) * R(rotation)` — translation on the left, rotation on the right, so rotation (the rightmost matrix) applies to the point first, then translation moves the already-rotated shape into place. Composed once, applying it to N pad points is O(K+N) rather than O(K·N) for K chained transforms. Get the order backwards (`R * T`) and every component rotates around the *board* origin instead of its own placement point — every rotated part visibly swings to a wrong location, a classic and highly visible placement bug.

**CG2.** Given a trace segment from `A` to `B` with width `w`, compute the two boundary edge points offset from `A` that form the trace's copper outline.
Approach: take the direction vector `d = (B - A).normalized()`, rotate it 90° via `perpendicular()` to get the offset direction `n`, then the two edge points are `A + n * (w/2)` and `A - n * (w/2)`. O(1) per endpoint. Guard against `d` being near-zero-length (a degenerate zero-length segment) before normalizing, per Part 6's floating-point pitfall on `length() == 0.0`.

**CG3.** Two connected trace segments meet at a corner. Determine whether the corner is a clean 45°/90° miter or an illegal acute angle, given the two segment direction vectors.
Approach: normalize both direction vectors and compute the angle between them via `std::acos(a.normalized().dot(b.normalized()))`; compare against the allowed corner angles (typically 45°, 90°, or arbitrary for curved/arc routing depending on design rules) within a tolerance. O(1). The sign of the cross product additionally tells you which way the corner turns, useful for classifying the miter direction, not just its magnitude.

## 3.2 Bounding Boxes (CG4-CG5)

**CG4.** Given N pad AABBs on a layer, write the broad-phase check for "does the new pad's (inflated-by-clearance) AABB overlap any existing pad's AABB?" and state its complexity as a pre-filter versus without it.
Approach: inflate the new pad's AABB by the minimum clearance, then test `intersects()` against each existing AABB — O(1) per test, O(n) for all-pairs against n existing pads, which is the standard *broad-phase* pre-filter (Part 6 §4) before any expensive exact-shape test runs on survivors. At real board scale, pair this with a spatial index (CG17-20) so the broad phase itself doesn't have to touch all n objects either.

**CG5.** A rectangular SMD pad is placed rotated 37° as part of its footprint's placement transform. Compute its axis-aligned bounding box in board space.
Approach: transform all four corners of the local-space rectangle through the instance's `localToBoard()` matrix (Part 6 §3), then take the componentwise min/max of the four transformed points to build the AABB — O(1), four point transforms plus eight comparisons. Note the resulting AABB is necessarily looser (larger) than the true rotated-rectangle footprint, which is exactly the acceptable imprecision-for-speed trade a broad-phase filter is supposed to make (Part 6 §4).

## 3.3 Line/Segment Intersection (CG6-CG8)

**CG6.** While interactively routing, determine whether the trace segment currently being drawn crosses an existing trace belonging to a *different* net (a potential short).
Approach: use the parametric segment-intersection test from Part 6 §5 (`segmentIntersect`), restricted to candidate segments returned by a broad-phase spatial-index query (not all-pairs) on the active layer; report a violation only when `intersects` is true *and* the two segments' owning nets differ. O(1) per pair tested, sub-linear overall thanks to the spatial-index narrowing. Boundary care matters here: an endpoint landing exactly on another segment needs a consistent, symmetric convention (Part 6's `t`/`u` epsilon discussion) so the check doesn't disagree with itself when the same pair is tested with arguments swapped.

**CG7.** Determine whether a routed trace crosses the board outline polygon (an off-board routing violation).
Approach: test the trace's segment(s) against each edge of the board outline polygon using the same segment-intersection primitive — for a simple (non-self-intersecting) outline this is O(E) per trace segment against E outline edges, or accelerate with a broad-phase AABB/spatial check against outline edges if the outline is complex (many cutouts/notches). A cheaper equivalent formulation: test whether both trace endpoints are inside the outline polygon (point-in-polygon, CG24) *and* the segment doesn't cross any outline edge — necessary because a segment with both endpoints inside can still bulge outside a concave outline.

**CG8.** A user's drag ends exactly on top of an existing via's center — do you report an intersection between the dragged trace and the via's pad boundary?
Approach: this is the degenerate-endpoint case flagged in Part 6 §5 — treat the via's pad as a small circle/polygon and test distance-to-shape rather than raw line intersection, with a defined, consistently-applied inclusive/exclusive boundary convention (typically inclusive, since "snapped exactly onto the via" is the common, intended case during routing, not a violation). The key discipline is that this convention must be applied identically regardless of which object is queried first, or you get the "DRC flags it but the router doesn't see it" class of bug Part 6 warns about.

## 3.4 Polygon Clipping / Boolean (CG9-CG11)

**CG9.** Compute the fillable copper region for a ground pour: the pour boundary minus every keepout region on that layer minus every other net's clearance-expanded shape.
Approach: this is a chain of Boolean subtractions, not a single Sutherland-Hodgman clip (which only handles convex *clip* windows) — use a general polygon-Boolean engine (Weiler-Atherton/Vatti-style, Part 6 §16) to subtract each obstruction polygon from the accumulating pour region, or better, batch all subtrahends into one multi-polygon sweep rather than looping pairwise subtractions sequentially. Complexity per pairwise operation is roughly O((V1+V2) log(V1+V2)); the batched multi-polygon sweep avoids the cost of a growing intermediate result across many sequential operations. Always finish with a cleanup pass — snap near-coincident vertices, drop zero/near-zero-area slivers — since chained Boolean ops are exactly where floating-point error compounds most dangerously (Part 6's "the big one" pitfall).

**CG10.** Check how much of a component's rectangular courtyard overlaps a rectangular restricted-placement zone, to flag a placement-DRC violation.
Approach: since both shapes are convex, Sutherland-Hodgman (Part 6 §6) directly computes the intersection polygon by clipping the courtyard against the restricted zone as the convex clip window; a nonzero-area result (via the shoelace formula, CG29) means a violation, and the area itself quantifies "how much." O(V·C) where V, C are the two shapes' vertex counts — trivially fast for two quadrilaterals.

**CG11.** Two adjoining copper shapes, drawn as separate polygons by two different routing operations but touching along a shared edge, need to be merged into a single connected pour shape for rendering and net extraction.
Approach: run a polygon union (Part 6 §16) on the two shapes; because they share an edge rather than truly overlapping, the union algorithm needs robust handling of exactly-coincident/collinear edges (the same degenerate case flagged for clipping in CG9-10) to avoid emitting a spurious sliver or duplicate-vertex seam at the join. O((V1+V2) log(V1+V2)) for the union itself.

## 3.5 Convex Hull (CG12-CG13)

**CG12.** Given a footprint's scattered pad centers and body-outline points, compute a reasonable default courtyard boundary.
Approach: Graham scan (Part 6 §7) over the union of pad and body-outline points gives the convex hull in O(N log N) (dominated by the polar-angle sort), then optionally expand (offset) the hull outward by a courtyard clearance margin. A convex hull is a deliberately conservative *approximation* here — actual courtyards may be manually adjusted to be tighter/concave for irregular parts, but the hull is a fast, always-safe starting default.

**CG13.** A user rubber-band-selects 40 components and starts dragging; the tool needs a "no-go" boundary around the whole selection to preview collision against other placed parts in real time.
Approach: compute the convex hull of all 40 components' AABB corners (or footprint outlines) once at drag-start — O(N log N) — then, as the drag proceeds, translate the hull by the drag delta (O(1), just a vector add to every hull vertex, not a full recompute) and test it against nearby obstacles via the spatial index. Recomputing the full hull every drag-frame would be wasteful; the hull only needs to be rebuilt if the *selection* changes, not on every mouse-move.

## 3.6 Sweep Line (CG14-CG16)

**CG14.** Batch DRC needs to find every pair of trace segments on a layer whose X-extents overlap, as a cheap pre-filter before the full 2D spacing check.
Approach: sort segment start/end X-coordinates into events and sweep left-to-right, maintaining an active set of segments whose X-range currently contains the sweep position; only segments simultaneously active are candidate pairs for the (separate) Y-overlap/exact-distance narrow-phase check. O(n log n), versus O(n^2) for testing every pair's X-extents directly — this is a 1D special case of the general sweep-line pattern from Part 6 §8 / Part 7 §7.10.

**CG15.** Given N trace segments on one layer, find every pair that actually crosses (a short-circuit detector for a full-board verify pass).
Approach: Bentley–Ottmann (Part 6 §8): process start/end/crossing events in X order, maintain the active segments ordered by their current Y at the sweep line in a balanced structure, and only test *newly adjacent* neighbor pairs at each event rather than all active pairs. O((N+K) log N) where K is the number of actual crossings found — for a mostly-clean board (K small), this is close to O(N log N), versus O(N^2) naive all-pairs.

**CG16.** Compute, across the X-extent of a layer, the maximum copper "coverage count" (how many overlapping shapes exist at any point) for a manufacturability/thermal density check.
Approach: sweep left to right over shape-start/shape-end events, maintaining a running coverage counter (increment on start, decrement on end) in a segment tree keyed on the sweep axis (Part 7 §7.9) so a query for "max coverage in range [x1,x2]" is O(log n) rather than an O(n) rescan at every event. Overall sweep cost O(n log n).

## 3.7 Spatial Indexing (CG17-CG20)

**CG17.** Choose a spatial index structure for (a) indexing via/pad centers for cursor-snap queries, and (b) indexing all copper shapes (traces, pads, pours) for DRC broad-phase — justify each choice.
Approach: (a) via/pad centers are point-like and relatively uniform in density across a board outline — a KD-tree (Part 6 §12) fits this well, giving O(log n) average nearest-neighbor queries via branch-and-bound. (b) copper shapes vary wildly in size (a tiny via pad next to a huge ground pour) and are inserted/removed constantly as the design is edited — an R-tree (Part 6 §11) fits better here specifically because it indexes bounding rectangles of variably-sized objects and self-balances via node splits on every insert/delete, holding its guarantees under the skewed size distribution real copper geometry has.

**CG18.** A design is loaded from a file all at once (50,000 shapes); building the R-tree by inserting shapes one at a time is measurably slow to load. Why, and what's the fix?
Approach: one-at-a-time insertion pays a per-insert O(log n) cost including occasional node-split rebalancing, and — worse — insertion order affects tree quality (a poorly-ordered insertion sequence produces more overlapping, less-tight bounding boxes, degrading later query performance). Bulk-loading (e.g., sort shapes along a space-filling curve or recursively partition the full set top-down, à la the STR — Sort-Tile-Recursive — algorithm) builds a well-balanced tree in one O(N log N) pass with tighter node bounds than incremental insertion typically achieves, and is the standard technique for "load a whole design at once."

**CG19.** A design has 5,000 stitching vias clustered densely in one 2mm×2mm region of an otherwise sparse 300mm board. A quadtree-backed spatial index for this layer is performing poorly. Why, and what's a better fit?
Approach: a quadtree subdivides by fixed spatial quadrants regardless of point distribution — the dense via cluster forces that one region to subdivide all the way to the max-depth cap, at which point it effectively linear-scans that one deeply-nested, overloaded leaf, while the rest of the (empty) board wastes tree structure. An R-tree doesn't have this failure mode as severely (it splits based on *entry count*, not fixed spatial regions, so it naturally creates more/smaller nodes wherever density actually is) — or, if points genuinely dominate the workload, a KD-tree bulk-built via median-partitioning (Part 6 §12) also handles skewed density gracefully since each split is data-driven, not geometry-driven.

**CG20.** Implement the rendering-culling query: given the current viewport rectangle, find all copper shapes on visible layers that need to be composited this frame.
Approach: a straightforward R-tree range query — `index.queryIntersecting(viewportAABB, out)` — per visible layer, O(log n + K) where K is the number of shapes actually in view; this is exactly what makes pan/zoom cheap (Part 3 §5) since the query only touches what's on-screen rather than the whole board, and the results feed directly into the retained-mode renderer's per-layer cached buffers.

## 3.8 Nearest Neighbor (CG21-CG23)

**CG21.** As the routing cursor moves, continuously find the nearest via within a 0.5mm snap radius and pull the cursor to it.
Approach: branch-and-bound nearest-neighbor search on a KD-tree of via centers (Part 6 §13), with the search additionally pruned to reject/ignore any candidate beyond the 0.5mm radius (a fixed-radius near-neighbor variant) so the traversal can bail out of far subtrees immediately rather than exploring them fully. O(log n) average case on a balanced tree; rebuild or periodically rebalance the KD-tree if vias are added/removed heavily during an editing session, since incremental insertion alone can unbalance it over time.

**CG22.** For a newly-placed pad, determine whether the nearest other-net shape violates minimum clearance.
Approach: this is a fixed-radius nearest-neighbor query — query the spatial index (an R-tree given mixed shape sizes, per CG17) for candidates within the clearance radius of the pad's AABB (broad phase), filter out same-net candidates, then run the exact minimum-distance geometry test (Part 6 §5/§14) on survivors (narrow phase) to get the precise answer. O(log n + K) for the broad phase, O(K) narrow-phase tests where K is typically small for a well-distributed board.

**CG23.** A "connect to nearest N pads" bus fan-out tool needs the 5 nearest unconnected pads to the cursor.
Approach: K-nearest-neighbor extension of the branch-and-bound KD-tree search — maintain a bounded max-heap of size 5 (instead of a single best-match) during the traversal, only descending into a branch if its nearest possible distance could still beat the current worst of the 5 best found so far. O(log n + 5) average case, essentially the same pruning logic as single nearest-neighbor with a slightly richer "current best" structure.

## 3.9 Point in Polygon (CG24-CG25)

**CG24.** Determine whether a pad's center point lies inside a routing keepout region.
Approach: ray-casting or winding-number test (Part 6 §15) against the keepout polygon's edges, O(V) in the keepout's vertex count per query; for a keepout tested against many pads, pre-bucket the keepout's edges by Y-span to speed up repeated queries. Winding number is the safer choice specifically if keepout polygons can be self-intersecting (e.g., generated by earlier, imperfectly-cleaned Boolean operations), since even-odd ray casting can disagree with the visually "obviously inside" answer in that case.

**CG25.** A pad's *center* is outside a keepout polygon, but one *corner* of the pad's rectangular shape is inside it — does this count as a DRC violation?
Approach: yes, and this is exactly why real keepout checks can't just test the center point — they need a shape-vs-polygon overlap test (effectively: does any part of the pad's actual geometry intersect the keepout boundary, or is the pad shape fully/partially contained), typically implemented via the polygon-Boolean intersection machinery (CG9-11) rather than a single point-in-polygon call, or via separating-axis-theorem overlap (CG26) if both shapes happen to be convex.

## 3.10 Boolean/Combined & Misc (CG26-CG30)

**CG26.** Two rotated rectangular pads (both convex) may or may not overlap. Compute this without doing a full polygon-Boolean intersection.
Approach: Separating Axis Theorem (SAT) — two convex polygons do *not* overlap if and only if there exists an axis (specifically, one perpendicular to some edge of either polygon) along which their projections don't overlap; test each candidate axis (4 for two rectangles) and if all axes show overlapping projections, the shapes overlap. O(E1+E2) candidate axes tested, each an O(V) projection — dramatically cheaper than a full Boolean-intersection computation when you only need a yes/no overlap answer, not the intersection region itself.

**CG27.** Compute the precise minimum clearance distance between two traces that don't intersect, for the narrow-phase of a spacing DRC check.
Approach: minimum distance between two polylines-with-width reduces to the minimum over all pairs of (segment-to-segment) distances between the two traces' constituent segments (each expanded conceptually by half their respective widths), where segment-to-segment distance itself reduces to point-to-segment distance among the four endpoint/segment combinations. O(S1·S2) for traces with S1, S2 segments — usually tiny (traces have few segments), which is why this is fine as a narrow-phase check run only on the small candidate set surviving a broad-phase spatial-index query.

**CG28.** After several chained Boolean subtractions building a pour shape, the result has a sliver polygon with near-zero area and a self-intersection at one vertex, breaking downstream rendering. Diagnose and fix.
Approach: this is the accumulated floating-point error Part 6 §16 warns about — each subtraction's output vertices (edge-intersection points) become the next operation's input, and tiny per-step error compounds into a visible degenerate artifact after enough chained operations. Fix with an explicit cleanup pass after every Boolean chain: snap vertices within some small manufacturing-relevant epsilon of each other together, and drop any resulting polygon whose area (shoelace formula, CG29) falls below a minimum area threshold — never treat this as a rare one-off bug fix, it's a standard required stage of the pipeline.

**CG29.** Given a polygon's ordered vertex list, compute its area to validate that a pour region isn't degenerate before feeding it to rendering/DRC.
Approach: the shoelace formula — `area = 0.5 * |sum over i of (x_i * y_{i+1} - x_{i+1} * y_i)|` — computed in O(V) with one pass over the vertices; a result below a small manufacturing-relevant threshold flags the polygon as a degenerate sliver to be dropped (directly feeding into the CG28 cleanup discipline). The signed (non-absolute-valued) version of this formula additionally tells you the polygon's winding direction (positive = counter-clockwise), useful for validating consistent winding before feeding shapes into algorithms (like Sutherland-Hodgman, CG9-10) that assume a specific winding order.

**CG30.** Given the board outline polygon and a proposed via drill location, determine whether the via would violate minimum board-edge clearance.
Approach: compute the minimum distance from the via's center to the board outline's boundary (not just "is it inside the outline," which point-in-polygon alone would answer) — iterate the outline's edges computing point-to-segment distance for each (O(E) in outline edge count, E is usually small for a board outline versus copper feature counts) and take the minimum, then compare against the required edge clearance rule. This is the same point-to-segment primitive used throughout CG27, applied to a boundary polygon instead of another trace.

---

# Section 4: 20 PCB Design Questions

**PCB1.** What is a net, and why is it modeled as a graph concept rather than a physical one before routing?
Answer: A net is the complete set of pins that must be electrically connected — a purely logical concept before routing, since it can exist (as ratsnest) with zero physical copper. Modeling it as a graph (pins as vertices, "same net" as connectivity) is exactly what lets algorithms like DFS/BFS/Union-Find (Part 7) operate on it directly; routing is the process of giving that logical connectivity a physical realization.

**PCB2.** What's the essential difference between a trace and a via?
Answer: A trace is copper that runs along a single layer, geometrically a polyline with width. A via is a plated hole that connects copper *between* layers — a point object with a layer-span rather than a single-layer footprint. Traces do the horizontal (in-layer) routing; vias do the vertical (cross-layer) jumps.

**PCB3.** Differentiate blind, buried, and through-hole vias.
Answer: A through-hole via spans the entire board top to bottom, drilled mechanically all the way through — the simplest and cheapest option. A blind via connects an outer layer to an inner layer without going all the way through, drilled from one side only. A buried via connects two inner layers only, invisible from either outer surface, and must be drilled before the outer layers are laminated on — used for high-density interconnect designs.

**PCB4.** What is annular ring, and why does a *minimum* annular ring matter as a manufacturing rule?
Answer: Annular ring is the width of copper remaining around a via's drilled hole on a given layer — the difference between the pad diameter and the drill diameter, divided by two. If it's too thin, manufacturing drill-position tolerance can cause the drill to break out of the copper entirely on one side, producing an unreliable or open connection; minimum annular ring is therefore a hard manufacturability constraint, not just an electrical one.

**PCB5.** What determines a trace's characteristic impedance, and why does it matter?
Answer: Impedance is determined by cross-sectional geometry — trace width, copper thickness, the dielectric material and thickness to the nearest reference plane, and (for differential pairs) spacing to the partner trace — not by trace length. It matters because a mismatch between driver, trace, and receiver impedance causes signal reflections that corrupt high-speed signals, which is why controlled-impedance routing computes trace width from stackup physics rather than treating it as a cosmetic parameter.

**PCB6.** Why must differential pair traces be both length-matched and consistently spaced?
Answer: A differential receiver responds to the *difference* between the two lines, which cancels common-mode noise as long as both traces pick up the same noise — that only holds if they're routed with constant, tight coupling the whole way. Length mismatch introduces timing skew between the two signals, degrading that cancellation even with correct spacing, which is why both constraints are enforced together, not independently.

**PCB7.** Why must DRC be spatial-index-accelerated and incremental rather than a naive all-pairs check?
Answer: A naive all-pairs comparison for spacing violations is O(n²) — for tens of thousands of copper objects, computationally infeasible to run live as a user edits. Production DRC uses spatial indexing to narrow "what's nearby" before running exact geometric checks, and runs incrementally (only re-checking dirty/changed regions) so a live violation marker can appear within a frame or two of an edit, not after a full-board recompute.

**PCB8.** What's the core structural difference between Gerber and ODB++?
Answer: Gerber (RS-274X) is a per-layer, independent-file image format — one file per copper/mask/silkscreen layer, with drill data and connectivity kept in separate files that can drift out of sync. ODB++ packages the entire manufacturing dataset (every layer, drill data, netlist connectivity, BOM/placement) into one unified, self-consistent structured dataset, letting a fab's CAM tooling cross-check geometry against intended connectivity in a way a bare Gerber set can't easily support.

**PCB9.** Why is a copper pour a dynamically recomputed shape rather than a fixed, hand-drawn polygon?
Answer: A pour must automatically respect clearance to every other net's geometry, every keepout, and the current board outline, all of which change as the design is edited — hand-maintaining that would be impractical at real design scale. It's instead computed as a Boolean chain (pour boundary minus keepouts minus other-net clearance regions) that gets re-flooded whenever relevant nearby geometry changes.

**PCB10.** Why are a component's schematic symbol and PCB footprint kept as two separate representations rather than one?
Answer: A symbol is an abstract, human-readable logical icon used only in the schematic (arranged for legibility, not physical accuracy); a footprint is the actual physical copper pad geometry sized to the real package. They serve entirely different consumers (logical connectivity vs. physical manufacturing) and must correspond only at the pin-number level — keeping them separate lets each be optimized for its own purpose while a strict pin-number cross-check (a real, recurring validation feature) guards against the classic "soldered correctly but wired backwards" manufacturing defect.

**PCB11.** What's the difference between a pin and a pad?
Answer: A pin is a logical terminal identity belonging to the schematic symbol/component definition (e.g., "pin 3 is the output"), existing even before a footprint is chosen. A pad is the physical copper landing area on the board where that terminal's lead actually solders down. They're joined by the pin-to-pad mapping established by the symbol-to-footprint pin correspondence.

**PCB12.** What is length matching, and how is it typically achieved without physically shortening a trace?
Answer: Length matching (or tuning) routes multiple related traces — bus members, or the two halves of a differential pair — to equal, or tightly tolerance-bounded, electrical length, because timing in high-speed digital signals is directly proportional to trace length. Since shortening the longest trace is usually impractical, designers instead add deliberate serpentine ("accordion") detour geometry to the *shorter* traces until all traces in the group fall within tolerance.

**PCB13.** What causes signal reflections, and how does controlled impedance address them?
Answer: Reflections occur when a signal encounters an impedance discontinuity along its path (a mismatch between the driver's output impedance, the trace's characteristic impedance, and the receiver's input impedance) — part of the signal's energy bounces back toward the source instead of being absorbed at the far end. Controlled impedance routing computes and holds trace geometry to a target impedance (commonly 50Ω single-ended) specifically so the trace itself never becomes such a discontinuity.

**PCB14.** What is crosstalk, and what layout choices mitigate it?
Answer: Crosstalk is unwanted electromagnetic coupling of energy from one trace onto a neighboring trace, injecting noise, worsened by long parallel runs at close spacing. Mitigations include increasing spacing between sensitive traces, routing on layers adjacent to a solid reference plane (which helps contain the field), and avoiding long parallel runs of aggressor/victim signal pairs.

**PCB15.** What is IR drop, and why do power nets get wide traces and dedicated planes?
Answer: IR drop is the voltage lost across a conductor's resistance as current flows through it — the voltage a chip actually receives is always somewhat lower than at the supply, proportional to current and copper resistance. Wide traces and dedicated power planes minimize this resistance, keeping the voltage drop to a level chips can tolerate without browning out or misbehaving.

**PCB16.** What problem do decoupling capacitors solve?
Answer: Digital chips draw current in sharp, fast pulses as internal transistors switch, faster than the main power supply — physically distant and comparatively slow — can respond to. Decoupling capacitors placed close to each chip's power pins act as small, fast, local energy reservoirs that absorb those current spikes, keeping the chip's local supply voltage stable.

**PCB17.** What's the practical difference between IPC-2221 and IPC-6012?
Answer: IPC-2221 is the generic design standard — the general rules for conductor spacing, width, and thermal considerations that drive many Constraint Manager defaults. IPC-6012 is a qualification/performance specification for the *manufactured* board, defining acceptability classes (e.g., Class 1 consumer, Class 3 high-reliability aerospace/medical) that determine how strictly a finished board is inspected and what defects are acceptable.

**PCB18.** What is copper thieving, and why is it added even though it carries no signal?
Answer: Copper thieving is small, deliberately scattered, electrically-isolated copper added to otherwise-empty board areas purely to make copper density more uniform across the board — uneven copper density can cause warping or inconsistent plating thickness during fabrication. It's a manufacturability aid, not an electrical or connectivity feature.

**PCB19.** Why can't a layout/routing tool "invent" or drop net connectivity during layout?
Answer: The netlist derived from schematic capture is the ground truth for what must be electrically connected — layout tools are only allowed to choose *how* to physically realize that connectivity (which copper path), never to add or remove connections on their own, since doing so would silently diverge the physical board from the verified logical design intent, defeating the entire purpose of schematic-driven layout.

**PCB20.** What's the difference between a via's drill diameter and pad diameter, and why is the clearance between the via pad and neighboring copper a common DRC check?
Answer: Drill diameter is the size of the actual mechanically/laser-drilled hole; pad diameter is the copper ring around that hole on each layer it connects to (drill diameter plus annular ring on each side, PCB4). The spacing between that pad's copper edge and neighboring copper belonging to a different net is a standard clearance rule, since insufficient spacing here risks a manufacturing short or a reliability failure at exactly the point where plating stress concentrates around the hole.

---

# Section 5: 20 Allegro Architecture Questions

*(Framed generically, as in Part 3 — these describe how CAD/EDA systems are typically engineered in the industry, not disclosed Allegro internals.)*

**ARCH1.** Why would a CAD editor maintain both an object graph AND a spatial index, rather than just one or the other?
Answer: The object graph gives semantic fidelity and referential integrity — a trace is a typed conductor with net/width/layer attributes, not just numbers — but answering "what's near this point?" by walking the whole graph is O(n), too slow for interactive editing at real design scale. A spatial index answers spatial queries in roughly O(log n), so the two are kept in lock-step: the graph is the source of truth, the index is a performance-oriented derived structure kept consistent by every mutation.

**ARCH2.** Why organize the board database as a strongly-typed object graph instead of a flat array of coordinates?
Answer: Domain fidelity (a trace carries width/layer/net/clearance attributes the compiler can help you use correctly, not just raw numbers), referential integrity (a pin belongs to exactly one component and is tied to exactly one net, modeled as an explicit reference rather than duplicated data), and extensibility (new object kinds can be added as new types without disturbing the rest of the graph) all favor a typed object model over a flat numeric array, despite the extra indirection cost.

**ARCH3.** Why is undo/redo typically implemented via a command-object log rather than full-state snapshots?
Answer: Storing a complete copy of the design database before/after every edit would be prohibitively expensive at real design sizes. The command pattern instead stores, per edit, just enough information to apply and invert that specific change (e.g., a delta vector for a move) — proportional to the edit's actual size, not the whole design's.

**ARCH4.** What is a transaction in this context, and why wrap multi-step edits in one?
Answer: A transaction brackets a batch of related mutations (begin/commit/rollback) so that expensive cross-cutting passes — incremental DRC re-evaluation, render buffer regeneration, pushing one undo-stack entry — happen once at commit time rather than after every intermediate micro-step, and so the whole batch can be atomically rolled back if it fails partway through (e.g., a push-and-shove cascade that can't converge to a legal state).

**ARCH5.** Why must DRC be incremental/dirty-region-based rather than re-running the full rule set on every edit?
Answer: At production board sizes (tens of thousands of objects), a full-board rule re-evaluation on every single edit doesn't scale to interactive latency. Marking only the specific objects touched by a mutation (plus their spatially-near neighborhood) as dirty, and re-checking only those, keeps DRC feedback near-real-time regardless of overall board size — this dirty-tracking discipline is what makes large interactive CAD tools stay responsive as designs grow.

**ARCH6.** Why is a geometry kernel typically factored into its own layer, separate from business objects like Trace/Via?
Answer: Numerical robustness for polygon Boolean operations is a specialty in its own right — getting collinear-edge and near-degenerate cases right is genuinely hard, and a bug there produces silently wrong copper or DRC results. Isolating it as one well-tested kernel lets it be reused identically by every caller (pour generation, annular-ring computation, solder-mask generation, interactive shove) and optimized/tested independently of higher-level CAD logic.

**ARCH7.** Why does hit-testing use a broad-phase/narrow-phase split instead of one exact test per object?
Answer: Precise geometric hit testing (point-in-polygon, point-to-arc distance) is comparatively expensive per object, and running it against every object on a click would be too slow on a dense board. A cheap broad-phase spatial-index query (AABB comparisons) narrows the candidate set first, so the expensive exact test only runs against a short list of plausible matches.

**ARCH8.** Why do professional CAD renderers favor retained mode over immediate mode?
Answer: Immediate mode re-walks the entire model and reissues draw calls every frame, which scales with total model size regardless of how little actually changed — untenable for boards with millions of primitives. Retained mode caches per-layer geometry buffers built once and only regenerated for objects that actually changed (a dirty-object list populated by the same mutation path that updates the spatial index), making per-frame cost proportional to what changed, not to total design size.

**ARCH9.** What is level-of-detail (LOD) rendering, and why does it matter at board scale?
Answer: Rendering every drill hole and silkscreen stroke at every zoom level is wasteful and visually useless once features are sub-pixel — LOD collapses small features to simplified proxies or culls them entirely below a pixel-size threshold, and swaps between simplified and full-detail cached representations as the zoom level crosses thresholds, keeping rendering cost bounded regardless of how zoomed-out (and therefore how much geometry is nominally in view) the viewport is.

**ARCH10.** Why doesn't zooming require re-walking the model?
Answer: Zooming changes only the viewport transform (a scale/origin applied when compositing already-built cached layer buffers to the screen) — a cheap matrix operation — rather than regenerating geometry. The one thing zoom *does* affect is LOD tier selection (Q9) and potentially the tessellation tolerance for curved geometry, but neither requires re-walking the full object graph.

**ARCH11.** Grid-based (maze/Lee/A*) routing vs. shape-based (gridless) routing — what's the core trade-off?
Answer: Grid-based routing discretizes the board into cells and runs graph search (BFS/A*) over them — simple and provably optimal with respect to the grid, but coarse grid resolution makes fine, arbitrary-angle, dense modern geometry awkward, and finer resolution costs more memory/time. Shape-based (gridless) routing reasons directly about the actual polygon obstacles via a visibility/channel graph, naturally handling arbitrary angles and exact clearances at the cost of a more sophisticated obstacle-adjacency data structure — which is why modern professional routers generally favor the shape-based approach despite its added complexity.

**ARCH12.** What is push-and-shove interactive routing, and why does it need to run inside a transaction?
Answer: When a user drags a trace, instead of just refusing clearance violations, the system computes minimal displacements ("shoves") for neighboring geometry to restore legal clearance, which can cascade — one shove triggering the next — through the local neighborhood. Because this touches many objects in a chain that must all end up mutually consistent (or none of them should be committed), it runs inside a transaction so an unconverged cascade can be atomically rolled back rather than leaving the board half-shoved.

**ARCH13.** Why does a constraint manager resemble a spreadsheet, with rule resolution following an override hierarchy?
Answer: The natural conceptual shape of "one rule value per object, with sensible defaults" is rows (nets/net-classes) by columns (rule parameters), which is exactly a spreadsheet — and it needs an override hierarchy (object-level rule beats net-class rule beats board default) because most objects should inherit sensible defaults while allowing exceptions, avoiding the need to explicitly specify every rule for every one of tens of thousands of nets.

**ARCH14.** Why is composition generally favored over deep inheritance in long-lived CAD object models?
Answer: Deep inheritance hierarchies become brittle over decades of evolution — a change to a base class can silently break many derived classes (the fragile base class problem). Composition (a `ComponentInstance` *has-a* list of pins rather than a `Pin` inheriting from `Component`) lets new relationships be added without touching a fragile shared base contract, which matters enormously in a codebase with 20+ years of continuous evolution.

**ARCH15.** Why do serialized file formats store cross-references as IDs/indices rather than raw pointers?
Answer: Pointers are only valid within one process's address space at one moment in time — meaningless once written to disk and reloaded, possibly by a different process or even a different platform. IDs/indices survive serialization intact and get resolved back into live handles/pointers during a post-load "link" pass, directly mirroring the in-memory object-graph-plus-handles structure.

**ARCH16.** What's the difference between global and detailed routing passes?
Answer: Global routing assigns each net to a coarse region/corridor plan without committing to exact geometry, bounding the search space and balancing congestion across the whole board first. Detailed routing then works within each assigned region to produce exact trace geometry (grid-based or shape-based), honoring the global plan — splitting the problem this way keeps the harder, precise geometric search local and tractable rather than searching the whole board's exact geometry at once.

**ARCH17.** Why does an R-tree generally fit PCB copper geometry better than a quadtree?
Answer: Real copper geometry mixes wildly different object sizes (a tiny via pad next to a huge ground pour) and is inserted/removed constantly as the design is edited. A quadtree's fixed spatial subdivision assumes reasonably uniform density and degrades under clustering; an R-tree indexes bounding rectangles directly, allows sibling boxes to overlap (comfortable with mixed sizes), and self-balances via node splits on every insert/delete rather than relying on uniform distribution.

**ARCH18.** What does treating "layer" as a first-class object buy a CAD system, versus just tagging every primitive with an integer layer number?
Answer: It lets the system efficiently answer layer-scoped questions ("give me everything on layer TOP") without scanning all objects and filtering, supports per-layer spatial indices and per-layer cached render buffers (both central to keeping DRC and rendering fast), and gives stackup-aware logic (impedance calculation, layer-based compositing) a natural place to attach physical properties like dielectric thickness.

**ARCH19.** Why version-tag serialized records, and what are the two directions of backward compatibility?
Answer: A version tag lets a loader know which fields exist and what they mean for that specific format revision, enabling schema migration rather than silent misinterpretation. "Old file, new software" is handled by running migration passes that upgrade the in-memory model version by version to the current schema; "new file, old software" is harder and typically only partially supported, commonly by tagging newer constructs so an older reader can skip them without corrupting the rest of the file rather than failing to load entirely.

**ARCH20.** Walk through, at a subsystem level, what happens when a user drags a trace on screen from mouse-down to the updated frame being displayed.
Answer: Screen coordinates convert to world coordinates via the viewport transform; the selection engine hit-tests via a spatial-index broad-phase query followed by an exact narrow-phase test to identify the picked object; a transaction begins; push-and-shove routing logic computes tentative geometry and cascading neighbor displacements, updating the object graph and its spatial index entries as it goes; on mouse-up the transaction commits, triggering an incremental DRC pass (itself spatial-index-driven) over the dirty object set, marking affected render regions dirty, and pushing one composite command onto the undo stack; the renderer regenerates only the affected cached layer buffers and composites the updated frame. Every subsystem in this handbook's Part 3 discussion appears as a named participant somewhere in this one flow.

---

# Section 6: 10 Realistic Internship Tasks

## TASK1 — Fix a crash when deleting a via that has an active differential-pair constraint

**Ticket:** "Crash report from QA: select a via that's part of a routed differential pair, press Delete. Repro rate looks like 100% on the attached test board. Stack trace points somewhere inside constraint re-evaluation, not inside the delete code itself. Priority: high, this blocks the differential-pair regression suite."

**Investigation:** Start from the crash dump/repro, per Part 10's workflow. The fault is inside constraint re-evaluation, not the delete call itself — consistent with the "crash happens far from the actual bug" signature of heap corruption or a dangling reference (Part 10 §10.4/10.7). Reading `Board::deleteVia()`'s call graph, suppose it looks like this before the fix:

```cpp
// Illustrative, not real Allegro source.
struct DiffPairConstraint {
    Trace* memberA;
    Trace* memberB;
    Via*   viaOnA;   // via sitting on memberA's route, if any
    double maxSkew;
};

void Board::deleteVia(Via* via) {
    spatialIndex_.remove(via);
    objects_.erase(via->id());
    delete via;                              // via is freed here...
    constraintManager_.notifyGeometryChanged(); // ...but re-evaluation may still reference it
}

void ConstraintManager::notifyGeometryChanged() {
    for (auto& c : diffPairConstraints_) {
        if (c.viaOnA && c.viaOnA->layerSpan().crosses(currentEditLayer_))  // reads via->layerSpan()
            recomputeSkew(c);
    }
}
```

The bug: `DiffPairConstraint::viaOnA` is a raw, non-owning observer pointer into the via that was just deleted. Nothing clears it when the via is removed, so `notifyGeometryChanged()` walks every diff-pair constraint after the delete and dereferences a dangling pointer the moment it hits the constraint that referenced this specific via — a classic use-after-free (Part 15 DE1/DE4 pattern), and a great candidate to confirm precisely under ASan before touching any code.

**Solution:** Two changes. First, `Board::deleteVia` must notify dependent subsystems *before* freeing the object, not after, so any observer still gets a valid pointer during the notification. Second, and more robustly, the constraint manager shouldn't hold raw pointers into deletable geometry at all — it should either register itself as an observer that gets explicitly told "this via is going away, detach any reference to it," or (safer against future refactors) hold a stable, generation-checked handle instead of a raw pointer.

```cpp
// Fixed: notify before free, and give ConstraintManager an explicit detach hook.
void Board::deleteVia(Via* via) {
    constraintManager_.onObjectAboutToBeDeleted(via->id());  // detach references first
    spatialIndex_.remove(via);
    objects_.erase(via->id());
    delete via;
}

void ConstraintManager::onObjectAboutToBeDeleted(ObjectId id) {
    for (auto& c : diffPairConstraints_) {
        if (c.viaOnA && c.viaOnA->id() == id) c.viaOnA = nullptr;   // detach dangling reference
    }
}
```

A more robust long-term fix (worth raising in code review, possibly as a follow-up ticket rather than blocking this fix) is replacing the raw `Via*` in `DiffPairConstraint` with a handle/ID resolved through the board's object table on demand, so "the via is gone" is structurally impossible to observe as a dangling pointer — only as a failed lookup.

**Verification:** Add a regression test that creates a diff-pair-constrained via, deletes it, and asserts no crash and that the constraint's `viaOnA` is null afterward. Run the existing differential-pair regression suite and the new test under AddressSanitizer (Part 10 §10.10) to confirm the use-after-free report disappears entirely, not just that the crash symptom stops reproducing (a race-timing-dependent bug can appear "fixed" while still being present). Re-run the original QA repro board manually as a final sanity check.

## TASK2 — Add a new DRC check for minimum annular ring

**Ticket:** "Add a DRC rule: flag any via whose annular ring (pad radius minus drill radius) on any layer it spans falls below the net class's configured minimum. This is a common fab-capability constraint (PCB4) we don't currently check. Should integrate with the existing Constraint Manager rule resolution and incremental DRC pipeline."

**Investigation:** Locate the existing spacing-check implementation (Part 3 §7's `checkSpacing` pattern) as the template to follow — every DRC rule in this architecture follows the same two-stage shape: resolve the applicable rule for the object, then measure and compare. Annular ring is even simpler than spacing since it needs no spatial-index neighbor query at all — it's a property of the via object itself, evaluated per layer it spans.

**Solution:**
```cpp
// Illustrative, following the pattern from Part 3 §7.
struct AnnularRingRule { double minAnnularRingMm; };

AnnularRingRule resolveAnnularRingRule(const Via& via, const Board& board) {
    if (auto override = board.objectLevelRule<AnnularRingRule>(via.id())) return *override;
    if (auto classRule = board.netClassRule<AnnularRingRule>(via.netClass())) return *classRule;
    return board.defaultRule<AnnularRingRule>();
}

std::vector<DrcViolation> checkAnnularRing(const Via& via, const Board& board) {
    AnnularRingRule rule = resolveAnnularRingRule(via, board);
    std::vector<DrcViolation> violations;

    for (LayerId layer : via.spannedLayers()) {
        double padRadius   = via.padDiameterOnLayer(layer) / 2.0;
        double drillRadius = via.drillDiameter() / 2.0;
        double annularRing = padRadius - drillRadius;

        if (annularRing < rule.minAnnularRingMm) {
            violations.push_back(DrcViolation{
                via.id(), layer, annularRing, rule.minAnnularRingMm,
                DrcViolationKind::MinimumAnnularRing
            });
        }
    }
    return violations;
}
```

Wire this into the incremental DRC dispatch table so it runs whenever a via is created, resized, or has its padstack changed (the mutation paths that mark a via dirty) — reusing the existing dirty-object machinery from Part 3 §7 rather than inventing a new re-check trigger.

**Verification:** Unit-test `checkAnnularRing` directly with synthetic vias at, above, and exactly at the rule threshold (boundary condition — decide and test whether "exactly at minimum" passes or fails, and make sure the comparison operator matches the documented rule semantics). Add an integration test: a small board with one via violating the default annular-ring rule and one that doesn't, run full incremental DRC, and assert exactly one violation of the right kind is reported at the right via. Manually verify in the running application (per the `verify` skill's approach) that resizing a via's pad through the UI to shrink its annular ring below threshold produces a live violation marker without needing a full DRC re-run.

## TASK3 — Optimize an O(n²) net-highlight function using the spatial index

**Ticket:** "Performance bug: 'Highlight Net' becomes noticeably laggy (>500ms) on boards with 20k+ shapes, even though the selected net only has a few hundred segments. Profiling shows the highlight function iterating the entire board's shape list to find matching-net geometry. Should use the existing per-layer spatial index instead."

**Investigation:** Confirm the diagnosis with a profiler first — Part 8's guidance applies: don't guess, measure. Suppose the offending code looks like:

```cpp
// Before: O(total board shapes), regardless of net size.
std::vector<ObjectHandle> highlightNet(const Board& board, NetId net) {
    std::vector<ObjectHandle> matches;
    for (const auto& shape : board.allShapes()) {         // scans every shape on the board
        if (shape.netId() == net) matches.push_back(shape.handle());
    }
    return matches;
}
```

This is exactly the anti-pattern Part 3's closing checklist warns about: "if you find yourself about to write code that walks every object on the board in response to one operation, that is very likely the wrong shape." The fix isn't to spatially index by net (nets aren't spatially localized) — it's to recognize that the *net object itself* already owns references to its routed geometry (Part 3 §2: `Net` has-a `routedGeometry` list), so there's no need to scan the whole board at all.

**Solution:**
```cpp
// After: O(k), where k = number of shapes actually belonging to this net.
std::vector<ObjectHandle> highlightNet(const Board& board, NetId net) {
    const Net& n = board.netById(net);
    return n.routedGeometry();   // already maintained incrementally as traces/vias are added/removed
}
```

If `routedGeometry()` isn't already kept in sync incrementally (worth verifying — this is the real crux of the fix, not just the highlight function), the actual root cause may be that net-to-geometry association was never being maintained anywhere, forcing every caller to rediscover it by scanning. In that case, the correct fix is to update `Board::addTrace`/`Board::addVia`/`Board::deleteTrace`/etc. to append/remove from `Net::routedGeometry_` at the same time they update the spatial index — a one-time investment that turns not just this bug, but every future "find this net's geometry" caller, into an O(1)-lookup-then-O(k) operation instead of an O(n) scan.

**Verification:** Add a benchmark test (or reuse an existing perf harness if one exists in the codebase) measuring `highlightNet` wall-clock time on a synthetic 20k-shape board before and after — the fix should make cost scale with net size, not board size, so construct a test asserting execution time doesn't grow when unrelated board size grows (e.g., run against a 5k-shape and 50k-shape board with the same target net size and assert comparable timing, not proportionally different). Manually verify in the running app that highlighting a small net on a large loaded board is now visually instantaneous.

## TASK4 — Write a unit test suite for the Union-Find net-connectivity merger

**Ticket:** "The incremental net-connectivity Union-Find structure (Part 7 §7.6) has no dedicated unit tests — it's only exercised indirectly through integration tests. Write a focused unit test suite covering the core operations and the edge cases that have historically caused bugs in similar structures elsewhere in the codebase."

**Investigation:** Review the `UnionFind` implementation from Part 7 §7.6 to identify what actually needs coverage: basic union/find correctness, path compression's effect on subsequent finds, union-by-rank behavior, idempotency of redundant unions (the `unite()` return value signals this), and boundary conditions (single-element sets, unioning an element with itself).

**Solution:**
```cpp
// Illustrative unit tests, framework-agnostic (adapt to your test runner, e.g. GoogleTest).
#include "union_find.h"
#include <cassert>

void test_initial_state_all_disjoint() {
    UnionFind uf(5);
    for (std::size_t i = 0; i < 5; ++i)
        for (std::size_t j = 0; j < 5; ++j)
            assert(uf.connected(i, j) == (i == j));
}

void test_basic_union_connects_pair() {
    UnionFind uf(4);
    assert(!uf.connected(0, 1));
    bool merged = uf.unite(0, 1);
    assert(merged);
    assert(uf.connected(0, 1));
}

void test_redundant_union_returns_false() {
    UnionFind uf(3);
    uf.unite(0, 1);
    bool mergedAgain = uf.unite(0, 1);   // already in the same set
    assert(!mergedAgain);
}

void test_transitive_connectivity() {
    // Simulates: trace connects pad0-pad1, another trace connects pad1-pad2.
    // pad0 and pad2 must now report connected, even with no direct union call between them.
    UnionFind uf(3);
    uf.unite(0, 1);
    uf.unite(1, 2);
    assert(uf.connected(0, 2));
}

void test_self_union_is_a_no_op() {
    UnionFind uf(2);
    bool merged = uf.unite(0, 0);
    assert(!merged);       // already trivially connected to itself
    assert(uf.connected(0, 0));
}

void test_two_separate_components_stay_disjoint() {
    UnionFind uf(6);
    uf.unite(0, 1); uf.unite(1, 2);   // component {0,1,2}
    uf.unite(3, 4); uf.unite(4, 5);   // component {3,4,5}
    assert(uf.connected(0, 2));
    assert(uf.connected(3, 5));
    assert(!uf.connected(2, 3));      // the two components must not merge
}

void test_find_after_path_compression_is_still_consistent() {
    // Build a deliberately unbalanced chain to exercise path compression.
    UnionFind uf(6);
    for (std::size_t i = 0; i + 1 < 6; ++i) uf.unite(i, i + 1);
    std::size_t root = uf.find(0);
    for (std::size_t i = 1; i < 6; ++i) assert(uf.find(i) == root);   // all collapsed to same root
}

void test_large_scale_stress_no_incorrect_merges() {
    // Simulate ~10k pads with a known correct partition, verify no cross-contamination.
    constexpr std::size_t n = 10000;
    UnionFind uf(n);
    for (std::size_t i = 0; i + 1 < n / 2; ++i) uf.unite(i, i + 1);              // first half: one net
    for (std::size_t i = n / 2; i + 1 < n; ++i) uf.unite(i, i + 1);              // second half: another net
    assert(uf.connected(0, n / 2 - 1));
    assert(uf.connected(n / 2, n - 1));
    assert(!uf.connected(n / 2 - 1, n / 2));   // the two halves must remain separate nets
}
```

**Verification:** Run the suite under a sanitizer build (ASan/UBSan, Part 10 §10.10-10.11) even though `UnionFind` is unlikely to have memory-safety bugs — cheap insurance given how central this structure is to net-connectivity correctness board-wide. Check code coverage of `union_find.h`/`.cpp` after the run to confirm the union-by-rank tie-breaking branch and both directions of the rank comparison are actually exercised, not just the common path. Wire the suite into CI so any future refactor of the Union-Find implementation (e.g., swapping in a different rank/size heuristic) is caught immediately if it breaks correctness.

## TASK5 — Fix a memory leak in a shape-deletion code path

**Ticket:** "Field engineer reports Allegro's memory footprint climbs steadily over a multi-hour session involving heavy copper-pour editing (draw pour, delete pour, repeat). Diagnostic Tools snapshot diff (Part 10 §10.3) shows thousands more live `CopperShape` instances than pours actually on the board. Find and fix the leak."

**Investigation:** Following Part 10 Scenario C's workflow: reproduce a compressed version of the workload (draw-and-delete a pour in a scripted loop, watch memory), then use Visual Studio Diagnostic Tools' heap snapshot diff to identify the leaked type and its retention path. Suppose "View Paths to Root" on a leaked `CopperShape` instance shows it's still referenced by the layer's spatial index — the shape was removed from the board's object list but never removed from the spatial index, so the index (which holds its own reference/handle) keeps it alive indefinitely.

```cpp
// Before: removes from the object graph, forgets the spatial index.
void Board::deleteCopperShape(ObjectId id) {
    auto it = shapes_.find(id);
    if (it == shapes_.end()) return;
    shapes_.erase(it);          // object graph entry removed
    // BUG: spatialIndexByLayer_ still holds a reference to this shape's AABB entry
}
```

**Solution:**
```cpp
// After: symmetric add/remove — every insertion path has a matching removal path.
void Board::deleteCopperShape(ObjectId id) {
    auto it = shapes_.find(id);
    if (it == shapes_.end()) return;

    const CopperShape& shape = it->second;
    spatialIndexByLayer_[shape.layer()].remove(id);   // mirror of the insert in addCopperShape
    shapes_.erase(it);
}
```

This is a good moment to grep the codebase for every other `spatialIndexByLayer_[...].insert(...)` call site and confirm each has a matching `.remove(...)` on every corresponding deletion path (undo of a shape creation, batch-delete during a Boolean-subtraction cleanup pass, etc.) — a leak found in one deletion path is a strong signal to audit siblings for the same missing-symmetric-call mistake rather than declaring victory after fixing the one reported instance.

**Verification:** Re-run the scripted draw/delete-pour loop (say, 500 iterations) under the CRT debug heap (`_CrtSetDbgFlag`/`_CrtDumpMemoryLeaks`, Part 10 §10.3) and confirm the leak report disappears. Confirm with a second, independent tool — take a Diagnostic Tools heap snapshot before and after the loop and verify the `CopperShape` (and any owned sub-objects) live-instance count returns to its pre-loop baseline, not just "lower than before." Add the scripted repro as a permanent regression test run periodically under ASan's LeakSanitizer in CI, per Part 10's closing recommendation, so a similarly-shaped leak in a different object-graph/spatial-index pairing gets caught automatically.

## TASK6 — Implement nearest-via snap for interactive routing cursor

**Ticket:** "UX ask: while routing, the cursor should snap to the nearest via within a configurable radius (default 0.5mm) as it moves, so users can reliably land exactly on a via without pixel-perfect mouse precision. Needs to run every mouse-move event, so it must be fast — no full-board scans."

**Investigation:** This is a textbook fixed-radius nearest-neighbor query (Part 6 §13, CG21) — the per-layer KD-tree of via centers already exists for other point-query use cases (or, if it doesn't yet, this ticket is the reason to add one), so the task is mostly wiring, plus getting the radius-pruning right so the traversal doesn't waste time exploring far subtrees.

**Solution:**
```cpp
// Illustrative, extends the KD-tree nearest-neighbor sketch from Part 6 §13.
struct SnapResult { bool snapped = false; Vec2 point{}; ObjectId viaId{}; };

void nearestWithinRadius(const KDNode* node, const Vec2& query, double maxRadiusSq,
                          int depth, BestMatch& best) {
    if (!node) return;

    double d = (node->point - query).lengthSquared();
    if (d < best.distSq && d <= maxRadiusSq) {
        best.distSq = d; best.id = node->id; best.found = true;
    }

    int axis = depth % 2;
    double diff = (axis == 0 ? query.x - node->point.x : query.y - node->point.y);
    const KDNode* nearChild = diff <= 0 ? node->left.get()  : node->right.get();
    const KDNode* farChild  = diff <= 0 ? node->right.get() : node->left.get();

    nearestWithinRadius(nearChild, query, maxRadiusSq, depth + 1, best);

    // Prune: only descend the far side if it could contain something both closer
    // AND still within the snap radius.
    if (diff * diff < best.distSq && diff * diff <= maxRadiusSq) {
        nearestWithinRadius(farChild, query, maxRadiusSq, depth + 1, best);
    }
}

SnapResult snapToNearestVia(const KDTree& viaIndexForLayer, const Vec2& cursorWorldPos,
                             double snapRadiusWorldUnits) {
    BestMatch best;
    nearestWithinRadius(viaIndexForLayer.root(), cursorWorldPos,
                         snapRadiusWorldUnits * snapRadiusWorldUnits, 0, best);
    if (!best.found) return {};
    return SnapResult{true, viaIndexForLayer.pointFor(best.id), best.id};
}
```

Wire this into the mouse-move event handler on the active routing layer, calling it every event but relying on the O(log n)-average KD-tree query (rather than any per-frame full scan) to keep it cheap enough for continuous invocation — this is exactly the kind of hot, per-frame call where Part 8's "measure, don't guess" performance discipline applies if it turns out to still be too slow in practice.

**Verification:** Unit-test `nearestWithinRadius`/`snapToNearestVia` directly: a via just inside the radius snaps, a via just outside does not, the nearest of two candidate vias (one closer, one farther, both within radius) is chosen correctly, and an empty layer (no vias) returns `snapped = false` rather than crashing. Add a performance test asserting query time stays roughly flat (O(log n)-shaped, not O(n)) as synthetic via count scales from 100 to 100,000. Manually verify in the running app that moving the cursor near a via during interactive routing visibly snaps within the configured radius and does not snap once you drag outside it.

## TASK7 — Fix a deadlock in a multithreaded incremental DRC worker pool

**Ticket:** "Intermittent hang reported by QA running batch DRC on multi-core CI machines — roughly 1-in-20 runs, never reproduces locally on a single-core VM. No crash, just 0% CPU and the process never returns. Suspect a threading bug in the DRC worker pool introduced by the recent parallel-DRC change."

**Investigation:** No crash and 0% CPU strongly suggests a deadlock (Part 10's taxonomy, Q83/DE21) rather than a data race (which would typically show wrong *results*, not a hang) — and "never reproduces on single-core" is consistent with a genuine lock-ordering issue that only manifests under real concurrent scheduling. Attach a debugger to a hung repro and inspect each worker thread's call stack (Part 10 §10.1/§10.2) — suppose two threads are each blocked trying to acquire a lock the other already holds:

```cpp
// Illustrative: two different lock orders taken by different code paths.
class DrcWorkerPool {
    std::mutex resultsMutex_;
    std::mutex dirtySetMutex_;

    void reportViolation(const DrcViolation& v) {
        std::lock_guard<std::mutex> lockResults(resultsMutex_);
        std::lock_guard<std::mutex> lockDirty(dirtySetMutex_);   // order: results -> dirty
        // ... record violation, mark related objects dirty for re-check
    }

    void requeueDirtyObject(ObjectId id) {
        std::lock_guard<std::mutex> lockDirty(dirtySetMutex_);
        std::lock_guard<std::mutex> lockResults(resultsMutex_);  // order: dirty -> results (INVERTED)
        // ... check if this object's prior violation needs updating
    }
};
```

Two worker threads calling `reportViolation` and `requeueDirtyObject` concurrently, each grabbing its first lock before either gets to its second, deadlock exactly as in Part 15 DE21/Q83 — and it's rare precisely because it needs an unlucky interleaving, which single-core scheduling essentially never produces but real multi-core parallelism occasionally does.

**Solution:** The general-purpose fix, following Part 15 Q84, is to never nest two `lock_guard`s acquired one at a time when the same pair of mutexes might be locked in either order elsewhere — use `std::scoped_lock` to acquire both atomically regardless of argument order:

```cpp
void DrcWorkerPool::reportViolation(const DrcViolation& v) {
    std::scoped_lock lock(resultsMutex_, dirtySetMutex_);   // deadlock-safe regardless of order
    // ... record violation, mark related objects dirty
}

void DrcWorkerPool::requeueDirtyObject(ObjectId id) {
    std::scoped_lock lock(dirtySetMutex_, resultsMutex_);   // safe even with reversed argument order
    // ... check if this object's prior violation needs updating
}
```

If a genuine reason exists to keep the locks separate rather than always taking both together (e.g., most callers only ever need one of them and taking both unconditionally would hurt throughput), the alternative fix is establishing and documenting one fixed global lock order (e.g., "always `resultsMutex_` before `dirtySetMutex_`, everywhere, no exceptions") and auditing every acquisition site against it — `scoped_lock` is generally the more robust choice since it doesn't rely on every future contributor remembering and honoring an unenforced convention.

**Verification:** Because this bug is timing-dependent, a single passing test run proves little — run the batch-DRC repro workload in a loop (hundreds of iterations) under Thread Sanitizer (`-fsanitize=thread`, a close cousin of ASan/UBSan for concurrency bugs) if available for the platform, which can flag lock-order inversions statically-ish (by observing acquisition order across runs) even without hitting the exact deadlock timing. Also run the original stress repro a large number of times on multi-core CI hardware specifically (not a single-core dev VM) to build confidence the specific interleaving that caused the hang can no longer occur. Add a regression note in the test plan calling out that this class of bug needs multi-core CI execution to have any chance of catching a recurrence.

## TASK8 — Add a cleanup pass for degenerate slivers after pour Boolean subtraction

**Ticket:** "Rendering bug: some ground-pour shapes show thin, flickering sliver artifacts near where multiple keepouts and other-net clearances overlap. Geometry team suspects it's floating-point error compounding through the chained Boolean subtraction that generates the pour. Add a cleanup pass and verify the artifacts disappear."

**Investigation:** This matches Part 6 §16's explicitly-called-out "the big one" pitfall precisely: each Boolean subtraction's output vertices (edge-intersection points) feed into the next operation as input, and per-step floating-point error compounds into visible near-zero-area sliver polygons and near-duplicate vertices after enough chained operations. Confirm by instrumenting the pour-generation pipeline to dump intermediate polygon vertex counts/areas after each subtraction step — look for a step where a suspiciously small-area piece first appears.

**Solution:** Add an explicit, mandatory cleanup pass run after every Boolean chain (not as a one-off patch at the specific site that happened to trigger the bug report):

```cpp
// Illustrative cleanup pass, run after the full keepout/clearance subtraction chain.
namespace geom {

// Snap vertices within snapEpsilon of each other to a single shared coordinate,
// collapsing near-duplicate points introduced by chained intersection math.
void snapNearCoincidentVertices(PolygonWithHoles& poly, double snapEpsilon) {
    auto snapRing = [&](Ring& ring) {
        for (std::size_t i = 0; i < ring.size(); ++i) {
            std::size_t next = (i + 1) % ring.size();
            if ((ring[next] - ring[i]).length() < snapEpsilon) {
                ring[next] = ring[i];   // collapse the near-duplicate onto its neighbor
            }
        }
        ring.erase(std::unique(ring.begin(), ring.end()), ring.end());
    };
    snapRing(poly.outer);
    for (auto& hole : poly.holes) snapRing(hole);
}

double ringArea(const Ring& ring) {   // shoelace formula, CG29
    double sum = 0.0;
    for (std::size_t i = 0; i < ring.size(); ++i) {
        std::size_t next = (i + 1) % ring.size();
        sum += ring[i].x * ring[next].y - ring[next].x * ring[i].y;
    }
    return std::abs(sum) * 0.5;
}

std::vector<PolygonWithHoles> cleanupPourResult(std::vector<PolygonWithHoles> pieces,
                                                 double snapEpsilon, double minAreaThreshold) {
    std::vector<PolygonWithHoles> cleaned;
    for (auto& piece : pieces) {
        snapNearCoincidentVertices(piece, snapEpsilon);
        if (ringArea(piece.outer) >= minAreaThreshold) {   // drop degenerate slivers entirely
            cleaned.push_back(std::move(piece));
        }
    }
    return cleaned;
}

} // namespace geom
```

```cpp
// At the pour-generation call site:
auto rawResult = geom::booleanSubtract(pourBoundary, allObstructions);
auto cleanResult = geom::cleanupPourResult(std::move(rawResult),
                                            /*snapEpsilon=*/0.001 /*mm*/,
                                            /*minAreaThreshold=*/0.0001 /*mm^2*/);
```

Choose `snapEpsilon` and `minAreaThreshold` relative to the design's actual working units and manufacturing precision (per Part 6's recurring floating-point guidance), not an arbitrary constant — too large a threshold risks silently dropping legitimately small-but-real pour fragments (e.g., a narrow but electrically meaningful sliver of copper between two closely-spaced keepouts).

**Verification:** Regenerate the pour on the reported board and visually confirm the flickering sliver artifacts are gone (a `verify`-skill-style end-to-end check, not just a unit test). Add a unit test constructing a synthetic Boolean-subtraction chain deliberately engineered to produce a known near-zero-area sliver (e.g., two nearly-collinear subtraction boundaries) and assert `cleanupPourResult` removes it while preserving a separately-included, legitimately-sized polygon in the same input. Confirm the cleanup pass doesn't over-aggressively remove real geometry by running it against an existing large regression-suite board set and diffing total pour area before/after — a large, unexpected area drop would indicate the threshold is too aggressive.

## TASK9 — Implement length-matching (serpentine) target-length calculation

**Ticket:** "Feature request from the routing team: given a group of traces meant to be length-matched (e.g., a DDR data bus), compute each trace's actual routed electrical length and report how much serpentine detour length needs to be added to each shorter trace to bring the whole group within a configurable tolerance of the longest member. This feeds the interactive length-tuning tool."

**Investigation:** Per Part 6 §1's note on trace geometry, "length" here means the actual routed path length of a polyline (sum of segment lengths, and — if the trace includes arcs — arc length, not just straight-line pin-to-pin distance), not the Euclidean distance between endpoints. Review how `Trace` stores its geometry (an ordered vertex list, Part 3 §2) to confirm the accumulation approach.

**Solution:**
```cpp
// Illustrative — computes routed electrical length and required tuning length per trace.
double routedLength(const Trace& trace) {
    double total = 0.0;
    const auto& verts = trace.vertices();
    for (std::size_t i = 0; i + 1 < verts.size(); ++i) {
        total += (verts[i + 1] - verts[i]).length();
    }
    // If the trace stores arc segments distinctly, add their arc length here too:
    for (const auto& arc : trace.arcSegments()) {
        total += std::abs(arc.sweepAngleRadians) * arc.radius;
    }
    return total;
}

struct TuningNeeded { ObjectId traceId; double currentLength; double additionalLengthNeeded; };

std::vector<TuningNeeded> computeLengthMatchingTargets(const std::vector<Trace*>& group,
                                                        double toleranceMm) {
    std::vector<double> lengths;
    lengths.reserve(group.size());
    for (const Trace* t : group) lengths.push_back(routedLength(*t));

    double target = *std::max_element(lengths.begin(), lengths.end());  // match to the longest member

    std::vector<TuningNeeded> results;
    for (std::size_t i = 0; i < group.size(); ++i) {
        double deficit = target - lengths[i];
        if (deficit > toleranceMm) {
            results.push_back({group[i]->id(), lengths[i], deficit});
        }
        // Traces within tolerance of target need no reported tuning.
    }
    return results;
}
```

A subtlety worth flagging to the routing team during implementation: matching every trace to the single longest member is the simplest policy, but some workflows prefer matching to a specified target length (allowing the longest trace itself to also need trimming/rerouting) rather than always treating "longest as-routed" as authoritative — confirm which policy the feature actually wants before finalizing the interface, since it changes the function's contract, not just its implementation detail.

**Verification:** Unit-test `routedLength` against traces with known, hand-computed lengths (a straight two-point trace, a right-angle two-segment trace, a trace including a 90° arc with a known radius) to confirm the accumulation is correct including the arc-length term. Unit-test `computeLengthMatchingTargets` with a synthetic bus group where lengths are known exactly, asserting: the longest member gets zero additional length needed, shorter members get the correct deficit, and a member already within tolerance is excluded from the results. Manually verify in the app that running the tool against a real DDR bus test board produces additional-length values consistent with what the existing (manual) length report shows for the same board, as a cross-check against a trusted independent source of truth.

## TASK10 — Diagnose and fix a false-positive DRC clearance violation from a unit-conversion bug

**Ticket:** "QA (mirrors the scenario in Part 10 §10.14 Scenario B, now assigned as your fix): DRC flags a clearance violation between two traces on a specific test board that are visually obviously far enough apart. Reproduces 100% on that board, only for boards using a particular units/precision configuration. Find the root cause and fix it, with a regression test that would have caught this."

**Investigation:** Following Part 10 Scenario B's exact runbook: reproduce locally (deterministic, so straightforward), set a conditional breakpoint in the clearance-check function scoped to the two specific offending nets, and step through the distance calculation. Suppose the computed spacing comes out at 3.2 mils against a required 5, while the traces visually look like roughly 8 mils apart — meaning the *input coordinates* feeding the check are wrong, not the comparison logic itself. A data breakpoint on one trace's endpoint coordinate field, set from board-load time and left active through a full DRC run, reveals the write happens inside a units-normalization routine invoked well before DRC starts:

```cpp
// Illustrative root cause: truncating cast during unit conversion.
// Board stored in 0.1-micron database units; this board's source file used
// a legacy micron-precision unit that needs conversion to the internal unit.
int32_t convertMicronsToDbUnits(double microns) {
    return static_cast<int32_t>(microns * 10.0);   // BUG: truncates instead of rounding
}
```

For a coordinate like `12.34` microns, the intended database-unit value is `123.4`, which should round to `123`, but the specific input pattern for this board's precision setting produces values like `123.96` truncating down to `123` when it should round to `124` — a small, seemingly negligible per-coordinate error, but consistently biased in one direction across every coordinate on the board, and compounding enough (across several coordinates contributing to one clearance measurement) to produce a spurious few-mil discrepancy exactly matching the false-positive violation's magnitude.

**Solution:** Replace the truncating cast with proper rounding, and — since this is a numeric-correctness bug in a hot geometry path — consider whether UBSan's `-fsanitize=undefined` would have caught related truncation-adjacent issues automatically:

```cpp
#include <cmath>

int32_t convertMicronsToDbUnits(double microns) {
    return static_cast<int32_t>(std::lround(microns * 10.0));   // round-to-nearest, not truncate
}
```

Audit for sibling bugs: grep the codebase for other `static_cast<int32_t>(... * ...)`-shaped unit-conversion call sites, since a truncation bug found in one conversion routine is a strong signal the same copy-pasted or independently-reinvented pattern exists elsewhere (echoing Task 5's "audit siblings" discipline).

**Verification:** Re-run the exact QA repro board and confirm the false-positive violation disappears. Add a unit test for `convertMicronsToDbUnits` covering values that specifically exercise the truncation-vs-round boundary (e.g., `x.95` microns inputs that truncate to the wrong value but round to the right one) — this is the regression test that "would have caught this," per the ticket's explicit ask, and it should fail against the old implementation and pass against the fix, which is worth confirming by temporarily reverting the fix locally and re-running the new test. Add the specific board and units/precision configuration from the QA report to the permanent DRC regression suite. Finally, per Scenario B's closing recommendation, evaluate adding this coordinate-conversion path to the sanitizer-enabled CI test tier (`-fsanitize=undefined`) so a similar silent-truncation class of bug in a different conversion routine is caught automatically before it ever reaches QA again.

---

## Chapter Checklist

Before moving on, confirm your own pass through this chapter hit every count: **100** questions in Section 1 (Q1-Q100), **50** exercises in Section 2 (DE1-DE50), **30** problems in Section 3 (CG1-CG30), **20** questions in Section 4 (PCB1-PCB20), **20** questions in Section 5 (ARCH1-ARCH20), and **10** tasks in Section 6 (TASK1-TASK10) — 230 items in total. If you worked this chapter as a genuine self-test rather than reading straight through, you now have a reasonably complete picture of where your gaps are; go back to whichever earlier Part covers them.
