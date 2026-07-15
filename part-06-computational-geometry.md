---
---
# Part 6 — Computational Geometry

## Why this chapter exists

Strip away the menus, the dialogs, and the database layer, and Allegro (like any PCB
editor) is fundamentally a program that answers geometric questions billions of times
a day: *Does this trace cross that keepout? Is this pad close enough to that via to
violate clearance? What's the nearest snap point to my cursor? What shape should the
copper pour take once I've subtracted every obstruction?* Every placement, every route,
every design-rule check (DRC) is computational geometry wearing a EDA costume.

This chapter builds the toolbox from the ground up: vectors and matrices first, because
everything else is composed from them; then the classic algorithms (intersection,
clipping, hulls, sweep lines); then the spatial index structures that make those
algorithms fast enough to run interactively on boards with hundreds of thousands of
shapes. Code samples are illustrative C++17/20 — written to teach the concepts clearly,
not lifted from any real Cadence source tree. Treat the "Why this matters for Allegro"
callouts as plausible, illustrative connections to real EDA workflows, not documented
internal implementation details.

A running theme: **floating-point is not real-number arithmetic.** A huge fraction of
bugs in production CAD geometry code trace back to a coordinate comparison that assumed
exact equality, or an epsilon that was tuned for the wrong units. We'll flag these
pitfalls topic by topic.

---

## 1. Vectors — the atoms of 2D geometry

A 2D vector is a pair `(x, y)` representing a direction and magnitude (or, when used as
a point, a position relative to an origin). Almost everything downstream — transforms,
intersections, clipping — is built from three operations: **dot product**, **cross
product**, and **normalization**.

```cpp
struct Vec2 {
    double x = 0.0;
    double y = 0.0;

    Vec2 operator+(const Vec2& o) const { return {x + o.x, y + o.y}; }
    Vec2 operator-(const Vec2& o) const { return {x - o.x, y - o.y}; }
    Vec2 operator*(double s)      const { return {x * s, y * s}; }

    double dot(const Vec2& o) const { return x * o.x + y * o.y; }

    // 2D "cross product" is really the z-component of the 3D cross product
    // of (x, y, 0) x (o.x, o.y, 0). It's a scalar, not a vector.
    double cross(const Vec2& o) const { return x * o.y - y * o.x; }

    double lengthSquared() const { return dot(*this); }
    double length()        const { return std::sqrt(lengthSquared()); }

    Vec2 normalized() const {
        double len = length();
        // Guard: a degenerate zero-length vector has no direction.
        if (len < 1e-12) return {0.0, 0.0};
        return {x / len, y / len};
    }

    // Rotate 90 degrees counter-clockwise — the perpendicular direction.
    Vec2 perpendicular() const { return {-y, x}; }
};
```

**Dot product.** `a.dot(b) = |a||b| cos(theta)`. It tells you how much two vectors point
in the same direction. If both vectors are normalized, the dot product *is*
`cos(theta)`, so `std::acos(a.normalized().dot(b.normalized()))` gives you the angle
between them directly. Dot product is also how you project one vector onto another:
`a.dot(b) / b.length()` is the signed length of `a`'s shadow on `b`.

**Cross product (2D scalar form).** `a.cross(b) = |a||b| sin(theta)`. Its sign tells you
whether `b` is clockwise or counter-clockwise from `a`: positive means `b` is a
counter-clockwise turn from `a`, negative means clockwise, and (near) zero means the
vectors are (nearly) collinear. This single fact — the sign of a cross product — is the
workhorse behind orientation tests used in intersection, convex hull, and point-in-polygon
algorithms below.

**Normalization.** Dividing a vector by its own length produces a unit vector — same
direction, magnitude 1. Unit vectors are what you multiply a scalar offset by (e.g.
"move this trace 0.1mm to the left") without accidentally scaling the offset by however
long the original vector happened to be.

**Complexity.** All vector operations are O(1) — a handful of multiplies and adds. The
cost that matters in practice is how many times per second you call them, not their
individual cost.

**Why this matters for Allegro.** When a router lays a trace segment and needs to offset
it to create the two edges of the copper (trace width divided into two half-widths),
it takes the segment's direction vector, normalizes it, and rotates it 90 degrees with
`perpendicular()` to get the offset direction. When the editor needs to know the angle
between two connected trace segments to decide whether a corner is a clean 45-degree
miter or an illegal acute angle, it's computing the angle via dot product. When snapping
a component rotation to the nearest 15-degree increment, the cursor drag vector's angle
(via `atan2`) drives the snap.

**Floating-point pitfall:** never compare `length() == 0.0`. Coordinates accumulated
through several transform stages routinely leave a "zero-length" vector at something
like `1e-14`. Always compare against a tolerance appropriate to your working units
(e.g. PCB databases are frequently stored in fixed-point database units — hundred-
thousandths of an inch or nanometers — specifically *to avoid* this class of problem;
more on that trade-off in later chapters).

---

## 2. Matrices — composing affine transforms

A 2D affine transform maps a point to a new point via a combination of rotation, scale,
shear, and translation. It's usually represented as a 3x3 matrix operating on
homogeneous coordinates `(x, y, 1)`, so that translation — which isn't a linear
operation on `(x, y)` alone — becomes just another matrix multiplication:

```
| a  b  tx |   | x |   | a*x + b*y + tx |
| c  d  ty | * | y | = | c*x + d*y + ty |
| 0  0  1  |   | 1 |   |        1        |
```

`a, b, c, d` encode rotation/scale/shear; `tx, ty` encode translation.

{% raw %}

```cpp
struct Mat3 {
    // Row-major 3x3, bottom row is always (0, 0, 1) for affine transforms.
    double m[3][3];

    static Mat3 identity() {
        return {{
            {1,0,0}, 
            {0,1,0}, 
            {0,0,1}
        }};
    }

    static Mat3 translation(double tx, double ty) {
        return {{
            {1,0,tx}, 
            {0,1,ty}, 
            {0,0,1}
        }};
    }

    static Mat3 rotation(double radians) {
        double c = std::cos(radians), s = std::sin(radians);
        return {{
            {c,-s,0}, 
            {s,c,0}, 
            {0,0,1}
        }};
    }

    static Mat3 scale(double sx, double sy) {
        return {{
            {sx,0,0}, 
            {0,sy,0}, 
            {0,0,1}
        }};
    }

    // Composition: apply `rhs` first, then `this`. Matches math convention
    // (this * rhs) — read right to left, same as function composition.
    Mat3 operator*(const Mat3& rhs) const {
        Mat3 out{};
        for (int i = 0; i < 3; ++i)
            for (int j = 0; j < 3; ++j)
                out.m[i][j] = m[i][0]*rhs.m[0][j] + m[i][1]*rhs.m[1][j] + m[i][2]*rhs.m[2][j];
        return out;
    }

    Vec2 apply(const Vec2& p) const {
        double x = m[0][0]*p.x + m[0][1]*p.y + m[0][2];
        double y = m[1][0]*p.x + m[1][1]*p.y + m[1][2];
        return {x, y};
    }

    // Direction vectors ignore translation — only the linear part applies.
    Vec2 applyDirection(const Vec2& v) const {
        double x = m[0][0]*v.x + m[0][1]*v.y;
        double y = m[1][0]*v.x + m[1][1]*v.y;
        return {x, y};
    }
};
```

