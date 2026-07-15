---
---
# Part 2 — PCB Design Fundamentals

## Introduction: Why You, a Software Engineer, Need to Know Any of This

You were hired to write C++, not to design circuit boards. Nobody expects you to walk out of this chapter able to lay out a 20-layer server motherboard. But every data structure you will touch on the Allegro platform — `Net`, `Trace`, `Via`, `Padstack`, `Constraint` — is a direct software encoding of a physical, electrical concept that exists on a real board sitting on someone's bench. If you don't know what the *thing* is, the *class* that models it will always feel arbitrary: fields you memorize instead of reason about.

The Allegro PCB Design Platform is, at its core, a domain-specific CAD system: a graph engine, a computational-geometry engine, a constraint-solving engine, and a file-format engine, all wearing the costume of "electronics software." This chapter gives you the domain vocabulary so that when Part 3 onward starts talking about spatial indices, graph traversal, and rules engines, you already know *what* is being indexed, traversed, and checked, and *why* anyone would bother.

Read this chapter once for concepts, then come back to it as a glossary while you read the rest of the handbook.

---

## 1. The PCB Design Workflow, End to End

A printed circuit board (PCB) is the rigid (usually fiberglass-epoxy) board with copper wiring that physically holds and electrically connects chips, resistors, connectors, and every other component in an electronic product. Designing one is not a single step — it's a pipeline, and each stage produces data the next stage consumes.

```mermaid
flowchart TD
    A[Concept / Requirements] --> B[Schematic Capture]
    B --> C[Component Placement]
    C --> D[Routing]
    D --> E[DRC / Verification]
    E -->|violations found| D
    E -->|clean| F[Manufacturing Output]
    F --> G[Fabrication + Assembly]
```

- **Concept**: engineers decide what chips and functional blocks the product needs (a power supply, a microcontroller, an RF radio, etc.).
- **Schematic capture**: engineers draw the logical circuit — what connects to what — with no regard yet for physical space.
- **Placement**: every component gets an X/Y position (and rotation, and side of board) on the physical board outline.
- **Routing**: copper traces and vias are drawn to physically realize every connection the schematic demanded.
- **DRC / verification**: automated checks confirm the physical layout obeys every electrical and manufacturing rule.
- **Manufacturing output**: the finished design is exported into standardized files a factory can consume.

Notice the loop back from verification to routing — this is iterative, not linear, and in a real design it happens hundreds or thousands of times as engineers fix violations. Every stage after concept is, in Allegro, an *editor* operating on a shared in-memory design database, and the transitions between stages are really just "which fields of the database are now considered authoritative."

**Why a software engineer needs to know this:** Nearly every Allegro subsystem you'll be assigned to owns one pipeline stage. Knowing the pipeline tells you what your subsystem receives as input, what invariants it can assume were already established upstream, and what downstream stages depend on your output being correct.

---

## 2. Schematics

A **schematic** is a diagram of a circuit's *logical* connectivity — a graph of symbols and wires — with zero information about physical size, shape, or location. Two pins connected by a schematic wire simply means "these must be electrically the same node," nothing more.

This is the critical distinction to internalize early: **logical vs. physical**. The schematic answers "what connects to what." The PCB layout answers "where is everything, and by what physical copper path are they connected." The same schematic could be realized by an infinite number of valid physical layouts — small and cramped, or spread across a huge board; that freedom (and the rules that constrain it) is most of what layout software exists to manage.

```
Schematic (logical):        Layout (physical, one of many valid realizations):
                             
  R1 ---+--- U1.PIN3          [U1]---trace---[R1]---trace---[C1]
        |                          (actual X/Y positions,
       C1                           actual copper width,
        |                           actual routed path)
       GND
```

**Why a software engineer needs to know this:** Allegro is fundamentally a layout tool that *consumes* schematic-derived connectivity (via a netlist, covered below) and is *responsible* for keeping the physical layout consistent with that logical truth for the life of the design — this "logical-vs-physical consistency" is a recurring theme (and recurring bug class) in the codebase.

---

## 3. Components

A **component** in the data model sense is not "the physical part" — it's a *design object* that bundles together everything the tools need to place, route, and manufacture around one physical device. Minimally, a component record carries:

| Field | Meaning |
|---|---|
| Reference Designator (RefDes) | Unique instance name on this board, e.g. `R14`, `U3`, `C102` |
| Part Number | The manufacturer/internal part identity, e.g. `RC0402FR-0710KL` |
| Footprint (land pattern) reference | Which physical pad geometry represents this part on copper |
| Symbol reference | Which schematic symbol represents this part logically |
| Pin/Net associations | Which of the component's pins connect to which nets |
| Placement data | X, Y, rotation, board side, once placed |

