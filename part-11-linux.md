---
---
# Part 11 — Linux for the Working Software Engineer

## 11.0 Why this chapter exists

Allegro's UI ships on Windows, but a large share of the engineering that keeps it correct and fast happens on Linux: the regression farm, nightly builds, performance labs, and much of your future teammates' daily dev loop. You'll SSH into a build server to chase a Linux-only test failure, read a `perf` profile from the performance team, or get a linker error from a Linux CI job with your name on it. None of this requires becoming a Linux systems programmer — it requires muscle-memory command of about twenty tools. This chapter gives you that as a reference to return to, not something to memorize in one sitting.

## 11.1 The shell: your command center

Linux dev boxes at Cadence default to `bash` (occasionally `zsh`). The shell reads text you type, runs other programs, and wires their inputs/outputs together. A few ideas cover 90% of daily use.

**Pipes (`|`)** send the stdout of one command into the stdin of the next:

```bash
grep -r "AllegroErrorCode" src/ | wc -l
```

**Redirection** sends output to (or input from) a file instead of the terminal:

```bash
make -j16 > build.log 2>&1        # stdout and stderr both to build.log
./run_tests < test_input.txt      # feed a file in as stdin
echo "export PATH=$PATH:/opt/cadence/bin" >> ~/.bashrc   # append, don't clobber
```

`>` overwrites, `>>` appends, `2>` redirects only stderr, `2>&1` merges stderr into wherever stdout is currently going (order matters: put it *after* the stdout redirect).

**Environment variables** are named values every process inherits from its parent shell. `echo $VARNAME` reads one, `export VARNAME=value` sets one for child processes, `env`/`printenv` lists them all. `PATH` and `LD_LIBRARY_PATH` get their own section below (11.16).

**`~/.bashrc`** is a script bash runs every time you open a new interactive shell — where you put `export` lines, aliases, and customizations so you don't retype them:

```bash
# ~/.bashrc
export PATH="$HOME/tools/bin:$PATH"
export EDITOR=vim
alias ll='ls -alF'
alias gs='git status'
alias build='cmake --build build -j$(nproc)'
```

Run `source ~/.bashrc` (or open a new terminal) after editing it — existing shells don't auto-reload it.

**Idioms worth knowing immediately:**

```bash
cd -                 # jump back to the previous directory
!!                    # re-run the last command (sudo !! is the classic "oops, need root")
history | grep cmake  # search your command history
Ctrl-R                # interactive reverse search through history
command1 && command2   # run command2 only if command1 succeeded
command1 || command2   # run command2 only if command1 failed
command1 ; command2    # run both, regardless of success
$(command)             # substitute a command's output inline, e.g. cd $(git rev-parse --show-toplevel)
```

If you're coming from `cmd.exe` or PowerShell: there is no drive-letter concept, everything hangs off a single root `/`, and `~` is shorthand for your home directory (`/home/yourname`).

## 11.2 Quick-reference table

Bookmark this. Every tool below is covered in more detail in its own section.

| Tool | Purpose | Example |
|---|---|---|
| `grep` | search text for a pattern | `grep -rn "PCB_LAYER" src/` |
| `find` | locate files by name/type/age | `find . -name "*.cpp" -mtime -1` |
| `sed` | stream-edit text (substitution) | `sed -i 's/foo/bar/g' file.cpp` |
| `awk` | field-based text processing | `awk '{print $1}' access.log` |
| `make` | run a dependency-driven build | `make -j8 target_name` |
| `cmake` | generate build files from CMakeLists.txt | `cmake -B build -S .` |
| `gdb` | interactive debugger | see Part 10 |
| `objdump` | disassemble / inspect binaries | `objdump -d a.out` |
| `nm` | list symbols in an object/library | `nm -C libfoo.a \| grep Layer` |
| `ldd` | show shared-library dependencies | `ldd ./allegro_pcb` |
| `perf` | CPU/system profiling | `perf record -g ./allegro_pcb` |
| `strace` | trace system calls | `strace -f -e trace=open ./app` |
| `ssh` | remote login | `ssh you@build-server-03` |
| `chmod`/`chown` | change permissions/ownership | `chmod +x run.sh` |

