# Graphs

## Overview

Graphs are the most general data structure for representing relationships between entities. A graph G = (V, E) consists of a set of vertices (nodes) V and a set of edges E connecting pairs of vertices. This section covers graph representations, traversal algorithms, and key graph properties relevant to interviews.

---

### Q1. What are the common ways to represent a graph?

**Answer:**

**1. Adjacency List:** Each vertex stores a list of its neighbours. Best for sparse graphs (E << V^2).

```python
# Using a dictionary of lists
graph = {
    'A': ['B', 'C'],
    'B': ['A', 'D'],
    'C': ['A', 'D'],
    'D': ['B', 'C']
}

# Using defaultdict
from collections import defaultdict
graph = defaultdict(list)
graph['A'].append('B')
graph['B'].append('A')
```

**2. Adjacency Matrix:** A V x V matrix where matrix[i][j] = 1 (or weight) if edge (i, j) exists.

```python
# 4 vertices, edges: 0-1, 0-2, 1-3, 2-3
matrix = [
    [0, 1, 1, 0],
    [1, 0, 0, 1],
    [1, 0, 0, 1],
    [0, 1, 1, 0]
]
```

**3. Edge List:** A list of (u, v) or (u, v, w) tuples.

```python
edges = [(0, 1), (0, 2), (1, 3), (2, 3)]
```

| Operation | Adjacency List | Adjacency Matrix |
|-----------|---------------|-----------------|
| Space | O(V + E) | O(V^2) |
| Check edge (u,v) | O(degree(u)) | O(1) |
| Find neighbours | O(degree(u)) | O(V) |
| Add edge | O(1) | O(1) |
| Remove edge | O(degree(u)) | O(1) |

---

### Q2. How do BFS and DFS work on graphs?

**Answer:**

**BFS (Breadth-First Search):** Explores all neighbours at the current depth before moving to the next depth level. Uses a queue.

```python
from collections import deque

def bfs(graph: dict, start: str) -> list[str]:
    visited = {start}
    queue = deque([start])
    order = []
    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbour in graph[node]:
            if neighbour not in visited:
                visited.add(neighbour)
                queue.append(neighbour)
    return order
```

**DFS (Depth-First Search):** Explores as deep as possible along each branch before backtracking. Uses a stack (or recursion).

```python
def dfs(graph: dict, start: str) -> list[str]:
    visited = set()
    order = []

    def explore(node: str):
        visited.add(node)
        order.append(node)
        for neighbour in graph[node]:
            if neighbour not in visited:
                explore(neighbour)

    explore(start)
    return order

# Iterative DFS
def dfs_iterative(graph: dict, start: str) -> list[str]:
    visited = set()
    stack = [start]
    order = []
    while stack:
        node = stack.pop()
        if node in visited:
            continue
        visited.add(node)
        order.append(node)
        for neighbour in reversed(graph[node]):
            if neighbour not in visited:
                stack.append(neighbour)
    return order
```