Two `R1` refdes-named resistors on two different boards are different component *instances* even if they share the same part number and footprint — RefDes is scoped to one design, not global. A component is best thought of as a join record: it links a symbol (logical), a footprint (physical), a part number (procurement/manufacturing identity), and a set of pin-to-net associations (connectivity) into one coherent object.

**Why a software engineer needs to know this:** The `Component` class you'll encounter is a hub object with foreign-key-like references into several other subsystems (symbol library, footprint library, netlist). Understanding it as "a join, not a leaf" explains why editing a component often cascades edits into several other data structures.

---

## 4. Symbols vs. Footprints — The Same Part, Two Representations

This distinction trips up almost everyone at first, so it gets its own emphasis before the two sections below dive deeper individually.

Every real component that has both a schematic identity and a physical identity is represented **twice** in the design database:

- A **schematic symbol** — an abstract, standardized 2D icon used *only* in the schematic (a triangle for an op-amp, a zig-zag or rectangle for a resistor), with numbered/named pins arranged for human readability, not physical accuracy.
- A **footprint** (land pattern) — the actual copper pad geometry, sized and spaced to match the real, physical package (e.g., an SOIC-8, a 0402 chip resistor), used *only* in the PCB layout.

```
Symbol (schematic, logical)      Footprint (layout, physical)
      ___                         ┌──┐  ┌──┐  ┌──┐  ┌──┐
  1--|   |--5                     │1 │  │2 │  │3 │  │4 │
  2--| U |--6         <-- same    └──┘  └──┘  └──┘  └──┘
  3--|   |--7          component  ┌──┐  ┌──┐  ┌──┐  ┌──┐
  4--|___|--8          links both │8 │  │7 │  │6 │  │5 │
                                  └──┘  └──┘  └──┘  └──┘
    pin numbers must match 1:1 between symbol and footprint
```

The critical invariant: pin **numbers** (not positions) must correspond exactly between a symbol and its footprint, because that's the only way the tools can guarantee that "pin 3 of U1 in the schematic" and "pin 3 of U1's footprint on the board" are the same physical lead.

**Why a software engineer needs to know this:** This is the origin of one of the most important cross-checks in the entire platform — "does my symbol's pinout match my footprint's pinout" — and mismatches here are a classic, expensive, real-world manufacturing defect (a part soldered down correctly but wired backwards). Tooling that validates symbol-to-footprint pin correspondence is a recurring feature area.

---

## 5. Footprints (Land Patterns)

A **footprint**, also called a **land pattern**, is the physical arrangement of copper pads on the board that a real component's leads solder onto, plus (usually) a silkscreen outline for human assembly reference and a mechanical courtyard/keep-out region. Footprints are defined precisely to industry package standards (IPC-7351 is the common footprint-sizing standard) so that a manufacturer's automated pick-and-place and reflow-soldering equipment produces reliable joints.

A footprint is a *library object*: one footprint definition (say, "SOIC-8_3.9x4.9mm") gets reused by every component instance that happens to be packaged that way, regardless of what the part actually *does*. A voltage regulator and a dual op-amp might share the identical SOIC-8 footprint.

**Why a software engineer needs to know this:** Footprints are geometry libraries — collections of pads, outlines, and reference points — and Allegro's footprint editor and library-management systems are fundamentally geometric-data-modeling and version-control problems (many designs sharing, and needing to stay in sync with, common library parts).

---

## 6. Nets — The Connectivity Graph

A **net** is the single most important logical concept in this entire chapter, because it is the one that becomes a *literal graph data structure* in software, and graphs are how you should be thinking about connectivity for the rest of your time on this team.

Formally: a net is the complete set of every pin, on every component, that must be at the same electrical potential — i.e., electrically connected. `GND` is a net. `VCC_3V3` is a net. `U1.PIN3_TO_R14.PIN1` (an unnamed, auto-generated net name for a two-pin connection) is a net.

Think of the entire board's connectivity as an undirected graph:

- **Vertices** = pins (on components)
- An **edge exists** between two pins if they belong to the same net
- Equivalently: each **net is a connected component** (or, once routed, a literal connected subgraph of copper) of that graph

```
Net "VCC_3V3":                  Net "GND":
   U1.pin1 ---+                    U1.pin4 ---+
              |                               |
   C1.pin1 ---+---- (all one net)   C1.pin2 ---+---- (all one net)
              |                               |
   R2.pin1 ---+                    U2.pin2 ---+
```

Before routing, a net is purely logical — a set of pins that *must* end up connected. During routing, the net gains a physical realization: traces and vias that form an actual connected copper subgraph linking every pin in that set. DRC later checks, among other things, that the physical copper graph for each net is (a) fully connected — no pin left isolated — and (b) not accidentally touching copper that belongs to a *different* net (a short).