## 11.3 grep — finding patterns in text

`grep` searches file contents for a pattern and prints matching lines. On a codebase with millions of lines it's usually your first move when you don't know where something lives.

```bash
grep -n "AllegroErrorCode" file.cpp        # -n: show line numbers
grep -r "TODO(intern)" src/                # -r: recurse into a directory
grep -ri "deprecated" src/layer/           # -i: case-insensitive
grep -rn -E "class [A-Z][A-Za-z]+Manager" src/   # -E: extended regex (alternation, +, ?, etc.)
grep -rl "NetlistParser" src/              # -l: just filenames that matched, not the lines
grep -rn -w "Layer" src/                   # -w: whole word only, not "LayerStack"
grep -c "ERROR" build.log                  # -c: count matches per file
grep -v "^#" config.ini                    # -v: invert — show non-matching lines
```

Scenario: a bug report references the error string `"Invalid via stack configuration"` and you don't know which file emits it:

```bash
grep -rn "Invalid via stack configuration" --include="*.cpp" --include="*.h" .
```

For huge trees, `ripgrep` (`rg`) is a faster drop-in with the same mental model if installed — `rg -n -i pattern` mostly just works.

## 11.4 find — locating files

`grep` searches file *contents*; `find` searches the filesystem *structure* — names, types, timestamps, sizes.

```bash
find . -name "*.cpp"                        # by name (case-sensitive)
find . -iname "*.CPP"                       # case-insensitive name match
find . -type d -name "build"                # directories named "build"
find . -type f -mtime -1                     # files modified in the last 1 day
find . -type f -mmin -30                     # files modified in the last 30 minutes
find . -name "CMakeCache.txt" -exec rm {} \; # find and act on each match
find . -name "*.log" -size +100M             # log files bigger than 100 MB
find /usr/lib -name "libboost*"              # where is this library actually installed?
```

