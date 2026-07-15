---
---
# Part 10 — Debugging

## 10.0 Why this chapter matters

Allegro is a multi-million-line C++ codebase that has been evolving since the 1990s. It runs as a native Windows desktop application for most customers, with Linux builds used for batch/headless flows (DRC farms, CI, scripted extraction), regression suites, and some server-side tooling. As an intern, you will spend a surprising fraction of your time not writing new code but chasing down why existing code misbehaves — a crash reported by a customer, a memory leak that only shows up after eight hours of use, a DRC engine that reports a violation nobody can explain.

C++ gives you no safety net. The compiler will happily let you read freed memory, write past the end of an array, or recurse until the stack is gone, and the resulting crash will often occur far away from — and long after — the code that actually caused the problem. Debugging effectively means having a mental model of *what kind* of bug you're chasing (logic bug vs. memory corruption vs. resource exhaustion) and reaching for the right tool for that category. This chapter walks through the tools you'll actually use day to day: the Visual Studio debugger, gdb, sanitizers, Valgrind, static analysis, and crash-dump triage — and then ties them together in three realistic worked scenarios.

## 10.1 The Visual Studio Debugger

Most of your day-to-day interactive debugging on Allegro will happen in Visual Studio, since the primary product ships on Windows. A few fundamentals, beyond "press F5":

**Breakpoints.** Click in the left gutter next to a line, or press `F9` on the current line. A breakpoint pauses execution the instant that line is about to run.

- **Conditional breakpoints**: right-click a breakpoint → *Conditions...* and enter an expression, e.g. `netName == "GND" && layerIndex == 3`. The debugger evaluates this on every hit and only stops when it's true. This is essential when a function is called thousands of times per second (e.g. a hit-test callback during rendering) and you only care about one specific case.
- **Hit count conditions**: same dialog, "Hit Count" — break only on the Nth hit, or every Nth hit. Useful for loops that corrupt state gradually.
- **Function breakpoints**: `Debug → New Breakpoint → Function Breakpoint`, type a function name (e.g. `Cds::Board::DeleteVia`). Breaks the first line inside that function regardless of which file calls it — handy when you know the symptom (a via got deleted) but not which call site triggered it.
- **Exception breakpoints**: `Debug → Windows → Exception Settings` (Ctrl+Alt+E). Check "C++ Exceptions" to break the instant a `throw` happens, before any `catch` unwinds the stack. Also check the Win32 exception categories (access violation, stack overflow) if you want to break at the *first-chance* exception rather than after your top-level handler has already logged a useless generic message.

**Stepping.** `F10` steps over a line (executes function calls without entering them), `F11` steps into (enters the first callable on the line), `Shift+F11` steps out (runs to completion of the current function and stops in the caller). Ctrl-click the "step into" toolbar icon while hovering a specific call on a line with multiple calls to choose exactly which one to step into — useful in dense expressions like `a->GetLayer()->GetNet(idx)->GetName()`.

**Inspecting state.**
- *Locals* window: automatically shows every variable in scope. Expand structs/objects with the arrow; pin a value to keep it visible as you step elsewhere.
- *Autos*: like Locals, but scoped more narrowly to variables used "near" the current line — often less noisy for large functions.
- *Watch windows* (Watch 1–4): type any expression, including function calls (`board->GetViaCount()`) and member access chains. Watches persist across the whole debug session, unlike Locals, so they're better for tracking one value across many breakpoints.
- Hover over any variable in the editor while paused to get a live tooltip with an expandable tree.

**Edit and Continue.** While paused at a breakpoint, you can often edit the source (e.g. fix an off-by-one, add a log statement) and continue execution (`F5`) without restarting the whole debug session — Visual Studio recompiles just the changed function and patches it into the running process. This does not work for all edits (you can't change a function signature or add new member variables while paused), and it's not available for optimized/Release builds or for edits that cross certain optimization boundaries. It's a huge time-saver when you're iterating on a hypothesis fifteen minutes into reproducing a bug and don't want to lose your repro state.

**The Immediate window** (`Debug → Windows → Immediate`, or Ctrl+Alt+I). A live C++-expression evaluator against the paused process. You can call functions (`? board->GetViaCount()`), assign values (`via->m_diameter = 20`), or even call methods with side effects to nudge the program past a bad state and keep debugging forward instead of restarting.

**Data breakpoints** (a.k.a. watchpoints — see §10.8). `Debug → New Breakpoint → Data Breakpoint`, or right-click a variable in the Locals/Watch window → *Break When Value Changes*. You give it a memory address and byte width, and execution stops the instant something writes to that address — regardless of which line of code does the writing. Native (non-managed) data breakpoints in Visual Studio require the address to be valid at the time you set them, so you typically set these while already paused inside the object's constructor or right after allocation.

## 10.2 gdb — the Linux/cross-platform debugger

For headless Linux builds, CI regression failures, and any time you're on a customer's Linux extraction server, you'll use gdb (or an IDE front-end over it, like VS Code's C++ extension). Build with `-g` (debug symbols) and ideally `-O0` (or `-Og`) so the disassembly maps cleanly to source.