The full board connectivity — the collection of all nets — is usually called the **netlist**, and it is the ground truth that flows from schematic capture into layout. Layout tools are not allowed to invent or drop connectivity; they can only choose *how* to physically realize the netlist they were given.

**Why a software engineer needs to know this:** Nearly every non-trivial algorithm you'll write or touch — ratsnest display, auto-router, cross-probing between schematic and layout, connectivity-based DRC, net-based search/filter UI — is a graph algorithm operating on this net graph. When someone says "walk the net," they mean literally what a graph textbook means by traversal.

---

## 7. Pads

A **pad** is a single, discrete area of exposed copper on a footprint where a component lead makes physical and electrical contact with the board (usually via solder). A footprint is, geometrically, mostly just an ordered collection of pads plus some silkscreen/outline geometry.

Pads come in variants: surface-mount pads (flat copper, component sits on top), through-hole pads (copper surrounds a drilled hole the lead passes through), and thermal pads (large exposed copper under a part for heat dissipation, e.g., under a power IC). A pad's shape (circle, rectangle, rounded rectangle, oval, custom polygon) and size are chosen to match the real solder joint geometry the part needs.

In Allegro terminology, the reusable definition of a pad's shape-per-layer (top copper shape, bottom copper shape, solder mask opening, paste mask opening, drill if any) is called a **padstack** — one padstack definition can be reused across many pads and many footprints, similar to how a footprint is reused across many components.

**Why a software engineer needs to know this:** Pads are the base-level geometric primitive that DRC spacing checks, thermal-relief generation, and copper-pour clearance algorithms all operate on. A pad is effectively a typed 2D shape object with per-layer variants — this is the first "everything is a shape" moment in the platform's geometry model.

---

## 8. Pins — Not the Same Thing as Pads

**Pin** and **pad** are related but distinct, and the platform's data model keeps them separate on purpose:

| Concept | Lives in | Represents |
|---|---|---|
| **Pin** | Symbol (schematic) and the logical component definition | A named/numbered *logical terminal* of a component — "pin 3 is the output" |
| **Pad** | Footprint (layout) | The *physical copper landing area* on the board where that terminal's lead actually solders down |

A pin is the abstract "terminal #3, function = OUTPUT" concept that exists even before you've chosen a footprint. A pad is "the copper shape at coordinate (12.4mm, 8.1mm) on the top layer." The link between them (pin 3 maps to pad 3) is exactly the symbol-to-footprint correspondence discussed in Section 4 — and it's why a single physical connector part might have one pin mapped to *multiple* pads (a ganged ground pin with two physical shield tabs), or occasionally multiple logical pins mapped to one shared physical pad.

**Why a software engineer needs to know this:** Bugs and edge cases around "pin count doesn't match pad count," or "which pad does this net actually terminate at," are a real and recurring category of connectivity-validation work. Keeping pin (logical) and pad (physical) as separate typed entities, joined by an explicit mapping, is the correct mental model — never conflate them in code or in conversation with teammates.

---

## 9. Traces

A **trace** is a segment (or connected chain of segments) of copper drawn on a signal layer that physically realizes part of a net's connectivity between two points — typically pin to pin, pin to via, or via to via.

Geometrically, a trace is best understood as a **polyline with width**: an ordered list of vertices (corner points) connected by straight or curved (arc) segments, where every segment additionally carries a copper width (and the whole trace lives on exactly one layer). This is *not* a mathematical zero-width line — the width is a first-class geometric property, because copper width determines current-carrying capacity and electrical impedance (more on that in Section 14).

```
Trace as a polyline:

  (x1,y1)              (x3,y3)
     *------------------* 
                          \  <- 45° or curved corner
                           \
                            *------------* (x4,y4)
                          (x3',y3')
     width: 0.15mm, layer: TOP, net: DATA_CLK
```

**Why a software engineer needs to know this:** A trace is the second core geometric primitive after the pad, and it's the one that makes routing, DRC, and the auto-router into computational-geometry problems: segment-segment distance checks, polyline simplification, collision detection against other traces/pads/pours, and spatial indexing (so you're not comparing every trace against every other trace) are all direct consequences of "a trace is a polyline with width."

---

## 10. Vias — Connecting Layers

A **via** is a small plated (copper-lined) hole that electrically connects copper on one layer to copper on a different layer, letting a net's routing "jump" from, say, the top layer down to an internal layer to get around an obstacle or reach a component on the other side of the board.

| Via Type | Spans | Drilled | Typical Use |
|---|---|---|---|
| **Through-hole via** | Entire board, top to bottom | Mechanically, all the way through | Simplest, cheapest, most common |
| **Blind via** | Outer layer to an inner layer (not all the way through) | From one side only, stops partway | Dense boards needing outer-to-inner jumps without wasting inner routing space |
| **Buried via** | Two inner layers only (invisible from either outer surface) | Before outer layers are laminated on | High-density interconnect (HDI), fine-pitch BGAs |
| **Microvia** | Typically one layer pair, very small diameter | Laser-drilled, not mechanically drilled | Very high density HDI boards, small diameter (<150 microns) |