Internalize the `-exec ... {} \;` pattern: `{}` is replaced by each matched path, `\;` terminates the command (escaped so the shell doesn't eat it). To run one command against *all* matches at once instead of one process per file, use `+`:

```bash
find . -name "*.o" -exec rm {} +
```

Scenario: your incremental build behaves strangely and you suspect stale generated files left over from before a `git pull`:

```bash
find . -name "*.moc" -o -name "*_autogen*" | xargs ls -la
```

## 11.5 sed — stream editing

`sed` applies text transformations line by line, without opening an editor. Its bread and butter is substitution: `s/pattern/replacement/flags`.

```bash
sed 's/foo/bar/' file.txt            # replace first "foo" per line, print to stdout
sed 's/foo/bar/g' file.txt           # replace ALL occurrences per line ("g" = global)
sed -i.bak 's/foo/bar/g' file.txt    # -i: edit in place, keep file.txt.bak as a backup
sed -n '10,20p' file.txt             # print only lines 10-20
sed -i 's/OldClassName/NewClassName/g' src/*.cpp src/*.h   # crude rename across files
```

When to reach for `sed` vs. a proper script: `sed` is great for one-off, line-oriented edits — a quick rename across a few files, stripping trailing whitespace, fixing a line-ending pattern. The moment an edit needs to understand C++ syntax (matching braces, string literals vs. real code, renaming a symbol only at call sites and not in comments), stop — use a real script or a refactoring tool, not a fragile regex. `sed -i` across the whole tree without testing on one file first is a classic way to have a bad afternoon; always dry-run without `-i`, review the diff, then apply.

## 11.6 awk — field-based processing

`awk` treats each line as a record split into whitespace-separated fields (`$1`, `$2`, ... and `$0` for the whole line). It shines on structured, columnar text: logs, `ps` output, CSVs.

```bash
awk '{print $1}' access.log                  # print the first field of every line
awk '{print $1, $NF}' file.txt                # first field and last field ($NF = last)
awk -F: '{print $1}' /etc/passwd              # -F sets the field separator (here, ":")
awk '{sum += $3} END {print sum}' data.txt    # sum column 3, print total at the end
ps aux | awk '{print $2, $11}'                # PID and command name for every process
```

Scenario: your build log has thousands of warning lines and you want to know which source files produce the most:

```bash
grep "warning:" build.log | awk -F: '{print $1}' | sort | uniq -c | sort -rn | head
```

`grep` finds warning lines → `awk` extracts the filename field → `sort`/`uniq -c` counts occurrences → `sort -rn` ranks descending — a typical "pipeline of small tools" solution to a problem that would otherwise need a whole script.

## 11.7 make — the original build automation tool

A `Makefile` describes **targets**, the **dependencies** each target needs, and the **recipe** (shell commands) to build it:

```make
allegro_pcb: main.o layer.o netlist.o
	g++ -o allegro_pcb main.o layer.o netlist.o

main.o: main.cpp common.h
	g++ -c main.cpp

layer.o: layer.cpp layer.h common.h
	g++ -c layer.cpp
```

Run it with `make` or `make allegro_pcb`. The whole reason `make` exists is **incremental rebuilding**: it compares each target's timestamp against its dependencies' and only re-runs a recipe if a dependency is newer. On a codebase the size of Allegro's a full rebuild can take a long time; touching one `.cpp` file should recompile that one file and relink, not rebuild everything — that timestamp-based dependency graph is what makes it possible.

```bash
make -j16          # build with 16 parallel jobs (roughly one per core)
make clean          # usually a target that deletes build outputs
make -n target       # dry run: show what would execute without running it
make VERBOSE=1        # many generated Makefiles support this to show full compile commands
```

You will rarely hand-write Makefiles for Allegro-scale C++ — that's what CMake is for — but understanding "why did/didn't this file recompile" in terms of dependencies and timestamps will save you real debugging time.

## 11.8 cmake — generating the build

Hand-written Makefiles don't scale to thousands of source files, multiple platforms, multiple compilers, and generated code. **CMake** solves this one level up: you describe *what* to build in a `CMakeLists.txt`, and CMake generates the actual build files for whatever backend you choose — Makefiles on Linux, Visual Studio projects on Windows, or Ninja files on either.

A minimal `CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.20)
project(AllegroDemo CXX)

set(CMAKE_CXX_STANDARD 17)

add_library(layer_lib layer.cpp netlist.cpp)
add_executable(allegro_pcb main.cpp)
target_link_libraries(allegro_pcb PRIVATE layer_lib)
target_include_directories(layer_lib PUBLIC include/)
```

Key vocabulary: `add_executable`/`add_library` declare targets, `target_link_libraries` wires dependencies between them (transitively propagating include paths and flags via `PUBLIC`/`PRIVATE`/`INTERFACE`), `target_include_directories` adds header search paths scoped to one target instead of globally.

The typical two-step workflow:

```bash
cmake -B build -S . -DCMAKE_BUILD_TYPE=Debug   # configure: generate build files into ./build
cmake --build build -j16                        # build: invoke the underlying generator (make/ninja)
```

`cmake --build` is a generator-agnostic wrapper — it works regardless of whether the underlying generator is Makefiles, Ninja, or Visual Studio, which is exactly why large cross-platform C++ projects (Allegro included) standardize on CMake: one `CMakeLists.txt` tree, multiple platforms and IDEs downstream.

## 11.9 gdb — see Part 10

Debugging with `gdb` (breakpoints, stack inspection, core dumps, attaching to a running process) is covered in full in **Part 10 — Debugging**; this chapter won't repeat that material. Just know `gdb` is the Linux-side counterpart to the Windows debugger workflows discussed there, and the same mental model (breakpoints, stepping, inspecting frames) carries over.

## 11.10 objdump — disassembling and inspecting binaries

`objdump` pulls apart compiled binaries: disassembly, section layout, symbol tables, headers.

```bash
objdump -d allegro_pcb              # disassemble the executable code
objdump -d -C allegro_pcb           # -C: demangle C++ symbol names in the output
objdump -h allegro_pcb              # show section headers (.text, .data, .bss, ...)
objdump -t allegro_pcb              # symbol table
objdump -S allegro_pcb              # interleave disassembly with source, if debug info present
objdump -p libfoo.so                # show dynamic section: needed libraries, SONAME, etc.
```

Reach for `objdump` when you need to know what the compiler *actually emitted* — confirming whether a function got inlined, whether an optimization changed a hot loop, or examining machine instructions around a crash address when source-level `gdb` debugging isn't enough. It's lower-level than `gdb` and used far less often, but indispensable when a bug lives at the ABI/codegen level.

## 11.11 nm — listing symbols

`nm` lists the symbol table of an object file, static library, or shared library — every function and global variable it defines, references, or exports.

```bash
nm libnetlist.a                     # list symbols in a static library
nm -C libnetlist.a                  # -C: demangle C++ names (essential — raw mangled names are unreadable)
nm -D libfoo.so                     # -D: show dynamic symbols (what a .so exports at runtime)
nm allegro_pcb.o | grep " U "       # " U " = Undefined — symbols this file needs but doesn't define
nm allegro_pcb.o | grep " T "       # " T " = Text (defined) — symbols this file provides
```

The symbol-letter codes matter: `T`/`t` = defined in the text (code) section, `U` = undefined (needed from elsewhere), `D`/`d` = defined data, `W`/`w` = weak symbol.

The classic "why won't this link" moment. The linker says:

```
undefined reference to `NetlistParser::ParseVia(std::string const&)'
```

Your workflow:

```bash
# Confirm it's really missing from the library you think provides it:
nm -C libnetlist.a | grep ParseVia

# If nothing comes back, check what *is* there — maybe the signature differs
# (const-ness, namespace, overload) or the object was never added to the archive:
nm -C libnetlist.a | grep NetlistParser

# Check which .o file inside the archive should have it:
ar t libnetlist.a          # list archive members
nm -C netlist_parser.o | grep ParseVia
```

Nine times out of ten this is a signature mismatch (a header changed but the library wasn't rebuilt), a missing file in the build, or a link-order problem — `nm -C` is how you prove which one.

## 11.12 ldd — shared library dependencies

Once a binary links successfully, it still needs its shared libraries (`.so` files) present *at runtime*. `ldd` shows what an executable or `.so` needs and whether the dynamic linker can currently find each one.

```bash
ldd ./allegro_pcb
```

```
linux-vdso.so.1 =>  (0x00007ffd...)
libnetlist.so.1 => /opt/cadence/lib/libnetlist.so.1 (0x00007f2a...)
libboost_filesystem.so.1.74.0 => not found
libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f2a...)
```

`not found` is the smoking gun for the classic Linux runtime failure: the binary built and linked fine, but at launch it errors with `error while loading shared libraries: libboost_filesystem.so.1.74.0: cannot open shared object file`. Fix by installing the missing library or making sure its directory is in `LD_LIBRARY_PATH` (§11.16) or baked into the binary's `rpath` at link time.

Never run `ldd` on an untrusted binary — on some systems it can execute code while resolving dependencies. Use `objdump -p | grep NEEDED` instead, which is purely static.

## 11.13 perf — profiling on Linux

`perf` is the standard Linux profiler, and the natural companion to the performance-engineering material in **Part 8**. Where Part 8 covers *how to think about* performance (what to measure, algorithmic complexity, cache behavior), `perf` is one of the concrete tools you'd reach for on Linux to gather that data.

```bash
perf stat ./allegro_pcb load_big_design.brd     # high-level counters: instructions, cache misses, branches, cycles
perf record -g ./allegro_pcb load_big_design.brd   # sample the running program with call-graph info
perf report                                      # interactively browse the recorded profile
perf top                                         # live, top-like view of where CPU time is going system-wide
```

`perf stat` gives a quick summary (did this change increase instruction count? cache misses?) with no sampling overhead — a fast first check. `perf record` + `perf report` is the real profiling workflow: it samples the call stack periodically while your program runs, then shows a sorted, drillable breakdown of where time went, function by function. If a design load that should take 2 seconds is taking 20, `perf record -g` followed by `perf report` is usually the fastest way to see which function is actually eating the time, rather than guessing.

`perf` requires kernel support and permissions; on a shared build server you may need IT to enable `perf_event_paranoid` access, or run inside a container/VM that already allows it.

## 11.14 strace — tracing system calls

`strace` intercepts and prints every system call a program makes — file opens, reads, writes, network calls, process spawns. It's the tool for "this program is doing something to the OS that I can't explain from the source code."

```bash
strace ./allegro_pcb                          # trace everything (very verbose)
strace -f ./allegro_pcb                       # -f: also follow child processes/threads
strace -e trace=open,openat ./allegro_pcb     # only trace file-open calls
strace -c ./allegro_pcb                       # -c: summarize — counts and time per syscall type, not a full log
strace -o trace.log ./allegro_pcb             # write the trace to a file instead of the terminal
strace -p 12345                                # attach to an already-running process by PID
```

Scenario: a batch job works fine on your Windows dev machine but hangs indefinitely on Linux CI with no error and no output. Attach with `strace`:

```bash
strace -f -p $(pgrep allegro_batch)
```

If the trace shows the process sitting in a `futex()` or `read()` call forever, it's blocked on a lock or on I/O (socket, pipe, file) rather than spinning in a CPU loop — that narrows the search dramatically versus staring at source code. A common variant: the program calls `open()` in a loop on a config path that doesn't exist on Linux (a hardcoded Windows-style path, wrong case, or a missing env var), which `strace -e trace=open,openat` shows immediately as repeated failed opens.

`strace` adds significant overhead, so it's a diagnostic tool, not something you leave running in production.

## 11.15 SSH — working on remote Linux machines

Most of your Linux work happens on a machine you don't have physically in front of you — a build server, shared test rig, cloud dev box. `ssh` is how you get a shell on it.

```bash
ssh yourname@build-server-03.cadence.com          # connect, prompts for password (or uses a key)
ssh -p 2222 yourname@host                          # non-default port
scp file.cpp yourname@host:/home/yourname/         # copy a file TO a remote machine
scp yourname@host:/path/to/build.log .             # copy a file FROM a remote machine
ssh yourname@host "make -C /src/allegro -j16"      # run a single remote command and exit
```

**Key-based authentication** is the standard for anything beyond occasional use — it's more secure than passwords and lets you connect without typing a password every time (and is required by many automated/CI contexts).

```bash
ssh-keygen -t ed25519 -C "operations@marcxel.com"   # generate a keypair (accept default file location)
ssh-copy-id yourname@build-server-03                 # install your PUBLIC key on the remote server
ssh yourname@build-server-03                          # now connects without a password prompt
```

`ssh-keygen` creates two files: a private key (`~/.ssh/id_ed25519` — never share or commit it) and a public key (`~/.ssh/id_ed25519.pub` — safe to share, this is what gets installed on remote servers). `ssh-copy-id` appends your public key to the remote machine's `~/.ssh/authorized_keys`; from then on the remote machine verifies your identity by challenge against your private key without ever transmitting a password.

For a config you reuse often, `~/.ssh/config` saves typing:

```
Host buildsrv
    HostName build-server-03.cadence.com
    User yourname
    Port 2222
