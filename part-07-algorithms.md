---
---
# Part 7 — Algorithms That Appear Inside EDA Software

## 7.0 Why an intern should care about algorithms textbooks

It is tempting to think of "algorithms" as an interview-prep topic you leave behind once you have a job. At Allegro, the opposite is true: the algorithms you learned in a data-structures course are not academic exercises here — they are load-bearing production code. A board with 50,000 nets, hundreds of thousands of pads, and millions of copper shapes turns "just use a `std::vector` and loop" into a real engineering decision. The difference between an `O(n log n)` algorithm and an `O(n^2)` algorithm is the difference between a DRC run that finishes while the designer is still looking at the screen and one that finishes after they've gone home.

This chapter is a tour of the classic algorithms and data structures that recur throughout Allegro's routing, connectivity, and verification code, paired with why each one shows up where it does. Part 2 introduced the idea that a net is a graph. Part 3 talked about the routing engine's need for both quality and speed. Part 6 covered geometric algorithms and sweep-line techniques for DRC. This chapter formalizes the graph and data-structure toolbox that those parts assumed, and Part 8 will pick up the memory-layout thread we only touch on briefly here.

---

## 7.1 Graphs: the natural model for connectivity

A **graph** is a set of *vertices* (nodes) connected by *edges*. In PCB design, this is not a metaphor — it is the literal data model:

- **Vertices** = pins, pads, vias, or routing grid cells.
- **Edges** = traces, ratsnest (unrouted) connections, or adjacency between routing-grid cells.

As Part 2 discussed, a **net** is fundamentally a connected subgraph: every pin that must be electrically joined is a vertex, and the copper (or the "still to be routed" ratsnest lines) are edges. Component-to-component connectivity across the whole board is a much larger graph where components are vertices and nets are hyperedges (edges that can touch more than two vertices) or, more commonly, are expanded into a minimum spanning tree of ordinary edges for routing purposes.

### Adjacency list vs. adjacency matrix

There are two standard representations, and the choice matters a lot at Allegro's scale.

| Representation | Space | "Is A connected to B?" | "List neighbors of A" | Good for |
|---|---|---|---|---|
| Adjacency matrix (`N x N` grid, bit or bool per cell) | `O(V^2)` | `O(1)` | `O(V)` | Small, dense graphs; quick existence checks |
| Adjacency list (vector/hash-map of neighbor lists per vertex) | `O(V + E)` | `O(deg(A))` | `O(deg(A))` | Large, sparse graphs — which is almost everything in PCB design |

A board net list is **sparse**: a pin typically connects to a handful of other pins, not to all 50,000 pins on the board. An adjacency matrix for a 50,000-pin netlist would need `50000^2` = 2.5 billion cells — even as single bits that's over 300 MB for connectivity information alone, and most of it wasted on "no edge here." An adjacency list only pays for edges that actually exist, so real Allegro-style connectivity graphs are represented with adjacency lists (or, as we'll see in §7.6, an even lighter-weight Union-Find structure when all you need is "same net or not," not the full edge topology).

```cpp
#include <vector>
#include <unordered_map>
#include <cstdint>

using NodeId = std::uint32_t;

// Sparse adjacency-list graph: good fit for net/pin connectivity.
class Graph {
public:
    void addEdge(NodeId a, NodeId b) {
        adjacency_[a].push_back(b);
        adjacency_[b].push_back(a); // undirected: trace connects both ways
    }

    const std::vector<NodeId>& neighbors(NodeId n) const {
        static const std::vector<NodeId> empty;
        auto it = adjacency_.find(n);
        return it != adjacency_.end() ? it->second : empty;
    }

private:
    std::unordered_map<NodeId, std::vector<NodeId>> adjacency_;
};
```

```mermaid
graph LR
    U1["U1.3 (pin)"] --- R1["R1.1 (pin)"]
    R1 --- R1b["R1.2 (pin)"]
    R1b --- U2["U2.7 (pin)"]
    U1 --- V1((Via))
    V1 --- U3["U3.2 (pin)"]
    subgraph Net["Net: RESET_N"]
        U1
        R1
        R1b
        U2
        V1
        U3
    end
```

Everything else in this chapter — DFS, BFS, Dijkstra, A*, Union-Find, topological sort — is, at its core, a different way of walking or organizing exactly this kind of structure.

---

## 7.2 DFS: depth-first search

**DFS** explores a graph by going as deep as possible along one path before backtracking. It's usually implemented with an explicit stack (or, carefully, with recursion) and a `visited` set.

**Complexity:** `O(V + E)` — every vertex and edge is visited once.

### Where this shows up in a PCB tool

- **"Select all components connected to this net"**: start DFS from any pin on the net; every vertex you reach belongs to the same electrical net. This is exactly how a "highlight net" or "isolate net" command can be implemented in a schematic or layout viewer.
- **Cycle detection**: while building a netlist or checking for accidental short-loops in ground planes, DFS with a "currently on stack" marker detects back-edges, which indicate a cycle.
- **Flood-fill for copper pour connectivity**: when Allegro computes which copper-pour islands are actually connected to their intended net (versus isolated "dead copper" that got thermally relieved away from every pad), it is running a flood-fill — which is DFS or BFS over a raster or polygon-adjacency graph of pour regions.