```
Cross-section view (through-hole vs blind vs buried):

  Layer 1 (top)   ──●───────●───────●──
  Layer 2          │        │        
  Layer 3          │        ●────────●──  <- buried (L3-L4 only)
  Layer 4          │                 │
  Layer 5 (bottom) ─●─────────────────
                    ^through-hole     ^blind (L1 to L4-ish)
```

Every via also has a **drill diameter** (the hole itself) and a **pad diameter** (the copper ring around the hole on each layer it connects to) — and the clearance between that pad and neighboring copper is one of the most common DRC checks on a design.

**Why a software engineer needs to know this:** A via is a third geometric primitive, but a special one: it's a point object with a *layer span* rather than living on a single layer, which is exactly why the layer stackup (next section) has to be a first-class concept in the geometry engine, not an afterthought. Via modeling — spans, drill/pad pairs, and legal type-by-manufacturing-capability rules — shows up constantly in constraint and DRC code.

---

## 11. Layers and the Stackup

A PCB is not one flat sheet of copper — it's a laminated sandwich of thin copper layers separated by insulating dielectric material (commonly FR-4 fiberglass-epoxy). The specific sequence, count, thickness, and material of these layers is called the **layer stackup**.

Layers generally fall into two roles:

- **Signal layers**: carry routed traces for individual nets (e.g., TOP, BOTTOM, and internal signal layers).
- **Plane layers**: typically dedicated almost entirely to one net (usually ground or a power rail) as a large sheet of copper rather than individual traces — covered in the next section.

```
Simple 4-layer stackup cross-section:

  ══════════════════  <- L1 TOP        (signal)
  - - - - - - - - - -  <- dielectric (prepreg)
  ══════════════════  <- L2 GND        (plane)
  - - - - - - - - - -  <- dielectric (core)
  ══════════════════  <- L3 PWR        (plane)
  - - - - - - - - - -  <- dielectric (prepreg)
  ══════════════════  <- L4 BOTTOM     (signal)
```

| Layer Count | Typical Use Case |
|---|---|
| 2-layer | Simple, low-cost, low-speed hobbyist/consumer boards |
| 4-layer | Common baseline for professional products; adds dedicated GND/PWR planes |
| 6–8 layer | Moderate-complexity digital boards, some high-speed signals |
| 10–16+ layer | Complex, high-speed, high-density boards (servers, networking gear) |
| 20+ layer | Extreme density: large FPGAs/ASICs, advanced telecom/datacenter hardware |

Layer order and dielectric properties are not cosmetic choices — they directly determine controlled impedance (Section 14) and how well plane layers shield signal layers from each other (relevant to Sections 18–20).

**Why a software engineer needs to know this:** "Layer" is a dimension that nearly every geometric object in the data model is tagged with (traces and pads live *on* a layer; vias *span* a set of layers). Stackup definitions also drive impedance calculators and manufacturing rule sets, so stackup-aware logic threads through routing, DRC, and manufacturing-output code.

---

## 12. Copper Pours / Planes

A **copper pour** (also called a **plane**, or a **polygon fill**) is a large, often board-spanning area of copper — typically an entire layer or a large region of one — filled with copper and assigned to one net, most commonly `GND` or a power rail. Rather than routing hundreds of individual thin traces for a ground connection, the designer simply floods an area with copper and every pad/via on that net that touches the pour is automatically connected to it.

Pours serve several purposes at once: they reduce the resistance/inductance of high-current or shared-reference nets, they provide a return-current reference plane for signal integrity (Section 18), and they help with heat dissipation. A related, more subtle technique is **thieving copper** (or "copper thieving") — small, deliberately scattered, isolated copper dots or patterns added to otherwise-empty board areas purely to make copper density more uniform across the board, which improves manufacturing consistency (uneven copper density can cause warping or plating thickness variance during fabrication) without being electrically meaningful.

**Why a software engineer needs to know this:** A pour is not a fixed shape — it's usually a *dynamic polygon* that must be recomputed (re-flooded) whenever nearby traces, pads, or board outline geometry change, while automatically respecting clearance to everything on other nets. Pour-fill algorithms are a substantial, performance-sensitive polygon-boolean-operations problem (union, subtract, offset) in the geometry engine.

---

## 13. Differential Pairs

A **differential pair** is two traces, routed as a matched, closely-coupled pair, that together carry one high-speed signal as the *voltage difference* between them rather than each trace carrying an independent signal referenced to ground. Common examples: USB, PCIe, HDMI, Ethernet, DDR memory strobes.