```

...after which `ssh buildsrv` just works.

## 11.16 Environment variables: PATH and LD_LIBRARY_PATH

Two environment variables cause a disproportionate share of "works on my machine" bugs.

**`PATH`** is a colon-separated list of directories the shell searches, in order, when you type a bare command name. `which <command>` shows you exactly which file on `PATH` would run:

```bash
echo $PATH
# /usr/local/bin:/usr/bin:/bin:/opt/cadence/bin

which cmake
# /usr/bin/cmake   <- if you expected a different, newer cmake, PATH order is why
```

If you've installed a newer tool version and the shell still runs the old one, it's almost always because an earlier `PATH` directory has a stale copy. Fix by reordering `PATH` in `~/.bashrc` (put the directory you want prioritized *first*) or removing the stale binary.

**`LD_LIBRARY_PATH`** is the runtime analog for shared libraries: a colon-separated list of extra directories the dynamic linker searches for `.so` files, checked before the system default locations.

```bash
export LD_LIBRARY_PATH=/opt/cadence/allegro/lib:$LD_LIBRARY_PATH
./allegro_pcb
```

This is exactly the fix for the `ldd ... not found` scenario in §11.12: if the library exists but isn't on a standard system path, either add its directory to `LD_LIBRARY_PATH` or bake the path into the binary at link time with an `rpath` (`-Wl,-rpath,/opt/cadence/allegro/lib`, or `set_target_properties(... INSTALL_RPATH ...)` in CMake). Prefer `rpath` for anything you ship — `LD_LIBRARY_PATH` set globally in a shell affects *every* program run from it, and can make a different program accidentally pick up the wrong version of a common library (a subtle bug). Set it narrowly, ideally only for one invocation:

```bash
LD_LIBRARY_PATH=/opt/cadence/allegro/lib ./allegro_pcb    # scoped to this command only
```

## 11.17 Shared libraries: how dynamic linking actually works

A `.so` (shared object) file is Linux's equivalent of a Windows `.dll`. Instead of copying a library's code into every executable that uses it (static linking, `.a`/`.lib`), the code lives in one file on disk and gets mapped into each process's address space at load time — saving disk space and memory, and letting a library be updated without recompiling everything that uses it.

Three moments matter conceptually:

1. **Link time**: the linker records that your executable *needs* `libnetlist.so`, plus the symbols it expects to find there. It does **not** copy the code in.
2. **Load time**: the dynamic linker/loader (`ld.so`) reads that list of needed libraries, locates each `.so` (searching `rpath`, then `LD_LIBRARY_PATH`, then standard system paths, then `/etc/ld.so.cache`), and maps them into memory.
3. **Symbol resolution**: the loader matches each undefined symbol your executable needs against the symbols each loaded library exports, patching addresses in — why `nm -D` (exported dynamic symbols) and `ldd`'s `not found` output are your two main diagnostic windows into this process.

**Versioning basics**: you'll often see a library as three related names, e.g. `libnetlist.so`, `libnetlist.so.1`, `libnetlist.so.1.4.2`. The fully-versioned file is the real library; `.so.1` is a symlink representing "any ABI-compatible version 1.x"; the bare `.so` is a link-time-only symlink that normally exists only if the `-dev` package is installed. This lets multiple versions coexist on a system and lets a program keep running against whatever `.so.1.x` satisfies its recorded `SONAME` — `objdump -p libnetlist.so.1.4.2 | grep SONAME` shows that recorded name.

## 11.18 Filesystem hierarchy

Unlike Windows' per-drive-letter layout, Linux has a single root (`/`) with a fairly standardized layout underneath it:

| Path | Contains |
|---|---|
| `/usr` | Installed software: `/usr/bin` (user programs), `/usr/lib` (libraries), `/usr/include` (headers) |
| `/etc` | System-wide configuration files (mostly plain text) |
| `/home` | Per-user home directories (`/home/yourname`, analogous to `C:\Users\yourname`) |
| `/tmp` | Scratch space, world-writable, often cleared on reboot — fine for build scratch files, never for anything you need to keep |
| `/var` | Variable data: logs (`/var/log`), caches, spool files |
| `/opt` | Third-party/optional software, often where large tools like Cadence's own products get installed |
| `/proc` | A virtual filesystem — not real files on disk, but a live window into the kernel and running processes |

`/proc` deserves a moment of its own: `/proc/<pid>/` exists for every running process and exposes its state as pseudo-files.

```bash
cat /proc/12345/status        # memory usage, process state, thread count for PID 12345
cat /proc/12345/cmdline        # exact command line it was launched with
ls -l /proc/12345/fd/           # every file descriptor it currently has open (files, sockets, pipes)
cat /proc/cpuinfo               # info about the machine's CPUs
cat /proc/meminfo               # system-wide memory stats
```

If a process seems to be leaking file descriptors, or you want to confirm which config file it actually loaded, `/proc/<pid>/fd/` and `/proc/<pid>/cmdline` are often faster answers than adding logging and rebuilding.

## 11.19 Permissions

Every file has an owner, a group, and three permission triads (owner/group/other), each a combination of read (`r`), write (`w`), execute (`x`):

```bash
ls -l run_tests.sh
# -rwxr-xr-- 1 yourname eng 812 Jul 10 09:14 run_tests.sh
```

Reading `-rwxr-xr--` left to right: `-` (regular file, not a directory), then owner has `rwx`, group has `r-x`, other has `r--`.

```bash
chmod +x run_tests.sh          # add execute permission for everyone
chmod 755 run_tests.sh          # set exact permissions: owner rwx, group r-x, other r-x (numeric form)
chmod u+w file.txt               # add write for the owner (u=user/owner, g=group, o=other, a=all)
chown yourname:eng file.txt      # change owner and group
```

The numeric form is worth internalizing since it's everywhere in scripts and CI configs: each digit is `r=4 + w=2 + x=1` summed, one digit per owner/group/other. `755` = owner `rwx`, group/other `r-x`. `644` is the common "readable, not executable" default; `755` is the common "readable and runnable script/directory" default.

This matters for build work: a shell script or artifact copied from Windows often loses its execute bit, so you'll hit `Permission denied` running `./configure` or `./run_tests.sh` until you `chmod +x` it. CI build agents also typically run as a dedicated service user, so a file only the wrong user can read/execute will fail in CI even though it worked in your own shell — if a pipeline step fails with `Permission denied` and the file clearly exists, `ls -l` it first.

## 11.20 Tying it together: how a CI pipeline actually invokes all of this

Within a few weeks you'll see all of the above chained together in a single CI job:

```bash
# 1. Checkout code (git, not covered here)
# 2. Configure the build
cmake -B build -S . -G Ninja -DCMAKE_BUILD_TYPE=Release