```cpp
#include <vector>
#include <unordered_set>

// Returns all nodes reachable from `start` — e.g., every pin on a net.
std::vector<NodeId> findConnectedComponent(const Graph& g, NodeId start) {
    std::vector<NodeId> result;
    std::unordered_set<NodeId> visited;
    std::vector<NodeId> stack{start};

    while (!stack.empty()) {
        NodeId current = stack.back();
        stack.pop_back();
        if (!visited.insert(current).second) continue; // already visited

        result.push_back(current);
        for (NodeId neighbor : g.neighbors(current)) {
            if (!visited.count(neighbor)) stack.push_back(neighbor);
        }
    }
    return result;
}
```

Note the explicit `std::vector<NodeId>` used as a stack rather than a recursive function call. On a real board a net can have thousands of pins, and a naive recursive DFS risks blowing the call stack. This is a preview of the memory-efficiency discussion in §7.14 and Part 8: **prefer an explicit stack over deep recursion when the input size is attacker- or designer-controlled and potentially huge.**

---

## 7.3 BFS: breadth-first search

**BFS** explores level by level, using a queue instead of a stack. The first time you reach a vertex, you've reached it via a *shortest path in hop count* from the source.

**Complexity:** `O(V + E)`, same as DFS, but the traversal order and the queue-based implementation give it a different, very useful property: hop-distance optimality on unweighted graphs.

### Where this shows up in a PCB tool

- **Shortest-hop connectivity queries**: "how many components lie between this driver pin and this receiver pin, net-hop-wise?" is a BFS from the driver.
- **Level-order traversal of a design hierarchy**: schematic sheets, symbol hierarchy, and grouped/nested component instances (a connector assembly containing sub-boards, for example) form a tree or DAG. BFS visits it level by level — useful for UI tree population (populate the top level first, then lazily expand children) and for the layered-subsystem builds discussed in Part 5, where you often want "everything at dependency-depth 0, then depth 1, then depth 2…" ordering.

```cpp
#include <queue>
#include <unordered_map>
#include <optional>

// Returns hop-distance from `start` to every reachable node.
std::unordered_map<NodeId, int> hopDistances(const Graph& g, NodeId start) {
    std::unordered_map<NodeId, int> dist;
    std::queue<NodeId> q;

    dist[start] = 0;
    q.push(start);

    while (!q.empty()) {
        NodeId current = q.front();
        q.pop();
        for (NodeId neighbor : g.neighbors(current)) {
            if (!dist.count(neighbor)) {
                dist[neighbor] = dist[current] + 1;
                q.push(neighbor);
            }
        }
    }
    return dist;
}
```

DFS answers "*is* it connected, and what's everything reachable"; BFS answers "*how far* is it, in the fewest hops." Both are `O(V+E)`; the choice is about which question you're asking, not raw speed.

---

## 7.4 Dijkstra's algorithm: shortest weighted path

Real traces are not free — a router doesn't just want *a* path, it wants a *cheap* one, where cost might combine trace length, number of vias (layer changes), congestion, and differential-pair matching penalties. That's a weighted-graph shortest-path problem, and the classic solution is **Dijkstra's algorithm**.

Dijkstra maintains a "known shortest distance so far" for every vertex, repeatedly extracting the closest not-yet-finalized vertex from a **priority queue** (§7.12) and relaxing its neighbors' distances.

**Complexity:** `O((V + E) log V)` with a binary-heap priority queue (`std::priority_queue`); can be improved with a Fibonacci heap in theory, but binary heaps are what's used in practice because of better constants and cache behavior.

### Where this shows up in a PCB tool

Cost-based autorouting is the textbook use case. Model the routing surface as a grid graph (or a coarser "routing channel" graph): each cell is a vertex, each move to an adjacent cell (or layer) is an edge with a cost reflecting:

- Physical distance (Manhattan or diagonal step cost).
- **Via cost** — changing layers is expensive (drilling, reliability, and it eats routing area on every layer it passes through), so a layer-change edge gets a large weight, e.g., 10-50x a same-layer step.
- **Congestion cost** — cells near already-dense routing get a penalty so the router prefers less-crowded corridors, spreading traces out rather than jamming one channel.
- **Layer preference** — some layers are reserved for particular directions (horizontal vs. vertical preferred routing) in a grid-based router; going against the grain costs more.

```cpp
#include <queue>
#include <vector>
#include <limits>

struct Edge { NodeId to; double cost; };

struct WeightedGraph {
    std::unordered_map<NodeId, std::vector<Edge>> adjacency;
};

std::unordered_map<NodeId, double> dijkstra(const WeightedGraph& g, NodeId source) {
    std::unordered_map<NodeId, double> dist;
    using QueueItem = std::pair<double, NodeId>; // (distance, node)
    std::priority_queue<QueueItem, std::vector<QueueItem>, std::greater<>> pq;

    dist[source] = 0.0;
    pq.push({0.0, source});

    while (!pq.empty()) {
        auto [d, u] = pq.top();
        pq.pop();
        if (d > dist[u]) continue; // stale entry, skip (lazy deletion)

        auto it = g.adjacency.find(u);
        if (it == g.adjacency.end()) continue;

        for (const Edge& e : it->second) {
            double nd = d + e.cost;
            auto found = dist.find(e.to);
            if (found == dist.end() || nd < found->second) {
                dist[e.to] = nd;
                pq.push({nd, e.to});
            }
        }
    }
    return dist;
}
```

