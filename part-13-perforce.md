---
---
# Part 13 — Perforce for Git Users

## 13.0 Why You're Reading This

If you've only ever used Git, Perforce (often called "P4") will feel simultaneously familiar and alien. The goal is the same — track changes over time, let engineers collaborate without stepping on each other, preserve history — but the mental model differs enough that mapping every Git habit onto Perforce one-for-one will get you into trouble.

The Allegro PCB Design Platform codebase — like most large, long-lived EDA/CAD codebases — lives in Perforce, not Git. This chapter translates Git concepts into Perforce terms, flags where the analogy breaks down, and walks through the day-to-day workflow you'll use as an intern. Read it once end to end, then keep it as a reference — nobody memorizes `p4` flags on day one.

### Why a company like this still uses Perforce

You'll wonder "why not just use Git for everything?" The answer isn't inertia — there are real, well-understood tradeoffs that lead large EDA/CAD companies, and other companies with similarly-shaped codebases, to choose a centralized VCS like Perforce for their primary repository:

- **Huge binary assets.** EDA tools ship with enormous regression-test corpora, reference design databases, and golden output files. Git assumes every clone gets full history of every file and handles large binaries poorly; Perforce was built to handle them gracefully, including exclusive checkout/locking.
- **Exclusive locking for unmergeable files.** You can't three-way-merge a compiled library or a binary design database. Perforce's `p4 lock`/exclusive-checkout model enforces "only one person edits this file at a time" — a workflow Git has no first-class equivalent for.
- **A single source of truth.** One depot, everyone on head revision from the same server — a simpler mental frame than reconciling many distributed clones on one deeply interdependent codebase.
- **Fine-grained, path-based permissions.** Protections restrict read/write access down to individual depot paths, which matters for export-control requirements, IP-sensitive subsystems, and contractor access boundaries.
- **Performance at extreme scale.** A repo with millions of files and decades of history doesn't behave like a typical Git repo. Systems built for this shape — huge monorepo, engineers touching only a slice, huge binary history — have historically scaled more predictably, since a workspace only pulls what you actually ask for.

None of this makes Git "worse" — it's outstanding for distributed, branch-heavy, mostly-text workflows. The two systems were optimized for different shapes of problem, and a decades-old monorepo full of binary regression data is Perforce's home turf.

---

## 13.1 Workspace: Your Local Checkout, With a Twist

In Git, `git clone` gets you a full copy of the entire history on disk. Your working directory is wherever that clone lives.

In Perforce, you create a **client workspace** ("workspace" or "client") — a named mapping between depot paths and a directory on your local disk. Critically, a workspace does **not** contain full history — it's a materialized view of specific depot paths at specific revisions, typically head revision of the files you've mapped.

```bash
# View your current workspace mapping
p4 client

# Sync (pull) the mapped files down from the server
p4 sync
```

A workspace specification (view mapping) looks like this:

```
Client: intern-jsmith-allegro
Root:   C:\dev\allegro
View:
    //allegro/main/... //intern-jsmith-allegro/main/...
    //allegro/tools/...  //intern-jsmith-allegro/tools/...
```

That view says "map everything under `//allegro/main/` in the depot to `main/` under my workspace root, and everything under `//allegro/tools/` to `tools/`." You can map narrow slices of an enormous depot — you don't need the whole thing on disk. This is the biggest conceptual difference from Git: a clone is "give me everything," a workspace is "give me exactly this view."

**Key contrast:** a Git working directory is a byproduct of cloning a repo you already have entirely, locally, in `.git/`. A Perforce workspace is a *server-tracked object* — the server knows it exists, what it's mapped to, and what you've synced. There's no local `.git`-equivalent database of full history; the server is the source of truth beyond your currently-synced files.

---

## 13.2 Depot: The Central Repository (There's Only One)

In Git, a "remote" (commonly `origin`) is just another repository — a full copy of history you push to and pull from. Any clone can act as a remote for someone else. Git is **distributed**: every clone is a complete, independent copy.

Perforce's **depot** is the server-side, canonical, versioned repository. Perforce is **centralized**: one depot (or a small number of depots) that everyone talks to. There's no "distributed" story — you don't clone the depot, you sync a workspace view of it, and there's no local equivalent of the full commit graph on your machine.

```bash
# List depots visible to you
p4 depots

# Show depot file paths (like browsing the remote repo tree)
p4 files //allegro/main/...
```

