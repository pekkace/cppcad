---
---
# Part 14 — Software Engineering at Cadence: A Day in the Life

> **A note on what this chapter is.** Everything below describes *typical, representative* practices at a large enterprise C++ product company — the kind of Agile/Scrum rhythm, code-review culture, CI pipeline, and mentorship structure you'd find at any mature software organization shipping a multi-million-line desktop product to demanding professional customers. It is synthesized from general industry knowledge about how large C++ teams operate, not from disclosed specifics of Cadence's actual internal tools, ticket systems, or processes, which are not public and which this handbook has no visibility into. Where this chapter says "your team probably uses something like Jira" or "expect a daily standup," read that as "here is the shape of the thing you should expect," not "here is exactly what you will find on your first day." Treat this chapter as a calibration tool — it tells you what's normal, so that whatever your actual team does, you'll recognize the pattern instead of being surprised by it.

By this point in the handbook you've absorbed a lot of *what* — computational geometry, performance engineering, Linux and Windows tooling, how to read a codebase you didn't write. This chapter is about *how the days actually go*: what lands on your plate, how a piece of work moves from a ticket to something real users depend on, and what the people around you expect from you along the way. If Parts 1–13 taught you the terrain, this one is the trail map for your first three months of actually walking it.

## 1. What Interns Usually Work On

