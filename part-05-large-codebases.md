---
---
# Part 5 — Navigating and Contributing to Large Codebases

You have spent your academic career, and probably your internship prep, writing programs you could hold in your head. A few hundred lines, maybe a few thousand, all authored by you, all fresh in your memory. That skill does not disappear here, but it stops being sufficient on roughly your second day.

A codebase like Allegro's — decades old, multiple millions of lines of C++, contributed to by hundreds of engineers who joined and left over a span longer than most of them have been programmers — cannot be held in anyone's head. Not the architects', not the twenty-year veterans'. Everyone who works effectively in a codebase like this has, consciously or not, replaced "know the whole system" with "know how to quickly find and safely change the part of the system I need." This chapter is about building that second skill.

## 1. Reading Unfamiliar Code

You will spend far more time reading code than writing it — realistic estimates in mature codebases put the ratio at 10:1 or higher. Reading is a skill you can get deliberately better at. Some concrete techniques:

**Start from an entry point, not a file.** Don't open a random class and start reading top to bottom. Pick something concrete and observable — a menu command, a keyboard shortcut, a public API function, a failing test — and follow *it*. If you're trying to understand how the DRC (Design Rule Check) engine flags a clearance violation, don't start by reading the geometry library. Start by running DRC in the UI, watching a violation appear, and asking "what code path produced this marker?"

**Outside-in vs. inside-out reading.** These are two legitimate, complementary strategies:

- *Outside-in*: Start at the entry point (a UI callback, a command handler) and step downward through each function call, only descending into a function when you need to understand what it actually does. This is good when you're trying to understand a *behavior* — "why does this net highlight red?"
- *Inside-out*: Start at a low-level utility or data structure (say, a `Polygon` or `LayerStack` class) and read its public interface, its invariants, and its handful of callers, without following any of them further. This is good when you're trying to understand a *building block* you'll be reusing.

New engineers often default to outside-in because it feels like "following the story," but inside-out is frequently faster when your actual task is "I need to add a field to this data structure" — you don't need the whole story, you need to know who touches this object.

**Trace one concrete user action end-to-end, once.** Pick the single most common action in the module you're about to touch (for a board editor, that might be "user drags a trace") and trace it from mouse-down event to database mutation to redraw. Do this once, thoroughly, with a notebook. You are building a mental map of the layers described in Section 2, and that map will keep paying off long after this specific trace is forgotten.

**Use the debugger as a reading tool, not just a bug-finding tool.** This is the single highest-leverage habit you can build in your first month. Set a breakpoint at the entry point of the function you're studying, run the real application, and step through with the debugger open next to the source. Watching the actual values of `m_layer`, `m_netId`, and `pathList.size()` change as you step is a vastly faster way to build a correct mental model than reading the same code silently and imagining what it does. In particular:

- Step *over* functions you already understand or don't currently care about; step *into* ones you don't.
- Use conditional breakpoints (`i == 47`, `netName == "GND"`) to skip past the boring 46 iterations and land exactly where things get interesting.
- Watch windows and the call stack pane tell you as much as the source file — read them together.

**Read history, not just structure.** `git blame` (or your Perforce/Helix equivalent, `p4 annotate`) on a confusing block of code often surfaces the commit that added it, and that commit's message or linked ticket frequently explains the "why" that the code itself doesn't. A function that looks over-defensive, or that special-cases what seems like an impossible input, was very often written that way because of a real customer bug — the commit history is the only place that context survives. Before you "simplify" something that looks redundant, check its history.