**Key contrast:** in Git, "the remote" is a peer with full history you can walk offline. In Perforce, the depot is the *only* full history, and most history operations (blame, old revisions, branch relationships) require a live server connection. Perforce workspaces are deliberately "thin" — part of why Perforce copes well with codebases far too large to fully clone onto every laptop.

---

## 13.3 Streams: Structured Branching (Perforce's Answer to Git Branches)

Git branches are lightweight, cheap, informal — create and delete them constantly, with no enforced relationship between them beyond commit ancestry.

Perforce's classic branching model (plain depot-path branches via `p4 integrate`) is closer to that free-form style, but most modern shops — including how Allegro's codebase is organized — use **Streams**, which impose an explicit, declared hierarchy between branches. A stream is a first-class object that knows its parent stream and its type (mainline, release, development, task, virtual), and Perforce uses that declared hierarchy to make merging up/down largely automatic.

```mermaid
flowchart TD
    M["//allegro/main<br/>(mainline stream)"]
    R1["//allegro/rel-24.1<br/>(release stream)"]
    R2["//allegro/rel-24.2<br/>(release stream)"]
    D1["//allegro/dev-routing-engine<br/>(development stream)"]
    D2["//allegro/dev-drc-perf<br/>(development stream)"]
    T1["//allegro/task-jsmith-bugfix<br/>(task stream)"]

    M --> R1
    M --> R2
    M --> D1
    M --> D2
    D1 --> T1
```

- **Mainline stream** — the trunk, roughly analogous to Git's `main`/`master`, the stable integration point everything eventually flows through.
- **Release streams** — branched off mainline at a stabilization point, like a Git release branch (`release/24.1`). Bug fixes flow in and periodically get merged ("copied") back up to mainline.
- **Development streams** — longer-lived feature branches, like a Git feature branch, but with the parent relationship tracked explicitly so `p4 merge` knows "up" and "down" without a specified merge base.
- **Task streams** — short-lived, personal, throwaway streams for one unit of work, closest to a Git topic branch created for one PR and deleted right after.

```bash
# See streams you have visibility into
p4 streams //allegro/...

# Switch your workspace to track a different stream
p4 client -S //allegro/dev-routing-engine intern-jsmith-allegro
```

**Key contrast:** Git branches don't know their "parent" in any enforced sense — `git merge-base` infers a common ancestor from commit topology, and any branch can merge into any other. Perforce Streams *declare* their parent/child relationship up front, and the server uses that structure to guide merges, flag divergence, and answer "which direction do I merge." It's a more rigid, more guided model — well suited to a large team that wants firm answers to "where does this branch's work eventually need to land."

---

## 13.4 Changelists: Perforce's Unit of Change (Built Incrementally, Not Committed Repeatedly)

This is one of the most important mental-model shifts coming from Git.

In Git, your workflow is typically: make changes, `git add` some files, `git commit`, repeat many times, building up a series of commits, then `git push` them all at once (or as you go).

In Perforce, a **changelist** is the unit of change, and it maps loosely to a Git commit — but the workflow to build one is different. You typically:

1. Open files for edit/add/delete *into* a pending changelist (this can happen over hours or days).
2. Keep adding/editing/removing files in that same changelist as you work.
3. When you're done, `p4 submit` **once**, turning the whole pending changelist into a single permanent, numbered revision in the depot.

```bash
# Create a new pending changelist (or use the "default" changelist)
p4 change

# Mark an existing depot file as one you intend to edit, into the default changelist
p4 edit path/to/file.cpp

# Mark a new file to be added
p4 add path/to/newfile.cpp

# Mark a file for deletion
p4 delete path/to/oldfile.cpp

# See what's pending
p4 opened

# Submit the changelist — this both "commits" AND "pushes" in one step
p4 submit -d "Fix off-by-one in trace clearance check"
```

There is no local staging-then-commit-many-times loop. A pending changelist *is* your staging area, except it lives on the server (visible to teammates as "user X has these files checked out"), and it typically results in exactly **one** submission per logical unit of work rather than a string of small commits you'll later squash. You *can* have multiple pending changelists open at once (numbered, not just the "default" one) to keep unrelated work separated before submit — the closest Perforce gets to Git's "many small commits" habit — but each still submits as a single atomic revision. See the full comparison table in 13.15 for the complete commit-vs-changelist breakdown.

---

## 13.5 Shelving: Perforce's Answer to `git stash` (But Server-Side)

You know `git stash` — work in progress, switch context, stash it locally, do something else, `git stash pop` later. It's local to your machine and invisible to everyone else.