# 3. Build — cmake dispatches to whichever generator you picked (make, ninja, ...)
cmake --build build -j$(nproc)

# 4. Run tests, capturing output
ctest --test-dir build --output-on-failure > test_results.log 2>&1

# 5. On failure, the pipeline (or you, investigating afterward) reaches for
#    grep/awk to summarize the log, nm/ldd if it's a link/runtime failure,
#    and strace/perf if it's a hang or a performance regression.
grep -c "FAILED" test_results.log
```

`ninja` deserves a one-line mention: a build tool like `make`, but deliberately minimal and fast, designed as a *compilation target* for generators like CMake rather than hand-written directly. `build.ninja` files in a build directory are CMake's Ninja generator output — same relationship as CMake-generated Makefiles, just a faster backend. Large C++ projects increasingly default to Ninja for exactly the incremental-rebuild-speed reason discussed in §11.7.

That's the throughline of this chapter: `cmake` describes the build, `make`/`ninja` executes it incrementally, and when something goes wrong at any layer — compile, link, or runtime — `grep`/`find`/`sed`/`awk` help you search and manipulate the evidence, `nm`/`ldd`/`objdump` help you inspect the binaries, and `strace`/`perf`/`gdb` help you watch the program actually run. Comfort with this toolchain is one of the fastest ways to go from "intern who needs help with the Linux side" to someone the team trusts to just handle it.