You will not be handed the DRC engine's core clearance algorithm in week two. That's not a lack of trust in you personally — it's how risk-aware teams staff *any* unfamiliar engineer, intern or not, into a codebase where a subtle mistake can silently corrupt a customer's board design (see Part 5's discussion of why EDA regression testing is unusually high-stakes).

Typical intern-scoped work looks like:

- **Well-scoped bug fixes** — a specific, reproducible defect with a known symptom, usually already triaged by someone more senior, where the fix is expected to touch a small, bounded region of code.
- **Small feature additions** — a new option in an existing dialog, a new export format variant, an incremental extension to something that already works, rather than a from-scratch subsystem.
- **Test coverage improvements** — writing unit tests for code that has none, or extending the regression corpus (Part 5, Section 11) with a new representative design that exercises an under-tested path.
- **Tooling and internal utilities** — a script that automates a repetitive QA step, a small internal diagnostic tool, a build-log analyzer. Low blast radius, high day-to-day usefulness, and a great way to learn the codebase's edges without touching its core.
- **Performance investigations under mentorship** — profiling a slow operation, forming a hypothesis, and proposing (not necessarily landing solo) a fix, usually paired closely with your mentor for the "is this actually safe to ship" judgment call.

This scoping is deliberate, and it serves two masses at once. For *you*, a small, well-bounded task with a fast feedback loop — you can actually finish it, see it reviewed, see it ship, and build real confidence — teaches you far more per week than being dropped into a sprawling task you can't finish or fully understand. For *the product*, a fix confined to fifty lines in a leaf-level module has a small, reviewable blast radius; a rewrite of the router's core pathfinding does not, no matter how talented the person attempting it. This is the same "match the size of the change to your and the codebase's actual risk tolerance" instinct that Part 5 describes for refactoring — it applies just as much to how your manager and mentor scope your tickets as it does to how you scope your own commits.

None of this means your work is unimportant. A fixed off-by-one in a clearance check, a new regression test that catches a real class of bug, a script that saves QA two hours a week — these compound. Plenty of engineers who've been at a company like this for a decade will tell you their first six months looked almost exactly like this.

## 2. Bug Fixing: The Typical Lifecycle

The vast majority of your early tickets will be bugs. The lifecycle is fairly standard across mature C++ product teams, and it maps closely onto the debugging discipline from Part 5, Section 8:

1. **Triage** — someone (often your mentor, sometimes you) confirms the bug is real, assigns it a rough severity/priority, and makes sure it has enough information (repro steps, affected version, a design file if relevant) to be actionable.
2. **Reproduce** — you get the bug to happen reliably on your own machine, ideally with a *minimized* repro (Part 5's "strip it down to the smallest input that still triggers it").
3. **Root-cause** — you form a hypothesis about *why* it happens, not just where it happens, and confirm it with a debugger or logs before writing a fix.
4. **Fix** — the smallest change that addresses the root cause, not the symptom.
5. **Test** — you write (or extend) a test that fails before your fix and passes after, per Part 5's non-negotiable rule about regression tests.
6. **Review** — a teammate (see Section 12 below) reviews the change.
7. **Verify against the regression suite** — your change runs against the existing automated suite (Section 9) to confirm you haven't broken something unrelated, before and often after the human review.

Expect this loop to take anywhere from a day to a couple of weeks depending on how deep the root cause turns out to be — and expect your first few bugs to take *longer* than they "should," because you're also learning the surrounding code as you go. That's normal, not a sign you're behind.

## 3. Feature Development: Spec to Shipped

A small feature follows a scaled-down version of the pipeline described in Part 5, Section 12: a short spec or design note (even a few paragraphs, for something intern-sized), a quick design review or sanity-check conversation with your mentor, implementation, code review, automated tests plus the regression suite, and — for anything user-facing — some form of manual verification before it's considered done. The feedback loops in that pipeline (review sends you back to implementation; the regression suite catches something the spec didn't anticipate) are normal and expected, not a sign the plan was bad. For an intern-scoped feature, the "design review" step might be a fifteen-minute conversation rather than a formal document — but skipping it entirely, and writing code before anyone's agreed on the approach, is one of the most common ways intern work ends up needing a rewrite.

## 4. Touching the Geometry Engine

If your team's work brings you near computational-geometry code (Part 6), expect your first contact to be narrow and well-fenced: adding a unit test for an under-tested edge case in a segment-intersection routine, fixing a floating-point epsilon that's inconsistent between two call sites, or extending an existing bounding-box pre-filter rather than writing a new spatial index from scratch. Geometry code is exactly the category Part 6 flags as bug-prone in subtle, hard-to-see ways — a boundary-inclusion inconsistency or a degenerate near-collinear case can produce a bug that only shows up on one customer's board, three operations downstream from where the actual mistake was made. Expect closer review here than almost anywhere else, and expect to lean hard on the golden-file regression suite (Part 5, Section 11) before you're confident a change is safe.

## 5. Touching Rendering

Rendering work as an intern typically means something bounded and visually verifiable: fixing a redraw glitch in a specific view mode, adding a visual indicator for a new state (a highlight color, a marker icon), or improving how a particular shape type is drawn at extreme zoom levels. Rendering bugs are usually easy to *see* and therefore easy to verify — that visibility is a real advantage for a new contributor, because "does this look right" is a much faster feedback loop than "is this geometrically correct to the tenth decimal place." The risk profile is moderate: a rendering bug is rarely going to corrupt a customer's design data, but it can still be highly visible and annoying if it ships broken, so expect review to focus on edge cases (many layers stacked, extreme zoom, unusual color themes) more than on deep architecture.

## 6. Touching UI

UI work is often the most accessible entry point for a new contributor, and it's common for an intern's very first change to live here. Adding a field to a dialog, wiring up a new menu command to existing functionality, improving an error message, fixing a layout glitch — these changes are typically confined to a single dialog or panel, don't touch shared state that other subsystems depend on, and are easy for a reviewer *and* for QA to verify just by clicking through the affected screen. That combination — small blast radius, fast visual verification — is exactly why UI tweaks sit at the lower end of the risk table in Section 8 below.

## 7. Touching the Board Database

The board database — the core in-memory (and on-disk) representation of nets, layers, shapes, and their relationships — is the highest-stakes place an intern is likely to touch, and teams treat it accordingly. Even a small, seemingly self-contained change here can ripple: other subsystems (geometry, rendering, DRC, file I/O, undo/redo) all read and mutate this shared state, and a subtle bug can produce a design that *looks* fine and passes checks but is quietly wrong, in exactly the way Part 5, Section 11 describes as EDA's worst-case regression scenario. If you're assigned database-adjacent work, expect it to be smaller in scope than your other tickets, expect more reviewers, expect closer pairing with your mentor before you write the first line, and don't read that scrutiny as distrust — it's the same scrutiny a fifteen-year veteran's database change gets.

## 8. Risk and Review Level by Type of Work

A rough map of what to expect, roughly ordered from lightest to heaviest review:

| Type of work | Typical risk / review level | Why |
|---|---|---|
| Internal tooling / scripts | Low — usually one reviewer, fast turnaround | Doesn't ship in the product; blast radius is your own team's workflow |
| UI tweak (dialog field, menu wiring, message text) | Low — one reviewer, quick visual verification | Confined to one screen; easy to see if it's wrong; low coupling to other subsystems |
| Test-only changes (new unit test, new regression case) | Low-to-moderate — reviewed for correctness of the test itself | Doesn't change product behavior, but a wrong test can hide a real bug, so it's not zero-scrutiny |
| Rendering change | Moderate — one or two reviewers, visual QA pass | Visible if wrong, but rarely corrupts underlying data |
| Bug fix in application logic (routing rules, editing operations) | Moderate — reviewer familiar with the module, regression suite required | Behavioral change outside pure UI; needs domain-aware review |
| Geometry engine change | Moderate-to-high — domain expert review, golden-file regression suite mandatory | Subtle floating-point/robustness bugs are easy to introduce and hard to see |
| Board database core change | High — multiple reviewers, mentor closely involved, extensive regression coverage | Shared foundational state; a silent bug here can corrupt design data across every downstream subsystem |
| Build system / CI config change | High — reviewed by whoever owns build infra, tested across the full platform matrix | Breaking the build or CI blocks every other engineer, not just you |

## 9. Regression Testing: Contributing to the Suite

Part 5 introduced golden-file regression testing as EDA's answer to "a silent geometry bug can slip past a normal test suite and end up in a fabricated board." As an intern, your most common contribution to this suite isn't writing the framework — it's *feeding* it: adding a new representative design that captures the bug you just fixed, so the exact same regression can never silently reappear. Expect this to be treated as close to mandatory, not optional polish, for anything behavioral. When you touch the suite, be conservative about updating a "golden" reference output — Part 5's warning applies directly to you: a golden update needs the same scrutiny as the change that caused it, because carelessly accepting a new golden output is exactly how a real regression becomes "the new normal."

## 10. Build Systems

You're unlikely to redesign CMake structure as an intern, but you will touch build configuration in small ways: adding a new source file to a `CMakeLists.txt` (Part 11, Section 8), adding a test target, or adjusting a compiler warning flag for a file you're actively cleaning up (Part 12's discussion of `/W4` vs. `/W3`). Because a broken build blocks *everyone*, build-system changes get reviewed by whoever owns that infrastructure, and it's normal for a build change to be held to a higher bar than an equivalently-sized change to application code — see Section 8's table.

## 11. Continuous Integration

Picture a typical CI pipeline for a large cross-platform C++ product like the one described in Parts 11 and 12: every pull request triggers a **build matrix** — Windows (MSVC, Debug and Release configurations) and Linux (GCC/Clang), because code that only ever builds and runs on one platform silently accumulates non-portable assumptions the other platform is what actually catches (Part 12, Section 2). On top of the build matrix, expect an automated **regression suite run** (Section 9), a **static analysis gate** (compiler warnings-as-errors, plus a dedicated static analyzer looking for likely bugs — null derefs, resource leaks, suspicious casts), and a **code review gate** requiring at least one, often more, human approvals before merge is even possible. None of this is exotic — it's the standard shape of CI at any serious C++ shop, illustrated here rather than documented as Cadence-specific.

## 12. Code Reviews: Receiving Feedback as an Intern

Part 5, Section 9 covers what a good review looks for; this section is specifically about the experience of *being reviewed* early in your career here. A few things worth internalizing:

- **Treat comments as being about the code, not you.** A terse "this leaks if `Simplify()` throws" is information, not a verdict on your competence. Reviewers moving through a queue quickly write tersely; it's rarely personal.
- **Respond to every comment, even the ones you agree with instantly.** A quiet fix with no reply leaves the reviewer wondering if you saw it. "Good catch, fixed in the next revision" costs you five seconds and closes the loop.
- **Ask when you don't understand a comment, rather than guessing.** "I don't follow why this needs a lock here — can you point me at what it's protecting?" is a far better response than silently making a change you don't understand, or silently ignoring it. This is doubly true in a codebase this old, where a comment often encodes hard-won context from an incident years before you joined.
- **Push back with evidence, not just disagreement, when you think a comment is wrong.** A benchmark, a test that demonstrates correctness, or a citation of the existing module convention (Part 5, Section 4) is a legitimate way to disagree; simply re-asserting your original approach is not.
- **Expect more rounds of review on your early PRs than you'll get later.** This isn't a signal you're doing badly — it's the natural cost of a reviewer and an author still building a shared model of what "good" looks like in this specific codebase. It converges fast.

## 13. Mentorship: How the Relationship Actually Works

Most interns on a team structured like this are paired with a mentor — sometimes a formal assignment, sometimes just "the senior engineer who owns the area you're working in" (Part 5, Section 5's discussion of code ownership is directly relevant here: find out early who that person is). The relationship typically includes:

- **Regular 1:1s** — often weekly, sometimes more often early on — where you talk through what you're stuck on, what you've learned, and what's next. Come with specific questions rather than a vague "how's it going," and you'll get far more out of the time.
- **Pairing sessions**, especially for your first change in an unfamiliar module — your mentor drives or narrates while you watch, or you drive while they navigate. This is one of the fastest ways to absorb the "why," not just the "what," of a codebase this size (echoing Part 5's advice to trace one real user action through a module in the debugger, with someone).
- **An explicit or implicit norm about how long to struggle before asking.** A widely-used rule of thumb across mature engineering teams — not unique to any one company — is something like **fifteen to thirty minutes** of genuinely stuck, unproductive struggle before you ask for help. Shorter than that, and you haven't given yourself a real chance to learn by working through it; longer than that, and you're often burning hours on something a five-minute conversation would resolve. The failure mode almost every mentor worries about more than "asks too many questions" is the opposite one: an intern who goes quiet for two days, stuck, out of a fear of looking unable to solve it alone. Asking early is not a weakness signal — going dark is the actual risk.
- **Mentors expecting to be wrong sometimes, and to be pushed back on.** A good mentor relationship isn't one-directional; if something they told you contradicts what you're seeing in the code, say so. You're allowed to be the one who's right.

## 14. Agile Workflow: Sprints, Standups, Planning, Retros

Enterprise C++ product teams commonly organize work in **sprints** — a fixed cadence, often one to two weeks, at the end of which a defined slice of work is expected to be in a shippable or near-shippable state. The rhythm around that cadence typically includes:

- **Daily standups** — a short (10-15 minute) sync where each person briefly covers what they did, what they're doing next, and anything blocking them. It's a coordination tool, not a status report to a manager — the goal is "does anyone need to talk to anyone else today," not a performance review.
- **Sprint planning** — at the start of each sprint, the team looks at the backlog (Section 15) and agrees what's realistic to take on, given everyone's current capacity.
- **Sprint review/demo** — at the end, a short walkthrough of what actually got built, sometimes to a wider audience than just the immediate team.
- **Retrospectives** — a regular, blame-light conversation about what worked and what didn't in how the team operated (not what individual people did wrong), aimed at incrementally improving process.

Some teams run a stricter Scrum cadence; others lean toward Kanban (a continuous flow of work pulled from a prioritized queue, without fixed sprint boundaries). Don't be surprised if your specific team is a hybrid — most real teams are, regardless of what the org chart's methodology slide says.

## 15. Jira (or a Jira-Like Tracker)

Expect some form of issue tracker — Jira is the most common in the industry, though the exact tool varies — organizing work into a hierarchy roughly like: **epics** (a large body of related work, spanning multiple sprints), containing **stories** or **tasks** (a concrete, sprint-sized unit of work), sometimes with **story points** attached as a rough, team-calibrated estimate of relative effort (not a literal time unit — a team's sense of "how big is this compared to things we've done before"). Bugs typically live as their own ticket type, with a severity/priority field driving triage order.

A typical intern workflow: your mentor or team lead assigns (or helps you pick) a ticket sized for where you are, you move it from "To Do" to "In Progress" when you start, you link your commits/pull request to the ticket, and you move it to "In Review" and then "Done" as it clears the pipeline in Sections 2/3/11 above. Don't be shy about asking for a ticket to be re-scoped if, once you're in the code, it turns out to be bigger (or smaller) than it looked from the outside — tickets are estimates, not contracts, and a mentor would much rather re-scope early than watch you silently struggle against a ticket that was mis-sized from the start.

## 16. Expected Coding Standards

A mature enterprise C++ shop typically enforces, in roughly this order of strictness:

- **A style guide**, usually enforced automatically by a formatter (so you rarely have to think about brace placement or spacing) plus a set of naming/structural conventions that are *not* automatically enforced and that you learn by reading surrounding code (Part 5, Section 4's point about matching existing convention over personal preference applies directly).
- **Static analysis gates in CI** (Section 11) — compiler warnings at a strict level, often `/W4`-equivalent or stricter for actively maintained code, plus a dedicated static analyzer catching likely-bug patterns before a human reviewer ever sees the diff.
- **Mandatory code review** before merge — no exceptions for "it's a small change," because small changes are exactly where a second pair of eyes catches the cheapest-to-fix mistakes (Section 12).
- **Test coverage expectations** — new behavior typically needs an accompanying test, and a bug fix without a regression test is, per Part 5, considered incomplete, not just under-polished.
- **Documentation comments on public APIs** — any function, class, or method other modules or teams call is expected to have a comment describing its contract (what it expects, what it guarantees, what can go wrong), not because comments are inherently valuable, but because a public API's *only* documentation, for a caller who will never read its implementation, is often exactly that comment.

None of this is meant to feel bureaucratic once it's habit — it's the same accumulated discipline Part 5 described for working safely in a codebase too large for anyone to hold in their head, applied to the process around the code rather than the code itself.

## The Pipeline, End to End

Here's what a typical intern bug fix looks like as it moves from "assigned to me" to "shipped," pulling together Sections 2, 9, 11, and 12:

```mermaid
flowchart TD
    A[Pick up ticket<br/>from sprint backlog] --> B[Reproduce locally<br/>minimize the repro]
    B --> C[Root-cause with<br/>debugger / logs]
    C --> D[Write the fix]
    D --> E[Add/extend a test<br/>that fails before, passes after]
    E --> F[Run locally:<br/>unit tests + relevant<br/>regression subset]
    F -->|fails| D
    F -->|passes| G[Open pull request<br/>link the ticket]
    G --> H[Code review<br/>address feedback]
    H -->|changes requested| D
    H -->|approved| I[CI: build matrix<br/>Windows + Linux]
    I -->|red| D
    I -->|green| J[CI: static analysis gate]
    J -->|fails| D
    J -->|passes| K[CI: full regression suite]
    K -->|regression found| D
    K -->|clean| L[Merge]
    L --> M[Ticket moves to Done]
```

Notice how many arrows point back to "write the fix." That's not a flaw in the pipeline — it's the pipeline working as intended. Each loop is cheaper the earlier it happens, exactly as Part 5 argued about the full feature-development pipeline; a review comment that sends you back to `D` costs you an afternoon, while the same mistake reaching a customer costs vastly more.

## What a Strong First Three Months Looks Like

A genuinely honest checklist — not "be a 10x intern by week two," but what actually separates a strong first-quarter intern from one who's merely present:

- [ ] You know who owns the module(s) you work in, and you've actually talked to them, not just looked up their name.
- [ ] You've shipped at least a handful of small, real changes — merged, in the product, not sitting in a branch.
- [ ] Every bug fix you've landed came with a regression test that fails without your fix.
- [ ] You've been on the receiving end of critical code review feedback more than once, and you can point to something you do differently now because of it.
- [ ] You've asked for help within your first half hour of being stuck, at least a few times — not waited two days.
- [ ] You can explain, in your own words, why your team scopes intern work the way it does, rather than experiencing it as an arbitrary restriction.
- [ ] You've read more code than you've written, and you know it — and you're comfortable with that ratio, not fighting it.
- [ ] You understand your team's sprint rhythm well enough to predict, without being told, roughly what a standup or a planning meeting will cover.
- [ ] At least once, you caught something in someone *else's* pull request — a missing edge case, a question worth asking — even as the newest person on the team.
- [ ] You're a little less intimidated by the size of the codebase than you were on day one. Not because it got smaller. Because you got better at finding your way around it.

That last one is the real marker. Nobody expects you to know the whole system by month three — nobody who's been here for years knows the whole system either, as Part 5 opened by pointing out. What changes is your confidence that, handed an unfamiliar corner of it, you know how to go find out.