{% endraw %}

**Composition order matters.** To place a footprint that must first rotate around its
own origin and *then* move to its board location, you compose
`T(placement) * R(rotation)` — translation on the left, rotation on the right — so that
when applied to a point, rotation happens first (the rightmost matrix touches the point
first), then translation. Get this backwards and every rotated component on the board
spins around the wrong point (typically the board origin instead of its own placement
point) — a classic and very visible bug class in placement code.

**Complexity.** Multiplying two 3x3 matrices is O(1) (27 multiply-adds, fixed size).
Applying a transform to N points is O(N). Composing a chain of K transforms once and
applying the single resulting matrix to N points is O(K + N), dramatically cheaper than
applying K transforms to each of the N points individually (O(K*N)) — this is precisely
why transform composition matters, not just correctness.

**Why this matters for Allegro.** This is *the* mechanism behind placing components on
a board. See Section 3 for the full local-space/board-space discussion, but the short
version: every footprint's geometry (pads, silkscreen outline, courtyard) is authored
once in the footprint's own local coordinate system, and a single composed matrix per
instance (rotation * mirror * scale * translation) reprojects that geometry into board
space every time it needs to be drawn, hit-tested, or checked. Nudging a component,
rotating it 90 degrees, or mirroring it to the bottom side are all, mechanically,
"replace this instance's matrix."

---

## 3. Transforms — local space vs. board space

**Why footprints are authored in local coordinates.** A resistor footprint's two pads
are defined once, relative to the footprint's own origin — say, pad A at `(-1.0, 0)` mm
and pad B at `(1.0, 0)` mm, with the footprint's "forward" direction along +X. This
local definition is placed thousands of times across a design (every resistor of that
package type shares the same footprint definition) at different positions, rotations,
and possibly mirrored to the opposite side of the board. If pad geometry were stored
in board coordinates directly, every one of those thousands of instances would need
its own independently-edited copy of the pad shapes — any correction to the footprint
library would require re-editing every instance by hand.

Instead, each placed instance stores just an affine transform (position, rotation,
side/mirror flag, sometimes non-uniform scale for flex/rigid-flex work) and a reference
to the shared footprint definition. Rendering, hit-testing, or DRC-checking an instance
means: take the local-space geometry, apply the instance's transform, get board-space
geometry, on demand.

```cpp
struct FootprintInstance {
    const FootprintDef* def;   // shared, immutable local-space geometry
    Vec2   position;           // board-space placement
    double rotationRadians;
    bool   mirrored;           // placed on bottom side?

    Mat3 localToBoard() const {
        Mat3 mirror = mirrored ? Mat3::scale(-1, 1) : Mat3::identity();
        return Mat3::translation(position.x, position.y)
             * Mat3::rotation(rotationRadians)
             * mirror;
    }

    // Board-space centers of every pad, computed on demand.
    std::vector<Vec2> padCentersInBoardSpace() const {
        Mat3 xform = localToBoard();
        std::vector<Vec2> out;
        out.reserve(def->pads.size());
        for (const auto& pad : def->pads)
            out.push_back(xform.apply(pad.localCenter));
        return out;
    }
};
```

**Nested local spaces.** Real designs go a level deeper: a panel contains boards, a
board contains components, and (in some tools) a component's silkscreen text has its
own local offset within the footprint. Each level composes its own transform onto the
chain, and a single matrix multiplication chain — `panelToWorld * boardToPanel * footprintToBoard * padToFootprint` — resolves any leaf geometry into world space in one
shot. This hierarchical-transform pattern is identical to a scene graph in 3D graphics
or robotics kinematic chains; the math doesn't care that the "world" here is a
two-layer FR4 board instead of a 3D scene.

**Inverse transforms for hit-testing.** Given a mouse click in board/screen space, you
often want to know "which local pad did the user click?" Two equivalent approaches: (a)
transform every candidate pad into board space and test against the click point, or (b)
compute the inverse of the instance's transform once and transform the click point back
into local space, then test against the untransformed local pad shapes. For a footprint
with many pads, (b) is one matrix inversion plus one point transform, versus transforming
every pad — a meaningful win when hit-testing against many instances at once (e.g. a
rubber-band selection box over a densely populated board).

**Complexity.** Composing a chain of K nested transforms is O(K) per instance,
independent of how much geometry that instance contains; applying the final matrix to
geometry is O(N) in the number of points. Matrix inversion for an affine 3x3 with only
rotation/scale/translation has a closed form and is O(1).

**Why this matters for Allegro.** This local/board split is why editing a footprint in
the library editor doesn't require touching a single instance on any board that uses
it (until the design is explicitly re-synced), and why moving or rotating a hundred
selected components is cheap — each is just a transform update, not a geometry rewrite.

---

## 4. Bounding boxes — the cheap pre-filter

An axis-aligned bounding box (AABB) is the smallest rectangle, aligned to the X/Y axes,
that fully contains a shape. It's deliberately imprecise — a diagonal trace segment's
AABB includes a lot of empty space — in exchange for being extremely cheap to compute,
store, and test.

```cpp
struct AABB {
    double minX, minY, maxX, maxY;

    bool intersects(const AABB& o) const {
        // Two intervals overlap iff each one's min is <= the other's max.
        return minX <= o.maxX && maxX >= o.minX
            && minY <= o.maxY && maxY >= o.minY;
    }

    bool contains(const Vec2& p) const {
        return p.x >= minX && p.x <= maxX && p.y >= minY && p.y <= maxY;
    }

    AABB unioned(const AABB& o) const {
        return {std::min(minX, o.minX), std::min(minY, o.minY),
                std::max(maxX, o.maxX), std::max(maxY, o.maxY)};
    }

    double area() const { return (maxX - minX) * (maxY - minY); }
};
```

`intersects` is four comparisons — O(1) — versus a full polygon-polygon or
segment-segment test that might be dozens of floating-point operations with trig or
division involved.

**Why the pre-filter pattern works.** In a design with 50,000 copper shapes, checking
every shape against every other shape for a DRC pass is O(N^2) — 2.5 billion pairs. But
almost all of those pairs are nowhere near each other. The standard pattern (used
throughout the rest of this chapter) is:

1. **Broad phase:** compute each shape's AABB once, cheaply reject the overwhelming
   majority of pairs using AABB-vs-AABB tests (or better, using a spatial index — see
   Sections 9-13 — so you never even generate most of the pairs).