The "stale entry" check (`if (d > dist[u]) continue;`) is the standard trick for using `std::priority_queue`, which has no `decrease-key` operation: instead of decreasing a key in place, you push a new, better entry and just ignore old, now-obsolete entries when they're popped later.

---

## 7.5 A*: heuristic-guided pathfinding

Dijkstra explores outward in all directions equally — it doesn't know where the target is, so it wastes time exploring vertices that lead away from the goal. **A\*** fixes this by adding a *heuristic* estimate `h(n)` of the remaining distance to the goal, and prioritizing vertices by `f(n) = g(n) + h(n)`, where `g(n)` is the known cost-so-far (same as Dijkstra) and `h(n)` is the estimate.

If `h` never *overestimates* the true remaining cost (an "admissible" heuristic — Manhattan or Euclidean distance to the target both qualify for grid routing), A\* is guaranteed to still find the optimal path, just by exploring far fewer nodes.

**Complexity:** worst case still `O((V+E) log V)`, same as Dijkstra, but in practice — especially with a good heuristic on a grid with a known target — A\* touches a small fraction of the vertices Dijkstra would, which matters enormously on a board-sized routing grid with millions of cells.

### Where this shows up in a PCB tool

This is the direct payoff of Part 3's routing-engine discussion: **interactive routing** needs to feel instantaneous as the designer drags a trace toward a target pad. Dijkstra's "expand in every direction" behavior is wasteful when you already know the destination pin's coordinates — A\* with a Manhattan-distance heuristic (appropriate for grid/orthogonal routing) converges toward the goal directly, exploring mostly in the useful direction, while still finding the true lowest-cost path when combined with the same via/congestion cost model from §7.4. Production autorouters often run A\* (or variants) for interactive, single-net "push a trace from here to there" moves, and something closer to full Dijkstra or a global optimizer for batch, whole-board autorouting passes where optimality across many nets matters more than millisecond responsiveness.

```mermaid
graph TD
    S((Start)) -->|explored| A1[ ]
    S -->|explored| A2[ ]
    A1 -->|explored, toward goal| B1[ ]
    A2 -->|pruned, away from goal| B2["(not expanded — high f)"]
    B1 -->|explored| C1[ ]
    C1 --> G((Goal))
    style G fill:#2b8a3e,color:#fff
    style S fill:#1864ab,color:#fff
    style B2 fill:#868e96,stroke-dasharray: 5 5
```

```cpp
#include <queue>
#include <unordered_map>
#include <cmath>
#include <vector>

struct GridPos {
    int x, y, layer;
    bool operator==(const GridPos& o) const { return x==o.x && y==o.y && layer==o.layer; }
};

struct GridPosHash {
    std::size_t operator()(const GridPos& p) const {
        return (static_cast<std::size_t>(p.x) * 73856093u) ^
               (static_cast<std::size_t>(p.y) * 19349663u) ^
               (static_cast<std::size_t>(p.layer) * 83492791u);
    }
};

// Admissible heuristic: Manhattan distance + a via-change estimate.
double heuristic(const GridPos& a, const GridPos& b, double viaCost) {
    double manhattan = std::abs(a.x - b.x) + std::abs(a.y - b.y);
    double layerPenalty = (a.layer != b.layer) ? viaCost : 0.0;
    return manhattan + layerPenalty; // never overestimates true grid cost
}

std::vector<GridPos> neighborsOf(const GridPos& p); // grid-move generator (elsewhere)
double stepCost(const GridPos& a, const GridPos& b);  // congestion/via-aware cost

std::vector<GridPos> aStarRoute(const GridPos& start, const GridPos& goal, double viaCost) {
    using ScoredPos = std::pair<double, GridPos>;
    struct Cmp {
        bool operator()(const ScoredPos& a, const ScoredPos& b) const { return a.first > b.first; }
    };
    std::priority_queue<ScoredPos, std::vector<ScoredPos>, Cmp> open;

    std::unordered_map<GridPos, double, GridPosHash> gScore;
    std::unordered_map<GridPos, GridPos, GridPosHash> cameFrom;

    gScore[start] = 0.0;
    open.push({heuristic(start, goal, viaCost), start});

    while (!open.empty()) {
        auto [f, current] = open.top();
        open.pop();

        if (current == goal) {
            // Reconstruct path by walking cameFrom back to start.
            std::vector<GridPos> path{current};
            while (!(path.back() == start)) path.push_back(cameFrom.at(path.back()));
            std::reverse(path.begin(), path.end());
            return path;
        }

        for (const GridPos& next : neighborsOf(current)) {
            double tentativeG = gScore[current] + stepCost(current, next);
            auto it = gScore.find(next);
            if (it == gScore.end() || tentativeG < it->second) {
                gScore[next] = tentativeG;
                cameFrom[next] = current;
                open.push({tentativeG + heuristic(next, goal, viaCost), next});
            }
        }
    }
    return {}; // no path found — e.g., completely blocked region
}
```

The structure is almost identical to Dijkstra — swap `g(n)` for `f(n) = g(n) + h(n)` in the priority queue ordering. That similarity is the whole point: A\* is Dijkstra with a target-aware sense of direction bolted on.