Perforce's **shelve** does something similar but with a crucial difference: shelved changes are stored **on the server**, attached to a changelist, and visible/retrievable by anyone with appropriate permissions — not just you.

```bash
# Shelve the contents of a pending changelist to the server
p4 shelve -c 12345
```

Why this matters in practice: it's a **backup** (shelve work-in-progress at end of day as a safety net, even if it's not submit-ready), a **handoff** mechanism (tell a teammate "12345 has my in-progress fix, can you pick it up" — they pull the exact file states into their own workspace, no diff-emailing required), and the standard mechanism for **review** before submit (more in 13.13).

**Key contrast:** `git stash` is local, ephemeral, and personal. `p4 shelve` is server-side, durable, and shareable — closer in spirit to pushing a WIP branch to a remote than to stashing locally, except it's attached to a changelist number rather than a branch name.

---

## 13.6 Unshelving: Retrieving Shelved Work

The counterpart to shelving. `p4 unshelve` pulls a shelved changelist's file contents down into your (or someone else's) workspace as a pending changelist, ready to keep editing or submit.

```bash
# Unshelve changelist 12345 into your own workspace
p4 unshelve -s 12345

# Unshelve into a specific changelist rather than creating a new one
p4 unshelve -s 12345 -c 12399
```

If it's your own shelve, this is roughly `git stash pop`. If it's a teammate's shelve, it's more like fetching their WIP branch and checking it out locally — something `git stash` can't do across machines, since stashes never leave your local `.git`.

After unshelving, discard the original shelf with:

```bash
p4 shelve -c 12345 -d
```

---

## 13.7 Resolve: Merging Conflicting Changes

When you sync new revisions from the depot and they touch the same lines you've edited locally, Perforce requires you to **resolve** before you can submit — conceptually the same moment as Git telling you `CONFLICT (content): Merge conflict in file.cpp`.

```bash
# After a sync reveals your edited file is now out of date relative to depot head
p4 resolve
```

`p4 resolve` walks you through each conflicting file and asks you to choose a resolution type: **Accept Yours (`ay`)** keeps your local version and discards incoming depot changes, closest to `git checkout --ours`; **Accept Theirs (`at`)** discards your edits and takes the depot version, closest to `git checkout --theirs`; **Accept Merged (`am`)** lets Perforce auto-merge non-overlapping hunks, the same idea as Git's automatic three-way merge succeeding without intervention; **Edit Merge** opens a merge tool to manually reconcile overlapping hunks — the same moment as editing `<<<<<<< / ======= / >>>>>>>` markers in Git, except Perforce typically launches a visual three-way tool (P4Merge or similar) rather than leaving inline markers in the file.

```bash
# Non-interactive shortcuts for scripting / CI:
p4 resolve -am     # auto-resolve safe (non-conflicting) merges only
p4 resolve -ay     # force accept yours on everything
p4 resolve -at     # force accept theirs on everything
```

**Key contrast:** Git leaves conflict markers directly in the file for you to hand-edit and `git add` to mark resolved. Perforce drives you through an explicit per-file resolve dialogue/tool up front, and file content is rarely left with raw `<<<<<<<` markers — resolve is more structured and file-by-file than "conflicts appear in your working tree, go fix them."

---

## 13.8 Merge: Bringing Changes Between Streams

`p4 merge` (in Streams-based workflows, often invoked via the GUI as "Merge/Integrate" or just `p4 merge` at the CLI) is how you bring changes from one stream into another — say, merging a bugfix from a release stream up into mainline, or pulling mainline changes down into your development stream to stay current.

```bash
# From within a workspace mapped to your target stream, merge in changes
# from a source stream
p4 merge //allegro/rel-24.1/... //allegro/main/...

# Preview what would merge without actually doing it
p4 merge -n //allegro/rel-24.1/... //allegro/main/...
```

Because Streams declare their parent/child relationships, Perforce usually infers the correct source/target direction when you're just catching your dev stream up with mainline — the GUI's "Merge down/copy up" actions handle common cases without you specifying explicit paths.

**Key contrast:** `git merge` figures out a merge-base automatically from the commit graph; `git cherry-pick` replays one specific commit regardless of branch relationships. `p4 merge` is closer to `git merge` in spirit, but since it's aware of the *declared* Stream hierarchy, it doesn't need to infer relationships from ancestry — the hierarchy is already known to the server.

---

## 13.9 Submit: Commit and Push, Atomically, in One Step

We touched on this in 13.4, but it deserves its own callout because it's the single biggest daily-workflow difference from Git.