2. **Narrow phase:** only for AABB pairs that *do* overlap, run the expensive, precise
   test (segment intersection, polygon overlap, exact clearance distance).

**Complexity.** Computing one shape's AABB is O(vertices in the shape). Testing two
AABBs is O(1). Naive all-pairs AABB filtering is still O(N^2) *tests*, but each test is
so cheap that this alone is often "fast enough" for a few thousand shapes; beyond that,
pair it with a spatial index so the broad phase itself is sub-quadratic (see Section 14).

**Why this matters for Allegro.** Every DRC spacing check, every "does this new trace
overlap an existing shape" test during interactive routing, and every hit-test when you
click near a crowded area of the board starts with an AABB check. It's also what backs
the bounding rectangles stored at every internal node of an R-tree (Section 11) — the
AABB isn't just a leaf-level trick, it's the fundamental building block spatial indexes
are made of.

**Floating-point pitfall:** when building an AABB for a shape with an associated
clearance/keepout margin, inflate the box by the margin *before* storing it, not after
retrieving it — recomputing padded AABBs on every query wastes cycles that mount up
fast at DRC scale.

---

## 5. Line (segment) intersection

Given two finite line segments, does an intersection point exist, and if so, where?
The clean way to derive this uses the cross product from Section 1.

Parameterize segment `AB` as `A + t*(B-A)` for `t in [0,1]`, and segment `CD` as
`C + u*(D-C)` for `u in [0,1]`. Solving for where they're equal:

```cpp
struct IntersectResult {
    bool intersects = false;
    Vec2 point{};
    double t = 0.0, u = 0.0;   // parametric positions along each segment
};

IntersectResult segmentIntersect(const Vec2& a, const Vec2& b,
                                  const Vec2& c, const Vec2& d,
                                  double eps = 1e-9) {
    Vec2 r = b - a;   // direction of AB
    Vec2 s = d - c;   // direction of CD
    double denom = r.cross(s);

    if (std::abs(denom) < eps) {
        // Parallel (or collinear). Treat as "no transversal intersection";
        // collinear-overlap is a separate special case handled by the caller
        // if it matters (e.g. two collinear trace segments that overlap).
        return {};
    }

    Vec2 ac = c - a;
    double t = ac.cross(s) / denom;
    double u = ac.cross(r) / denom;

    IntersectResult res;
    if (t >= -eps && t <= 1.0 + eps && u >= -eps && u <= 1.0 + eps) {
        res.intersects = true;
        res.t = t;
        res.u = u;
        res.point = a + r * t;
    }
    return res;
}
```

**Complexity.** O(1) — a fixed number of arithmetic operations per pair of segments.
The cost that scales is how many *pairs* you test, which is where sweep line
(Section 8) and spatial indexing (Sections 9-13) come in: finding all intersecting
pairs among N segments naively is O(N^2), but a sweep line brings that down to
O((N + K) log N) where K is the number of actual intersections.

**Floating-point robustness.** This is one of the most bug-prone primitives in any CAD
system, for a few concrete reasons:

- **The parallel epsilon is unit-dependent.** `1e-9` is meaningless without knowing
  whether coordinates are in inches, millimeters, or database integer units. A
  production system typically works in fixed-point integer database units precisely to
  sidestep this — cross products of integers up to a bounded range are computed
  exactly, with no epsilon needed for the "are they parallel" test at all (though the
  final division back to a floating intersection point may still need care).
- **`t`/`u` boundary inclusion (`-eps` to `1+eps`)** decides whether a segment endpoint
  that lands *exactly* on another segment counts as an intersection. Get this
  inconsistent between two calls with swapped arguments (`segmentIntersect(a,b,c,d)` vs
  `segmentIntersect(c,d,a,b)`) and you can get contradictory answers for the same
  geometric configuration — a classic source of "the DRC flags it but the router
  doesn't see it" bugs.
- **Near-collinear near-misses.** Two segments that are almost, but not quite, parallel
  can produce a `t`/`u` solution that's technically in range but numerically unstable
  (tiny `denom` amplifies rounding error in the numerator). Production geometry kernels
  often fall back to interval/exact arithmetic or symbolic perturbation for these
  degenerate cases rather than trusting the naive formula blindly.

**Why this matters for Allegro.** Segment intersection is the atomic test underneath:
detecting whether a newly-drawn trace crosses another net's trace (an electrical
short), whether a trace crosses a board-outline edge (off-board routing), and whether
two edges of adjacent copper shapes touch (which matters for pour-merge and
net-connectivity extraction). It's also a building block for polygon clipping and
Boolean geometry (Sections 6 and 16), which repeatedly test polygon *edges* against
each other.

---

## 6. Polygon clipping (Sutherland–Hodgman)

Polygon clipping computes the portion of a **subject polygon** that lies inside a
**convex clip polygon** (Sutherland-Hodgman specifically requires the clip polygon to
be convex; general polygon-polygon clipping, including concave clip shapes and
multiple disjoint output pieces, needs a more general algorithm like Weiler-Atherton,
covered conceptually in Section 16).

**The idea:** clip the subject polygon one clip-edge at a time. For each clip edge,
walk the subject polygon's edges and keep only the portions on the "inside" half-plane
of that clip edge, inserting a new vertex wherever an edge crosses the clip edge. After
processing all clip edges, what remains is the intersection.

```
Before clipping:                  After clipping against
                                   the rectangular window:
   subject polygon (5-gon)         only the overlapping
   partially outside a             portion remains, with
   rectangular clip window         new vertices at the
                                    window edges

    +----clip window----+              +----clip window----+
    |                    |              |   ______           |
  __|__                  |            __|__/      \          |
 /  |  \                 |           |  |    kept   |        |
 \  |__/__________       |    -->    |  |___________|        |
    |                    |              |                    |
    +--------------------+              +--------------------+
```

```cpp
using Polygon = std::vector<Vec2>;

// Is point p on the inside of the directed edge (edgeA -> edgeB)?
// "Inside" = to the left, consistent with counter-clockwise-wound polygons.
bool isInside(const Vec2& p, const Vec2& edgeA, const Vec2& edgeB) {
    return (edgeB - edgeA).cross(p - edgeA) >= 0.0;
}

Vec2 lineIntersection(const Vec2& a, const Vec2& b,
                       const Vec2& edgeA, const Vec2& edgeB) {
    Vec2 r = b - a, s = edgeB - edgeA;
    double denom = r.cross(s);
    double t = (edgeA - a).cross(s) / denom;   // assumes non-parallel
    return a + r * t;
}

Polygon clipAgainstEdge(const Polygon& subject, const Vec2& edgeA, const Vec2& edgeB) {
    Polygon output;
    if (subject.empty()) return output;

    for (size_t i = 0; i < subject.size(); ++i) {
        const Vec2& current  = subject[i];
        const Vec2& previous = subject[(i + subject.size() - 1) % subject.size()];

        bool currentInside  = isInside(current, edgeA, edgeB);
        bool previousInside = isInside(previous, edgeA, edgeB);

        if (currentInside) {
            if (!previousInside)
                output.push_back(lineIntersection(previous, current, edgeA, edgeB));
            output.push_back(current);
        } else if (previousInside) {
            output.push_back(lineIntersection(previous, current, edgeA, edgeB));
        }
        // both outside: emit nothing
    }
    return output;
}

// clipConvex must be wound counter-clockwise.
Polygon sutherlandHodgman(Polygon subject, const Polygon& clipConvex) {
    for (size_t i = 0; i < clipConvex.size(); ++i) {
        const Vec2& edgeA = clipConvex[i];
        const Vec2& edgeB = clipConvex[(i + 1) % clipConvex.size()];
        subject = clipAgainstEdge(subject, edgeA, edgeB);
        if (subject.empty()) break;   // fully clipped away — nothing left to clip further
    }
    return subject;
}
```