| Property | BFS | DFS |
|----------|-----|-----|
| Data structure | Queue | Stack/Recursion |
| Time | O(V + E) | O(V + E) |
| Space | O(V) | O(V) |
| Shortest path (unweighted) | Yes | No |
| Cycle detection | Yes | Yes |
| Topological sort | No (use Kahn's) | Yes |

---

### Q3. How do you detect a cycle in a directed graph?

**Answer:**

Use DFS with three states: unvisited, in-progress (on the current recursion stack), and completed.

```python
def has_cycle_directed(graph: dict) -> bool:
    WHITE, GREY, BLACK = 0, 1, 2
    colour = {node: WHITE for node in graph}

    def dfs(node):
        colour[node] = GREY
        for neighbour in graph.get(node, []):
            if colour[neighbour] == GREY:
                return True  # back edge = cycle
            if colour[neighbour] == WHITE and dfs(neighbour):
                return True
        colour[node] = BLACK
        return False

    for node in graph:
        if colour[node] == WHITE:
            if dfs(node):
                return True
    return False
```

A cycle exists if and only if there is a back edge (an edge from a grey node to another grey node on the current DFS path).

**For undirected graphs:** A cycle exists if DFS encounters a visited node that is not the parent of the current node.

```python
def has_cycle_undirected(graph: dict) -> bool:
    visited = set()

    def dfs(node, parent):
        visited.add(node)
        for neighbour in graph[node]:
            if neighbour not in visited:
                if dfs(neighbour, node):
                    return True
            elif neighbour != parent:
                return True
        return False

    for node in graph:
        if node not in visited:
            if dfs(node, None):
                return True
    return False
```

---

### Q4. What is topological sorting and how do you implement it?

**Answer:**

A topological sort of a DAG (directed acyclic graph) is a linear ordering of vertices such that for every edge (u, v), u comes before v. It is used for task scheduling, dependency resolution, and build systems.

**DFS-based (Tarjan's approach):**

```python
def topological_sort_dfs(graph: dict) -> list:
    visited = set()
    order = []

    def dfs(node):
        visited.add(node)
        for neighbour in graph.get(node, []):
            if neighbour not in visited:
                dfs(neighbour)
        order.append(node)

    for node in graph:
        if node not in visited:
            dfs(node)

    return order[::-1]
```

**BFS-based (Kahn's algorithm):**

```python
from collections import deque

def topological_sort_bfs(graph: dict) -> list:
    # Compute in-degrees
    in_degree = {node: 0 for node in graph}
    for node in graph:
        for neighbour in graph[node]:
            in_degree[neighbour] = in_degree.get(neighbour, 0) + 1

    # Start with nodes that have no incoming edges
    queue = deque([node for node in in_degree if in_degree[node] == 0])
    order = []

    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbour in graph.get(node, []):
            in_degree[neighbour] -= 1
            if in_degree[neighbour] == 0:
                queue.append(neighbour)

    if len(order) != len(in_degree):
        return []  # cycle detected
    return order
```

Kahn's algorithm also detects cycles: if the result has fewer nodes than the graph, a cycle exists. Time: O(V + E) for both approaches.

---

### Q5. What is a Directed Acyclic Graph (DAG) and what are its applications?

**Answer:**

A DAG is a directed graph with no directed cycles. Key properties:
- Every DAG has at least one topological ordering.
- A DAG has at least one source (no incoming edges) and one sink (no outgoing edges).
- The longest path in a DAG can be found in O(V + E) using topological sort + DP.

**Applications:**
- **Build systems (Make, Bazel):** Dependencies between compilation targets.
- **Task scheduling:** Prerequisite relationships between tasks.
- **Version control (Git):** Commit history forms a DAG.
- **Data processing pipelines (Apache Spark, Airflow):** Stages of computation.
- **Circuit design:** Combinational logic circuits.
- **Shortest/longest paths:** DAG relaxation is O(V + E).

```python
# Shortest path in a DAG
def dag_shortest_path(graph: dict, start: str) -> dict:
    topo_order = topological_sort_dfs(graph)
    dist = {node: float('inf') for node in graph}
    dist[start] = 0

    for node in topo_order:
        if dist[node] != float('inf'):
            for neighbour, weight in graph[node]:
                if dist[node] + weight < dist[neighbour]:
                    dist[neighbour] = dist[node] + weight
    return dist
```

---

### Q6. How do you find connected components in an undirected graph?

**Answer:**

Each connected component is a maximal set of vertices such that there is a path between every pair.

```python
def connected_components(graph: dict) -> list[list]:
    visited = set()
    components = []

    def dfs(node: str, component: list):
        visited.add(node)
        component.append(node)
        for neighbour in graph[node]:
            if neighbour not in visited:
                dfs(neighbour, component)

    for node in graph:
        if node not in visited:
            component = []
            dfs(node, component)
            components.append(component)

    return components
```

**Using Union-Find:** Often more efficient for dynamic connectivity.

```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x, y):
        px, py = self.find(x), self.find(y)
        if px == py:
            return
        if self.rank[px] < self.rank[py]:
            px, py = py, px
        self.parent[py] = px
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1
```

---

### Q7. How do you find strongly connected components in a directed graph?

**Answer:**

**Kosaraju's algorithm (two-pass DFS):**

1. Perform DFS on the original graph and push vertices to a stack in finish order.
2. Transpose the graph (reverse all edges).
3. Pop vertices from the stack and perform DFS on the transposed graph; each DFS tree is an SCC.

```python
def kosaraju_scc(graph: dict) -> list[list]:
    # Step 1: DFS and record finish order
    visited = set()
    finish_order = []

    def dfs1(node):
        visited.add(node)
        for neighbour in graph.get(node, []):
            if neighbour not in visited:
                dfs1(neighbour)
        finish_order.append(node)

    for node in graph:
        if node not in visited:
            dfs1(node)

    # Step 2: Transpose graph
    transposed = defaultdict(list)
    for node in graph:
        for neighbour in graph[node]:
            transposed[neighbour].append(node)

    # Step 3: DFS in reverse finish order on transposed graph
    visited.clear()
    sccs = []

    def dfs2(node, component):
        visited.add(node)
        component.append(node)
        for neighbour in transposed.get(node, []):
            if neighbour not in visited:
                dfs2(neighbour, component)

    for node in reversed(finish_order):
        if node not in visited:
            component = []
            dfs2(node, component)
            sccs.append(component)

    return sccs
```

Time: O(V + E). Tarjan's algorithm is an alternative single-pass approach using DFS discovery times and low-link values.

---

### Q8. How do you check if a graph is bipartite?

**Answer:**

A graph is bipartite if vertices can be coloured with two colours such that no two adjacent vertices share the same colour. Use BFS or DFS to attempt the colouring.

```python
from collections import deque

def is_bipartite(graph: dict) -> bool:
    colour = {}

    for start in graph:
        if start in colour:
            continue
        queue = deque([start])
        colour[start] = 0
        while queue:
            node = queue.popleft()
            for neighbour in graph[node]:
                if neighbour not in colour:
                    colour[neighbour] = 1 - colour[node]
                    queue.append(neighbour)
                elif colour[neighbour] == colour[node]:
                    return False
    return True
```

A graph is bipartite if and only if it contains no odd-length cycles. Time: O(V + E).

---

### Q9. What is the difference between a tree, a forest, and a general graph?

**Answer:**

| Property | Tree | Forest | General Graph |
|----------|------|--------|---------------|
| Cycles | No | No | Possible |
| Connected | Yes | Not necessarily | Not necessarily |
| Edges | V - 1 | V - C (C = components) | Any |
| Unique path | Yes (between any two nodes) | Yes (within components) | No |
| Root | Optional (rooted tree) | Optional | N/A |

**A tree** is a connected acyclic undirected graph. Adding any edge creates a cycle. Removing any edge disconnects it.

**A forest** is a disjoint union of trees (an acyclic undirected graph that may be disconnected).

**Spanning tree** of a connected graph: a subgraph that is a tree containing all vertices. A connected graph with V vertices and E edges has E - V + 1 fundamental cycles.

---

### Q10. How do you find the shortest path in an unweighted graph?

**Answer:**

BFS finds shortest paths from a source to all other vertices in an unweighted graph.

```python
from collections import deque

def shortest_path(graph: dict, start: str, end: str) -> list[str]:
    if start == end:
        return [start]
    visited = {start}
    queue = deque([(start, [start])])

    while queue:
        node, path = queue.popleft()
        for neighbour in graph[node]:
            if neighbour == end:
                return path + [neighbour]
            if neighbour not in visited:
                visited.add(neighbour)
                queue.append((neighbour, path + [neighbour]))

    return []  # no path exists
```

**Space-optimised (store parent pointers instead of full paths):**

```python
def shortest_path_optimised(graph: dict, start: str, end: str) -> list[str]:
    if start == end:
        return [start]
    visited = {start}
    parent = {start: None}
    queue = deque([start])

    while queue:
        node = queue.popleft()
        for neighbour in graph[node]:
            if neighbour not in visited:
                visited.add(neighbour)
                parent[neighbour] = node
                if neighbour == end:
                    # Reconstruct path
                    path = []
                    curr = end
                    while curr is not None:
                        path.append(curr)
                        curr = parent[curr]
                    return path[::-1]
                queue.append(neighbour)

    return []
```

Time: O(V + E). Space: O(V).

---

### Q11. How do you find all paths between two nodes in a graph?

**Answer:**

Use DFS with backtracking. This explores all possible paths.

```python
def all_paths(graph: dict, start: str, end: str) -> list[list[str]]:
    result = []

    def dfs(node: str, path: list[str], visited: set):
        if node == end:
            result.append(path[:])
            return
        for neighbour in graph[node]:
            if neighbour not in visited:
                visited.add(neighbour)
                path.append(neighbour)
                dfs(neighbour, path, visited)
                path.pop()
                visited.remove(neighbour)

    dfs(start, [start], {start})
    return result
```

**Warning:** The number of paths can be exponential (O(2^n) in the worst case). For DAGs, the problem is more tractable and can be solved with memoisation.

---

### Q12. How do you detect a cycle in an undirected graph using BFS?

**Answer:**

During BFS, if we encounter a visited node that is not the parent of the current node, a cycle exists.

```python
from collections import deque

def has_cycle_bfs(graph: dict, n: int) -> bool:
    visited = set()
    for start in range(n):
        if start in visited:
            continue
        queue = deque([(start, -1)])
        visited.add(start)
        while queue:
            node, parent = queue.popleft()
            for neighbour in graph[node]:
                if neighbour not in visited:
                    visited.add(neighbour)
                    queue.append((neighbour, node))
                elif neighbour != parent:
                    return True
    return False
```

---

### Q13. What is a weighted graph and how do you represent edge weights?

**Answer:**

A weighted graph assigns a numerical value (weight or cost) to each edge. Weights can represent distance, time, capacity, probability, or any quantity.

```python
# Adjacency list with weights: node -> [(neighbour, weight)]
weighted_graph = {
    'A': [('B', 4), ('C', 2)],
    'B': [('A', 4), ('D', 3)],
    'C': [('A', 2), ('D', 1)],
    'D': [('B', 3), ('C', 1)]
}

# Adjacency matrix with weights (0 or inf = no edge)
import math
INF = math.inf
weight_matrix = [
    [0,   4,   2,   INF],
    [4,   0,   INF, 3  ],
    [2,   INF, 0,   1  ],
    [INF, 3,   1,   0  ]
]

# Edge list with weights
edges = [('A', 'B', 4), ('A', 'C', 2), ('B', 'D', 3), ('C', 'D', 1)]
```

---

### Q14. How do you find the number of islands in a 2D grid?

**Answer:**

Treat the grid as a graph where each land cell is a node connected to its 4-directional neighbours. Count connected components of land cells.

```python
def num_islands(grid: list[list[str]]) -> int:
    if not grid:
        return 0
    rows, cols = len(grid), len(grid[0])
    count = 0

    def dfs(r: int, c: int):
        if r < 0 or r >= rows or c < 0 or c >= cols or grid[r][c] != '1':
            return
        grid[r][c] = '0'  # mark visited
        dfs(r + 1, c)
        dfs(r - 1, c)
        dfs(r, c + 1)
        dfs(r, c - 1)

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                count += 1
                dfs(r, c)

    return count
```

Time: O(m * n). Space: O(m * n) for recursion in worst case. BFS or Union-Find are alternative approaches.

---

### Q15. How do you clone a graph?

**Answer:**

Perform DFS or BFS, creating a copy of each node and mapping original nodes to copies.

```python
class GraphNode:
    def __init__(self, val=0, neighbors=None):
        self.val = val
        self.neighbors = neighbors if neighbors else []

def clone_graph(node: GraphNode) -> GraphNode:
    if not node:
        return None
    cloned = {}

    def dfs(original: GraphNode) -> GraphNode:
        if original in cloned:
            return cloned[original]
        copy = GraphNode(original.val)
        cloned[original] = copy
        for neighbour in original.neighbors:
            copy.neighbors.append(dfs(neighbour))
        return copy

    return dfs(node)
```

Time: O(V + E). Space: O(V) for the hash map.

---

### Q16. How do you find bridges (cut edges) in an undirected graph?

**Answer:**

A bridge is an edge whose removal disconnects the graph. Use Tarjan's bridge-finding algorithm with DFS discovery times and low-link values.

```python
def find_bridges(n: int, edges: list[list[int]]) -> list[list[int]]:
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)

    disc = [-1] * n
    low = [-1] * n
    bridges = []
    timer = [0]

    def dfs(node: int, parent: int):
        disc[node] = low[node] = timer[0]
        timer[0] += 1
        for neighbour in graph[node]:
            if disc[neighbour] == -1:
                dfs(neighbour, node)
                low[node] = min(low[node], low[neighbour])
                if low[neighbour] > disc[node]:
                    bridges.append([node, neighbour])
            elif neighbour != parent:
                low[node] = min(low[node], disc[neighbour])

    for i in range(n):
        if disc[i] == -1:
            dfs(i, -1)

    return bridges
```

Time: O(V + E). `low[v]` is the minimum discovery time reachable from the subtree rooted at v. An edge (u, v) is a bridge if `low[v] > disc[u]`, meaning v cannot reach u or any ancestor of u without using edge (u, v).

---

### Q17. What is the difference between BFS and Dijkstra's algorithm?

**Answer:**

| Property | BFS | Dijkstra's |
|----------|-----|-----------|
| Edge weights | Unweighted (or unit weight) | Non-negative weights |
| Data structure | Queue | Priority queue (min-heap) |
| Time complexity | O(V + E) | O((V + E) log V) |
| Correctness | All edges equal weight | Non-negative weights only |
| Principle | Level-by-level exploration | Greedy: process nearest unvisited |

```python
import heapq

def dijkstra(graph: dict, start: str) -> dict:
    dist = {node: float('inf') for node in graph}
    dist[start] = 0
    heap = [(0, start)]

    while heap:
        d, node = heapq.heappop(heap)
        if d > dist[node]:
            continue
        for neighbour, weight in graph[node]:
            new_dist = d + weight
            if new_dist < dist[neighbour]:
                dist[neighbour] = new_dist
                heapq.heappush(heap, (new_dist, neighbour))

    return dist
```

For unweighted graphs, BFS is always preferred because it is simpler and faster. For weighted graphs with non-negative weights, use Dijkstra's. For graphs with negative weights (but no negative cycles), use Bellman-Ford.

---

### Q18. How do you represent and traverse a graph stored as an adjacency matrix?

**Answer:**

```python
def bfs_matrix(matrix: list[list[int]], start: int) -> list[int]:
    n = len(matrix)
    visited = [False] * n
    visited[start] = True
    queue = deque([start])
    order = []

    while queue:
        node = queue.popleft()
        order.append(node)
        for neighbour in range(n):
            if matrix[node][neighbour] and not visited[neighbour]:
                visited[neighbour] = True
                queue.append(neighbour)

    return order
```

BFS/DFS on an adjacency matrix is O(V^2) because finding neighbours requires scanning an entire row. This is acceptable for dense graphs where E is close to V^2, but wasteful for sparse graphs.

**Converting between representations:**

```python
def matrix_to_adj_list(matrix: list[list[int]]) -> dict:
    graph = defaultdict(list)
    n = len(matrix)
    for i in range(n):
        for j in range(n):
            if matrix[i][j]:
                graph[i].append(j)
    return dict(graph)

def adj_list_to_matrix(graph: dict, n: int) -> list[list[int]]:
    matrix = [[0] * n for _ in range(n)]
    for node in graph:
        for neighbour in graph[node]:
            matrix[node][neighbour] = 1
    return matrix
```

---

### Q19. What is a minimum spanning tree and how do you find one?

**Answer:**

An MST of a connected weighted undirected graph is a spanning tree with the minimum total edge weight. It has exactly V - 1 edges.

**Kruskal's algorithm (edge-centric):** Sort edges by weight, add edges greedily if they do not create a cycle (use Union-Find).

```python
def kruskal(n: int, edges: list[tuple]) -> list[tuple]:
    edges.sort(key=lambda x: x[2])  # sort by weight
    uf = UnionFind(n)
    mst = []
    for u, v, w in edges:
        if uf.find(u) != uf.find(v):
            uf.union(u, v)
            mst.append((u, v, w))
            if len(mst) == n - 1:
                break
    return mst
```

Time: O(E log E). Best for sparse graphs.

**Prim's algorithm (vertex-centric):** Start from any vertex, greedily add the minimum-weight edge connecting the MST to a non-MST vertex.

```python
def prim(graph: dict, start: int) -> list[tuple]:
    visited = {start}
    edges = [(w, start, v) for v, w in graph[start]]
    heapq.heapify(edges)
    mst = []

    while edges and len(visited) < len(graph):
        w, u, v = heapq.heappop(edges)
        if v in visited:
            continue
        visited.add(v)
        mst.append((u, v, w))
        for neighbour, weight in graph[v]:
            if neighbour not in visited:
                heapq.heappush(edges, (weight, v, neighbour))

    return mst
```

Time: O(E log V). Best for dense graphs.

---

### Q20. How do you perform a topological sort on a course schedule problem?

**Answer:**

Given n courses and prerequisite pairs, determine a valid order to take all courses, or detect if it is impossible (cycle).

```python
from collections import deque, defaultdict

def find_order(num_courses: int, prerequisites: list[list[int]]) -> list[int]:
    graph = defaultdict(list)
    in_degree = [0] * num_courses

    for course, prereq in prerequisites:
        graph[prereq].append(course)
        in_degree[course] += 1

    # Kahn's algorithm
    queue = deque([i for i in range(num_courses) if in_degree[i] == 0])
    order = []

    while queue:
        course = queue.popleft()
        order.append(course)
        for next_course in graph[course]:
            in_degree[next_course] -= 1
            if in_degree[next_course] == 0:
                queue.append(next_course)

    return order if len(order) == num_courses else []
```

Time: O(V + E). If the result has fewer than num_courses entries, a cycle exists (impossible to complete all courses). This is one of the most frequently asked graph problems in interviews.