```bash
p4 submit -d "Add clearance check for differential pair routing"
```

`p4 submit` takes your pending changelist and, in one atomic server-side operation, validates it's still resolvable against depot head, assigns it a permanent sequential number, writes the new file revisions to the depot, and makes them immediately visible to every other user syncing that path.

**Key contrast:** Git separates `git commit` (local, private, freely amendable) from `git push` (shares it, after which rewriting history is antisocial). Perforce has no "local, private, amend freely" phase — a changelist is either pending (mutable but team-visible as checked-out files) or submitted (immutable, immediately shared, permanently numbered). There's no local commit to quietly rewrite before anyone sees it — a direct consequence of being centralized, with no local repo copy for a "not-yet-pushed" commit to live in.

Practical implication: don't expect to "commit early, clean up history before pushing." Get your changelist right (or reviewed via shelve) *before* you submit, because submit is final and immediately public.

---

## 13.10 Revert: Discarding Local Changes

```bash
# Discard your edits to one file, restoring depot head content and un-checking-out
p4 revert path/to/file.cpp

# Discard everything in a changelist
p4 revert -c 12345

# Only revert files that are unchanged from depot head (safe cleanup)
p4 revert -a
```

`p4 revert` is the rough equivalent of `git restore` / `git checkout -- <file>` combined with un-staging, since "opened for edit" plays the role Git's staging area plays. There's no separate "revert the index vs. revert the working tree" distinction — reverting simply un-opens the file and restores it to the synced revision, in one step.

**Key contrast:** with no local commit history for uncommitted work, there's no equivalent of `git reset --soft HEAD~1`. To undo an already-submitted changelist, use `p4 undo` (modern Perforce) or submit a reversing changelist — closer to `git revert` than to `git reset`.

---

## 13.11 Integrating Changes: Perforce's Explicit Integration History

`p4 integrate` is the lower-level command underneath both `p4 merge` and classic (non-Stream) branch-to-branch merges. It's worth understanding because Perforce treats "integration" as a first-class, permanently recorded relationship between file revisions — not just a byproduct of commit ancestry.

```bash
# Integrate changes from one branch/stream path into another
p4 integrate //allegro/dev-drc-perf/... //allegro/main/...

# Then resolve and submit as usual
p4 resolve
p4 submit -d "Integrate DRC performance improvements from dev-drc-perf"
```

When you integrate revision X of a file from branch A into branch B, Perforce permanently records that relationship. You can query it later with `p4 filelog` or `p4 integrated` and see the exact integration lineage of any file, in either direction, at any time.

**Key contrast:** Git's merge/cherry-pick rely on the commit graph (cherry-pick leaves only an optional `(cherry picked from commit ...)` message convention, not a real link). Perforce's integration record is structured, queryable metadata — "has this fix reached every active release stream" is a query, not an exercise in grepping commit messages.

---

## 13.12 Conflict Resolution: A Practical Walkthrough

Let's walk through what actually happens when you hit a conflict.

1. You have `routing_engine.cpp` open for edit, mid-way through a fix.
2. A teammate submits a changelist that also touched `routing_engine.cpp`, overlapping some of the same lines.
3. You run `p4 sync`. Everything else syncs fine, but your edited file is left as-is — sync doesn't touch files you have open for edit.
4. You try `p4 submit` — Perforce refuses: the file is out of date and needs resolving.
5. You run `p4 resolve -am` first to auto-resolve any files where the changes don't actually overlap — very common, and it often clears most of a large changelist with zero manual work.
6. For the genuinely overlapping hunk, running `p4 resolve` opens a merge tool (e.g., P4Merge) with a three-pane view — "yours," "theirs," "base" — plus a pane for the merged result. You manually reconcile the overlap, the same judgment call as resolving `<<<<<<<`/`=======`/`>>>>>>>` markers in Git, just in a dedicated visual tool instead of inline in the file.
7. Save and close the tool; Perforce marks the file resolved. `p4 resolve -n` confirms nothing remains unresolved, then `p4 submit -d "..."` succeeds.

The overall shape — sync, discover a conflict, reconcile overlapping lines, finalize — will feel familiar from Git's `git pull` → conflict → hand-edit → `git add` → `git commit` flow. The difference is mechanical: Perforce drives a structured per-file resolve step rather than leaving markers scattered in your working tree for `git status` to surface, and it happens before submit rather than as part of "completing a pull."

---

## 13.13 Code Review Workflow: Swarm and Shelved Changelists