**Treat existing unit tests as documentation.** In a codebase this old, the tests next to a class are frequently the *only* up-to-date, executable description of what that class is supposed to do — comments rot, tests (if they're run in CI) cannot lie about current behavior without immediately failing. If you want to know what `TraceRouter::snapToGrid()` is contractually supposed to do at a boundary condition, look for `TraceRouterTest.SnapToGridAtBoundary` before you look for a design doc.

## 2. Dependency Graphs

Every large system has a dependency graph whether or not anyone drew it: which modules `#include` or link against which other modules. The *direction* of that graph is one of the most important structural properties of the codebase, for a very unglamorous reason: it determines what breaks, and what has to recompile, every time you touch a file.

A healthy layered system looks roughly like this:

```mermaid
graph TD
    UI["UI Layer<br/>(dialogs, views, commands)"]
    APP["Application Logic<br/>(design rules, routing, editing operations)"]
    CORE["Core / Geometry<br/>(board database, shapes, layers, nets)"]
    UTIL["Utilities<br/>(strings, containers, math, file I/O primitives)"]

    UI --> APP
    APP --> CORE
    CORE --> UTIL

    style UI fill:#4a6fa5,color:#fff
    style APP fill:#5b8c5a,color:#fff
    style CORE fill:#b08d57,color:#fff
    style UTIL fill:#7a7a7a,color:#fff
```

The rule that keeps this healthy: **a lower layer must never depend on a layer above it.** `Core/Geometry` must never `#include` anything from `UI`, and ideally shouldn't even know the UI exists. This isn't aesthetic purity — it has three very concrete payoffs:

1. **Reusability.** The geometry engine can be used by a batch/headless tool, an automated regression runner, or a future different front-end, only if it has no idea a UI exists.
2. **Testability.** You can unit-test core geometry logic without spinning up a windowing system, a license manager, or a rendering context — which is the difference between a test that runs in 10 milliseconds and one that can't run in CI at all.
3. **Build time and blast radius.** In large C++ codebases, dependency direction *is* compile-time. If `Core` depended on `UI`, then touching a dialog box header could force a rebuild of the geometry engine, which forces a rebuild of everything built on the geometry engine — potentially the whole product. Keeping dependencies flowing one direction keeps changes local.

A circular dependency (module A depends on B, and B depends back on A, even indirectly through three other modules) is one of the most expensive mistakes to leave uncorrected in a large codebase, because it means A and B can never be compiled, tested, versioned, or reasoned about independently — they are effectively one giant module wearing two name tags.

**How to actually see the graph**, rather than guess at it:

- **Build system introspection.** Modern build systems (CMake with `--graphviz`, Bazel's `bazel query --output=graph`, or even parsing `.vcxproj`/makefile dependencies) can emit the *actual* linked dependency graph, not the aspirational one from an architecture diagram. Run this occasionally on the module you're about to touch — it's common to find "aspirational" layering docs that no longer match reality.
- **Include-what-you-use thinking.** Even without the formal `include-what-you-use` tool, adopt its mindset: a file should `#include` exactly what it directly uses, and nothing it merely gets transitively through another header. When you find yourself needing a UI header inside a core geometry file just to get *one* helper function, that's a design smell worth flagging, not silently working around.
- **Ask "which direction does this arrow point?" before adding a new call.** The single most common way layering erodes over twenty years is one engineer, under deadline pressure, adding one convenient reverse-direction call ("I'll just have the geometry class pop up this warning dialog directly, it's easier"). Multiplied by hundreds of engineers over decades, this is exactly how large codebases end up with tangled dependency graphs that no one intended and no one is happy about. Don't be that commit.

## 3. Layered Architecture in Practice

The layering above isn't just a diagram — it's a discipline, and the practical case for it in an EDA product is:

- **Correctness isolation.** A bug in how a dialog box lays out its widgets cannot corrupt board geometry, because the UI layer can only *call into* geometry, never the reverse — geometry code has no way to reach up and be affected by UI state.
- **Parallel team velocity.** Different teams can own different layers and ship independently as long as the interface between layers (not the internals) stays stable. The routing team and the DRC team can both be mid-refactor simultaneously without stepping on each other, provided neither breaks the core geometry API they both sit on top of.
- **Compile-time blast radius**, worth restating concretely: touch a widely-depended-on low-level header (say, the core `Point` or `LayerId` type) and in a codebase this size you may trigger a rebuild that touches thousands of translation units and takes a long time, even on a well-provisioned build farm. Touch a leaf-level dialog box class and you rebuild that one file and relink one binary. Experienced engineers develop an instinct for "how expensive is this change to make," and dependency depth is a huge factor in that instinct — it directly affects how many times a day you can iterate.

A practical corollary: when you're deciding where new code belongs, ask "what does this *need to depend on* to do its job?" and put it in the lowest layer that satisfies that. A validation routine that only touches geometry data belongs in the geometry layer even if today it's only ever called from one dialog — because tomorrow it may be needed from the batch DRC runner too, and you don't want to have to extract it under pressure later.

## 4. Naming Conventions

You will see several generations of naming style coexisting in the same file, sometimes the same function, in a codebase old enough to have been through multiple official style guides. It's common to see:

| Convention | Example | Where you'll typically see it |
|---|---|---|
| Hungarian-ish member prefix | `m_layerCount`, `m_pNext` | Older classes, C++ from the 90s/2000s era |
| Leading underscore members | `_layerCount` | Some modules, some external contributions |
| Trailing underscore members | `layerCount_` | Google-style-influenced newer modules |
| PascalCase types, camelCase functions | `class LayerStack { void addLayer(); }` | Common enterprise C++ default |
| snake_case throughout | `layer_stack.h`, `add_layer()` | Newer modules, or code with STL-heavy influence |
| Namespace-per-module | `namespace pcb::geometry { ... }` | Larger, more recently designed subsystems |

None of these is objectively correct, and arguing for your preferred one in a PR review is rarely a good use of anyone's time. **The rule that matters is: match the surrounding code's existing convention, not your personal preference.** If you're adding a method to a class that uses `m_` prefixes and Hungarian-ish naming throughout, use `m_` prefixes for the member you add, even if you'd never choose that style greenfield. Consistency *within a file or module* is worth more than any individual convention being "better" — a reader's ability to instantly recognize "this is a member variable" or "this is a parameter" without re-deriving it every time is the entire point, and mixed conventions inside one file destroy that. Save your opinions about style for greenfield modules or an actual style-guide discussion, not for a one-line addition to fifteen-year-old code.

## 5. Code Ownership

At the scale of a codebase like this, "everyone owns everything" quietly becomes "no one owns anything" — reviews get rubber-stamped by whoever's free, subtle domain mistakes slip through because the reviewer doesn't actually know the module, and when something breaks in production, tracking down who actually understands the affected code becomes its own investigation.

The fix most large C++ shops converge on is some form of explicit ownership: a `CODEOWNERS`-style file mapping directories or modules to individuals or teams, or — less formally — a well-known "who's the expert on the autorouter" tribal knowledge that new hires are told explicitly in onboarding (consider this that notice, for whatever module you land on). The point of ownership is not gatekeeping or ego; it's:

- **Review routing.** Your pull request against the DRC engine should be seen by someone who actually understands DRC's constraints, not just whoever has review bandwidth.
- **Accountability without bureaucracy.** When a regression surfaces in polygon boolean operations, there's a fast, obvious answer to "who do we loop in," rather than a scramble.
- **Institutional memory.** Owners accumulate the "why" behind non-obvious decisions (see Section 1's point on git blame) — they're a shortcut to context that would otherwise take you days to reconstruct from history alone.

As an intern, find out early who owns the module you're assigned to, introduce yourself, and default to looping them into anything nontrivial you touch there — even when the process doesn't strictly require it.

## 6. Logging

In a shipped desktop CAD application, you frequently cannot attach a debugger to a customer's machine when something goes wrong on their board with their design data. Logging is often your *only* window into what happened, which makes it a first-class engineering concern rather than an afterthought sprinkled in during debugging.

Mature logging setups distinguish **levels** — typically `trace` (extremely verbose, off by default, for deep local debugging), `debug` (developer-facing detail, usually off in shipped builds), `info` (significant, expected events — "design opened," "DRC run started"), `warn` (recoverable oddities worth knowing about — "layer stack has an unusual gap"), and `error` (something failed and the user is affected).

It's worth separating two audiences your logs serve, because they want different things:

- **Developer-facing logging** is dense, technical, and assumes source-code familiarity — it might log internal object IDs, exact function names, and raw data structure state. This is what you reach for while actively debugging locally, usually at `trace`/`debug` level.
- **Field-diagnostic logging** is what ships enabled (typically `info`/`warn`/`error`) in the customer's build and gets attached to a support ticket. It has to be intelligible to a support engineer who has never read the source, needs to be safe to send to Cadence (no accidental dump of a customer's proprietary design data beyond what's necessary), and needs to reliably capture enough context — file being processed, operation attempted, relevant IDs — to let an engineer reconstruct a customer's failure *without* a live repro.

When you add a log line, ask which audience it's for, and set the level accordingly. A `trace`-level line accidentally shipped at `info` floods field logs with noise; an important failure logged only at `debug` means it silently vanishes from every customer diagnostic bundle that matters.

## 7. Assertions vs. Validation vs. Exceptions

These three mechanisms look similar (they all "check something and react if it's false") but serve fundamentally different purposes, and confusing them is a common and costly mistake in C++ codebases.

- **`assert()`** (or a project's custom assertion macro) encodes an *invariant that should be logically impossible* if the rest of the code is correct — "this pointer is non-null because we just checked it two lines up," "this index is in bounds because the caller guarantees it." Assertions are a debugging and documentation tool for *programmer errors*, and critically, they are typically **compiled out entirely in release builds** (classic `assert()` compiles to nothing when `NDEBUG` is defined). That means you must never rely on an assertion to protect against something that can actually happen at runtime with real user data — if it can happen, it will happen in the release build with the assertion silently absent, and now you have undefined behavior instead of a clean crash.
- **Runtime/input validation** must run in *every* build, always, because it's guarding against conditions that are entirely expected to occur — a malformed file from disk, a network response, a user typing invalid input, a corrupted design file from an older or newer version of the tool. This is `if (!isValid(x)) { return Error; }`, not `assert(isValid(x))`.
- **Exceptions** are one mechanism for propagating a validation failure (or any error) up to a caller who can meaningfully handle it, particularly across layers where returning an error code at every level would be unwieldy. Many large C++ codebases — including plenty of EDA tools — use exceptions sparingly and deliberately (e.g., for file-parsing failures, not for routine control flow) due to historical performance concerns and the difficulty of guaranteeing exception safety across a codebase with decades of pre-existing code that wasn't written with exceptions in mind. Know your module's convention before reaching for `throw`.

Concretely: if you're parsing a customer's board file and encounter a corrupt record, that's validation — return an error, log it, surface a message to the user. If you're indexing into a layer array with an index your own code computed three lines earlier, and it should mathematically always be in range, that's an assertion — it exists to catch a *bug in your logic*, not a bad input.

## 8. Debugging Strategy

Effective debugging in a large codebase is systematic, not inspired guesswork. A reliable sequence:

1. **Reproduce reliably.** An intermittent, unreliable repro is not yet a debuggable bug — chasing it wastes time and produces false "fixes." Invest in a deterministic reproduction first, even if that means writing a small script or test case that reliably triggers it.
2. **Minimize the repro.** Strip the reproduction down to the smallest input and smallest sequence of steps that still triggers the bug — a huge customer board file with an obscure geometry corruption is much harder to debug than a five-shape test file demonstrating the same failure. This step alone frequently makes the bug's cause obvious.
3. **Bisect.** If the bug is a regression (it used to work), binary-search over commit/changelist history to find the exact change that introduced it — most version control systems support this directly (`git bisect`, or a manual binary search over Perforce changelists). If it's not a regression but a complex code path, bisect over *code*, not history: comment out or short-circuit half the suspect logic and see if the bug persists, narrowing the search space by half each time, the same way you'd binary search an array.
4. **Form a hypothesis before you dive back into the debugger.** "I think the polygon union is producing a degenerate edge when two layers share an exact boundary" is a hypothesis you can test. "Let me just start stepping through and see" is not — it works eventually but is far slower than directed investigation.
5. **Verify with the debugger and logs, not assumption.** Set a breakpoint or watch right at the point your hypothesis predicts something goes wrong, and confirm it. If you're wrong, that's fine — you've eliminated a hypothesis and learned something real about the system; form the next one.
6. **Fix at the root cause**, not the symptom. In geometry-heavy code especially, it's tempting to special-case away a crash without understanding why the invalid state arose in the first place — resist this, because the same root cause usually resurfaces elsewhere in a different disguise.
7. **Add a regression test that fails before your fix and passes after.** This is not optional in a codebase this size. Without it, there is nothing stopping the exact same bug from being silently reintroduced in eighteen months by someone (possibly you) who has never heard of this incident.

## 9. Code Reviews

"Does it compile and pass CI" is the floor, not the review. A good reviewer — and a good review to receive — is also checking:

| Signal (worth raising) | Noise (usually skip, or mention lightly) |
|---|---|
| Logic error in an edge case (empty net, zero-width trace, degenerate polygon) | Personal stylistic preference already covered by the linter/formatter |
| Missing or inadequate test coverage for the new behavior | Variable naming that's fine but not what the reviewer would personally pick |
| A change that silently alters on-disk file format compatibility | Minor rewording of a comment that was already clear |
| Performance regression in a hot path (e.g., an O(n²) added to per-shape DRC processing) | Whitespace/formatting nitpicks a formatter should catch |
| An API change that breaks other callers elsewhere in the codebase | Bikeshedding on naming when the existing convention is already followed |
| Backward compatibility with older saved design files | Restructuring unrelated to the PR's purpose ("since you're here, also...") |

As an intern **giving** feedback: focus on questions over pronouncements early on ("what happens if `layerList` is empty here?" rather than "this is wrong"), and know that flagging something you don't understand yet ("I don't follow why this needs a lock — can you help me understand?") is valuable review, not a weakness — reviewers who are new to a module often catch things experts have stopped questioning.

As an intern **receiving** feedback: treat review comments as being about the code, not you, and assume competence and good intent on the reviewer's part even when a comment feels blunt — in a fast-moving review queue, terseness is usually about time pressure, not judgment. Push back with evidence and reasoning when you disagree (a benchmark, a test that demonstrates correctness, a citation of the existing convention) rather than either capitulating silently or getting defensive. If a reviewer flags something you don't understand, ask — that's what the review is for, and it's far cheaper to ask now than to guess wrong.

## 10. Refactoring

Legacy code accumulates cruft, and refactoring is how you pay that down — but refactoring in a codebase this large and this depended-upon carries real risk, so it has to be disciplined:

- **Small, behavior-preserving steps.** A refactor should never change behavior; if you find yourself wanting to both restructure a class *and* fix a bug in it, do those as two separate commits/reviews, not one. Mixing them makes both harder to review and impossible to safely revert independently.
- **Well-tested before you start.** If the code you're about to refactor has no tests, write characterization tests first (see Section 14) so you have a safety net that tells you the moment your "pure refactor" accidentally changed behavior.
- **Prefer many small commits over one giant rewrite.** A thousand-line "rewrite the router" PR is nearly unreviewable and, in a codebase depended on by other in-flight work, likely to cause painful merge conflicts and destabilize other people's work for weeks. A sequence of ten small, individually-reviewable, individually-revertible changes achieves the same end state far more safely.
- **The Rule of Three.** Don't build an abstraction for a pattern you've seen once, or even twice — premature abstraction in unfamiliar territory usually guesses wrong about what actually varies, and you end up with a "flexible" interface that fits no real use case well. Wait until you (or the codebase) have three concrete instances of a pattern before extracting the shared abstraction; by then you actually know what's genuinely common versus what only looked similar.
- **Refactoring is not free** — it has to be justified against the feature or fix it's enabling. "This code is ugly" alone rarely justifies the review burden and risk of touching a widely-depended-on module; "this code is ugly *and it's actively slowing down the feature I need to add safely*" usually does.

## 11. Regression Testing

In EDA specifically, regression testing carries higher stakes than in most software domains: a silent regression in geometry processing doesn't just crash — it can produce a board design that *looks* fine, passes DRC, and gets fabricated, only for the physical board to fail because a clearance was computed incorrectly. Correctness bugs here can cost a customer a fabrication run, or worse.

This is why EDA regression suites lean heavily on **golden-file (reference-output) comparison testing**: run a known, representative design through the tool, capture the output (geometry, DRC violation list, generated Gerber/ODB++ files, whatever the operation produces), and compare it byte-for-byte or field-for-field against a previously-approved "golden" reference on every change. A typical structure:

- A large corpus of representative input designs, curated over years, covering both common cases and specific historical bug reproductions (every fixed regression tends to permanently add a test case, so the corpus only grows).
- An automated pipeline that runs every corpus design through the current build and diffs the output against golden references, flagging any deviation for human review.
- A deliberate, reviewed process for *updating* a golden reference when a deviation is an intended improvement (e.g., "we fixed a rounding bug, so this trace width legitimately changed by 0.0001mm") versus rejecting it as an unintended regression. Updating goldens without genuine scrutiny is how real regressions quietly become "the new normal" — treat golden updates with the same rigor as the change that caused them.
- Performance regression tracking alongside correctness — a change that's byte-identical in output but suddenly takes 5x longer on a large board is also a regression worth catching automatically.

If you touch geometry, DRC, or file I/O code, assume there is a golden-file suite guarding it, run it locally before you push if you can, and read its failures carefully rather than reflexively updating the golden output — the suite existing at all is a direct, hard-won response to past incidents where a subtle change silently corrupted customer data.

## 12. Feature Development Lifecycle

A nontrivial feature in a codebase like this moves through a fairly standard pipeline, and understanding the pipeline helps you understand *why* review and QA take the time they do:

```mermaid
flowchart LR
    A[Spec / design doc] --> B[Design review]
    B --> C[Implementation]
    C --> D[Code review]
    D --> C
    D --> E[Automated tests<br/>+ regression suite]
    E --> C
    E --> F[QA / manual verification]
    F --> C
    F --> G[Staged rollout<br/>internal dogfood → beta → GA]
    G --> H[Field monitoring<br/>logs, support tickets]
```

Note the feedback loops back into `C` (implementation) — a real feature rarely moves through this pipeline once, cleanly. Design review surfaces edge cases the spec missed; code review surfaces bugs or better approaches; the regression suite catches an unintended geometry change; QA finds a workflow that's technically correct but confusing. Each loop is cheaper the earlier it happens, which is the whole argument for writing a design doc *before* implementing, and for running the regression suite locally *before* sending a PR for human review rather than after.

Staged rollout matters especially for a mature desktop product with a large installed base: a change ships to internal users first, then a beta population, then general availability, precisely so that a subtle regression that slipped through automated testing and QA is caught by a small, informed population before it reaches every customer running production board designs.

## 13. Technical Debt

Technical debt is any place where the current code takes a shortcut — a quick fix, an outdated abstraction, a missing test, a workaround for a since-fixed external limitation — that made sense (or was simply necessary) at the time but now costs extra effort every time someone works nearby. It's not inherently a mistake; deliberately taking on debt to hit a real deadline is a legitimate engineering tradeoff, *as long as it's tracked and eventually repaid* rather than forgotten.

In a codebase over twenty years old, debt accumulates from entirely ordinary sources: APIs designed for constraints (memory, single-core CPUs, screen resolutions) that no longer apply; abstractions built for a product direction that later changed; code written to a since-superseded style guide; "temporary" workarounds for bugs in long-since-upgraded third-party libraries or compilers; and simply the accumulated weight of many well-intentioned local decisions that individually made sense but collectively created inconsistency.

Managing it against feature pressure — the perpetual tension in any product team — typically involves:

- **Making debt visible**, not just felt: filing tickets for known debt so it can be prioritized deliberately rather than existing only as tribal grumbling.
- **Paying it down opportunistically**, tied to work already touching that area (see Section 14's "boy scout rule") rather than exclusively via large dedicated "rewrite" efforts, which are expensive to justify and risky to execute in a shipped product.
- **Prioritizing debt that actively blocks velocity or correctness** (a module so tangled that every change in it takes 3x longer than it should, or a known-fragile area that keeps producing regressions) over debt that's merely aesthetically unpleasant.
- **Resisting the urge to "rewrite it properly"** as a default response to debt — a full rewrite of a battle-tested module discards years of accumulated bug fixes and edge-case handling that isn't written down anywhere except in the existing code, and large rewrites of core systems have a well-earned reputation for running over schedule and introducing new regressions that took the original code years to shake out.

## 14. Working Safely in Legacy Code (Especially Without Tests)

Large swaths of a decades-old codebase predate its current testing culture and simply have no automated tests. That doesn't mean you get to skip caution — it means you build your own safety net before you cut:

- **Characterization tests.** Before changing behavior you don't fully understand, write a test that captures *what the code currently does* (not what it should do) across a representative set of inputs. This isn't a test of correctness — it's a tripwire: if your subsequent change alters that captured behavior unintentionally, the test tells you immediately, even if you never fully understood the code's original logic.
- **Find or create a seam.** A "seam" (the term comes from Michael Feathers' work on legacy code) is a point in the code where you can alter behavior for testing purposes without editing that exact line — e.g., injecting a fake file reader instead of hitting real disk, or a test double for a hardware/license dependency. In old C++ with heavy concrete-class coupling, seams are often scarce; sometimes the smallest safe first step is introducing one narrow interface purely to make a class testable, without touching its actual logic.
- **The boy scout rule, applied narrowly.** "Leave the code a little better than you found it" — rename a genuinely misleading variable, add a comment explaining a non-obvious invariant you just had to reverse-engineer, delete a dead code path you're certain is unreachable. Do this *within the scope of the change you're already making*, not as a license to sprawl into an unrelated rewrite of the file. A PR titled "fix off-by-one in via spacing check" that also renames forty variables and reformats the whole file is not boy-scouting — it's scope creep that makes your actual fix harder to review and risks unrelated regressions.
- **Change the smallest thing that fixes the problem**, and let the rest of the module's debt wait for a moment when it's actually blocking something, per Section 13.

## 15. A Day-One Checklist for a New Module

Putting the above together, here's roughly what an experienced engineer actually does when handed an unfamiliar module for the first time — use this as a literal checklist the first few times a task takes you somewhere new:

1. **Find the owner.** Ask who the subject-matter expert or listed owner is before you write a line of code. A five-minute conversation with them can save days of misreading.
2. **Find the tests.** Read the existing unit and regression tests for the module before the implementation — they're the fastest accurate summary of intended behavior you'll get.
3. **Trace one real, concrete user action through the module in a debugger**, end to end, taking notes on the layers and objects involved.
4. **Check the dependency direction** the module sits in — what does it depend on, what depends on it — before assuming you understand its role in the larger system.
5. **Skim recent history** (`git log`/`p4 changes` on the directory) for the last few months of changes, to understand what's actively in flux versus stable.
6. **Identify the module's naming and structural conventions**, and plan to follow them, not your own preferences.
7. **Make your first change as small as possible.** A tiny, well-reviewed, well-tested first change in a new module teaches you far more about its real constraints than a large one, and costs far less if you get something wrong.
8. **Write or extend a regression/characterization test alongside the change**, even a small one — both to protect your own change and to leave the module slightly more guarded than you found it.
9. **Send it for review expecting to learn**, and read the feedback as free information about a system you're still building a model of, not as a verdict.

None of this is exotic. It's the accumulated, unglamorous discipline of engineers who've been burned by skipping each of these steps at least once. Apply it consistently, and a multi-million-line codebase stops being intimidating and starts being simply large — a very different and much more manageable thing.