---

## 7.6 Union-Find (Disjoint Set Union): near-O(1) connectivity merging

Sometimes you don't need the full shortest-path machinery — you just need to answer "are these two things in the same group?" and "merge these two groups," over and over, as traces get added incrementally. That's exactly what **Union-Find** (a.k.a. Disjoint Set Union, DSU) is built for, and it's dramatically cheaper than re-running DFS/BFS from scratch on every trace addition.

Each element points to a "representative" of its set. Two optimizations make this nearly constant time:

- **Path compression**: when you `find()` an element, re-point every node on the path directly to the root, flattening future lookups.
- **Union by rank/size**: when merging two sets, attach the smaller tree under the root of the larger one, keeping trees shallow.

**Complexity:** with both optimizations, each operation is `O(α(n))` amortized, where `α` is the inverse Ackermann function — for any input size that could ever exist in practice, `α(n) ≤ 4`, so this is *effectively* constant time.

### Where this shows up in a PCB tool

This is the natural data structure for **incremental net connectivity** as a design is edited: every pad/pin starts in its own set. As traces (or vias) are drawn, `union()` the two endpoints' sets. At any point, `find(padA) == find(padB)` tells you instantly whether two pads are now electrically connected — no graph walk required. It's also how a "merge nets" or "detect accidental short" check can run cheaply as the designer interactively edits copper: every edit is a near-`O(1)` union, and a short-circuit between two nets that should be separate shows up the moment their `find()` roots collide.

```cpp
#include <vector>
#include <numeric>

class UnionFind {
public:
    explicit UnionFind(std::size_t n)
        : parent_(n), rank_(n, 0) {
        std::iota(parent_.begin(), parent_.end(), 0); // each node is its own root initially
    }

    // Find with path compression (iterative to avoid deep recursion on huge nets).
    std::size_t find(std::size_t x) {
        std::size_t root = x;
        while (parent_[root] != root) root = parent_[root];
        while (parent_[x] != root) {
            std::size_t next = parent_[x];
            parent_[x] = root;
            x = next;
        }
        return root;
    }

    // Returns false if a and b were already in the same set (e.g., redundant trace).
    bool unite(std::size_t a, std::size_t b) {
        std::size_t ra = find(a), rb = find(b);
        if (ra == rb) return false;

        if (rank_[ra] < rank_[rb]) std::swap(ra, rb);
        parent_[rb] = ra;
        if (rank_[ra] == rank_[rb]) ++rank_[ra];
        return true;
    }

    bool connected(std::size_t a, std::size_t b) { return find(a) == find(b); }

private:
    std::vector<std::size_t> parent_;
    std::vector<std::size_t> rank_;
};
```

Applied to a board: `UnionFind netConnectivity(padCount);` initialized once, then every trace-add calls `netConnectivity.unite(padIndexA, padIndexB)`. A live "which net is this?" query is just a `find()` away — no graph traversal, no revisit of the whole net every time a single trace is added.

---

## 7.7 Topological sort: ordering things that depend on other things

A **topological sort** orders the vertices of a **DAG** (directed acyclic graph) so that every edge `u -> v` has `u` appear before `v`. It only exists if the graph has no cycles — if it does, that's a *design error* worth detecting on its own (circular dependency).

Two standard implementations: **Kahn's algorithm** (repeatedly remove vertices with in-degree 0, tracking counts in a queue) and **DFS-based** (post-order DFS, then reverse). Both are `O(V + E)`.

### Where this shows up in a PCB tool