You're used to GitHub/GitLab pull requests: push a branch, open a PR, get comments, push more commits, merge when approved.

In a Perforce/Streams shop, the equivalent tool is typically **Swarm** (Perforce's code review product), built directly on the shelving feature from 13.5.

Typical flow: work in a pending changelist as usual; instead of submitting, **shelve** it (`p4 shelve -c 12345`); open (or let Swarm auto-create) a **review** referencing that changelist, and reviewers get notified. They view the diff in Swarm's web UI and leave inline comments, much like a GitHub PR. You address feedback by editing further and **re-shelving** (`-f` to overwrite), which updates the review with a new revision — reviewers see a diff-of-diffs, similar to pushing new commits to a PR branch. Once approved, **submit** (`p4 submit -c 12345`) finalizes the change and typically closes the Swarm review automatically.

```mermaid
flowchart LR
    A[Edit files in<br/>pending changelist] --> B[p4 shelve]
    B --> C[Swarm review created<br/>from shelved changelist]
    C --> D{Reviewer<br/>feedback?}
    D -- "changes requested" --> E[Edit more, re-shelve<br/>-f to update]
    E --> C
    D -- approved --> F[p4 submit]
    F --> G[Swarm review<br/>marked complete]
```

**Key contrast:** GitHub/GitLab PRs review a *branch* (an open-ended, growing series of commits), and the merge itself finalizes things. Perforce/Swarm reviews a *shelved changelist* (a specific snapshot of a pending change), and submit is the finalizing action, separate from the review tool — somewhat more decoupled than a PR is from its merge button, but the day-to-day rhythm (open a review, get comments, push updates, get approval, land it) feels the same.

---

## 13.14 Typical Enterprise Workflow: Full Walkthrough

Putting it all together, here's what a normal task looks like end to end on this team:

```mermaid
flowchart TD
    A["p4 sync<br/>(pull latest depot state)"] --> B["p4 edit / p4 add / p4 delete<br/>(open files into a pending changelist)"]
    B --> C["Make your code changes"]
    C --> D["Build and run tests locally"]
    D --> E{"Tests pass?"}
    E -- no --> C
    E -- yes --> F["p4 shelve<br/>(share changelist for review)"]
    F --> G["Open Swarm review"]
    G --> H{"Reviewer feedback?"}
    H -- "changes requested" --> I["Address feedback,<br/>re-shelve (-f)"]
    I --> G
    H -- approved --> J["p4 resolve<br/>(if depot moved since you started)"]
    J --> K["p4 submit"]
    K --> L["Changelist is now permanent,<br/>visible depot-wide"]
```

Narrated briefly: `p4 sync` refreshes your mapped paths to head (like `git pull`, minus local history to rebase). `p4 edit`/`p4 add`/`p4 delete` open files into your pending changelist — explicit, *before* editing, since Perforce syncs files read-only by default. You edit, build, and test locally, then `p4 shelve` once it's ready for eyes rather than submitting straight away. A Swarm review gathers feedback; you iterate by editing and re-shelving until approved. If the depot moved under you while you waited, `p4 resolve` clears conflicts. Finally, `p4 submit` finalizes the changelist as a permanent, numbered, depot-wide-visible revision.

This maps onto Git's `git pull` → branch → commit(s) → push → PR → review → merge — with server-side shelving standing in for a pushed WIP branch, and a single submit standing in for both the commit and the merge.

---

## 13.15 Comprehensive Comparison Table

| Git Concept | Perforce Equivalent | Key Difference |
|---|---|---|
| `git clone` | Create + `p4 sync` a workspace | Partial, path-mapped view — no full history locally |
| Working directory | Client workspace | Server-tracked; the server knows what you've synced |
| Remote (`origin`) | Depot | The *only* copy of history; centralized, not distributed |
| Branch | Stream (or classic branch) | Streams declare parent/child explicitly; Git infers from commit graph |
| `git checkout -b` | `p4 client -S //stream/path` or a task stream | Reconfigures your workspace view, not just a local pointer |
| Staging area (`git add`) | `p4 edit`/`p4 add`/`p4 delete` | Opening a file is visible to teammates immediately, not just local `git status` |
| Commit (`git commit`) | Changelist (submitted) | Often built incrementally over hours/days before one `p4 submit` |
| `git commit` (local only) | *(no true equivalent)* | No "committed but not shared" state — pending changelists are team-visible once opened |
| `git push` | *(folded into `p4 submit`)* | No separate push step — submit commits and publishes atomically |
| `git commit` + `git push` combined | `p4 submit` | One atomic step vs. two separate Git steps |
| `git stash` | `p4 shelve` | Lives on the *server*, numbered, unshelvable by teammates — not local/private |
| `git stash pop` | `p4 unshelve` | Can unshelve someone else's shelved changelist into your own workspace |
| Merge conflict resolution | `p4 resolve` | Structured per-file step (yours/theirs/merge) before submit, not inline markers |
| `git merge` | `p4 merge` (Stream-aware) or `p4 integrate` | Uses declared Stream hierarchy instead of inferring a merge-base |
| `git cherry-pick` | `p4 integrate` (single revision range) | Records integration lineage as queryable metadata, not a message convention |
| `git restore` / `git checkout --` | `p4 revert` | No "unstage" vs. "discard working tree" distinction — one step does both |
| `git reset --soft` | *(no equivalent)* | No local commit history to soft-reset back into the working tree |
| `git revert` (new commit undoing an old one) | `p4 undo` or a reversing changelist | Closest analog for undoing an already-submitted change |
| Pull request (GitHub/GitLab) | Swarm review of a shelved changelist | Built on shelve, decoupled from the eventual submit action |
| `git blame` | `p4 annotate` | Similar output, tied back to changelist numbers |
| `git log` | `p4 filelog` / `p4 changes` | `p4 filelog` traces integration lineage across branches, not just linear history |
| Tags | Labels (`p4 labels`) | A named snapshot of specific file revisions across the depot |
| `.gitignore` | `P4IGNORE` file | Same purpose, different filename/mechanism |
| Fork | *(no real equivalent)* | No notion of an independent, fully-owned copy of the whole repo |
| Rebase | *(no real equivalent)* | No local commit history to rewrite; history is append-only |

---

## 13.16 Best Practices

Coming from Git, some instincts transfer directly; others need adjusting for a centralized, large-scale system.

- **Keep changelists small and focused.** Easier to review, resolve, and understand later in `p4 filelog`. Resist letting one changelist balloon into "fix the routing engine and also clean up 40 unrelated files."
- **Write descriptive changelist descriptions.** Permanent and public the moment you submit — there's no later `git rebase -i` to clean it up. Write it as if it's the only sentence a future auditor will see, because often it is.
- **Sync frequently.** Workspaces don't carry full history, so staying close to depot head keeps resolves small. Long-lived, rarely-synced workspaces accumulate large, painful conflicts — like a Git branch drifted hundreds of commits behind `main`.
- **Don't leave files checked out for a long time.** An open file is team-visible and, for exclusive-lock files, can block others entirely. If you're not actively working on it, submit, shelve, or revert it.
- **Shelve before you disappear.** Unfinished work at end of day? Shelve it — server-side backup, costs nothing since it doesn't finalize anything.
- **Use `p4 resolve -am` early when integrating.** Auto-resolve the non-conflicting bulk first, then handle only genuine overlaps — saves enormous time on big merges.
- **Respect the Stream hierarchy.** Don't route changes around declared parent/child relationships — Streams let the server reason about "has this fix propagated everywhere," which depends on integration happening through the declared hierarchy.
- **Centralized habits differ from distributed habits.** In Git you commit constantly and rewrite history freely before sharing. In Perforce, opening a file is already team-visible, and submit is immediately permanent — there's no private drafting phase. Plan changes more deliberately, and lean on shelve, not endless local churn, as your "not ready to finalize" safety valve.

---

## 13.17 Quick Reference

```bash
p4 sync                          # pull latest depot state
p4 edit <file>                   # open a tracked file for editing
p4 add <file>                    # mark a new file to be added
p4 delete <file>                 # mark a file for deletion
p4 revert <file>                 # discard local changes, close file
p4 submit -d "description"       # commit + push, atomically

p4 shelve -c <changelist>        # push a pending changelist to the server, no submit
p4 unshelve -s <changelist>      # pull a shelved changelist into your workspace

p4 resolve                       # walk through conflicting files interactively
p4 resolve -am                   # auto-resolve safe, non-conflicting merges
p4 merge <source>... <target>... # bring changes from one stream into another
p4 integrate <source> <target>   # lower-level integration between branches/streams

p4 opened                        # files you currently have checked out
p4 changes                       # recent changelists
p4 filelog <file>                # history and integration lineage of a file
```

Next time you sit down to make a change: sync, open the files you need, edit, build/test, shelve for review, iterate, resolve if needed, submit. That loop becomes as automatic as `git pull`, `git checkout -b`, `git commit`, `git push` ever was.