**Complexity.** Clipping against one convex edge is O(V) where V is the subject
polygon's current vertex count (each clip step can add at most one new vertex per
original edge). Clipping against a clip polygon with C edges is O(V*C) total.

**Why this matters for Allegro.** Copper pour (plane/polygon fill) generation is
fundamentally repeated clipping: start from the pour boundary, subtract every keepout
region, subtract every other net's clearance-expanded shape, and what's left is
fillable copper. Sutherland-Hodgman itself only does convex-clip-window intersection,
so real pour engines generalize to arbitrary subtraction/union with the Boolean
operations discussed in Section 16 — but the "walk the polygon, classify each vertex as
inside/outside, emit intersection points at crossings" pattern is the conceptual core
that generalizes.

**Floating-point pitfall:** vertices that land exactly on the clip edge are a classic
degenerate case for the `>=` in `isInside` — flip it to `>` inconsistently between two
clip passes and you get slivered, self-intersecting, or duplicate-vertex output
polygons downstream, which then break whatever consumes them (fill rasterization,
further Boolean ops, DRC).

---

## 7. Convex hull (Graham scan)

The convex hull of a set of points is the smallest convex polygon containing all of
them — think of stretching a rubber band around a scattering of pins on a board.

**Graham scan:** pick the point with the lowest Y (breaking ties by lowest X) as a
pivot, sort all other points by polar angle around the pivot, then walk the sorted
points maintaining a stack, popping whenever the last three points on the stack make a
clockwise (non-left) turn.

```cpp
double cross(const Vec2& o, const Vec2& a, const Vec2& b) {
    return (a - o).cross(b - o);
}

Polygon convexHull(std::vector<Vec2> pts) {
    if (pts.size() < 3) return pts;

    Vec2 pivot = *std::min_element(pts.begin(), pts.end(), [](const Vec2& a, const Vec2& b) {
        return a.y < b.y || (a.y == b.y && a.x < b.x);
    });

    std::sort(pts.begin(), pts.end(), [&](const Vec2& a, const Vec2& b) {
        double c = cross(pivot, a, b);
        if (std::abs(c) < 1e-12) {
            // Collinear with pivot: keep the nearer point first.
            return (a - pivot).lengthSquared() < (b - pivot).lengthSquared();
        }
        return c > 0;   // counter-clockwise order
    });

    std::vector<Vec2> hull;
    for (const auto& p : pts) {
        while (hull.size() >= 2 &&
               cross(hull[hull.size()-2], hull[hull.size()-1], p) <= 0) {
            hull.pop_back();   // last turn wasn't a left turn — not on the hull
        }
        hull.push_back(p);
    }
    return hull;
}
```

**Complexity.** O(N log N), dominated by the polar-angle sort; the scan itself is O(N)
amortized (each point is pushed once and popped at most once).

**Why this matters for Allegro.** Convex hull shows up wherever a tool needs a simple
convex envelope rather than a shape's exact (possibly concave) outline: generating a
default component courtyard boundary from an irregular set of body/pad extents,
simplifying a complex silkscreen or mechanical outline into a coarse bounding shape for
fast clearance pre-checks, or computing a convex "no-go" region around a cluster of
selected shapes during interactive drag operations. It's also a useful narrow-phase
convex-vs-convex overlap test building block (via the separating-axis theorem, which
depends on having a convex vertex set to test against).

**Floating-point pitfall:** the collinear-tie handling in the polar sort (`abs(c) < 1e-12`) is easy to get wrong — many points at exactly the same angle from the pivot (a
common case for regularly-spaced pad grids) need consistent tie-breaking by distance,
or the hull scan sees a spurious clockwise turn and drops a point it shouldn't.

---

## 8. Sweep line

Sweep line is a general technique, not a single algorithm: imagine a vertical line
sweeping left-to-right across the plane. As it moves, it processes discrete **events**
(a segment starts, a segment ends, two segments cross) in left-to-right order,
maintaining an **active set** of the objects currently intersected by the sweep line.
The trick that makes this fast is that the active set only needs to be checked against
its *immediate neighbors* in the sweep-line ordering — you never re-examine the whole
active set for every event.

```
Sweep direction ------->

  y
  |        B \-------------------\
  |    A \-------\      /---------/ C
  |        \      \    /
  |         \      \  /
  |          \      \/  <-- event: A and B's order in the
  |           \      \      active set swaps here (candidate
  |            \------\     for intersection test)
  +----------------------------------------------------- x
       ^event: A starts   ^B ends   ^C starts
```

**Concrete application — Bentley–Ottmann for segment intersection detection.** Given N
line segments, find all pairwise intersections:

1. **Events**, sorted by X coordinate: each segment contributes a "start" event (left
   endpoint) and an "end" event (right endpoint); intersection events are discovered
   and inserted dynamically as the sweep progresses.
2. **Active set**: a balanced structure (conceptually an ordered set/tree) keyed by each
   active segment's current Y position at the sweep line's X — segments are ordered
   top-to-bottom.
3. On a **start** event: insert the segment into the active set; check it against its
   new immediate neighbors above/below for intersection.