- **Build order of layered subsystems** (Part 5's layering discussion): if the geometry-kernel library must build before the DRC-engine library, which must build before the UI layer, that dependency graph is exactly what topological sort orders into a valid build sequence — and it's also how a build-system misconfiguration that introduces a circular dependency between libraries gets caught early (no valid topological order exists).
- **Constraint evaluation ordering**: Allegro-style constraint managers let designers define constraints that reference other constraints (e.g., a "differential pair skew" constraint that depends on the individually-computed "trace length" constraint of each member trace). Evaluating them in the wrong order gives stale results. Building a small dependency DAG between constraint definitions and topologically sorting it guarantees every constraint is evaluated only after its inputs are ready.

```cpp
#include <vector>
#include <queue>
#include <unordered_map>
#include <stdexcept>

std::vector<NodeId> topologicalSort(const Graph& dag, const std::vector<NodeId>& allNodes) {
    std::unordered_map<NodeId, int> inDegree;
    for (NodeId n : allNodes) inDegree[n] = 0;
    for (NodeId n : allNodes)
        for (NodeId neighbor : dag.neighbors(n)) ++inDegree[neighbor];

    std::queue<NodeId> ready;
    for (auto& [node, deg] : inDegree) if (deg == 0) ready.push(node);

    std::vector<NodeId> order;
    order.reserve(allNodes.size());

    while (!ready.empty()) {
        NodeId n = ready.front();
        ready.pop();
        order.push_back(n);
        for (NodeId neighbor : dag.neighbors(n)) {
            if (--inDegree[neighbor] == 0) ready.push(neighbor);
        }
    }

    if (order.size() != allNodes.size())
        throw std::runtime_error("cycle detected — no valid topological order");

    return order;
}
```

---

## 7.8 Interval trees: efficient 1D overlap queries

An **interval tree** stores a set of `[low, high]` ranges and answers "which stored intervals overlap this query interval (or point)?" efficiently. It's typically built as a balanced binary search tree keyed on interval start, where each node also tracks the maximum `high` endpoint in its subtree — that extra field lets a query prune whole subtrees that can't possibly overlap.

**Complexity:** `O(log n + k)` per query (`k` = number of overlaps reported), `O(log n)` insert/delete, `O(n)` space, `O(n log n)` to build from `n` intervals.

### Where this shows up in a PCB tool

Trace segments on a single axis-aligned routing track, keep-out zones along an edge, or scheduling of drill operations on a shared axis are all naturally 1D interval problems: "does this new trace segment's X-range overlap any existing segment's X-range on the same track/layer?" An interval tree turns an `O(n)` linear scan against every existing segment into an `O(log n + k)` query, which matters when a track has thousands of segments and you're checking overlap interactively as the designer drags a trace.

```cpp
struct Interval { double low, high; NodeId owner; };

struct ITNode {
    Interval interval;
    double maxHigh;
    ITNode* left = nullptr;
    ITNode* right = nullptr;
};

// Collect all intervals in the tree rooted at `node` that overlap `query`.
void queryOverlaps(ITNode* node, const Interval& query, std::vector<Interval>& out) {
    if (!node) return;

    if (node->interval.low <= query.high && query.low <= node->interval.high)
        out.push_back(node->interval);

    // Only descend left if that subtree could possibly contain an overlap.
    if (node->left && node->left->maxHigh >= query.low)
        queryOverlaps(node->left, query, out);

    // Right subtree only matters if the query starts before this node ends.
    if (node->right && node->interval.low <= query.high)
        queryOverlaps(node->right, query, out);
}
```

A simpler, very common alternative used in practice for the same problem is the **sweep-line** technique from §7.10 — often the pragmatic choice when you're processing the *whole* set at once (batch DRC) rather than needing repeated online queries against a changing set (interactive editing), where the interval tree's logarithmic update cost wins out.

---

## 7.9 Segment trees: range queries and range updates

A **segment tree** partitions an array (or a coordinate range) into a binary tree of segments, where each node summarizes an aggregate (sum, min, max, count) over its range. It answers "what's the aggregate over range `[l, r]`?" and "update this element/range" both in `O(log n)`, versus `O(n)` for a naive rescan.

**Complexity:** `O(log n)` query and point update; `O(log n)` for range updates with **lazy propagation**; `O(n)` build; `O(n)` space.

### Where this shows up in a PCB tool

- **Aggregate stats over a coordinate range**: "what's the maximum copper density in X-range `[100, 500]` on layer 3?" — useful for thermal or manufacturability analysis, or for a router's congestion map (recall §7.4's congestion cost) that needs fast range-max queries as it plans a path through busy regions.
- **Sweep-line event processing**: a segment tree over the sweep axis (see §7.10) is the classic way to maintain "how many intervals currently cover each point" efficiently, letting a DRC sweep answer coverage-count queries at each event in `O(log n)` instead of rescanning all active intervals.

```cpp
#include <vector>
#include <algorithm>

// Range-maximum segment tree (e.g., max copper density per coordinate bucket).
class MaxSegmentTree {
public:
    explicit MaxSegmentTree(std::size_t n) : n_(n), tree_(4 * n, 0.0) {}

    void update(std::size_t pos, double value) { update(1, 0, n_ - 1, pos, value); }
    double queryMax(std::size_t l, std::size_t r) { return query(1, 0, n_ - 1, l, r); }

private:
    std::size_t n_;
    std::vector<double> tree_;

    void update(std::size_t node, std::size_t lo, std::size_t hi, std::size_t pos, double val) {
        if (lo == hi) { tree_[node] = val; return; }
        std::size_t mid = lo + (hi - lo) / 2;
        if (pos <= mid) update(2 * node, lo, mid, pos, val);
        else            update(2 * node + 1, mid + 1, hi, pos, val);
        tree_[node] = std::max(tree_[2 * node], tree_[2 * node + 1]);
    }

    double query(std::size_t node, std::size_t lo, std::size_t hi, std::size_t l, std::size_t r) {
        if (r < lo || hi < l) return 0.0; // no overlap
        if (l <= lo && hi <= r) return tree_[node]; // fully covered
        std::size_t mid = lo + (hi - lo) / 2;
        return std::max(query(2 * node, lo, mid, l, r),
                         query(2 * node + 1, mid + 1, hi, l, r));
    }
};
```

---

## 7.10 Sweep line, revisited

Part 6 introduced sweep-line algorithms for geometric problems like intersection detection. It's worth re-anchoring here as the general *pattern* it is: **turn a spatial or interval problem into a 1D "process events left-to-right" problem**, keeping an *active set* of objects currently intersecting the sweep position, updated at discrete *events* (usually object start/end).

**Complexity:** typically `O(n log n)` — sorting the events dominates, and each event does an `O(log n)` update to the active-set structure (often a balanced tree, a segment tree from §7.9, or an interval tree from §7.8).

### Where this shows up in a PCB tool

