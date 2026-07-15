---
---
# Part 3 — Allegro Internals (Representative Architecture)

> **A note on sourcing, please read before anything else.**
>
> Cadence's Allegro PCB Editor is closed-source. Its real internal data structures, class names, file formats, and exact algorithms are proprietary and are not published anywhere you or I can read. Nothing in this chapter is a leaked or reverse-engineered description of Allegro's actual source code, and you should never repeat anything here as if it were a documented fact about Allegro internals in a design review, a support ticket, or a resume.
>
> What this chapter *is*: a description of how large-scale interactive PCB/CAD editors are **generally** engineered in the EDA and CAD industries, synthesized from well-known computer science techniques (spatial indexing, A* search, command-pattern undo, retained-mode scene graphs), publicly available EDA and computational-geometry literature, PCB routing patents (many of which describe maze routing and shove-aware interactive routing in detail because patents are, by design, public), and standard practice for any professional 2D/3D CAD application (think AutoCAD, KiCad, or a mechanical CAD kernel — the architectural patterns rhyme across the whole industry). Every subsystem below is framed as "a system like this is typically built with..." rather than "Allegro's Router does X." Read it that way throughout.
>
> The reason this chapter exists at all: when you open unfamiliar production code in your first week — whatever tool it belongs to — you need a mental scaffold to hang it on. You need to already have an intuition for *why* there's a spatial index next to the object graph, *why* undo is implemented as a log of commands instead of full-state snapshots, and *why* editing a single trace doesn't trigger a full-board recompute. That intuition is the actual teaching goal here. Once you have it, reading real code — in this codebase or any other CAD system — goes from "wall of unfamiliar symbols" to "oh, this is the spatial index, this is the transaction log, I know what these are for."

---

## 1. The Board Database: the object everything else revolves around

At the center of almost every interactive CAD application is a single in-memory data structure usually called something like the **design database** or **board database**. Every other subsystem — the renderer, the router, the constraint checker, undo/redo, the file loader/saver — reads from and writes to this one structure. It is the "single source of truth" for the design at any instant.

A board database is typically organized as a **strongly-typed object graph**, not a flat table of numbers. Why an object graph rather than, say, a giant array of floats?

- **Domain fidelity.** A trace is not "a list of coordinates" — it's a conductor on a specific layer, belonging to a specific net, with specific width and clearance rules, possibly tapered, possibly part of a differential pair. An object graph lets each entity carry exactly the typed attributes and relationships it needs, and lets the compiler help you use them correctly.
- **Referential integrity.** A pin belongs to a component instance, which belongs to the board, and is electrically tied to a net. Modeling these as object references (or handles/IDs) rather than duplicated data means there is exactly one place that "owns" each fact, which is essential once you add undo/redo and incremental recompute (Sections 8 and on).
- **Extensibility.** New object kinds (say, a new keepout type, or a new manufacturing annotation) can be added as new classes/subtypes without disturbing the rest of the graph.

But a pure object graph with no spatial awareness is disastrous for performance. If you ask "what's near this point?" or "what does this new trace overlap?", a naive answer means walking every object on the board — for a 10,000-component, 50,000-net board with millions of geometric primitives, that is not viable at interactive (sub-16ms) latency. So a production board database is really **two data structures kept in sync**:

1. The **object graph** — the semantically rich, strongly-typed model (Board → Layers → Objects → Geometry).
2. A **spatial index** — typically a quadtree, an R-tree, or a uniform grid, per layer (or per a small number of layer groups) — that answers "what geometry exists near this location/region?" in roughly O(log n) or better, instead of O(n).

Every mutation to the object graph updates the spatial index for the affected object(s) only — this is the seed of the "incremental" theme that recurs throughout this chapter (Section 11).

```cpp
// Representative / illustrative only — not real Allegro source.
class Board {
public:
    LayerStack&        layers()        { return layerStack_; }
    NetList&           nets()          { return netList_; }
    std::vector<ComponentInstance>& components() { return components_; }

    // Spatial index queries — this is how almost every other
    // subsystem asks "what's here?" instead of scanning everything.
    std::vector<ObjectHandle> queryRegion(const Rect& area, LayerId layer) const;
    std::vector<ObjectHandle> queryPoint(const Point2D& pt, LayerId layer) const;

private:
    LayerStack   layerStack_;     // ordered stack: signal, plane, silkscreen, mask, ...
    NetList      netList_;
    std::vector<ComponentInstance> components_;

    // One spatial index per layer (or per layer-class); kept in
    // lock-step with the object graph by every mutating operation.
    std::unordered_map<LayerId, SpatialIndex> spatialIndexByLayer_;
};
```

A `LayerStack` models the physical stackup: an ordered sequence of `Layer` objects (signal layers, plane layers, solder-mask, silkscreen, drill layers, and so on), each of which owns the geometry that lives on it. Modeling layers as first-class objects (rather than an integer tag on every primitive) is what lets a system efficiently answer layer-scoped questions — "give me everything on layer `TOP`" — and lets rendering/DRC iterate layer-by-layer, which matters a great deal for both compositing (Section 5) and rule checking (Section 7).

### Object hierarchy (Topic 13)

Most CAD object models use a shallow-but-typed inheritance hierarchy plus composition, rather than either extreme (one giant class, or an unbounded inheritance tree). A representative shape:

- A common abstract base (`DesignObject` or similar) provides identity (a stable object ID/handle), an owning layer, a bounding box, undo/redo hookup, and virtual hit-test/render entry points.
- Concrete leaf types (`Trace`, `Via`, `Pad`, `CopperShape`, `Component`, `Text`) derive from it and add their own geometry and attributes.
- Composition is used far more than deep inheritance: a `ComponentInstance` *has-a* footprint definition and *has-a* list of `Pin`s, rather than a `Pin` inheriting from `Component`. A `Net` *has-a* collection of connected `Pin`s and owns the `Trace`/`Via` geometry that realizes it.

This "shallow hierarchy + composition" choice is deliberate: deep inheritance trees tend to become brittle in long-lived CAD codebases (20+ years of evolution is normal in this industry), whereas composition lets new object relationships be added without touching a fragile base-class contract.

---

## 2. Objects, Nets, Pins, Shapes: the core entity types

Every PCB design, regardless of which tool produced it, decomposes into a small number of recurring entity kinds. A representative class diagram:

```mermaid
classDiagram
    class DesignObject {
        <<abstract>>
        +ObjectId id
        +LayerId layer
        +BoundingBox bounds()
        +bool hitTest(Point2D pt, double tolerance)
        +void accept(Visitor&)
    }

    class Net {
        +string name
        +NetClass netClass
        +vector~PinRef~ pins
        +vector~ObjectId~ routedGeometry
        +double totalLength()
    }

    class Pin {
        +PinId id
        +Point2D location
        +PadStack padStack
        +NetId owningNet
    }

    class ComponentInstance {
        +RefDes refDes
        +FootprintDef footprint
        +Transform placement
        +vector~Pin~ pins
    }

    class Shape {
        <<abstract>>
    }
    class Polygon {
        +vector~Point2D~ vertices
    }
    class Arc {
        +Point2D center
        +double radius
        +double startAngle
        +double sweepAngle
    }
    class CopperShape {
        +Polygon outline
        +vector~Polygon~ voids
        +NetId owningNet
    }

    class Trace {
        +Point2D startPt
        +Point2D endPt
        +double width
        +NetId owningNet
    }

    class Via {
        +Point2D location
        +PadStack padStack
        +LayerId fromLayer
        +LayerId toLayer
        +NetId owningNet
    }

    DesignObject <|-- Trace
    DesignObject <|-- Via
    DesignObject <|-- CopperShape
    DesignObject <|-- ComponentInstance
    Shape <|-- Polygon
    Shape <|-- Arc
    CopperShape --> Polygon : outline
    Net "1" o-- "many" Pin : connects
    Net "1" o-- "many" Trace : realizes
    ComponentInstance "1" *-- "many" Pin : owns
    Pin --> Net : owningNet
```

A few things worth internalizing from this diagram, because they show up constantly in real code:

- **`Net` is a logical/electrical concept**, separate from the geometric objects (`Trace`, `Via`, `CopperShape`) that *implement* the connectivity on the board. A net can exist (as a rat's-nest, unrouted) with zero geometry. This separation — connectivity model vs. physical realization — is one of the most important ideas in the whole system, because DRC, the constraint manager, and the router all reason primarily about nets, while the renderer and geometry kernel reason primarily about shapes.
- **`Pin` belongs to a `ComponentInstance`** but is *also* referenced by a `Net`. This is the classic "many-to-one plus cross-reference" pattern in CAD object graphs: ownership (component owns its pins) is distinct from association (a pin participates in a net). Getting this distinction right is what makes operations like "delete this component" (must also detach its pins from their nets, possibly leaving dangling/incomplete nets) tractable.
- **`Shape` is the geometric vocabulary** (polygon, arc, and derived composite shapes) that both copper features and non-electrical features (silkscreen text outlines, keepouts, board outline) are built from. Keeping shape math independent of "is this a copper feature" is what allows a single geometry kernel (Section 3) to serve every layer type.

---

## 3. The geometry kernel

Underneath the "business objects" (`Trace`, `CopperShape`, and so on) sits a lower-level, deliberately dumb layer usually called a **geometry kernel**: a library of primitive shapes (points, segments, arcs, polygons, polygon-with-holes) plus a set of robust **boolean operations** (union, subtraction, intersection) and **offsetting** (growing/shrinking a shape by a clearance distance).

This is almost always factored into its own layer, separate from the semantic object model, for a few durable reasons:

- **Numerical robustness is a specialty in its own right.** Polygon boolean operations are notoriously easy to get subtly wrong at the edge cases (collinear edges, near-zero-length segments, self-intersecting input from a bad footprint) and a system that gets this wrong produces silently incorrect copper pours or DRC results. Investing serious engineering in one well-tested kernel and reusing it everywhere is much safer than reimplementing polygon clipping ad hoc in the router, in DRC, and in plane-shape generation.
- **Reuse across very different callers.** The same union/subtraction primitives are needed to (a) generate a copper pour shape that fills an area minus clearance around every other net's geometry, (b) compute a via's annular ring, (c) generate a solder-mask opening, and (d) support the "shove" step of interactive routing (Section 6.3). One kernel, many callers.
- **Independent optimization.** Boolean ops on polygons are usually implemented with classic computational-geometry algorithms — Bentley–Ottmann-style plane sweeps for intersection-finding, Weiler–Atherton or Vatti-style polygon clipping for boolean combination — and these benefit from being tuned and tested in isolation from higher-level CAD logic.

Representative interface:

```cpp
// Representative / illustrative only.
namespace geom {
    // A polygon may have holes (outer ring + inner rings).
    struct PolygonWithHoles {
        Ring outer;
        std::vector<Ring> holes;
    };

    std::vector<PolygonWithHoles> booleanUnion(const std::vector<PolygonWithHoles>& shapes);
    std::vector<PolygonWithHoles> booleanSubtract(const PolygonWithHoles& a,
                                                   const std::vector<PolygonWithHoles>& subtract);
    PolygonWithHoles offset(const PolygonWithHoles& shape, double distance); // clearance grow/shrink

    bool intersects(const PolygonWithHoles& a, const PolygonWithHoles& b);
    double distanceBetween(const PolygonWithHoles& a, const PolygonWithHoles& b);
}
```

Arcs deserve a special mention: PCB geometry (teardrops, rounded traces, arc-based routing) genuinely needs circular arcs, not just polygons, but most boolean-operation algorithms are polygon-only. A common, pragmatic approach is to **tessellate arcs into short line segments** for boolean-op purposes (with an error tolerance tied to the current zoom/manufacturing precision) while keeping the arc as the "true" representation for display and for length/clearance calculations that can be solved in closed form. This tension — exact circular math vs. polygon-approximated math for the operations that need it — is a recurring theme in CAD geometry kernels generally.

---

## 4. Spatial indexing, hit testing, and the selection engine (Topics 6, 12)

### Why a spatial index

Interactive editing lives and dies on one operation: given a screen pixel the user clicked, or a rectangular marquee they dragged, *what design objects are there?* Answering that by scanning every object on the board is O(n) per click; on a dense board that is not interactive-speed. Instead, a per-layer spatial index — a **quadtree** (recursively subdivide space into quadrants until each leaf holds a small number of objects) or an **R-tree** (a B-tree-like structure of nested bounding rectangles) — narrows "what's near this point" down to O(log n) candidates before any expensive geometric math runs.

| Structure        | Good at                                                                                             | Typical use in CAD                                                   |
| ---------------- | --------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Uniform grid     | Very fast insert/query when objects are roughly uniform in size and density                         | Simple/embedded routing grids, coarse pre-filtering                  |
| Quadtree         | Adapts to non-uniform density, simple recursive implementation                                      | General-purpose per-layer object index                               |
| R-tree / R*-tree | Handles rectangles of very different sizes well, good for large polygons + tiny pads mixed together | Spatial index for mixed geometry sizes (pads, planes, board outline) |

### The two-phase hit test (Topic 12)

Precise geometric hit testing — "is this exact point inside this polygon, or within N microns of this arc's edge" — is comparatively expensive per object. So virtually every CAD system uses a **two-phase filter**:

1. **Broad phase**: query the spatial index with a small tolerance rectangle around the click point (or the marquee rectangle) to get a short candidate list using cheap axis-aligned bounding-box (AABB) comparisons.
2. **Narrow phase**: run exact geometric hit tests only on that short candidate list — point-in-polygon for shapes, point-to-segment distance for traces, point-to-arc distance for arcs — respecting a small pixel-to-world tolerance so users can click "near" a thin trace and still hit it.

```cpp
// Representative / illustrative only.
std::optional<ObjectHandle> Board::pickAt(const Point2D& worldPt, LayerId activeLayer,
                                           double pickToleranceWorldUnits) const {
    Rect probe = Rect::centeredOn(worldPt, pickToleranceWorldUnits);

    // Broad phase: cheap AABB filter via the spatial index.
    std::vector<ObjectHandle> candidates = queryRegion(probe, activeLayer);

    // Narrow phase: exact geometry test, closest match wins.
    std::optional<ObjectHandle> best;
    double bestDist = std::numeric_limits<double>::max();
    for (auto& h : candidates) {
        double d = objectAt(h)->distanceTo(worldPt);
        if (d <= pickToleranceWorldUnits && d < bestDist) {
            best = h;
            bestDist = d;
        }
    }
    return best;
}
```

A few refinements that real systems layer on top of this basic pattern:

- **Layer-aware picking.** Only the active/visible layer(s) are usually eligible for picking by default, with a modifier key or a "pick from all layers" mode for exceptions — otherwise clicking on a busy 40-layer board is ambiguous.
- **Priority ordering.** When multiple candidates tie (e.g., a via sits exactly on a trace endpoint), object-type priority (pins/vias often outrank traces, which outrank shapes) resolves the tie predictably.
- **Marquee (rectangle) selection** reuses the same spatial-index broad phase but asks for full-containment or any-intersection against the query rectangle instead of point distance, and simply returns every survivor — no "closest" narrowing needed.

This is the **selection engine**: broad-phase spatial query + narrow-phase exact test + tie-breaking policy, invoked on every mouse click and every marquee drag, hundreds of times per editing session, so its performance profile (not its complexity) is what buyers of these tools actually feel.

---

## 5. The rendering engine (Topics 5, 14, 15, 16)

### Retained-mode vs. immediate-mode

There are two broad philosophies for turning a model into pixels:

|                            | Immediate mode                                                                                     | Retained mode                                                                                                                                     |
| -------------------------- | -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| What's kept between frames | Nothing — every frame, the app walks the model and issues draw calls from scratch                 | A separate "scene" data structure (display lists, vertex buffers, cached layer bitmaps) that persists and is only updated where the model changed |
| Pro                        | Simple mental model, no separate scene state to keep in sync                                       | Much cheaper per-frame cost once built; enables partial/dirty-region updates                                                                      |
| Con                        | Cost scales with total model size every single frame — bad for boards with millions of primitives | More implementation complexity; scene must be kept consistent with the model on every edit                                                        |

Professional CAD viewers are almost always **retained-mode with incremental updates**, layered over an immediate-mode graphics API (Direct3D/OpenGL/Vulkan) at the very bottom. The typical structure is:

- **Per-layer cached geometry buffers** (e.g., vertex buffers of triangulated shapes) built once and only rebuilt for the specific objects that changed, not the whole layer.
- A thin immediate-mode draw call per frame that just says "composite these already-built layer buffers," rather than re-walking the object graph.
- A **dirty-region** or **dirty-object** list, populated by the same mutation path that updates the spatial index (Section 1), that tells the renderer exactly which cached buffers need regeneration before the next frame.

### Layer-based compositing

Because a PCB genuinely *is* a stack of physical layers, rendering naturally follows suit: each layer is rendered (or has its cached buffer regenerated) independently, then the layers are **composited** together in stackup order with per-layer color, opacity, and visibility — closely analogous to how an image editor composites layers. This has practical benefits beyond conceptual cleanliness: toggling a layer's visibility, or "X-ray" / see-through modes, is then just a compositing-flag flip, not a geometry recompute; and a layer whose geometry didn't change this frame can reuse its cached buffer untouched.

### Level of detail (LOD)

At real-world board scale, rendering every drill hole, every silkscreen character stroke, and every polygon vertex at all zoom levels is both wasteful and visually useless — at a zoomed-out view of an entire 300mm board, a 0.1mm pad is sub-pixel anyway. So renderers apply **level-of-detail** techniques:

- Below some pixel-size threshold, small features collapse to simplified proxies (a filled dot instead of a fully rendered pad stack with plating rings), or are culled entirely.
- Text and silkscreen detail may drop out entirely at low zoom and reappear once it would be legible.
- Densely packed via arrays / stitching vias can be rendered as a coarser aggregate pattern when zoomed out, and as individually accurate pad stacks when zoomed in.

### Zoom (Topic 15) — it's a matrix, and it's paired with LOD

Zooming is fundamentally a **viewport transform**, not a "redraw everything bigger" operation. The renderer maintains a transform (conceptually an affine matrix, or explicit scale + pan offset) that maps world coordinates (design units, e.g. nanometers or mils) to screen pixels:

```
screen.x = (world.x - viewport.originX) * viewport.scale
screen.y = (world.y - viewport.originY) * viewport.scale
```

Zooming in/out changes `viewport.scale` (usually anchored so the point under the cursor stays fixed, which requires solving for a new origin such that that world point maps to the same screen point before and after the scale change). Critically, **zooming does not imply re-walking the model** — the cached per-layer buffers from Section 5.2 are reused; only the transform applied when compositing them to the screen changes, which is cheap (a GPU-side matrix multiply). What *does* change with zoom is the LOD selection described above — as `viewport.scale` crosses thresholds, the renderer swaps which cached representation (full detail vs. simplified) it composites, and it may need to regenerate a cached buffer at a new tessellation tolerance (recall from Section 3 that arcs are tessellated to an error tolerance — that tolerance is usually chosen relative to current screen scale, so an arc gets more segments when zoomed in and fewer when zoomed out).

### Pan (Topic 16) — a viewport translation plus dirty-rect redraw

Panning changes `viewport.originX/Y` and otherwise reuses the exact same cached geometry and the exact same LOD tier (unless the pan happens to cross a zoom-adjacent LOD boundary, which it normally doesn't, since pan doesn't change scale). The classic optimization here is **dirty-rectangle / scroll-and-fill redraw**: rather than repainting the entire viewport, the renderer can blit (shift) the portion of the previous frame that's still valid in the new viewport position, and only render the newly exposed strip along the edge the view panned toward. Modern GPU-composited UIs often skip the blit trick and simply recomposite cached layer buffers against the new transform every frame (cheap, per Section 5.2), but the *conceptual* dirty-region idea — "only recompute what actually changed on screen" — is the same optimization principle whether it's applied to pixels (pan) or to cached vertex buffers (edits).

---

## 6. The routing engine (Topics 3, 18, 19)

Routing is the process of generating copper geometry (traces, vias) that satisfies a net's connectivity while obeying design rules. There are two big families of algorithms, and understanding the difference matters because it explains a lot of behavioral differences between routers you'll encounter.

### 6.1 Grid-based (maze / Lee-style) routing

The classic approach, going back to the **Lee algorithm** (1961) and still the conceptual basis for a lot of automatic/maze routing literature: overlay the routable area with a discrete grid. Each grid cell is a node in a graph; edges connect adjacent cells (4- or 8-connected). Finding a path from a source pin to a target pin becomes a **shortest-path search** over this graph.

- **Breadth-first search (Lee's original formulation)** expands outward in "waves" from the source until it reaches the target, guaranteeing the shortest path in unweighted grid-distance terms, then traces back the path.
- **A\* search** is the practical modern refinement: instead of expanding uniformly in all directions, it uses a priority queue ordered by `f(n) = g(n) + h(n)`, where `g(n)` is the actual cost accumulated so far and `h(n)` is an admissible heuristic estimate of remaining cost (typically Manhattan or Euclidean distance to the target). This focuses the search toward the goal and is dramatically faster than plain BFS on large boards, while still finding an optimal (lowest-cost) path if the heuristic never overestimates.

{% raw %}

```cpp
// Representative / illustrative only — classic A* over a routing grid.
double heuristic(GridCell a, GridCell b) { return manhattanDistance(a, b); }

std::vector<GridCell> aStarRoute(const RoutingGrid& grid, GridCell start, GridCell goal) {
    PriorityQueue<GridCell, double> open;   // ordered by f = g + h
    std::unordered_map<GridCell, double> gScore{{start, 0.0}};
    std::unordered_map<GridCell, GridCell> cameFrom;
    open.push(start, heuristic(start, goal));

    while (!open.empty()) {
        GridCell current = open.popLowest();
        if (current == goal) return reconstructPath(cameFrom, current);

        for (GridCell neighbor : grid.neighborsOf(current)) {
            double stepCost = grid.traversalCost(current, neighbor); // see cost function below
            if (stepCost == INFEASIBLE) continue;                    // blocked / violates clearance
            double tentativeG = gScore[current] + stepCost;
            if (tentativeG < gScore.count(neighbor) ? gScore[neighbor] : INF_D) {
                cameFrom[neighbor] = current;
                gScore[neighbor] = tentativeG;
                open.push(neighbor, tentativeG + heuristic(neighbor, goal));
            }
        }
    }
    return {}; // no path found
}
```

{% endraw %}

The **cost function** for `traversalCost` is where routing "intelligence" actually lives. It typically combines:

- A base distance cost (encourage shortest paths).
- A **layer-change penalty** (discourage unnecessary vias — vias cost manufacturing yield and signal integrity).
- A **congestion/blockage cost** (cells near existing traces of *other* nets cost more, or are outright blocked if they'd violate clearance).
- A **bend penalty** (discourage unnecessary direction changes, both for manufacturability and signal integrity).
- Rule-driven costs (avoid areas under BGA fanout, respect keepouts, prefer certain layers for certain net classes).

| Approach                  | Model                                                                             | Strength                                                                    | Weakness                                                                                                                                     |
| ------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| Grid-based (Lee/maze, A*) | Discretized cells, graph search                                                   | Simple, provably finds shortest path w.r.t. grid, easy to add cost terms    | Grid resolution vs. memory/speed tradeoff; diagonal/45° traces and fine geometry are awkward on a coarse grid                               |
| Shape-based / gridless    | Continuous geometry, routes as sequences of segments/arcs between obstacle shapes | Naturally handles arbitrary angles, exact clearances, dense modern geometry | Path-search algorithms are more elaborate (visibility graphs / channel routing over the actual polygon obstacles rather than a uniform grid) |

Modern professional routers generally favor **shape-based (gridless) routing**: instead of quantizing the board into a grid, the algorithm reasons directly about the polygons that already exist (pads, other traces, keepouts) and searches for a path through the free space between them — often modeled as a **visibility graph** or **channel graph** connecting the corners/edges of obstacles, then run through a shortest-path search conceptually similar to the A* approach above, just over a continuous-geometry graph instead of a grid graph. This avoids the grid-resolution/memory tradeoff and produces cleaner, more compact geometry, at the cost of a more sophisticated obstacle-adjacency data structure (which, notably, leans heavily on the same spatial index and geometry kernel described in Sections 3–4).

### 6.2 Global vs. detailed routing

Large-scale automatic routers commonly split the problem into two passes, both well documented in general EDA literature:

1. **Global routing** assigns each net to a coarse region/channel plan (which general corridor it will travel through) without committing to exact geometry — this bounds the search space for the harder second pass and helps balance congestion across the board.
2. **Detailed routing** works within each region to produce the exact trace geometry (grid-based or shape-based, per above), honoring the global plan.

### 6.3 Interactive / push-and-shove routing (Topic 19)

This is the routing mode you'll see engineers use constantly and is worth understanding at the algorithm level because it's genuinely elegant. In **push-and-shove routing**, the user drags a trace (or draws a new one) interactively, and instead of just refusing to violate clearance against a neighboring trace, the system **automatically nudges the neighboring geometry out of the way**, and can cascade that nudge to *its* neighbors, all while keeping every affected net's connectivity and constraints (Section 7) intact.

Conceptually, this is a form of **local constraint propagation / iterative geometric relaxation**, similar in spirit to constraint-solving in physics engines or CAD sketch solvers:

1. As the user's cursor moves, the router computes a **candidate path** for the trace being edited (often re-running a fast local shape-based search, per Section 6.1, constrained to the local neighborhood rather than the whole board).
2. The candidate path is checked against the spatial index (Section 4) for clearance violations against neighboring geometry.
3. For each violated neighbor, the algorithm computes a minimal **displacement** (a shove vector) — the smallest geometric adjustment to the neighbor's path that restores legal clearance — while preserving that neighbor's own connectivity (its endpoints stay pinned to its pins/vias) and its own routing rules (width, other clearances).
4. That displaced neighbor may now itself violate clearance against *its* other neighbors — so the same procedure recurses outward, one shove triggering the next, until the system reaches a stable, fully legal configuration or hits an iteration/distance limit (at which point it typically refuses the move, or leaves a violation flagged for the user, rather than shoving indefinitely).
5. Because this cascades through the object graph, it is executed inside a single **transaction** (Section 8) so that if the shove sequence cannot converge to a legal state, the entire attempted edit can be rolled back atomically rather than leaving the board half-shoved.

```mermaid
flowchart TD
    A[User drags trace segment] --> B[Compute candidate path for dragged trace]
    B --> C[Spatial-index query: neighbors within clearance envelope]
    C --> D{Any clearance<br/>violations?}
    D -- No --> E[Commit new geometry in one transaction]
    D -- Yes --> F[Compute minimal shove vector<br/>for each violated neighbor]
    F --> G[Apply tentative displacement<br/>to neighbor, re-check its own neighbors]
    G --> D
    F -.iteration/distance limit exceeded.-> H[Reject move / flag unresolved violation]
```

The reason this feels "live" to a user (traces visibly sliding out of the way in real time as you drag) is that each iteration only touches a **small, spatially-local neighborhood** — again, the spatial index is what makes it feasible to find "who's nearby" fast enough to run this loop at interactive frame rates, and the incremental-update discipline (Section 11) is what keeps DRC and rendering in sync with each cascading shove without re-checking the whole board.

---

## 7. The constraint manager and DRC (Topics 4, 17)

### The constraint manager as a rules engine

Modern PCB tools expose electrical and physical rules — minimum spacing, trace width, differential pair matching, impedance targets, maximum/minimum net length, layer restrictions — through something that behaves like a **spreadsheet-backed rules engine**: rules are organized into named rule sets (often hierarchical — a default board-wide rule, overridden per net class, overridden per individual net), and the UI presentation genuinely resembles a spreadsheet because that's a good conceptual fit — rows are objects (nets, net classes), columns are rule parameters (min spacing, target impedance, max length), and cells are the effective (possibly inherited/overridden) values.

Underneath that spreadsheet UI sits a **rule evaluation engine** with two halves:

1. **Rule resolution** — given an object (say, a specific trace on a specific net), determine which rule applies, respecting the override hierarchy (object-level rule > net-class rule > board default, or whatever precedence the tool defines).
2. **Rule evaluation / checking** — given the resolved rule and the actual geometry, determine pass/fail (and by how much), typically by querying the geometry kernel and spatial index for the actual measured value (e.g., "actual clearance between this trace and its nearest neighbor of a different net") and comparing it against the resolved threshold.

```cpp
// Representative / illustrative only.
struct SpacingRule { double minClearance; };

SpacingRule resolveSpacingRule(const Net& net, const Board& board) {
    if (auto override = board.objectLevelRule<SpacingRule>(net.id())) return *override;
    if (auto classRule = board.netClassRule<SpacingRule>(net.netClass())) return *classRule;
    return board.defaultRule<SpacingRule>();
}

std::vector<DrcViolation> checkSpacing(const DesignObject& obj, const Board& board) {
    SpacingRule rule = resolveSpacingRule(board.netOf(obj), board);
    Rect searchArea = obj.bounds().expandedBy(rule.minClearance);

    std::vector<DrcViolation> violations;
    for (ObjectHandle neighborHandle : board.queryRegion(searchArea, obj.layer())) {
        const DesignObject& neighbor = *board.objectAt(neighborHandle);
        if (neighbor.id() == obj.id() || board.netOf(neighbor).id() == board.netOf(obj).id())
            continue; // same object or same net: no spacing violation between them
        double actual = geom::distanceBetween(obj.shape(), neighbor.shape());
        if (actual < rule.minClearance)
            violations.push_back({obj.id(), neighbor.id(), actual, rule.minClearance});
    }
    return violations;
}
```

### DRC (Design Rule Check) as spatial query + geometric evaluation (Topic 17)

Notice that the sketch above *is* a DRC check: it is nothing more than "spatial-index query to find nearby candidates, then a geometric measurement per candidate, then a comparison against a resolved rule." This is the general shape of essentially every spacing/clearance-style DRC rule. Other rule categories (length matching, impedance, differential-pair skew) follow the same two-stage pattern but substitute different measurements — net length is a sum over the routed geometry belonging to that net rather than a distance-to-neighbor query; impedance is typically a lookup/estimate driven by trace width, layer stackup dielectric properties, and reference-plane distance rather than a live geometric measurement, but is still evaluated against a resolved rule and reported as a DRC-style pass/fail/warning.

```mermaid
flowchart LR
    subgraph Trigger
        A[Object created/moved/resized] 
    end
    A --> B[Mark object + its net dirty]
    B --> C[Spatial-index query:<br/>expand bounds by max relevant rule distance]
    C --> D[Resolve applicable rule<br/>rule-set hierarchy]
    D --> E[Geometry kernel measurement<br/>distance / length / overlap]
    E --> F{Within rule?}
    F -- Yes --> G[Clear any prior violation marker]
    F -- No --> H[Create/update DRC violation marker]
    G --> I[Render updated DRC markers<br/>for affected region only]
    H --> I
```

### Why DRC must be incremental (ties into Topic 11)

Running the full rule set against the entire board on every single edit does not scale once you're at production board sizes (10,000+ components, hundreds of thousands of geometric primitives). The standard answer, used broadly across CAD/EDA tooling, is **dirty-region / incremental recomputation**:

- Every mutation marks the specific object(s) it touched — and, transitively, objects whose *own* rule evaluation could be affected (typically anything spatially near the edit, found via the same spatial index) — as "dirty."
- A background or end-of-transaction pass re-runs rule checks *only* for dirty objects and their spatially-adjacent neighborhood, not the whole board.
- The result is that editing one trace on a 10,000-component board costs roughly "check this trace and whatever's nearby," not "recheck 10,000 components," which is what keeps DRC feedback near-real-time as you edit.

This dirty-tracking discipline is genuinely one of the most important ideas in this whole chapter — it is the single biggest reason large interactive CAD tools stay responsive as designs grow, and it recurs in identical form for rendering (Section 5), routing cost-map updates (Section 6), and undo (Section 8).

---

## 8. Undo/redo and database transactions (Topics 7, 10)

### Command pattern, not state snapshots

Storing a full copy of the board database before/after every edit for undo purposes would be prohibitively expensive at real design sizes. Instead, large CAD applications almost universally implement undo/redo with the **command pattern**: every user-visible edit is represented as a command object capturing enough information to both **apply** the change and **invert** it.

```cpp
// Representative / illustrative only.
class Command {
public:
    virtual void execute(Board& board) = 0;
    virtual void undo(Board& board) = 0;
    virtual ~Command() = default;
};

class MoveObjectCommand : public Command {
public:
    MoveObjectCommand(ObjectHandle obj, Vector2D delta) : obj_(obj), delta_(delta) {}
    void execute(Board& board) override { board.translate(obj_, delta_); }
    void undo(Board& board)    override { board.translate(obj_, -delta_); }
private:
    ObjectHandle obj_;
    Vector2D delta_;
};

class UndoStack {
public:
    void push(std::unique_ptr<Command> cmd, Board& board) {
        cmd->execute(board);
        redoStack_.clear();          // a fresh edit invalidates the redo history
        undoStack_.push_back(std::move(cmd));
    }
    void undo(Board& board) {
        if (undoStack_.empty()) return;
        auto cmd = std::move(undoStack_.back()); undoStack_.pop_back();
        cmd->undo(board);
        redoStack_.push_back(std::move(cmd));
    }
    void redo(Board& board) {
        if (redoStack_.empty()) return;
        auto cmd = std::move(redoStack_.back()); redoStack_.pop_back();
        cmd->execute(board);
        undoStack_.push_back(std::move(cmd));
    }
private:
    std::vector<std::unique_ptr<Command>> undoStack_, redoStack_;
};
```

For complex operations that touch many objects at once (push-and-shove's cascading displacement from Section 6.3 is the canonical example), a **composite command** groups a sequence of primitive commands so the whole group undoes/redoes as one atomic user-visible step, even though internally it may have executed dozens of individual object mutations.

### Transactions: why grouping matters beyond undo (Topic 10)

The command/composite-command pattern above solves undo, but there is a second, related need: keeping the **UI, the constraint manager, and the spatial index consistent** while a multi-step edit is in flight. If push-and-shove is displacing six neighboring traces one at a time, you do not want DRC re-evaluating and flashing violation markers after each intermediate micro-step, nor do you want the renderer repainting six times for what the user experiences as one drag gesture.

The standard solution is a **transaction** (sometimes called an edit or begin/commit block) that wraps a batch of mutations:

```cpp
// Representative / illustrative only.
class Transaction {
public:
    explicit Transaction(Board& board) : board_(board) { board_.beginTransaction(); }
    ~Transaction() {
        if (!committed_) board_.rollbackTransaction();
    }
    void commit() {
        board_.commitTransaction();   // triggers: spatial index flush, dirty-DRC pass,
                                       // dirty-render pass, single undo-stack push
        committed_ = true;
    }
private:
    Board& board_;
    bool committed_ = false;
};
```

Within a transaction, mutations still update the spatial index and mark dirty regions immediately (so the *next* mutation in the same transaction sees consistent state — e.g., the shove cascade needs each step's spatial index up to date to find the *next* neighbor to check), but expensive **cross-cutting passes** — full incremental DRC re-evaluation, render buffer regeneration, and pushing a single entry onto the undo stack — are deferred until `commit()`. If anything goes wrong mid-transaction (the push-and-shove cascade in Section 6.3 hits its iteration limit without converging), `rollbackTransaction()` unwinds every mutation made since `beginTransaction()`, so the board is never left in a half-edited, rule-inconsistent state. This atomicity guarantee is exactly analogous to a database transaction in the ACID sense, applied to an in-memory object graph instead of a disk-backed relational store.

---

## 9. File formats: general concepts (Topic 8)

CAD file formats — regardless of vendor — tend to converge on a small set of recurring design decisions, because they're all solving the same problem: persist a large, richly typed object graph, load it back byte-for-byte semantically, and stay compatible across years of format evolution.

- **Binary vs. text.** Text/ASCII formats (S-expression-based, XML-based, or custom line-oriented formats) are human-diffable, easier to hand-edit or script against, and compress well under version control, at the cost of larger file size and slower parse. Binary formats are far more compact and faster to load (especially for million-primitive designs), at the cost of needing dedicated tooling to inspect and being unfriendly to text-based version control diffing. Many professional tools support both — a native (often binary, or binary-ish) working format for performance, plus a text/exchange format (IPC-2581, ODB++, Gerber/drill for manufacturing handoff, or a scripting-friendly export) for interoperability.
- **Versioning.** Every serialized record is typically tagged, directly or indirectly, with a **format version**. Loaders branch on that version to know which fields exist, which have changed meaning, and which need to be defaulted or migrated. A common pattern is a monotonically increasing version counter checked against a table of "features introduced at version N," rather than embedding assumptions about version numbers throughout the codebase.
- **Backward compatibility strategies.** Two directions matter and are handled differently:
  - *Old file, new software* ("upgrade on load"): the loader recognizes an old version tag and runs one or more migration steps (sometimes literally a chain of small transformation passes, each bumping the in-memory model from version N to N+1) until the design is normalized to the current in-memory schema. This is essentially schema migration, the same concept used in database systems.
  - *New file, old software* ("graceful forward degradation"): harder, and often only partially supported — a common approach is to tag newer, unrecognized constructs so an older reader can at least skip them without corrupting the rest of the file, rather than failing to load entirely.
- **Chunked/sectioned layout.** Rather than one monolithic blob, professional CAD formats are commonly organized into independently parseable sections (header/metadata, layer stackup definition, component library/footprints, net list, geometry, rule definitions) often with a table of contents or offset index up front. This allows partial loads (e.g., reading just the header to show a file preview) and more resilient recovery if one section is damaged.
- **Referential encoding.** Because the in-memory model is a graph with lots of cross-references (pin → net, trace → net, component → footprint definition), serialized formats typically store those references as IDs/indices rather than duplicating data, then resolve them into live pointers/handles during a post-load "link" pass — directly mirroring the object-graph-plus-handles structure described in Section 1.

---

## 10. Interactive editing, end to end (Topic 20)

Everything above is a subsystem. What actually happens, top to bottom, when an engineer drags a trace on screen? This is where the pieces connect.

```mermaid
sequenceDiagram
    participant User
    participant EventLoop as UI Event Loop
    participant Selection as Selection Engine
    participant Cmd as Command / Router Logic
    participant Txn as Transaction
    participant DB as Board Database
    participant Spatial as Spatial Index
    participant DRC as Constraint Manager / DRC
    participant Render as Rendering Engine

    User->>EventLoop: mouse down at screen (x, y)
    EventLoop->>EventLoop: screen -> world transform (Section 5.4)
    EventLoop->>Selection: pickAt(worldPt)
    Selection->>Spatial: queryRegion(probe rect)
    Spatial-->>Selection: candidate objects
    Selection->>Selection: narrow-phase exact hit test
    Selection-->>EventLoop: picked trace segment

    User->>EventLoop: drag to new position
    EventLoop->>Cmd: begin interactive move (push-and-shove)
    Cmd->>Txn: beginTransaction()
    Cmd->>Spatial: query neighbors within clearance envelope
    Cmd->>DB: tentative geometry update (dragged trace)
    Cmd->>DB: cascading shove updates (neighbors)
    DB->>Spatial: update index entries per mutated object
    DB-->>Cmd: dirty object set

    User->>EventLoop: mouse up (commit gesture)
    EventLoop->>Cmd: finalize move
    Cmd->>Txn: commit()
    Txn->>DRC: incremental re-check(dirty objects + neighborhood)
    DRC->>Spatial: nearby-object queries per dirty object
    DRC-->>Txn: updated violation set
    Txn->>Render: mark dirty layers/regions
    Txn->>DB: push composite command onto undo stack
    Render->>Render: regenerate cached buffers for dirty regions only
    Render-->>User: updated frame (new geometry + DRC markers)
```

Reading this sequence diagram is, in a real sense, the summary of this entire chapter: **event loop → hit test (spatial index) → command execution (transaction) → mutate board database (+ spatial index) → incremental constraint check (spatial index again) → incremental render (dirty regions) → undo stack entry.** Every subsystem discussed above is a named participant in this one flow, and the reason the flow *feels* instantaneous to the user, on boards with tens of thousands of objects, is entirely due to the "incremental/dirty" discipline repeated at every stage — nothing here is O(board size) except the very first load.

---

## Putting it together

The board database is not "one subsystem among many" — it is the hub every other subsystem reads from and writes back into, almost always mediated through the spatial index for anything spatial, and almost always wrapped in a transaction for anything that mutates state. Holding that one fact in your head will make most unfamiliar CAD code legible: whatever module you're staring at, ask "what does it read from the database, what spatial index does it query, and does it mutate through a transaction?" and you'll usually be most of the way to understanding it.

{% raw %}

```mermaid
flowchart TB
    UI[UI Event Loop<br/>mouse/keyboard, viewport transform]

    subgraph Core["Board Database (object graph + per-layer spatial index)"]
        DB[(Board / Layers / Nets / Objects)]
        SP[[Spatial Index<br/>quadtree / R-tree per layer]]
        DB <---> SP
    end

    Sel[Selection Engine<br/>hit testing]
    Route[Routing Engine<br/>grid & shape-based search,<br/>push-and-shove]
    Cons[Constraint Manager / DRC<br/>rule resolution + evaluation]
    Rend[Rendering Engine<br/>retained-mode, LOD, compositing]
    Undo[Undo/Redo<br/>command log]
    Geo[Geometry Kernel<br/>boolean ops, offsetting]
    Txn{{Transaction<br/>begin / commit / rollback}}
    File[File I/O<br/>load / save, versioned schema]

    UI --> Sel
    Sel --> SP
    UI --> Route
    UI --> Undo

    Route --> Txn
    Sel --> Txn
    Txn --> DB
    Txn --> Undo
    Txn -->|on commit: dirty set| Cons
    Txn -->|on commit: dirty set| Rend
```

{% endraw %}

    Route --> Geo
    Cons --> Geo
    Route --> SP
    Cons --> SP

    Rend --> DB
    Rend --> SP

    File <--> DB

    Undo -->|inverse commands| DB

    style Core fill:#1e293b,color:#fff,stroke:#64748b
    style Txn fill:#7c2d12,color:#fff,stroke:#f97316

```

A closing checklist worth keeping in mind as you start reading real, unfamiliar CAD source in your first weeks — again, framed generically rather than as a claim about any specific tool's internals:

1. **Find the central object graph first.** Every other file you open will make more sense once you know where "the board" lives and what owns what.
2. **Look for the spatial index next.** Anything performance-sensitive and spatial (picking, DRC, routing, shoving) will be calling into it rather than iterating the object graph directly.
3. **Look for the transaction boundary.** Multi-step edits should be bracketed by something like begin/commit/rollback; if you're modifying state, find out what you're supposed to wrap it in.
4. **Assume incrementality is the point.** If you find yourself about to write code that walks "every object on the board" in response to a single edit, that is very likely the wrong shape for a production CAD codebase at real design scale — there is almost certainly a dirty-tracking or spatial-query mechanism you should be hooking into instead.
5. **Separate "what is true" from "what it looks like."** The object graph/database is the source of truth; the render buffers are a derived, cached view of it. Never mutate through the render path.

These five habits — find the database, find the spatial index, find the transaction boundary, think incrementally, don't confuse the model with its rendering — are the practical payoff of this whole chapter, and they will transfer directly to whatever specific, real, unfamiliar code you encounter once you're actually reading production sources rather than this representative overview.
```