```
g++ -g -O0 board_editor.cpp -o board_editor
gdb ./board_editor
```

Core command reference:

| Command | Purpose |
|---|---|
| `break FILE:LINE` / `break FUNC` | Set a breakpoint at a line or function entry |
| `break FILE:LINE if COND` | Conditional breakpoint |
| `run [args]` | Start the program (rerun with same args: just `run`) |
| `next` (`n`) | Step over (execute line, don't descend into calls) |
| `step` (`s`) | Step into |
| `finish` | Run until the current function returns (step out) |
| `continue` (`c`) | Resume execution until next breakpoint/signal |
| `print EXPR` (`p`) | Evaluate and print an expression, e.g. `p via->m_diameter` |
| `backtrace` (`bt`) | Show the full call stack |
| `frame N` | Move to stack frame N to inspect its locals |
| `info locals` | Show all local variables in the current frame |
| `info args` | Show arguments to the current function |
| `watch EXPR` | Set a watchpoint — break when the expression's value changes |
| `list` | Show source around the current line |
| `up` / `down` | Move one frame up/down the call stack |
| `bt full` | Backtrace with locals for every frame |

Since you'll bounce between Windows and Linux constantly on this team, memorize the rough equivalence:

| Task | Visual Studio | gdb |
|---|---|---|
| Set breakpoint | Click gutter / F9 | `break file.cpp:42` |
| Conditional breakpoint | Right-click → Conditions | `break file.cpp:42 if x==5` |
| Run/start debugging | F5 | `run` |
| Step over | F10 | `next` |
| Step into | F11 | `step` |
| Step out | Shift+F11 | `finish` |
| Continue | F5 | `continue` |
| Inspect variable | Hover / Locals / Watch | `print var` |
| Call stack | Call Stack window | `backtrace` |
| All locals | Locals window | `info locals` |
| Data breakpoint | Right-click var → Break When Value Changes | `watch expr` |
| Evaluate expression live | Immediate window | `print` / `call` |

`tui enable` in gdb gives you a split source/command text UI in the terminal if you don't have a GUI front-end handy — useful when SSH'd into a build/CI machine.

## 10.3 Memory Leaks

A memory leak is allocated memory that is never freed and for which the program has lost every pointer that could free it. In a script that runs for two seconds, nobody cares. In Allegro, where a designer routinely leaves the board editor open for an entire eight-hour shift — undoing, redoing, opening dialogs, running DRC passes hundreds of times — even a small per-operation leak compounds. Symptoms: the process's working set climbs steadily in Task Manager over hours; the app eventually becomes sluggish as the OS pages memory out; in the worst case it exhausts available memory and the next allocation throws `std::bad_alloc` or the process is killed by the OS.

Common Allegro-shaped leak sources: a listener/observer registered on a document but never unregistered when a dialog closes, keeping the dialog's entire object graph alive; a raw `new` in an error path that skips the matching `delete`; a `shared_ptr` cycle (two objects each holding a `shared_ptr` to the other, so refcount never reaches zero); a cache keyed by object pointer that's never evicted.

**Tools:**

- **Visual Studio Diagnostic Tools** (`Debug → Windows → Show Diagnostic Tools`, or just start debugging with `Alt+F2`): the *Memory Usage* tab lets you take heap snapshots at two points in time (e.g. "before opening the Via Edit dialog 50 times" and "after closing it 50 times") and diff them. It shows you object counts and total bytes by type, so you can see e.g. "3,400 more `ViaEditDialog` instances alive than before" and jump straight to what's retaining them.
- **CRT Debug Heap**: in debug builds, the MSVC CRT can track every allocation. Add near program start:
  ```cpp
  #define _CRTDBG_MAP_ALLOC
  #include <crtdbg.h>
  ...
  _CrtSetDbgFlag(_CRTDBG_ALLOC_MEM_DF | _CRTDBG_LEAK_CHECK_DF);
  ```
  Then call `_CrtDumpMemoryLeaks()` before exit (or let `_CRTDBG_LEAK_CHECK_DF` do it automatically at process termination). Leaks print to the Output window with file/line if you also `#define _CRTDBG_MAP_ALLOC` before including headers that call `new`. This is coarse but zero-setup and good for catching leaks in unit tests.
- **Valgrind's memcheck** on Linux — see §10.12; run with `--leak-check=full` and it will give you a stack trace for the allocation site of every unreachable block at process exit.
- **AddressSanitizer's LeakSanitizer** (bundled with ASan by default on Linux) reports leaks automatically at process exit — see §10.10.

## 10.4 Heap Corruption

Heap corruption happens when code writes to heap memory it doesn't own: writing past the end of a `new[]`'d array (buffer overrun), writing to an object after it's been `delete`d (use-after-free), or calling `delete` twice on the same pointer (double-free). The defining, maddening symptom is that **the crash happens somewhere completely unrelated to the bug** — you overrun a small buffer, quietly stomp on the heap's internal bookkeeping (or an adjacent, unrelated object's fields), and the program doesn't actually fall over until some later, uninvolved allocation or free touches that corrupted metadata. You'll see crashes inside `malloc`/`free`/`operator new` themselves, or objects whose fields contain garbage that "shouldn't be possible" given the code path that reads them.

Tools, roughly in order of how much you should prefer them:
- **AddressSanitizer** (§10.10) — catches the overrun/use-after-free at the *instant* it happens, with a stack trace, rather than at the later, confusing crash point. This is the single highest-leverage tool for heap corruption bugs. Available on both Windows (MSVC `/fsanitize=address`) and Linux (`-fsanitize=address`).
- **Application Verifier** (Windows-only, from the Windows SDK): attach it to your app (`appverif.exe`, enable the "Heap" check) and it configures the OS heap to add guard pages and page-heap validation, catching many of the same classes of bugs without recompiling, which is useful when you can't easily rebuild with sanitizers (e.g. against a third-party-supplied DLL).
- **Valgrind memcheck** on Linux — slower than ASan but catches uninitialized-memory reads that ASan does not.

## 10.5 Stack Corruption

Two distinct failure modes share the name "stack corruption":

1. **Stack buffer overflow**: writing past the end of a local array or buffer, e.g. `char name[32]; strcpy(name, someLongNetName);`. This overwrites adjacent stack memory — other locals, saved registers, and ultimately the saved return address. If the return address is clobbered, the function's `return` jumps to garbage, producing a crash (or, in security contexts, exploitable control-flow hijack) that appears to happen at a completely unrelated instruction. MSVC's `/GS` flag (on by default in most Allegro build configs) inserts a stack "canary" value before the return address and checks it before returning, converting a silent corruption into an immediate, diagnosable `__fastfail`/`STACK_BUFFER_OVERRUN` — much easier to debug than the alternative.
2. **Stack overflow from unbounded recursion**: a recursive function (common in Allegro's geometry and net-tracing code — e.g. recursively walking a connectivity graph) that never hits its base case, or hits it too late for a pathological input (a board with an unusually large or cyclic net), exhausts the ~1 MB default thread stack and crashes with `STATUS_STACK_OVERFLOW` (Windows) or `SIGSEGV` at a stack address (Linux). The telltale sign in a debugger's call stack is the *same handful of frames repeating hundreds or thousands of times*.

Symptoms to recognize: an access violation whose faulting address is suspiciously close to a stack address range, or a Visual Studio callstack window that shows an obviously-truncated/garbled set of frames (because the frame pointers themselves got corrupted). AddressSanitizer detects stack-buffer overflows the same way it detects heap ones (with `-fsanitize=address`, which also instruments stack "redzones"). For runaway recursion, just read the repeating call stack — it names the recursive function directly.

## 10.6 Core Dumps (Linux)

On Linux, when a process receives a fatal signal (`SIGSEGV`, `SIGABRT`, `SIGFPE`, etc.), the kernel can write its entire memory image to disk as a **core file** — a snapshot you can load into gdb after the fact, exactly as if you were live-debugging the moment of the crash.

Core dumps are usually disabled by default (limit of 0). Enable them for your shell session:

```bash
ulimit -c unlimited          # allow core files of any size, for this shell
ulimit -a                    # confirm it took effect
```

Run the program, let it crash, then find the core file (location/name is controlled by `/proc/sys/kernel/core_pattern` — often just `core` in the working directory, or `/var/crash/...` on some distros). Load it:

```bash
gdb ./board_editor core
(gdb) bt          # backtrace at the moment of the crash — start here
(gdb) frame 3      # jump to a specific frame
(gdb) info locals  # inspect that frame's variables
(gdb) print *this  # dump an object if you're inside a member function
```

Everything you can do live in gdb (except continuing execution — the process is dead, this is a read-only snapshot) works against a core file: `bt`, `frame`, `print`, `info locals`, `list`. This is your primary tool for post-mortem analysis of a crash on a Linux build/CI/DRC-farm machine, and it's the direct analog of a Windows minidump (§10.7).

## 10.7 Crash Analysis on Windows (Minidumps, WinDbg)

Most Allegro customer crash reports arrive as a **minidump** (`.dmp`) — a compact snapshot (typically just stack + register state + loaded module list, not full memory) generated automatically by Windows Error Reporting or by an in-app crash handler when the process faults. You cannot reproduce the customer's exact board file or workflow, so the dump is often your *only* evidence.

Workflow for triaging a crash report with no repro:

1. **Open the dump.** Double-click a `.dmp` in Visual Studio (it opens a summary page with exception type and a "Debug with Native Only" button), or open it in **WinDbg** (`windbg -z crash.dmp` or `windbg -y symbolPath -i imagePath -z crash.dmp`) for finer control and scriptability.
2. **Get symbols matching.** The dump alone is just addresses — you need the exact PDB files that match the exact build the customer ran, or the call stack shows raw hex instead of function names. Point WinDbg/Visual Studio at your internal symbol server: `.sympath srv*C:\symcache*\\allegro-symsrv\symbols` then `.reload /f`. Version mismatch between the dump's binary and your local PDBs is the #1 reason a stack shows garbage — check the build number in the dump's module list against what you're symbolicating with.
3. **Read the exception record.** `!analyze -v` in WinDbg gives an automated first pass: exception code (e.g. `c0000005` = access violation), faulting instruction, and a best-guess "probably caused by" module. Treat the guess skeptically — it's frequently the *symptom* frame, not the root cause, exactly because of the "crash far from the bug" problem described in §10.4.
4. **Read the call stack manually.** `k` (or the Call Stack window in VS) — walk up from the faulting frame. Look for the first frame that's *your* code (not CRT/OS internals) — that's usually where investigation should start. Note the exception type: null-deref access violations (address near `0x0`) point to logic bugs; access violations at wildly invalid addresses (`0xfeeefeee`, `0xcdcdcdcd`, `0xdddddddd`) are recognizable debug-heap fill patterns indicating use of freed or uninitialized memory — that pattern alone tells you "go look for use-after-free," not "go look for a null check."
5. **Cross-reference with version/config.** Check the customer's Allegro version, OS, and any distinguishing details in the bug report (board size, specific command they ran) against your issue tracker for similar recent crash signatures (same faulting module + similar stack).
6. **Form a hypothesis and try to repro locally**, ideally under AddressSanitizer or Application Verifier so that *if* you do reproduce it, you get a precise root-cause report instead of just another dump.
7. **If you can't repro**, add defensive logging or an assertion at the suspected fault site, ship it to a beta/internal build, and ask the customer (or QA) to reproduce with that instrumented build.

## 10.8 Watchpoints (Data Breakpoints)

A watchpoint stops execution the moment a specific memory location's value changes, *no matter which line of code changes it*. This is the single best tool for the classic frustrating bug: "this object's field is getting corrupted somewhere, and I have no idea where." Instead of guessing and sprinkling breakpoints across every function that touches the object, you watch the field directly and let the debugger tell you.

- Visual Studio: pause in a debugger session (e.g. right after the object is constructed), right-click the field in the Watch/Locals window → *Break When Value Changes*. Alternatively `Debug → New Breakpoint → Data Breakpoint` and supply the address (`&via->m_diameter`) and size in bytes.
- gdb: `watch via->m_diameter` (software watchpoint, works anywhere) or, if the debugged target supports hardware watchpoints (most do), gdb will use CPU debug registers transparently, which is far faster than single-stepping.

Practical tip: hardware watchpoints are limited in count (typically 4 on x86/x64) and can only watch a fixed, small number of bytes efficiently — watching an entire large struct or array can silently fall back to slow software watchpoints. Watch the specific field, not the whole object, when you can.

## 10.9 Breakpoints — a Taxonomy

You'll reach for different breakpoint types depending on what you know about the bug:

- **Line breakpoints**: you know the exact line. The default, most common case.
- **Conditional breakpoints**: you know the line but it's hit too often to stop on every time (e.g. inside a per-pixel render loop or per-net DRC check) — add a condition (§10.1/10.2).
- **Function breakpoints**: you know *which function* is involved but not which of its many call sites, or you're looking at a symbol without source open yet.
- **Exception breakpoints**: you know an exception is thrown (or a first-chance access violation happens) but the `catch` that eventually handles it is far away and unhelpful for root-causing — break at the throw site itself.
- **Data breakpoints / watchpoints**: you know *what* is wrong (a value) but not *where* it goes wrong. See §10.8.

## 10.10 AddressSanitizer (ASan)

ASan is a compiler-instrumentation-based runtime checker built into Clang, GCC, and (for native code) recent MSVC. It catches, at the exact moment they occur:

- Heap buffer overflows (read/write past the end of a `new`/`malloc` allocation)
- Stack buffer overflows
- Global buffer overflows
- Use-after-free (heap)
- Use-after-return / use-after-scope (stack)
- Double-free / invalid free
- Memory leaks (via the bundled LeakSanitizer, Linux/macOS by default)

**Enabling it:**

```bash
# Linux/Clang or GCC
clang++ -fsanitize=address -g -O1 board_editor.cpp -o board_editor
./board_editor
```

```
:: Windows / MSVC (Visual Studio 2019 16.9+)
cl /fsanitize=address /Zi board_editor.cpp
```
Or in the IDE: Project Properties → C/C++ → General → Enable Address Sanitizer → Yes.

Typical overhead: roughly 2x slower execution, 2–3x more memory — noticeable but very usable for interactive debugging and for CI test suites; not something you'd ship in a release build.

**Example bug and report.** Consider a simplified via-deletion path with a classic use-after-free:

```cpp
struct Via {
    int diameter;
    int layer;
};

void DeleteViaFromNet(Net* net, Via* via) {
    net->RemoveVia(via);
    delete via;              // via is freed here...
    net->LogLastDeletedDiameter(via->diameter); // ...but still read here
}
```

Compiled and run under ASan, this produces a report along these lines:

```
==12345==ERROR: AddressSanitizer: heap-use-after-free on address 0x60300000eff0
READ of size 4 at 0x60300000eff0 thread T0
    #0 DeleteViaFromNet(Net*, Via*) board_editor.cpp:11
    #1 Board::DeleteSelectedVia() board.cpp:204
    #2 main board_editor.cpp:340

0x60300000eff0 is located 0 bytes inside of 8-byte region [0x60300000eff0,0x60300000eff8)
freed by thread T0 here:
    #0 operator delete(void*) (interceptor)
    #1 DeleteViaFromNet(Net*, Via*) board_editor.cpp:10

previously allocated by thread T0 here:
    #0 operator new(unsigned long) (interceptor)
    #1 Board::CreateVia(...) board.cpp:88

SUMMARY: AddressSanitizer: heap-use-after-free board_editor.cpp:11 in DeleteViaFromNet
```

Notice how precise this is compared to a raw crash: it names the exact read (line 11), the exact free (line 10), and the exact allocation site (`board.cpp:88`) — three facts that, without ASan, you'd otherwise have to reconstruct manually from a confusing later crash.

## 10.11 UndefinedBehaviorSanitizer (UBSan)

UBSan catches operations the C++ standard defines as undefined behavior — cases that often don't crash at all, but silently produce wrong results or become exploitable once the optimizer assumes UB "can't happen" and transforms the code accordingly. It catches:

- Signed integer overflow (`INT_MAX + 1`)
- Division by zero, `INT_MIN / -1`
- Null pointer dereference
- Misaligned pointer access (e.g. casting a `char*` to `int*` without proper alignment)
- Out-of-bounds array indexing on fixed-size arrays (with `-fsanitize=array-bounds`)
- Invalid enum values, invalid `bool` values (any bit pattern other than 0/1)
- Shift amounts ≥ the bit width of the type (`1 << 40` on a 32-bit int)

Enable alongside or independently of ASan (they can be combined):

```bash
clang++ -fsanitize=undefined -g board_editor.cpp -o board_editor
```

A typical hit looks like:

```
board_editor.cpp:47:15: runtime error: signed integer overflow:
2147483647 + 1 cannot be represented in type 'int'
```

This class of bug is especially relevant in Allegro's geometry math (coordinate transforms, area/length accumulation over large boards) where signed overflow or misalignment can silently produce a wrong DRC result rather than a crash — arguably worse, since nobody notices until a board comes back from fab wrong.

## 10.12 Valgrind

Valgrind is a Linux/macOS dynamic-analysis framework; **memcheck** is the tool within it you'll use most. Unlike ASan (compile-time instrumentation), Valgrind runs your *unmodified* binary on a synthetic CPU it emulates, instrumenting every memory access at runtime. Run it as:

```bash
valgrind --leak-check=full --show-leak-kinds=all --track-origins=yes ./board_editor
```

Memcheck catches everything ASan catches (overruns, use-after-free, double-free, leaks) plus one thing ASan does not: **reads of uninitialized memory** (`--track-origins=yes` even tells you the stack trace of *where* the uninitialized value was allocated, not just where it was read). This makes it valuable for chasing "the DRC result differs between two supposedly identical runs" style bugs, which are often caused by an uninitialized field whose garbage value happens to differ between runs.

**ASan vs UBSan vs Valgrind:**

| | Catches | Overhead | Platform | Needs recompile? |
|---|---|---|---|---|
| **AddressSanitizer** | Heap/stack/global buffer overflow, use-after-free, use-after-return, double-free, leaks | ~2x slower, ~2-3x memory | Linux, macOS, Windows (MSVC/Clang) | Yes |
| **UBSan** | Signed overflow, null deref, misaligned access, bad shifts, invalid enum/bool values | ~Low, often <20% | Linux, macOS, Windows (Clang) | Yes |
| **Valgrind (memcheck)** | Everything ASan catches, plus uninitialized-memory reads | 10–30x slower | Linux, macOS (no native Windows support) | No — runs unmodified binaries |

**When to use which:** reach for ASan/UBSan first during day-to-day development and in CI — they're fast enough to run routinely and you rebuild anyway. Reach for Valgrind when you don't have (or don't want) a sanitizer-instrumented build handy, when you specifically suspect an uninitialized-read bug, or when debugging a third-party/vendor `.so` you can't recompile. Do not run Valgrind against interactive, latency-sensitive workflows (rendering a large board live) — the 10-30x slowdown makes it painful; use it against smaller repro cases or batch/headless paths (DRC on a small test board, a unit test) instead.

## 10.13 Static Analysis

Static analyzers find bugs by examining source without executing it, which means they can flag code paths your tests never exercise. On a codebase Allegro's size, static analysis run in CI catches a steady stream of real bugs before they ever reach a customer.

- **clang-tidy**: a linter/static-analyzer built on the Clang frontend. Configurable via `.clang-tidy`; checks span from style (`readability-*`) to genuine bug classes (`bugprone-use-after-move`, `bugprone-integer-division`, `clang-analyzer-core.NullDereference`, `cppcoreguidelines-owning-memory`). Run it locally with `clang-tidy board.cpp -- -std=c++17 -I...` or integrate it into your build so warnings surface in CI.
- **Visual Studio's built-in analyzer**: `Analyze → Run Code Analysis on Solution` (or enable "Run on Build"). Backed by the PREfast/C++ Core Guidelines checker; flags things like uninitialized variable use, resource/handle leaks (`CppCoreGuidelinesViolation` checks), buffer-overrun-prone patterns, and null-pointer-dereference paths it can prove statically.
- **PVS-Studio / Coverity**: commercial, enterprise-grade static analyzers common on large, long-lived C++ codebases like Allegro. They do much deeper interprocedural and whole-program data-flow analysis than clang-tidy's default checks, catching things like: a copy-paste bug where `a == a` was meant to be `a == b`; a resource acquired on one branch but only released on another; suspicious sign-compare or truncation in arithmetic; and dead code that indicates a logic error (a condition that can provably never be true). These tools typically run as a nightly/periodic CI job against the whole codebase rather than on every commit, because a full run can take hours; results show up in a dashboard that gets triaged like a bug queue.

Static analysis complements rather than replaces the runtime tools above: it catches classes of bugs before you ever hit "run," but it also produces false positives that require judgment to dismiss, and it fundamentally cannot catch bugs that depend on runtime state (e.g. "this crashes only when the board has more than 64K vias").

## 10.14 Worked Scenarios

### Scenario A: "The tool crashes when I delete a via — no repro on your machine"

A customer support ticket comes in: deleting a via on a specific board crashes Allegro. They've attached a Windows Error Reporting minidump but, critically, not the board file (NDA-restricted design). You cannot reproduce it locally. Walk it as a runbook:

1. **Open the dump** in Visual Studio or WinDbg. Check the exception type first (`!analyze -v` in WinDbg, or the VS crash summary page). Say it's an access violation reading address `0xcdcdcdcd`.
2. **Recognize the pattern.** `0xcdcdcdcd` is the MSVC debug-heap "uninitialized/freed" fill pattern — this immediately narrows your hypothesis from "generic crash" to "use of freed or never-initialized memory." (See §10.7 step 4.)
3. **Load symbols** matching the exact build/version in the report (`.reload /f` after setting `.sympath`); confirm build number in the module list matches your local PDBs before trusting the stack.
4. **Read the call stack**: top frames are inside CRT/heap internals (expected, since a corrupted heap crashes on the *next* operation, not the bad write itself); the first frame that's recognizably your code is, say, `Net::RecalculateBoundingBox()`, called from `Board::DeleteVia()`. Note that the crash is *not* literally in the delete-via code path itself — consistent with the "crash far from the bug" pattern for heap corruption (§10.4).
5. **Form a hypothesis**: something in the via-deletion path frees an object (maybe a cached bounding-box or a listener) that `RecalculateBoundingBox()` later touches. Read `Board::DeleteVia()` and its call graph for anything getting deleted before later use, or a dangling raw pointer/reference into the via or its net that outlives the delete.
6. **Attempt a local repro**: construct a small synthetic board with a via that has a bounding-box cache and delete it, this time compiled with `-fsanitize=address` (or under Application Verifier if you must stay on the exact production binary).
7. If it reproduces under ASan, you get an exact use-after-free report (as in §10.10) naming the free site and the read site — fix is now mechanical: either null out/reset the cache reference in `DeleteVia()`, or reorder operations so the recalculation happens (or is skipped) before the free.
8. If it does *not* reproduce with your synthetic board, the trigger likely depends on a board-specific configuration (e.g. a specific layer stack, or the via being a member of a differential pair). Add a targeted assertion or logging at the suspected free site, ship an internal/beta build, and ask the customer or a field engineer to run it against the real board — this converts "no repro" into "repro with instrumentation," which usually closes the loop.

### Scenario B: DRC reports a false-positive violation

QA reports that the DRC pass flags a clearance violation between two traces that, visually, are clearly far enough apart. This is a logic/data bug, not a memory-corruption bug, so the tool choice shifts.

1. **Reproduce locally** — this one you almost certainly can, since it's deterministic given the board file and rule set. Load the board, run DRC, confirm the false positive.
2. **Set a conditional breakpoint** in the clearance-check function (e.g. `ClearanceChecker::CheckSpacing`) with a condition matching the two specific nets/objects involved: `netA->GetName() == "CLK_OUT" && netB->GetName() == "GND_PLANE"`. This avoids stopping on the thousands of other (correct) clearance checks the pass performs.
3. **Step through the actual distance calculation** (F10/`next`) and inspect the computed spacing value in the Watch window / `print`. Suppose it computes 3.2 mils when the rule requires 5, but visually the traces look like they're 8 mils apart — the *input coordinates* being fed into the calculation are wrong, not the comparison logic.
4. **Set a data breakpoint / watchpoint** on the specific trace segment's endpoint field (e.g. `&segment->m_endPoint.x`) from the moment the board is loaded, then re-run the whole DRC pass. The watchpoint fires the instant *anything* writes to that coordinate — which might happen during an unrelated earlier pass (e.g. a layer-stackup normalization step or a units-conversion routine) well before DRC even starts.
5. The watchpoint stops inside, say, `UnitsConverter::NormalizeToDatabaseUnits()`, revealing a truncating integer cast that rounds the coordinate incorrectly for boards using a particular unit/precision combination — the real root cause, several call frames and possibly several passes removed from where the *symptom* (the DRC report) appeared. This is exactly why watchpoints matter: line/conditional breakpoints in the DRC code alone would never have led here, because the corruption happens upstream of DRC entirely.
6. Fix the cast, add a regression test board specifically using that unit/precision combination, and consider whether UBSan (`-fsanitize=undefined`) would have caught the truncation/overflow automatically in CI — if so, add that board to the sanitizer-enabled test suite so the class of bug can't silently return.

### Scenario C: The app slowly consumes more memory over an 8-hour session

A field engineer reports that after a full day of use — opening/closing dozens of dialogs, running DRC repeatedly, panning/zooming — Allegro's memory footprint climbs from ~400 MB to over 4 GB and the app becomes sluggish. No crash, just gradual degradation: a classic leak.

1. **Reproduce a compressed version of the workload.** You can't wait eight hours, so write or use an existing UI-automation/scripted-repro that performs one plausible high-frequency operation in a tight loop — e.g. open the Via Edit dialog, change a value, close it, 500 times — while watching memory.
2. **Baseline with Visual Studio Diagnostic Tools.** Start debugging (Alt+F2), open the Memory Usage tab, take a heap snapshot before the loop starts and another after it completes. Diff the two snapshots.
3. **Read the diff.** The tool shows object counts and byte totals by type. If `ViaEditDialog` (or a class it owns, like a data-bound view-model) shows hundreds more live instances than the number of times you actually opened the dialog concurrently (should be 0 or 1, not 500), that's your leak — something is keeping every closed dialog instance alive.
4. **Find the retainer.** Right-click a leaked instance in the Diagnostic Tools object list → "View Paths to Root" (or similar retention-graph view) to see exactly what's holding a reference — commonly an event/listener the dialog registered on the document (`document->AddChangeListener(this)`) that was never unregistered in the dialog's destructor/close handler.
5. **Confirm with the CRT debug heap** as a second signal: build a debug configuration with `_CRTDBG_ALLOC_MEM_DF | _CRTDBG_LEAK_CHECK_DF` set and `_CrtDumpMemoryLeaks()` called at shutdown after running the same scripted loop — the Output window will list the leaked allocations with file/line of the allocating `new`, corroborating the dialog constructor as the source.
6. **If this were a Linux/headless batch tool** instead of the interactive Windows app, the equivalent workflow is `valgrind --leak-check=full --show-leak-kinds=all ./batch_tool <repro args>`, which gives you an allocation-site stack trace per leaked block directly, without needing a two-snapshot diff.
7. **Fix**: unregister the listener in the dialog's destructor (or, better, switch to a weak/scoped subscription pattern that can't be forgotten), then rerun the same scripted 500-iteration repro and confirm the post-loop object count for `ViaEditDialog` returns to zero. Add the scripted repro as a permanent regression test, ideally run periodically under ASan's LeakSanitizer or Valgrind in CI so a similar leak in a *different* dialog gets caught automatically before it ships.

## 10.15 Summary

Match the tool to the failure mode. Interactive logic bugs you can reproduce: Visual Studio or gdb, breakpoints (conditional/function/exception) and watch windows. A value getting corrupted from an unknown location: a watchpoint, every time. Crashes that seem to happen far from their cause: suspect heap or stack corruption, and reach for AddressSanitizer first, Application Verifier or Valgrind if you can't rebuild. A customer crash with no repro: minidump or core file, symbol-matched call stack, form a hypothesis, try to repro under a sanitizer. Memory that grows over hours: Diagnostic Tools' snapshot diff on Windows, Valgrind or LeakSanitizer on Linux. And treat static analysis (clang-tidy, the VS analyzer, PVS-Studio/Coverity) as a standing filter that catches a meaningful share of these bugs before they're ever debuggable at all — the cheapest bug is the one that never runs.