The headline use case, as flagged in Part 6, is **DRC spacing-violation detection**: rather than checking every pair of the board's tens of thousands of copper objects against every other pair (`O(n^2)`, hopeless at scale), sweep a line across the board, maintain the set of objects currently active at the sweep position (typically ordered by their perpendicular coordinate), and only test spacing between objects that are *simultaneously active and geometrically near each other* along that ordering. This collapses an `O(n^2)` all-pairs check into `O(n log n)`, which is the difference between a DRC pass that finishes in milliseconds and one that doesn't finish before the coffee gets cold — directly illustrating the complexity discussion in §7.15.

```mermaid
graph LR
    subgraph "Sweep line moving left→right"
    direction LR
    E1["Event: Trace A starts"] --> E2["Event: Trace B starts"]
    E2 --> E3["Check A↔B spacing (both active)"]
    E3 --> E4["Event: Trace A ends"]
    E4 --> E5["Event: Trace C starts"]
    E5 --> E6["Check B↔C spacing"]
    end
```

---

## 7.11 Dynamic programming: reusing overlapping subproblems

**Dynamic programming (DP)** applies when a problem has (a) *optimal substructure* — an optimal solution is built from optimal solutions to subproblems — and (b) *overlapping subproblems* — the same subproblem recurs many times. Instead of recomputing, you cache (*memoize*) each subproblem's result.

### Example: fuzzy net-name / part-number matching for BOM reconciliation

When reconciling a Bill of Materials against a schematic or a supplier catalog, part numbers and net/reference designators rarely match character-for-character across tools (`R101` vs `R-101`, or a supplier's `MCU_STM32F4_REV2` vs. the schematic's `STM32F4_REV2_MCU`). A standard approach is **edit distance** (Levenshtein distance) — the minimum number of single-character insertions, deletions, or substitutions to turn one string into another — used as a similarity score to suggest likely matches for human review.

Edit distance is the canonical DP example: `dp[i][j]` = edit distance between the first `i` characters of string A and the first `j` characters of string B, built up from smaller prefixes.

**Complexity:** `O(m * n)` time and, naively, `O(m * n)` space for strings of length `m` and `n` — reducible to `O(min(m, n))` space with a rolling-row optimization, since each row only depends on the previous one.

```cpp
#include <string>
#include <vector>
#include <algorithm>

// Levenshtein edit distance with rolling-row space optimization: O(m*n) time, O(min(m,n)) space.
int editDistance(const std::string& a, const std::string& b) {
    const std::string& shorter = (a.size() < b.size()) ? a : b;
    const std::string& longer  = (a.size() < b.size()) ? b : a;

    std::vector<int> prev(shorter.size() + 1), curr(shorter.size() + 1);
    for (std::size_t j = 0; j <= shorter.size(); ++j) prev[j] = static_cast<int>(j);

    for (std::size_t i = 1; i <= longer.size(); ++i) {
        curr[0] = static_cast<int>(i);
        for (std::size_t j = 1; j <= shorter.size(); ++j) {
            if (longer[i - 1] == shorter[j - 1]) {
                curr[j] = prev[j - 1];
            } else {
                curr[j] = 1 + std::min({prev[j], curr[j - 1], prev[j - 1]});
            }
        }
        std::swap(prev, curr);
    }
    return prev[shorter.size()];
}
```

A BOM reconciliation pass runs this pairwise between unmatched part numbers and flags pairs below a distance threshold as "probable match, please confirm" — much cheaper than any human reading every row, and far more forgiving than requiring exact string equality.

### Other DP shows up wherever "optimal choice built from optimal sub-choices" applies

A closely related use case is **optimal via placement / layer-assignment cost**: choosing which layer to route each segment of a multi-segment connection on, where changing layers costs a via, can be framed as a DP over "minimum cost to reach segment `i` on layer `L`," analogous to the classic DP formulation of weighted interval scheduling — each state's optimal cost is built from the optimal costs of the states before it, reusing shared sub-results instead of exploring every combination of layer choices from scratch (which would be exponential).

---

## 7.12 Priority queues: keeping "what's next" cheap to find

A **priority queue** (typically backed by a **binary heap**) supports `push` and `pop-minimum` (or maximum) in `O(log n)`, with `O(1)` peek at the top. It's the structural glue that makes Dijkstra (§7.4) and A\* (§7.5) efficient: both algorithms are, at their core, "always process the most promising not-yet-finalized vertex next," and a priority queue is exactly the structure that keeps "most promising" a cheap lookup rather than an `O(n)` scan every iteration.

**Complexity:** `O(log n)` push/pop, `O(1)` peek, `O(n)` build-from-array (`std::make_heap` / heapify, not `n` individual pushes).

### Where this shows up in a PCB tool

- **A\*/Dijkstra's open set**, as shown directly in the code in §7.4-7.5 (`std::priority_queue`).
- **Event queue for sweep-line algorithms** (§7.10): sweep events (object-starts, object-ends, intersection points discovered mid-sweep) must be processed in sweep-axis order, and new events can be discovered *during* the sweep — a priority queue ordered by event position is the natural structure, since it lets you insert newly discovered events and still always pop the next one in order.

```cpp
std::priority_queue<double, std::vector<double>, std::greater<>> minHeap; // min at top
```

`std::priority_queue` defaults to a max-heap; supplying `std::greater<>` (as used in the Dijkstra code above) flips it to a min-heap, which is what "process the closest/soonest thing next" algorithms need.