4. On an **end** event: remove the segment; check its former neighbors above/below
   against each other (they're now adjacent).
5. On an **intersection** event: report it, then swap the two segments' order in the
   active set (their relative Y order flips past that point) and re-check the new
   neighbor pairs.

```cpp
// Sketch — real implementation needs an ordered structure keyed on
// "Y at current sweep X", which changes as the sweep progresses, so a
// plain std::set with a static comparator is a simplification here.
struct SweepEvent {
    double x;
    enum Kind { Start, End, Crossing } kind;
    int segmentId;
};

// Process events in x-order, maintaining activeSegments (ordered by y),
// testing only newly-adjacent pairs at each step — never all pairs.
```

**Complexity.** O((N + K) log N), where N is the segment count and K is the number of
intersections actually found. This is the key win over the naive O(N^2) all-pairs test:
when intersections are sparse (the common case on a real, mostly-DRC-clean board), the
sweep is close to O(N log N).

**Why this matters for Allegro.** Beyond raw segment-intersection detection, sweep line
is the natural way to think about **1D interval/spacing checks along a scan direction**
— e.g., sweeping across a layer to find every pair of shapes whose X-extents overlap
(a broad-phase filter cheaper than full 2D spatial indexing for some batch DRC passes),
then narrow-testing only the Y-overlapping subset. It's also the conceptual basis for
some polygon Boolean-operation implementations (Section 16), which process edges in
sweep order to determine, at every X, which regions are "inside" the accumulating
result.

---

## 9. Spatial indexing — the general idea

Every algorithm so far that's O(N) or O(N log N) *per query* becomes a bottleneck the
moment you need to run that query N times — e.g., "for every shape, find nearby
shapes" is naively O(N^2). Spatial indexes exist to answer "what's near this
point/region?" in **sub-linear time** by pre-organizing geometry so a query only
touches a small, relevant subset of it.

This connects directly back to Part 3's discussion of data structure selection: a
spatial index is, at its core, still a tree or grid — the same tradeoffs around
balance, insertion cost, and cache locality that govern any tree/array choice apply
here, just specialized to 2D (or 3D) coordinate keys instead of scalar keys. The
recurring question is always: **what does one query need to touch, and how do we avoid
touching everything else?**

The three structures below (quadtree, R-tree, KD-tree) are the classic answers, each
suited to different data shapes. All share the same high-level pattern: recursively
partition space (or the data) so that a query can prune entire subtrees without
examining their contents.

| Structure | Indexes                                 | Best for                                              | Insert                                                                    | Range/window query       | Nearest neighbor               | Rebalancing                                            |
| --------- | --------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------- | ------------------------ | ------------------------------ | ------------------------------------------------------ |
| Quadtree  | points or regions in fixed bounds       | roughly uniform density, known bounding area          | O(log N) typical, O(N) worst case (skewed)                                | O(log N + K) typical     | possible, less natural         | none built-in; can get unbalanced with clustered data  |
| R-tree    | bounding rectangles of*sized* objects | variable-sized shapes (traces, pads, polygons)        | O(log N) amortized                                                        | O(log N + K)             | O(log N) with branch-and-bound | periodic node splits/merges keep it balanced           |
| KD-tree   | points (or point-like keys)             | point-heavy data (via/pad locations), static-ish sets | O(log N) if balanced, degrades if built incrementally without rebalancing | O(sqrt(N) + K) for range | O(log N) average               | typically built once, rebuilt periodically for balance |

(`K` above is the number of results returned by the query — a query that legitimately
matches many objects can't be faster than reporting them.)

**Why this matters for Allegro.** Every interactive operation that needs to answer "what
else is around here?" — hit-testing a click, highlighting ratsnest to nearby pins,
running incremental DRC as a trace is dragged, snapping to nearby vias/pads — depends
on a spatial index existing per layer (or per net class, or per object type) so the
answer comes back in microseconds instead of scanning the entire net list.

---

## 10. Quadtrees

A quadtree recursively divides a bounded 2D region into four equal quadrants (NW, NE,
SW, SE), stopping when a quadrant holds fewer than some threshold of items (or a max
depth is reached).

```
+-------------------+-------------------+
|         |         |                   |
|   NW    |   NE    |                   |
|  (2pts) | (1pt)   |        NE         |
|_________|_________|      (empty,      |
|         |         |    not further    |
|   SW    |   SE    |     subdivided)   |
|  (1pt)  |(4pts,   |                   |
|         | further |                   |
|         |subdiv'd)|                   |
+-------------------+-------------------+
        (top-level split)          (one quadrant further subdivided
                                     because it exceeded the threshold)
```

{% raw %}

```cpp
struct QuadNode {
    AABB bounds;
    std::vector<Vec2> points;              // only populated at leaves
    std::unique_ptr<QuadNode> children[4]; // NW, NE, SW, SE; null until split
    static constexpr size_t kMaxPointsPerLeaf = 8;
    static constexpr int    kMaxDepth = 12;

    bool isLeaf() const { return children[0] == nullptr; }

    void subdivide() {
        double midX = (bounds.minX + bounds.maxX) / 2.0;
        double midY = (bounds.minY + bounds.maxY) / 2.0;
        children[0] = std::make_unique<QuadNode>(QuadNode{{bounds.minX, midY, midX, bounds.maxY}});
        children[1] = std::make_unique<QuadNode>(QuadNode{{midX, midY, bounds.maxX, bounds.maxY}});
        children[2] = std::make_unique<QuadNode>(QuadNode{{bounds.minX, bounds.minY, midX, midY}});
        children[3] = std::make_unique<QuadNode>(QuadNode{{midX, bounds.minY, bounds.maxX, midY}});
        for (const auto& p : points) insertIntoChild(p);
        points.clear();
    }

    void insertIntoChild(const Vec2& p) {
        for (auto& c : children) if (c->bounds.contains(p)) { c->insert(p, 0); return; }
    }

    void insert(const Vec2& p, int depth) {
        if (!isLeaf()) { insertIntoChild(p); return; }
        points.push_back(p);
        if (points.size() > kMaxPointsPerLeaf && depth < kMaxDepth) subdivide();
    }

    void queryRange(const AABB& range, std::vector<Vec2>& out) const {
        if (!bounds.intersects(range)) return;
        if (isLeaf()) {
            for (const auto& p : points) if (range.contains(p)) out.push_back(p);
            return;
        }
        for (const auto& c : children) c->queryRange(range, out);
    }
};
```

{% endraw %}

**Complexity.** With reasonably uniform point density, depth is O(log N), so insert and
point-query are O(log N). Range queries are O(log N + K) where K is the number of
points reported. **Worst case matters here**: if points cluster heavily (e.g. thousands
of vias stacked in one small region while the rest of the board is sparse), the tree
degenerates toward the max-depth cap and effectively linear-scans that dense leaf —
quadtrees assume reasonably uniform density and degrade when that assumption breaks.

**Why this matters for Allegro.** Quadtrees fit workloads with roughly uniform spatial
density over a known, bounded area — a natural match for board-outline-bounded data
like via/pad placement over a mostly-evenly-populated board, or spatial buckets for
rendering (deciding which quadrant of the visible viewport needs a redraw). They're
less natural for the *variable-sized* shapes typical of copper geometry, which is
exactly what the R-tree in the next section is built for.

---

## 11. R-Trees

An R-tree indexes **bounding rectangles** rather than points, and it's built
bottom-up/incrementally rather than by spatial subdivision: every leaf holds a set of
actual object bounding boxes, and every internal node holds the bounding box that
tightly encloses all of its children's boxes. Sibling bounding boxes are allowed to
overlap — unlike a quadtree's clean, non-overlapping quadrants — which is precisely
what makes the R-tree comfortable with objects of wildly different sizes (a via's tiny
AABB and a ground-pour polygon's huge AABB can coexist in the same tree without forcing
degenerate subdivisions).

```
                    +--------------------------+
                    |     Root: bbox(R1,R2)     |
                    +--------------------------+
                     /                        \
        +---------------------+     +---------------------+
        |   R1: bbox(A,B,C)   |     |   R2: bbox(D,E)      |
        +---------------------+     +---------------------+
         /        |        \              /        \
     [Trace A] [Via B]  [Pad C]      [Pour D]   [Keepout E]

   Note: R1 and R2's bounding boxes MAY overlap in the plane —
   that's normal and expected, unlike a quadtree's clean split.
```

```cpp
struct RTreeLeaf {
    AABB box;
    ObjectId id;
};

struct RTreeNode {
    AABB box;                                   // bbox of all children
    std::vector<RTreeLeaf> leaves;               // populated only if isLeafNode
    std::vector<std::unique_ptr<RTreeNode>> children;
    bool isLeafNode = true;
    static constexpr size_t kMaxEntries = 8;

    void queryIntersecting(const AABB& query, std::vector<ObjectId>& out) const {
        if (!box.intersects(query)) return;      // prune whole subtree — the payoff
        if (isLeafNode) {
            for (const auto& leaf : leaves)
                if (leaf.box.intersects(query)) out.push_back(leaf.id);
            return;
        }
        for (const auto& child : children)
            child->queryIntersecting(query, out);
    }
    // insert() picks the child whose bbox needs the *least enlargement* to
    // accommodate the new entry (classic R-tree heuristic), recurses, and
    // splits a node into two when it exceeds kMaxEntries, redistributing
    // entries to keep the resulting boxes as tight/non-overlapping as
    // practical (e.g. Guttman's quadratic-cost split heuristic).
};
```

**Complexity.** Insert and delete are O(log N) amortized, occasionally triggering a
node split that's more expensive but still bounded. Range/window queries are
O(log N + K). Because R-trees self-balance via node splits/merges on every
insert/delete (rather than relying on data being uniformly distributed, as quadtrees
implicitly do), they hold their query performance guarantees under skewed or clustered
data better than quadtrees do.

**Why this matters for Allegro.** Real PCB copper geometry is exactly the case R-trees
are built for: traces, pads, vias, polygons, and keepouts are wildly different sizes
and shapes, and they're inserted/removed constantly as a design is edited (route a
trace, delete a via, resize a pour). An R-tree (or one of its refinements — R*-tree for
better split quality, or an R-tree of R-trees per layer) is a natural fit as the
per-layer spatial index backing DRC's broad phase (Section 14), pour-boundary lookups,
and "select everything in this rubber-band box" queries. Between quadtree, R-tree, and
KD-tree, the R-tree is the closest conceptual match to real PCB shape data specifically
*because* it indexes bounding rectangles of variably-sized objects rather than points.

---

## 12. KD-Trees

A KD-tree indexes **points** (or point-like keys, e.g. a via center) by recursively
splitting on alternating axes: the root splits the point set by X (points left of the
median go left, right go right), the next level splits each half by Y, the level after
that splits by X again, and so on.

```cpp
struct KDNode {
    Vec2 point;
    ObjectId id;
    std::unique_ptr<KDNode> left, right;
};

std::unique_ptr<KDNode> buildKDTree(std::vector<std::pair<Vec2,ObjectId>> pts, int depth = 0) {
    if (pts.empty()) return nullptr;
    int axis = depth % 2;   // 0 = split on x, 1 = split on y
    std::nth_element(pts.begin(), pts.begin() + pts.size()/2, pts.end(),
        [axis](const auto& a, const auto& b) {
            return axis == 0 ? a.first.x < b.first.x : a.first.y < b.first.y;
        });
    size_t mid = pts.size() / 2;
    auto node = std::make_unique<KDNode>();
    node->point = pts[mid].first;
    node->id    = pts[mid].second;
    std::vector<std::pair<Vec2,ObjectId>> leftPts(pts.begin(), pts.begin() + mid);
    std::vector<std::pair<Vec2,ObjectId>> rightPts(pts.begin() + mid + 1, pts.end());
    node->left  = buildKDTree(std::move(leftPts), depth + 1);
    node->right = buildKDTree(std::move(rightPts), depth + 1);
    return node;
}
```

Building via `nth_element` (median-of-points partitioning) at every level, as above,
produces a **balanced** tree in O(N log N) total. This median-based bulk-build is
usually preferred over naive one-at-a-time insertion, which — like an unbalanced BST —
can degrade toward O(N) depth if points arrive in an already-sorted or adversarial
order.

**Complexity.** Balanced build: O(N log N). Point/range query on a balanced tree:
O(sqrt(N) + K) for axis-aligned range queries in 2D (range queries are the KD-tree's
comparatively weak point — each level only halves the search space in *one* axis).
Nearest-neighbor query (Section 13) averages O(log N) on a balanced, reasonably
uniform tree.

**Why this matters for Allegro.** KD-trees fit **point-heavy** workloads best: via
centers, pad centers, drill-hit locations — data where the objects genuinely behave
like points rather than sized shapes with meaningful extent. "Find the nearest via to
snap the cursor to" (Section 13) is close to the textbook KD-tree use case. They're a
weaker fit for trace/polygon geometry with real extent, which is why an R-tree
(Section 11) is generally favored as the general-purpose per-layer index, with a
KD-tree potentially layered on top specifically for point-based queries like via/pad
snapping where its query pattern is a closer match.

---

## 13. Nearest neighbor

"Find the nearest via to snap to" or "what's the closest pad within clearance
distance" is the **nearest-neighbor (NN) query**: given a query point, find the closest
indexed object (or the K closest, for K-NN).

**Branch-and-bound NN on a KD-tree** — the standard approach:

```cpp
struct BestMatch { double distSq = std::numeric_limits<double>::infinity(); ObjectId id{}; bool found = false; };

void nearestNeighbor(const KDNode* node, const Vec2& query, int depth, BestMatch& best) {
    if (!node) return;

    double d = (node->point - query).lengthSquared();
    if (d < best.distSq) { best.distSq = d; best.id = node->id; best.found = true; }

    int axis = depth % 2;
    double queryCoord = axis == 0 ? query.x : query.y;
    double nodeCoord  = axis == 0 ? node->point.x : node->point.y;
    double diff = queryCoord - nodeCoord;

    // Descend into the half that contains the query point first — it's the
    // more likely source of a closer match.
    const KDNode* nearChild = diff <= 0 ? node->left.get()  : node->right.get();
    const KDNode* farChild  = diff <= 0 ? node->right.get() : node->left.get();

    nearestNeighbor(nearChild, query, depth + 1, best);

    // Only descend into the far side if it could *possibly* contain a
    // point closer than the current best — this pruning is what keeps
    // the query sub-linear instead of visiting every node.
    if (diff * diff < best.distSq) {
        nearestNeighbor(farChild, query, depth + 1, best);
    }
}
```

The same branch-and-bound idea (visit the most promising branch first, prune the other
branch when its bounding region provably can't beat the current best distance) applies
to R-trees too — the priority-ordered traversal is just keyed on distance-to-bounding-box
instead of distance-to-splitting-plane.

**Complexity.** O(log N) average case on a balanced KD-tree with reasonably uniform
points; can degrade toward O(N) in pathological/highly clustered distributions or an
unbalanced tree (another reason to prefer the median-bulk-build over incremental
insertion when the point set is known upfront, and to periodically rebuild after heavy
incremental edits).

**Why this matters for Allegro.** Two very concrete, very frequent Allegro-shaped
operations are nearest-neighbor queries in disguise: **snapping** (as the cursor moves
during routing, continuously find the nearest via/pad/grid point within some snap
radius, and pull the cursor to it) and **clearance-adjacent DRC** (for a given shape,
is the nearest other shape on the same or a restricted layer closer than the minimum
allowed spacing — which is a nearest-neighbor-with-a-max-radius query, sometimes called
a "fixed-radius near neighbor" search, letting the traversal prune anything outside the
clearance radius immediately).

---

## 14. Collision detection — broad phase + narrow phase

"Collision detection" in a PCB editor means the same thing it means in a game engine:
determine which pairs of objects among many actually overlap (or violate a minimum
separation), without paying an O(N^2) cost in exact geometric tests. The standard
two-phase pattern:

```
                 ALL OBJECTS ON LAYER (N shapes)
                              |
                              v
      +----------------------------------------------+
      |  BROAD PHASE                                  |
      |  Spatial index (R-tree) query using each      |
      |  object's AABB, inflated by clearance margin. |
      |  Cheap, approximate, high recall.              |
      |  Output: a much smaller candidate pair set.    |
      +----------------------------------------------+
                              |
                              v
      +----------------------------------------------+
      |  NARROW PHASE                                 |
      |  Exact test per candidate pair:                |
      |   - segment/segment intersection (Section 5)   |
      |   - point-in-polygon (Section 15)               |
      |   - precise min-distance for clearance checks   |
      |  Expensive, precise, only run on the few pairs  |
      |  that survived the broad phase.                 |
      +----------------------------------------------+
                              |
                              v
                    Confirmed violations / hits
```

```cpp
struct DrcViolation { ObjectId a, b; double actualClearance; };

std::vector<DrcViolation> checkClearances(const RTreeNode& index,
                                           const std::vector<Shape>& shapes,
                                           double minClearance) {
    std::vector<DrcViolation> violations;
    for (const auto& shape : shapes) {
        AABB inflated = shape.aabb();
        inflated.minX -= minClearance; inflated.minY -= minClearance;
        inflated.maxX += minClearance; inflated.maxY += minClearance;

        std::vector<ObjectId> candidates;
        index.queryIntersecting(inflated, candidates);   // broad phase

        for (ObjectId candidateId : candidates) {
            if (candidateId == shape.id) continue;
            const Shape& other = shapes[candidateId.index];
            if (other.netId == shape.netId) continue;     // same net, not a violation

            double actual = preciseMinDistance(shape, other);  // narrow phase
            if (actual < minClearance)
                violations.push_back({shape.id, other.id, actual});
        }
    }
    return violations;
}
```

**Complexity.** Broad phase: one R-tree range query per object, O(log N + K) each, for
O(N log N + total K) overall instead of O(N^2). Narrow phase: only pays the exact-test
cost (O(1) to O(V) depending on shape complexity) for the K survivors of the broad
phase, where K is normally a small fraction of N^2 for well-distributed geometry.

**Why this matters for Allegro.** This two-phase structure is essentially the design
pattern behind batch DRC and interactive "live DRC while routing" alike: as you drag a
trace, the tool doesn't re-test it against every other shape on the board — it queries
the layer's spatial index for the small neighborhood the trace currently occupies,
and only runs precise clearance/intersection math against that short candidate list.
The same pattern powers general hit-testing (what's under the cursor) and rubber-band
selection (what's inside this drag rectangle).

---

## 15. Point in polygon

Given a point and a polygon, is the point inside? Two standard algorithms:

**Ray casting.** Cast a ray from the point in any fixed direction (conventionally
+X) to infinity, and count how many polygon edges it crosses. Odd count = inside, even
count = outside.

```cpp
bool pointInPolygon(const Vec2& p, const Polygon& poly) {
    bool inside = false;
    size_t n = poly.size();
    for (size_t i = 0, j = n - 1; i < n; j = i++) {
        const Vec2& vi = poly[i];
        const Vec2& vj = poly[j];

        // Does the edge (vj -> vi) straddle p's y-coordinate?
        bool crosses = (vi.y > p.y) != (vj.y > p.y);
        if (crosses) {
            // x-coordinate where the edge crosses the horizontal line y = p.y
            double xCross = vj.x + (p.y - vj.y) * (vi.x - vj.x) / (vi.y - vj.y);
            if (p.x < xCross) inside = !inside;
        }
    }
    return inside;
}
```

**Winding number.** Instead of counting crossings, sum the signed angle the polygon's
boundary sweeps around the point as you walk it; a nonzero total winding number means
inside. Winding number is more robust for **self-intersecting polygons** (where "inside"
per the even-odd rule and "inside" per nonzero winding can legitimately disagree — the
even-odd rule can call a self-overlapping region "outside" where the winding number
correctly reports it wound around, e.g. twice, and therefore "inside"). Copper pour
shapes generated by repeated Boolean subtraction (Section 16) can, if not carefully
sanitized, end up self-intersecting at shared vertices, making winding number the safer
choice for that downstream consumer specifically.

**Complexity.** Both are O(V) per query, where V is the polygon's vertex count — every
edge needs to be examined once. For repeated point-in-polygon tests against the same
large polygon, pre-processing the polygon's edges into a spatial index (e.g. bucketing
edges by their Y-span) can bring the per-query cost down, at the expense of the
preprocessing time.

**Why this matters for Allegro.** Point-in-polygon backs keepout enforcement directly:
"is this pad's center (or, more precisely, does any part of this pad's shape) inside a
routing keepout / via keepout / placement keepout region?" It's also the core of
general hit-testing against non-rectangular shapes (clicking inside an irregular
board-outline cutout, or inside a polygon-shaped copper pour to select it) and DRC
region checks (is a component fully inside its assigned placement zone?).

**Floating-point pitfall:** a point that lies exactly on a polygon edge is the
canonical degenerate case — ray casting's answer for exactly-on-boundary points depends
on implementation details of the crossing test (the strict `<`/`<=` choices above), so
"is this pad's center inside" needs a defined, consistently-applied convention for
boundary points, and in practice, EDA tools usually need to test the pad's actual
*shape* against the polygon's boundary (a shape-vs-polygon overlap test), not just its
center point, since "center is outside but a corner is inside" is a real, common,
DRC-relevant configuration.

---

## 16. Boolean geometry — union, intersection, subtraction

Boolean operations combine two or more polygons into a new polygon (or set of
polygons — a subtraction can split one polygon into several disjoint pieces, and a
union can merge several into one, or leave them disjoint if they don't actually touch).

```
  A ∪ B (union)         A ∩ B (intersection)      A − B (subtraction)

  +-----+                                          +-----+
  |  A  |---+            +--+                       |  A  |---+
  |   +-|-+ |            |A∩|                       |   +-|   |  <- this corner
  +---|-+ | |            |B |                       +---|-+   |     removed
      | B | |            +--+                           | B (gone,
      +---+-+                                            +---+  it's the
       (merged                                                  subtrahend)
        outline)
```

Conceptually, robust polygon Boolean operations are built from the sweep-line pattern
(Section 8) applied to the *edges* of both input polygons together: sweep left to
right, and at every point along the sweep, track which polygon(s) currently cover that
vertical slice (using edge-crossing parity, an extension of the ray-casting idea from
Section 15). The output boundary is wherever the "am I inside the result?" status
changes, which differs by operation:

- **Union**: output boundary wherever the point transitions between "inside neither
  or one" and "inside at least one is now false-to-true" — the outer envelope of both
  shapes combined.
- **Intersection**: output boundary is where the status transitions between "inside
  both" and "not inside both."
- **Subtraction (A − B)**: output boundary is where the status transitions between
  "inside A and not inside B" and its complement.

This is a substantial algorithm to implement correctly and robustly from scratch (the
classic reference is Weiler-Atherton for general, possibly-concave polygons with
holes; Vatti's algorithm generalizes further to handle multiple polygons and self-
intersections in one pass) — in practice, production CAD systems either license/embed a
battle-tested polygon clipping library or invest heavily in an in-house geometry kernel
with careful handling of the degenerate cases below, rather than a bespoke
implementation per feature team.

**Complexity.** A single pairwise Boolean operation between polygons with V1 and V2
vertices is typically O((V1+V2) log(V1+V2)) using a sweep-line-based implementation.
Combining N shapes (e.g., subtracting N keepouts from one pour boundary, one at a time)
naively costs O(N) sequential Boolean ops, each against a potentially-growing result
polygon — real pour engines batch/optimize this rather than looping naively, partly
because sequential pairwise subtraction can be a lot more expensive than a single
multi-polygon sweep.

**Why this matters for Allegro.** Copper pour generation is the headline use case:
the fillable copper for a plane layer is, conceptually, `(board outline or pour boundary) − (every keepout region) − (every other net's shape, expanded by required clearance) − (thermal-relief/anti-pad regions around through-holes on that layer)`.
That's a chain of Boolean subtractions run over the whole design, and it needs to
produce clean, non-self-intersecting output because the resulting pour shape is itself
fed back into DRC (Section 14) and rendering. Boolean union shows up when merging
adjoining copper shapes drawn as separate pieces into one connected pour, and
intersection shows up in checks like "how much of this component's courtyard actually
overlaps this restricted placement zone."

**Floating-point pitfall — the big one.** Boolean operations are where floating-point
error compounds most dangerously, because output vertices from one operation (edge
intersection points, Section 5) become input vertices to the next operation in a
chain. Tiny errors accumulate, producing near-degenerate slivers (zero-or-near-zero-
area output pieces), duplicate/near-duplicate vertices, or edges that are supposed to
be exactly collinear but are off by a few ULPs and therefore register as a spurious
tiny gap or overlap. This is precisely why serious geometry kernels favor fixed-point/
integer coordinate representations with exact-arithmetic edge-crossing tests over naive
double-precision floating point for Boolean chains — an error that's invisible at one
step becomes a visible, DRC-flagged sliver three subtraction operations later. Any
production pour or clipping engine also needs an explicit **cleanup pass** — snapping
near-coincident vertices together, dropping zero-area slivers below some
manufacturing-relevant threshold — as a standard final stage of every Boolean chain, not
an occasional bug-fix afterthought.

---

## Closing summary

| Topic                   | Core operation                   | Typical complexity    | Primary Allegro-shaped use                  |
| ----------------------- | -------------------------------- | --------------------- | ------------------------------------------- |
| Vectors                 | dot / cross / normalize          | O(1)                  | angle checks, offsets, perpendiculars       |
| Matrices                | compose + apply affine transform | O(1) per point        | placement, rotation, mirroring              |
| Transforms              | local-to-board chain             | O(K) per instance     | footprint instancing, hit-testing           |
| AABB                    | interval overlap                 | O(1)                  | broad-phase pre-filter                      |
| Segment intersection    | cross-product solve              | O(1) per pair         | short/overlap detection                     |
| Polygon clipping        | Sutherland-Hodgman               | O(V*C)                | pour boundary vs. convex window             |
| Convex hull             | Graham scan                      | O(N log N)            | courtyard/outline simplification            |
| Sweep line              | event-ordered active set         | O((N+K) log N)        | bulk intersection finding                   |
| Spatial index (general) | prune-by-bounds                  | sub-linear query      | backing store for all "what's near" queries |
| Quadtree                | region subdivision               | O(log N) typical      | uniform-density point/region data           |
| R-tree                  | bounding-rect hierarchy          | O(log N) amortized    | variable-sized shapes — best PCB fit       |
| KD-tree                 | axis-alternating split           | O(log N) average      | point-heavy via/pad data                    |
| Nearest neighbor        | branch-and-bound descent         | O(log N) average      | snapping, clearance search                  |
| Collision detection     | broad + narrow phase             | sub-quadratic overall | DRC, live routing checks                    |
| Point in polygon        | ray cast / winding number        | O(V) per query        | keepout containment                         |
| Boolean geometry        | sweep-based set ops              | O(V log V) per op     | pour generation                             |

The thread running through all sixteen topics is the same: **exact math is expensive,
so approximate cheaply first (AABBs, spatial indexes) and only pay for precision
(intersection, Boolean ops, point-in-polygon) on the small set of candidates that
survive the cheap filter.** Every performant CAD system is, underneath, a careful
stack of these approximate/precise pairs. Getting the precise layer *correct* under
floating-point arithmetic — consistent epsilons, consistent boundary conventions, and
deliberate handling of degenerate cases — is arguably harder than getting the
asymptotic complexity right, and it's where a surprising fraction of real-world CAD
geometry bugs live. When you hit one, the first two questions worth asking are always:
*what tolerance was this comparison using, and is it consistent with the tolerance used
everywhere else this coordinate passes through?*