The receiver only cares about the difference between the two lines, which makes differential signaling highly resistant to external noise — if noise couples equally onto both traces (which it does, if they're routed close together), it cancels out at the receiver. This only works, however, if the two traces are kept:

- **The same length** (or very tightly matched — even a small mismatch introduces timing skew, degrading the noise cancellation), and
- **A constant, controlled spacing apart** along their entire routed path (spacing changes alter the pair's impedance).

```
Differential pair, correctly routed:

  D+  ────────────╮      ╭────────────
                    ╲    ╱
                     ╲  ╱   <- spacing held constant
                    ╱  ╲
  D-  ────────────╯      ╰────────────

  Both traces stay parallel, same length, tightly coupled the whole way.
```

**Why a software engineer needs to know this:** Differential-pair routing is not "route two traces" — it's a routing tool that must treat two `Trace` objects as one *coupled unit*, enforcing simultaneous length and spacing constraints as it goes. This is a genuinely hard interactive-routing and constraint-propagation problem, and it's a real feature area on the platform.

---

## 14. Controlled Impedance

Every trace on a board behaves, electrically, like a transmission line at high enough signal speeds — meaning it has a characteristic **impedance** (measured in ohms) determined not by trace length, but by its cross-sectional geometry: trace width, copper thickness, the dielectric material and thickness between the trace and its nearest reference plane, and (for differential pairs) the spacing to its partner trace.

**Controlled impedance** means the design deliberately calculates and holds trace geometry to a target impedance (commonly 50Ω single-ended, or 90/100Ω differential) because a mismatch between the driver's output impedance, the trace's impedance, and the receiver's input impedance causes a fraction of the signal to *reflect* back down the trace instead of being absorbed at the far end — corrupting the signal, especially at high speeds (Section 18 covers the resulting symptoms in more depth).

```
Cross-section geometry that determines impedance:

        trace width (w)
        <------>
        ┌──────┐            thickness (t)
════════│      │════════    <-- signal layer
· · · · └──────┘ · · · ·    <-- dielectric, height (h) to plane
════════════════════════    <-- reference plane (GND)

  Z0 depends on: w, t, h, and the dielectric constant of the material
```

Because the formula relating geometry to impedance is well understood physics (field-solver or closed-form approximations), CAD tools can compute "what trace width do I need, given this stackup, to hit 50Ω" and enforce it automatically during routing.

**Why a software engineer needs to know this:** Controlled impedance is what turns "trace width" from a cosmetic drawing parameter into a computed, constraint-driven output of a stackup-aware physics calculation — and it's a concrete example of the platform embedding a numeric solver (not just geometry) directly into the routing constraint system.

---

## 15. Length Matching

**Length matching** (or "length tuning") is the practice of routing multiple traces — usually within a bus, or the two halves of a differential pair — to have equal (or tightly-tolerance-bounded) electrical length, because in high-speed digital systems, signal timing is directly proportional to trace length: a longer trace delivers its signal measurably later.

If several signals in a parallel bus (e.g., a memory data bus) must all arrive at the receiver within a tiny time window relative to a clock edge, and one trace is significantly longer than the others, that signal arrives late and the receiver may sample the wrong value — a real, common failure mode in memory and high-speed bus design. To fix this without physically shortening traces (which is usually impractical), designers add deliberate serpentine ("accordion") routing detours to the *shorter* traces until all traces in the group match within a specified tolerance.

```
Before matching:              After length-tuning:
  A ───────────                 A ─╭╮╭╮╭╮─── (accordion added)
  B ─────────────────           B ───────────────
  (A is shorter than B)         (A and B now equal length)
```

**Why a software engineer needs to know this:** Length matching requires the routing engine to (a) compute accurate electrical length of an arbitrary polyline — not just Euclidean pin-to-pin distance — and (b) interactively insert/remove tuning geometry while continuously re-checking against a target length constraint. It's a good example of a constraint that is *numeric* (a length in mm) layered on top of *geometric* editing.

---

## 16. Design Constraints and the Constraint Manager Concept

A **design constraint** is any rule the finished, physical layout must obey in order for the board to work correctly or be manufacturable. You've already met several without the label: "these two nets must be at least 0.15mm apart," "this trace must be 0.2mm wide to hit 50Ω," "these two differential traces must match length within 0.5mm," "this via is not allowed on this net near this connector."

Constraints generally fall into a few families:

| Constraint Family | Example |
|---|---|
| Spacing / clearance | Minimum copper-to-copper distance between different nets |
| Width | Minimum/maximum trace width (often net-specific, e.g. power nets need wider traces) |
| Impedance | Target ohms for a signal or differential pair, tying back to Section 14 |
| Length / length matching | Absolute max length, or relative match tolerance within a group |
| Manufacturing | Minimum drill size, minimum annular ring, minimum silkscreen-to-pad distance |

Because a real design can have thousands of nets each with their own rules, professional PCB tools centralize all of this into what Allegro calls a **Constraint Manager**: essentially a rules database, organized by net, net-class, or physical region, that every other tool (the interactive router, the auto-router, DRC) consults as the single source of truth for "is this allowed."

**Why a software engineer needs to know this:** This is the moment PCB design becomes explicitly a **software architecture concept**, not just an EE concept: a constraint set is a rules engine with lookup keyed by net/class/region, consulted continuously by multiple independent subsystems, that must stay consistent as the design changes. If you work anywhere near constraint management, you are writing a domain-specific rules engine, full stop.

---

## 17. DRC — Design Rule Checking

**Design Rule Checking (DRC)** is the automated process of verifying that a physical layout obeys every applicable constraint from the Constraint Manager (Section 16) — geometric rules (spacing, width) and, in modern flows, some electrical rules too (unrouted nets, opens, unintended shorts).

Conceptually, DRC needs to answer questions like: "for every pair of copper objects on the board that belong to different nets, is the distance between them ≥ the required clearance for that net pair?" Naively, that's an all-pairs comparison — for a board with tens of thousands of pads, vias, and trace segments, a naive all-pairs check is computationally infeasible to run interactively (i.e., live, as the user drags a trace).

```mermaid
flowchart LR
    A[Geometry changed] --> B[Spatial index lookup:<br/>find nearby objects only]
    B --> C[Pairwise geometric checks<br/>on candidates]
    C --> D{Violates a<br/>constraint?}
    D -->|yes| E[Flag DRC marker]
    D -->|no| F[No marker]
```

Real DRC engines instead use spatial indexing (e.g., grid buckets, R-trees, quadtrees) to quickly narrow "what else is near this object" before running exact geometric distance checks only on plausible candidates, and they aim to run this *incrementally* and in near real time so a designer sees a red violation marker appear the instant they draw a trace too close to something.

**Why a software engineer needs to know this:** DRC is explicitly called out in this handbook because it is the clearest example in the whole platform of "PCB design concept" being, underneath, a **computational geometry + spatial indexing + incremental re-evaluation** problem — the kind of systems-level, performance-critical C++ work you were likely hired to do.

---

## 18. Signal Integrity (SI)

**Signal Integrity** is the discipline of ensuring that a digital or analog signal arrives at its receiver looking like a clean, correctly-timed, correctly-shaped version of what the driver sent — free of distortions that cause the receiver to misinterpret the data. At a conceptual level, the main SI problems are:

- **Reflections**: caused by impedance mismatches (Section 14) — part of the signal bounces back toward the source instead of being absorbed, potentially overlapping and corrupting later bits.
- **Crosstalk**: unwanted coupling of energy from one trace onto a neighboring trace (via shared electromagnetic fields), effectively injecting noise from one signal onto another — worse when traces run close together for long parallel stretches.
- **Ringing / overshoot**: oscillation around the signal's target voltage as it settles, often from reflections or excessive inductance, that can momentarily cross a false-triggering threshold.

```
Clean edge:            Signal with ringing/reflection:

   ┌──────                  ╭╮┌──────
   │                       ╭╯╰╯
───┘                     ──┘
```

SI is why nearly every earlier section in this chapter exists in the first place: controlled impedance, differential pair coupling, length matching, and plane-layer references (Section 11-12) are all techniques specifically aimed at controlling SI effects.

**Why a software engineer needs to know this:** SI-aware routing/analysis features (impedance calculators, crosstalk estimation, reflection simulation hooks) are a major, physics-adjacent feature category — you don't need to derive the electromagnetics, but you do need to understand what inputs (geometry, stackup, material properties) a simulator or estimator needs from the design database, since that data pipeline is often the software half of the problem.

---

## 19. Power Integrity (PI)

**Power Integrity** is the same idea as Signal Integrity, but focused on power delivery rather than data signals: ensuring every chip on the board reliably receives clean, stable, sufficient voltage under real, rapidly-changing current demand.

Two central PI concerns:

- **Voltage drop (IR drop)**: any copper conductor has some resistance, so as current flows from the power supply, through traces/planes/vias, to a chip, the voltage at the chip is always slightly *lower* than at the source — proportional to current and copper resistance. Too much IR drop and a chip may brown out or behave unreliably. This is why power nets get wide traces and dedicated planes (low resistance = low drop).
- **Decoupling**: modern digital chips draw current in sharp, fast pulses (as internal transistors switch), and the main power supply is physically too far away (and too slow) to respond to those pulses instantaneously. **Decoupling capacitors** are placed physically close to each chip's power pins specifically to act as tiny, fast, local energy reservoirs that absorb those current spikes, keeping the local voltage stable.

**Why a software engineer needs to know this:** PI concerns (plane resistance estimation, decoupling capacitor placement-proximity checks, current-carrying-capacity-driven width rules) show up as specific, checkable design rules and analysis features — another case where physical electrical behavior becomes encoded as a constraint or an automated check in the tool.

---

## 20. EMI and EMC

**Electromagnetic Interference (EMI)** is unwanted electromagnetic energy radiated by a board (or conducted out through its cables/connectors) that can interfere with other nearby electronics. **Electromagnetic Compatibility (EMC)** is the broader property/discipline of a product not emitting excessive EMI *and* not being unduly disrupted by external electromagnetic energy — and it's typically a hard regulatory requirement (products must pass EMC certification testing before they can legally be sold in most markets).

Layout choices directly affect EMI/EMC outcomes, which is why it belongs in this chapter rather than being purely a "test lab" concern:

- Fast edge rates and poorly-referenced signal traces (routed without a continuous nearby ground plane) radiate more energy.
- Loop area matters enormously: a signal trace routed far from its ground return path forms a larger effective "antenna loop" than one routed directly over a solid ground plane.
- Plane layers (Section 12) exist partly to give every signal a low-inductance, physically-close return path, directly minimizing loop area.
- Board-edge routing and connector placement affect how easily internal noise couples onto external cables, which then radiate far more effectively than the board itself.

**Why a software engineer needs to know this:** EMI/EMC concerns motivate a class of *layout-quality checks* (return-path continuity, plane-crossing/"stitching via" analysis near layer transitions) that are geometric/topological analyses over the routed board — same computational flavor as DRC, but checking a different category of rule.

---

## 21. Manufacturing Files — What a Fab House Actually Needs

Once a design passes DRC and every constraint is satisfied, it has to be translated into files a **fab house** (the factory that physically manufactures bare boards) and an **assembly house** (which solders components onto the bare board) can consume. A complete manufacturing data package typically includes:

- Copper layer images (one per layer) — Gerbers or ODB++ (Sections 22-23)
- Drill files (hole locations and sizes, for every via and through-hole pad)
- The layer stackup specification (Section 11)
- Solder mask and silkscreen layer images
- A pick-and-place / centroid file (component RefDes, position, rotation, side — for assembly-line placement machines)
- A bill of materials (BOM) — the list of every part, quantity, and reference designator needed
- Fabrication drawings and notes (board outline, tolerances, special instructions)

Note that this is inherently a **format-translation and packaging problem**: the same internal design database gets serialized into several different, standardized external formats, each historically built for a different tool or purpose in the fab/assembly pipeline.

**Why a software engineer needs to know this:** "Generate manufacturing output" is, in software terms, a multi-format exporter/serializer subsystem with strict correctness requirements — a bug here doesn't just misbehave in the UI, it can cause a physically manufactured, unrecoverable, expensive bad board.

---

## 22. Gerbers

**Gerber** (specifically the modern **RS-274X / Gerber X2** format) is the long-standing industry-standard file format for describing PCB manufacturing images. It is fundamentally an **image-based, one-file-per-layer** format: each Gerber file describes the 2D shapes (as vector "flashes" of predefined apertures, plus draw commands) that should exist as copper (or mask, or silkscreen) on exactly one layer. A typical board therefore produces a whole *set* of Gerber files — one for top copper, one for bottom copper, one for top silkscreen, one for solder mask, and so on — plus separate drill files, since Gerber itself doesn't natively describe drill holes.

```
Board -> Gerber export produces a FILE SET:

  board.GTL   (top copper)
  board.GBL   (bottom copper)
  board.GTS   (top soldermask)
  board.GBS   (bottom soldermask)
  board.GTO   (top silkscreen)
  board.TXT   (drill file, separate format)
  ... one file per layer/purpose
```

Gerber has been the de facto universal format for decades precisely because every fab house's equipment can read it — but it has a well-known weakness: because it's just a pile of independent per-layer images, there's no single file that ties everything together with full design intent (net names, component data, drill-to-copper association) unless a supplementary "job file" and separately generated drill/BOM/placement files are all included and kept consistent by hand or by the exporting tool.

**Why a software engineer needs to know this:** Gerber export is a canonical example of geometry serialization: converting the design database's internal polygon/pad/trace representation into the specific vector-drawing command grammar the format defines, correctly, for every layer, every time — a solved-but-detail-heavy correctness problem.

---

## 23. ODB++

**ODB++** is a newer (originally Valor/Mentor-developed, now an open, widely-adopted standard) unified manufacturing data format designed specifically to solve Gerber's fragmentation problem: instead of a loose pile of independent per-layer files, ODB++ packages the *entire* manufacturing dataset — every copper layer, drill data, netlist/connectivity information, component/BOM/placement data, and stackup — into **one self-consistent, structured file/folder set**.

| | Gerber (RS-274X) | ODB++ |
|---|---|---|
| Structure | One independent file per layer/purpose | One unified, structured dataset |
| Connectivity (netlist) included | No (separate/absent) | Yes, natively |
| Component/BOM/placement data | Separate files, format varies by tool | Included natively |
| Drill data | Separate file, loosely associated | Included, associated by design |
| Risk of internal inconsistency | Higher (files can drift out of sync) | Lower (single coherent export) |
| Industry adoption | Universal, decades-old, every fab accepts it | Very widely supported, especially by larger/modern fabs |

Because ODB++ carries netlist connectivity alongside geometry, a fab's incoming CAM (computer-aided manufacturing) tooling can cross-check that the geometry it received actually matches the intended electrical connectivity — a validation step that's much harder to do reliably from a bare Gerber file set.

**Why a software engineer needs to know this:** Supporting both formats means the manufacturing-output subsystem effectively has two serialization targets with very different structural models (many flat independent files vs. one linked dataset) — a good concrete example of "same source data, multiple structurally different export formats, each with their own correctness contract."

---

## 24. IPC Standards

**IPC** (originally "Institute for Printed Circuits," now known simply as IPC — International Electronics Industry Association) is the industry standards body that publishes the reference specifications governing PCB design, fabrication, and assembly quality across the entire electronics industry. You will hear specific IPC numbers referenced casually by EE colleagues; you don't need to memorize their contents, but you should recognize the two most commonly cited:

- **IPC-2221** — the generic standard for printed board design (general design rules: conductor spacing/width guidelines, thermal considerations, and more).
- **IPC-6012** — the qualification and performance specification for rigid printed boards (defines acceptability/quality classes — e.g., Class 1 general consumer electronics, Class 2 dedicated service electronics, Class 3 high-reliability electronics like aerospace/medical — that determine how strictly a manufactured board is inspected and what defects are acceptable).

Other IPC standards get referenced for specific sub-domains — IPC-7351 for footprint/land-pattern generation (mentioned back in Section 5), IPC-A-600 for visual acceptability of finished boards, and many more — but the pattern is consistent: IPC standards are where many of the *default* numeric values in a Constraint Manager rule set (Section 16) ultimately come from, because they represent decades of accumulated, industry-vetted manufacturing tolerance data.

**Why a software engineer needs to know this:** When a constraint's default value seems oddly specific (e.g., a particular minimum annular ring in millimeters), it's very often a direct citation from an IPC standard, not an arbitrary tool default — recognizing the IPC name in a code comment or requirements doc tells you the number is externally authoritative and not something to "simplify" without checking the source standard.

---

## Summary: PCB Concepts → Software/Data-Structure Concepts

| PCB Concept | Becomes, in Software |
|---|---|
| Schematic | Logical connectivity graph editor, decoupled from physical geometry |
| Component | Hub/join object linking symbol, footprint, part number, and net associations |
| Symbol | Schematic-only graphical object with a numbered pin list |
| Footprint | Reusable library object: a collection of pad/geometry primitives |
| Net | A set of pins forming a connected component in an undirected connectivity graph |
| Pad | A typed, per-layer 2D geometric shape primitive (via a reusable padstack) |
| Pin | Logical terminal identity, joined to physical pads via symbol-footprint mapping |
| Trace | A polyline (ordered vertices/segments) with width, layer, and net attributes |
| Via | A point primitive with a layer-span, drill/pad geometry, and type constraints |
| Layer / Stackup | A dimension/tag on geometric objects; also a physics-parameter table for impedance calc |
| Copper pour / plane | A dynamically-recomputed polygon (union/subtract/offset boolean ops) |
| Differential pair | Two `Trace` objects treated as one coupled unit under shared constraints |
| Controlled impedance | A numeric solver output constraining trace width, driven by stackup data |
| Length matching | A numeric length constraint plus interactive tuning-geometry generation |
| Design constraints | A rules database (Constraint Manager) keyed by net/class/region |
| DRC | A spatial-index-accelerated geometric/electrical rule-evaluation engine |
| Signal Integrity | Physics-informed analysis/estimation features consuming geometry + stackup |
| Power Integrity | Resistance/current-driven checks (width, decoupling proximity) as constraints |
| EMI / EMC | Topological/geometric checks over routed nets (return-path, loop-area analysis) |
| Manufacturing files | A packaging/export subsystem, multiple target formats, strict correctness needs |
| Gerbers | A per-layer vector-geometry serialization format (many independent files) |
| ODB++ | A unified, structured multi-domain export format (single coherent dataset) |
| IPC standards | External source-of-truth for default numeric values in the constraint rule set |

Carry this table forward. As later chapters introduce the actual C++ classes and algorithms behind these ideas, you should be able to point at almost any class name and immediately recall which row of this table it descends from.