---

## 7.13 Hash tables: O(1) average lookup at scale

A **hash table** (`std::unordered_map` / `std::unordered_set` in C++) maps keys to values using a hash function to bucket entries, giving **average-case `O(1)`** insert, lookup, and delete — versus `O(log n)` for a balanced tree map (`std::map`) or `O(n)` for a linear scan.

**Complexity:** average `O(1)` per operation; **worst case `O(n)`** if the hash function is bad and everything collides into one bucket — which is why hash quality is not a minor detail.

### Where this shows up in a PCB tool

- **Net-name lookup**: "give me the net object for the string `RESET_N`" — with 50,000+ nets, a linear scan (`O(n)`) per lookup, repeated thousands of times during netlist import or DRC, turns into a real bottleneck; a hash map makes it effectively instant regardless of net count.
- **Object ID lookup**: pads, vias, and shapes are usually referenced by a lightweight integer or GUID handle elsewhere in the system (a `NodeId`-style handle, as used throughout this chapter's code) — resolving a handle to the actual object is a hash-map (or, if IDs are dense small integers, a flat array indexed directly, which is even faster and is exactly the memory-layout tradeoff Part 8 goes into).

### Why load factor and hash quality matter at 50,000+ scale

The **load factor** (`size / bucket_count`) governs the average chain length per bucket. As it climbs past ~1.0, more keys collide into the same bucket, degrading toward `O(chain length)` per lookup instead of `O(1)`. `std::unordered_map` rehashes (grows the bucket array and redistributes everything) automatically once load factor exceeds its `max_load_factor()`, but each rehash is an `O(n)` pass — so on a 50,000-net design, if you're inserting nets one at a time without ever calling `reserve()` up front, you pay for *several* full rehashes as the table grows past successive thresholds. A quick, easy win in hot-path code:

```cpp
std::unordered_map<std::string, NetId> netByName;
netByName.reserve(expectedNetCount); // avoids repeated O(n) rehashes during bulk netlist load
```

A poor hash function (e.g., one that only looks at the first few characters of a net name, when many net names share a long common prefix like `DDR4_DATA_`) causes exactly the collision pileup described above — many distinct keys landing in the same bucket — silently turning your `O(1)` lookups into an `O(n)` linear scan without any change in the code that *calls* the hash map. This is a case where the abstraction (`unordered_map`) can quietly stop delivering its promised complexity if the key distribution and hash function aren't a good match — worth remembering the first time a "should be instant" lookup mysteriously isn't.

---

## 7.14 Memory-efficient algorithms: a preview of Part 8

Complexity in terms of operation *count* is only half the story — at Allegro's data scale, *memory access patterns* often dominate wall-clock time more than raw operation count does, because cache misses cost orders of magnitude more than an in-cache operation. A few principles worth internalizing now, expanded in full in Part 8:

- **Prefer an explicit stack/queue over deep recursion for huge inputs.** A recursive DFS over a net with tens of thousands of pins can exhaust the call stack; the iterative version in §7.2 sidesteps that entirely by using heap-allocated storage (`std::vector`) instead of stack frames.
- **Prefer flat, contiguous arrays over pointer-chasing structures (linked lists, tree-of-heap-nodes) when iterating millions of geometry objects.** A `std::vector<Shape>` scanned linearly is cache-friendly — each cache-line fetch delivers several useful shapes. A `std::list<Shape>` or a tree of individually `new`-allocated nodes scatters objects across memory, so each visit can be a fresh cache miss; the operation-count complexity might be identical, but the wall-clock difference at a million objects is dramatic.
- **Struct-of-arrays vs. array-of-structs** matters when a hot loop only touches a couple of fields (e.g., scanning only X-coordinates for a bounding check) — packing just those fields contiguously avoids loading unrelated data along with them.

These are complexity-adjacent but distinct concerns: two `O(n)` algorithms over the same `n` objects can differ by 10-100x in real time purely based on memory layout. Part 8 covers this in depth (custom allocators, object pools, and Allegro-relevant data layout patterns); this chapter just flags it so the algorithmic choices above aren't read as the whole performance story.

---

## 7.15 Algorithmic complexity: why Big-O is not academic here

**Big-O notation** describes how an algorithm's cost grows as input size `n` grows, ignoring constant factors — it's a statement about *scaling behavior*, not a stopwatch reading for any particular `n`. At small `n`, a "worse" complexity class can still be faster in absolute terms because of lower constants; at Allegro's scale, the complexity class usually wins.

| Complexity | Name | 50,000-object example (illustrative, relative ops) |
|---|---|---|
| `O(1)` | Constant | Hash lookup, array index, Union-Find `find()` |
| `O(log n)` | Logarithmic | ~17 steps — balanced tree lookup, heap push/pop |
| `O(n)` | Linear | 50,000 ops — single pass over all objects |
| `O(n log n)` | Linearithmic | ~850,000 ops — sort, sweep-line, Dijkstra/A\* with a heap |
| `O(n^1.5)` | e.g. some spatial-index queries | ~11,000,000 ops |
| `O(n^2)` | Quadratic | 2,500,000,000 ops — naive all-pairs comparison |
| `O(2^n)` | Exponential | Infeasible at any real `n` — avoid entirely except on tiny, bounded subproblems |

### Why this is concrete, not academic

A naive DRC spacing check that compares every copper object against every other object is `O(n^2)`. At 50,000 objects, that's on the order of 2.5 billion pairwise comparisons. Even at a wildly optimistic one nanosecond per comparison, that's roughly 2.5 seconds of pure comparison time — and real spacing checks (geometry intersection, not just a number compare) cost far more than a nanosecond each, easily pushing a naive full-board DRC run into minutes. The sweep-line-based approach from §7.10, at `O(n log n)`, does roughly 850,000 "comparisons" (really: sorted-event processing) for the same input — a difference of roughly 3 orders of magnitude, easily the gap between "instant" and "go get coffee." This is precisely why Part 6 emphasized sweep-line for DRC, and it's why an engineer proposing an `O(n^2)` change to a hot path in Allegro should expect a reviewer to ask, immediately, "what does this cost at 50,000 objects?"

---

## 7.16 Performance tradeoffs: time vs. space, exact vs. approximate

Two recurring tradeoff axes are worth naming explicitly, since they come up in nearly every design discussion about a new algorithm or data structure choice.

### Time vs. space

Caching (memoization in DP, precomputed spatial indices, hash maps trading memory for `O(1)` lookup) is the classic example: you spend memory to save time. At Allegro's scale this isn't free — a spatial index or connectivity cache over a huge board can itself become a significant memory consumer, so the tradeoff has to be made deliberately, not by default. Segment trees, interval trees, and hash tables all sit on this axis: they cost extra memory (`O(n)` beyond the raw data) in exchange for faster queries.

### Exact vs. approximate/heuristic algorithms

Not every problem needs — or can afford — an exact optimal answer on every interaction:

- **Interactive routing** (dragging a trace live on screen) needs to respond within a frame or two, so it leans on **fast heuristics**: A\* with a reasonably good (not necessarily perfectly tuned) heuristic, greedy layer assignment, or even simply "route it, accept a slightly suboptimal via count, let the designer nudge it." The cost of being 5% longer than optimal is invisible to the user; the cost of a laggy interaction is not.
- **A "verify" or "clean-up" pass** — run on demand, or overnight, or before final signoff — can afford a slower, more exact algorithm: full-board optimal-ish rip-up-and-reroute, exhaustive DRC across every object pair with the sweep-line optimization from §7.10 (exact, just algorithmically efficient rather than heuristically approximate), or an exact shortest-path recomputation (full Dijkstra rather than a heuristic-truncated A\*) to confirm the interactive router's live suggestions were actually optimal.

This exact/approximate split mirrors the earlier autorouting discussion in Part 3: a batch autorouter optimizing the whole board can afford to spend minutes finding a genuinely good global solution, while the same underlying pathfinding machinery, invoked interactively one net at a time, has to trade a little bit of optimality for responsiveness. Recognizing *which* mode a given code path is operating in — "this runs once per frame while the user drags the mouse" versus "this runs once, in the background, when they click Verify" — is often the single biggest factor in choosing which algorithm from this chapter is the right one to reach for.

---

## 7.17 Summary table

| Algorithm / structure | Typical complexity | EDA use case |
|---|---|---|
| Graph (adjacency list) | `O(V+E)` space | Modeling net/pin connectivity, component hierarchy |
| Graph (adjacency matrix) | `O(V^2)` space | Only for small, dense subgraphs — rarely used at board scale |
| DFS | `O(V+E)` | Connected-net discovery, cycle detection, copper-pour flood-fill |
| BFS | `O(V+E)` | Shortest-hop connectivity, level-order hierarchy traversal |
| Dijkstra | `O((V+E) log V)` | Cost-based autorouting (via/congestion-weighted shortest path) |
| A* | `O((V+E) log V)` worst case, far less typical | Interactive/autorouting pathfinding toward a known target |
| Union-Find (path compression + union by rank) | `O(α(n))` amortized (~constant) | Incremental net connectivity, short-circuit detection |
| Topological sort | `O(V+E)` | Build order of layered subsystems, constraint evaluation order |
| Interval tree | `O(log n + k)` query, `O(log n)` update | 1D overlap of trace segments, scheduling/conflict detection |
| Segment tree | `O(log n)` query/update | Range aggregate stats, sweep-line active-set/coverage counts |
| Sweep line | `O(n log n)` | DRC spacing-violation detection across thousands of objects |
| Dynamic programming (edit distance example) | `O(m·n)` time, `O(min(m,n))` space | BOM/part-number fuzzy matching; optimal via/layer-assignment cost |
| Priority queue (binary heap) | `O(log n)` push/pop | Dijkstra/A* open set, sweep-line event queue |
| Hash table | `O(1)` average | Net-name lookup, object ID resolution at 50,000+ scale |
| Memory-conscious iteration (flat arrays, explicit stacks) | same Big-O, much better constants | Iterating millions of geometry objects without cache thrashing |

The throughline across all sixteen topics is the same: PCB design data is naturally graph-shaped, naturally spatial, and naturally *large*, and the classic algorithms toolbox exists precisely to keep operations on that data fast enough to stay invisible to the designer. Part 8 picks up where §7.14 left off, going deep on the memory-layout and allocation strategies that make the complexity numbers in this chapter actually hold up in wall-clock time.
