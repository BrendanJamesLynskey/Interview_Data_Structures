# Disjoint Sets and Segment Trees

## Overview

Disjoint sets (Union-Find) and segment trees are advanced data structures that solve specific categories of problems very efficiently. Union-Find handles dynamic connectivity and equivalence classes, while segment trees and Fenwick trees enable fast range queries and updates. This section covers their design, optimisations, and interview applications.

---

### Q1. What is the Union-Find (Disjoint Set Union) data structure?

**Answer:**

Union-Find maintains a collection of disjoint sets and supports two operations: **Find** (determine which set an element belongs to) and **Union** (merge two sets). With path compression and union by rank, both operations run in nearly O(1) amortised time.

```python
class UnionFind:
    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n
        self.count = n  # number of connected components

    def find(self, x: int) -> int:
        """Find with path compression."""
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]

    def union(self, x: int, y: int) -> bool:
        """Union by rank. Returns True if a merge happened."""
        px, py = self.find(x), self.find(y)
        if px == py:
            return False
        if self.rank[px] < self.rank[py]:
            px, py = py, px
        self.parent[py] = px
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1
        self.count -= 1
        return True

    def connected(self, x: int, y: int) -> bool:
        return self.find(x) == self.find(y)
```

| Operation | Without optimisations | With path compression + union by rank |
|-----------|----------------------|--------------------------------------|
| Find | O(n) | O(alpha(n)) ~ O(1) |
| Union | O(n) | O(alpha(n)) ~ O(1) |

alpha(n) is the inverse Ackermann function, which is effectively constant (alpha(n) <= 4 for all practical n).

---

### Q2. How do path compression and union by rank work?

**Answer:**

**Path compression:** During a Find operation, make every node on the path point directly to the root. This flattens the tree structure.

```
Before find(4):    After find(4):
    1                  1
    |                / | \
    2               2  3  4
    |
    3
    |
    4
```

**Union by rank:** Always attach the shorter tree under the root of the taller tree. This prevents degenerate chains.

```python
# Without path compression — O(log n) per operation
def find_no_compression(self, x):
    while self.parent[x] != x:
        x = self.parent[x]
    return x

# Path compression only — amortised O(log n)
def find_path_compression(self, x):
    if self.parent[x] != x:
        self.parent[x] = self.find_path_compression(self.parent[x])
    return self.parent[x]

# Path halving (alternative to full compression)
def find_path_halving(self, x):
    while self.parent[x] != x:
        self.parent[x] = self.parent[self.parent[x]]
        x = self.parent[x]
    return x
```

**Combined:** Path compression + union by rank gives amortised O(alpha(n)) per operation. Path compression + union by size also achieves the same bound.

---

### Q3. How do you use Union-Find to detect cycles in an undirected graph?

**Answer:**

Process edges one by one. If both endpoints of an edge are already in the same set, adding that edge creates a cycle.

```python
def has_cycle(n: int, edges: list[tuple[int, int]]) -> bool:
    uf = UnionFind(n)
    for u, v in edges:
        if uf.connected(u, v):
            return True
        uf.union(u, v)
    return False
```

Time: O(E * alpha(V)) which is effectively O(E). This is used in Kruskal's MST algorithm to check whether adding an edge would create a cycle.

---

### Q4. How do you count the number of connected components using Union-Find?

**Answer:**

The `count` field tracks the number of components. Each successful union decreases the count by 1.

```python
def count_components(n: int, edges: list[list[int]]) -> int:
    uf = UnionFind(n)
    for u, v in edges:
        uf.union(u, v)
    return uf.count
```

**Dynamic connectivity:** Union-Find efficiently handles adding edges. For removing edges (decremental connectivity), the problem is harder and typically requires link-cut trees or offline algorithms.

---

### Q5. How do you solve the number of islands problem using Union-Find?

**Answer:**

Treat each land cell as a node. Union adjacent land cells.

```python
def num_islands_uf(grid: list[list[str]]) -> int:
    if not grid:
        return 0
    rows, cols = len(grid), len(grid[0])

    def idx(r, c):
        return r * cols + c

    uf = UnionFind(rows * cols)
    land_count = 0

    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                land_count += 1
                # Union with right and down neighbours
                if c + 1 < cols and grid[r][c + 1] == '1':
                    if uf.union(idx(r, c), idx(r, c + 1)):
                        land_count -= 1
                if r + 1 < rows and grid[r + 1][c] == '1':
                    if uf.union(idx(r, c), idx(r + 1, c)):
                        land_count -= 1

    return land_count
```

**Advantage over DFS:** Union-Find handles dynamic updates (adding or removing land cells) efficiently.

---

### Q6. What is a weighted Union-Find and how is it used?

**Answer:**

A weighted Union-Find stores the relative weight (distance/ratio) between each node and its root. This is useful for problems involving relationships between elements.

```python
class WeightedUnionFind:
    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n
        self.weight = [0.0] * n  # weight[x] = weight from x to parent[x]

    def find(self, x: int) -> tuple[int, float]:
        """Returns (root, weight_from_x_to_root)."""
        if self.parent[x] == x:
            return x, 0.0
        root, w = self.find(self.parent[x])
        self.parent[x] = root
        self.weight[x] += w
        return root, self.weight[x]

    def union(self, x: int, y: int, w: float) -> bool:
        """Merge sets with relationship: weight(x) / weight(y) = w."""
        rx, wx = self.find(x)
        ry, wy = self.find(y)
        if rx == ry:
            return False
        if self.rank[rx] < self.rank[ry]:
            self.parent[rx] = ry
            self.weight[rx] = wy - wx + w
        else:
            self.parent[ry] = rx
            self.weight[ry] = wx - wy - w
            if self.rank[rx] == self.rank[ry]:
                self.rank[rx] += 1
        return True

    def query(self, x: int, y: int) -> float:
        """Returns weight(x) / weight(y), or None if not connected."""
        rx, wx = self.find(x)
        ry, wy = self.find(y)
        if rx != ry:
            return None
        return wx - wy
```

**Application:** The "evaluate division" problem (LeetCode 399): given equations like a/b = 2.0, b/c = 3.0, find a/c.

---

### Q7. What is a segment tree and what problems does it solve?

**Answer:**

A segment tree is a binary tree where each node represents a range of the original array. It supports range queries (sum, min, max) and point/range updates in O(log n) time.

```python
class SegmentTree:
    def __init__(self, nums: list[int]):
        self.n = len(nums)
        self.tree = [0] * (4 * self.n)
        if self.n > 0:
            self._build(nums, 1, 0, self.n - 1)

    def _build(self, nums, node, start, end):
        if start == end:
            self.tree[node] = nums[start]
            return
        mid = (start + end) // 2
        self._build(nums, 2 * node, start, mid)
        self._build(nums, 2 * node + 1, mid + 1, end)
        self.tree[node] = self.tree[2 * node] + self.tree[2 * node + 1]

    def update(self, idx: int, val: int) -> None:
        self._update(1, 0, self.n - 1, idx, val)

    def _update(self, node, start, end, idx, val):
        if start == end:
            self.tree[node] = val
            return
        mid = (start + end) // 2
        if idx <= mid:
            self._update(2 * node, start, mid, idx, val)
        else:
            self._update(2 * node + 1, mid + 1, end, idx, val)
        self.tree[node] = self.tree[2 * node] + self.tree[2 * node + 1]

    def query(self, l: int, r: int) -> int:
        return self._query(1, 0, self.n - 1, l, r)

    def _query(self, node, start, end, l, r):
        if r < start or end < l:
            return 0  # identity for sum
        if l <= start and end <= r:
            return self.tree[node]
        mid = (start + end) // 2
        return (self._query(2 * node, start, mid, l, r) +
                self._query(2 * node + 1, mid + 1, end, l, r))
```

| Operation | Time |
|-----------|------|
| Build | O(n) |
| Point update | O(log n) |
| Range query | O(log n) |
| Space | O(n) |

---

### Q8. What is lazy propagation in a segment tree?

**Answer:**

Lazy propagation defers range updates, recording them as "pending" at internal nodes and only pushing them down when needed. This enables O(log n) range updates.

```python
class LazySegmentTree:
    def __init__(self, nums: list[int]):
        self.n = len(nums)
        self.tree = [0] * (4 * self.n)
        self.lazy = [0] * (4 * self.n)
        if self.n > 0:
            self._build(nums, 1, 0, self.n - 1)

    def _build(self, nums, node, start, end):
        if start == end:
            self.tree[node] = nums[start]
            return
        mid = (start + end) // 2
        self._build(nums, 2 * node, start, mid)
        self._build(nums, 2 * node + 1, mid + 1, end)
        self.tree[node] = self.tree[2 * node] + self.tree[2 * node + 1]

    def _push_down(self, node, start, end):
        if self.lazy[node] != 0:
            mid = (start + end) // 2
            left, right = 2 * node, 2 * node + 1
            self.tree[left] += self.lazy[node] * (mid - start + 1)
            self.tree[right] += self.lazy[node] * (end - mid)
            self.lazy[left] += self.lazy[node]
            self.lazy[right] += self.lazy[node]
            self.lazy[node] = 0

    def range_update(self, l: int, r: int, val: int) -> None:
        self._range_update(1, 0, self.n - 1, l, r, val)

    def _range_update(self, node, start, end, l, r, val):
        if r < start or end < l:
            return
        if l <= start and end <= r:
            self.tree[node] += val * (end - start + 1)
            self.lazy[node] += val
            return
        self._push_down(node, start, end)
        mid = (start + end) // 2
        self._range_update(2 * node, start, mid, l, r, val)
        self._range_update(2 * node + 1, mid + 1, end, l, r, val)
        self.tree[node] = self.tree[2 * node] + self.tree[2 * node + 1]

    def query(self, l: int, r: int) -> int:
        return self._query(1, 0, self.n - 1, l, r)

    def _query(self, node, start, end, l, r):
        if r < start or end < l:
            return 0
        if l <= start and end <= r:
            return self.tree[node]
        self._push_down(node, start, end)
        mid = (start + end) // 2
        return (self._query(2 * node, start, mid, l, r) +
                self._query(2 * node + 1, mid + 1, end, l, r))
```

Without lazy propagation, a range update is O(n). With lazy propagation, it is O(log n).

---

### Q9. What is a Fenwick tree (Binary Indexed Tree) and how does it compare to a segment tree?

**Answer:**

A Fenwick tree (BIT) is an implicit tree stored in an array that supports prefix sum queries and point updates in O(log n) with very low constants and minimal memory (just an array of n elements).

```python
class FenwickTree:
    def __init__(self, n: int):
        self.n = n
        self.tree = [0] * (n + 1)  # 1-indexed

    def update(self, i: int, delta: int) -> None:
        """Add delta to element at index i (1-indexed)."""
        while i <= self.n:
            self.tree[i] += delta
            i += i & (-i)  # add least significant bit

    def prefix_sum(self, i: int) -> int:
        """Sum of elements from index 1 to i."""
        total = 0
        while i > 0:
            total += self.tree[i]
            i -= i & (-i)  # remove least significant bit
        return total

    def range_sum(self, l: int, r: int) -> int:
        """Sum of elements from index l to r (1-indexed)."""
        return self.prefix_sum(r) - self.prefix_sum(l - 1)

    @classmethod
    def from_array(cls, nums: list[int]) -> 'FenwickTree':
        n = len(nums)
        bit = cls(n)
        for i, num in enumerate(nums):
            bit.update(i + 1, num)
        return bit
```

**How `i & (-i)` works:** This isolates the lowest set bit. For i = 12 (1100 in binary), `i & (-i)` = 4 (0100). This determines the range covered by each tree node.

| Property | Fenwick Tree | Segment Tree |
|----------|-------------|-------------|
| Space | O(n) | O(4n) |
| Point update | O(log n) | O(log n) |
| Prefix query | O(log n) | O(log n) |
| Range update | Requires modification | With lazy propagation |
| Range min/max | Not directly | Supported |
| Implementation | Very simple | More complex |
| Constant factor | Small | Larger |

---

### Q10. How do you use a Fenwick tree to count inversions in an array?

**Answer:**

An inversion is a pair (i, j) where i < j but a[i] > a[j]. Process elements from right to left, querying the BIT for the count of elements smaller than the current element already seen.

```python
def count_inversions(nums: list[int]) -> int:
    # Coordinate compression
    sorted_unique = sorted(set(nums))
    rank = {v: i + 1 for i, v in enumerate(sorted_unique)}
    n = len(sorted_unique)

    bit = FenwickTree(n)
    inversions = 0

    for num in reversed(nums):
        r = rank[num]
        inversions += bit.prefix_sum(r - 1)  # count of smaller elements to the right
        bit.update(r, 1)

    return inversions
```

Time: O(n log n). Space: O(n). This is more cache-friendly than the merge sort approach and easier to implement.

---

### Q11. How do you build a segment tree for range minimum queries?

**Answer:**

Replace the sum operation with min.

```python
class RMQSegmentTree:
    def __init__(self, nums: list[int]):
        self.n = len(nums)
        self.tree = [float('inf')] * (4 * self.n)
        if self.n > 0:
            self._build(nums, 1, 0, self.n - 1)

    def _build(self, nums, node, start, end):
        if start == end:
            self.tree[node] = nums[start]
            return
        mid = (start + end) // 2
        self._build(nums, 2 * node, start, mid)
        self._build(nums, 2 * node + 1, mid + 1, end)
        self.tree[node] = min(self.tree[2 * node], self.tree[2 * node + 1])

    def query_min(self, l: int, r: int) -> int:
        return self._query(1, 0, self.n - 1, l, r)

    def _query(self, node, start, end, l, r):
        if r < start or end < l:
            return float('inf')
        if l <= start and end <= r:
            return self.tree[node]
        mid = (start + end) // 2
        return min(self._query(2 * node, start, mid, l, r),
                   self._query(2 * node + 1, mid + 1, end, l, r))

    def update(self, idx: int, val: int) -> None:
        self._update(1, 0, self.n - 1, idx, val)

    def _update(self, node, start, end, idx, val):
        if start == end:
            self.tree[node] = val
            return
        mid = (start + end) // 2
        if idx <= mid:
            self._update(2 * node, start, mid, idx, val)
        else:
            self._update(2 * node + 1, mid + 1, end, idx, val)
        self.tree[node] = min(self.tree[2 * node], self.tree[2 * node + 1])
```

**Sparse table alternative:** For static arrays (no updates), a sparse table answers range minimum queries in O(1) after O(n log n) preprocessing.

---

### Q12. What is a sparse table and when is it preferred over a segment tree?

**Answer:**

A sparse table is a data structure for static range minimum/maximum queries. It preprocesses the array in O(n log n) time and answers queries in O(1) using the overlap property of min/max.

```python
import math

class SparseTable:
    def __init__(self, nums: list[int]):
        self.n = len(nums)
        self.LOG = max(1, int(math.log2(self.n)) + 1)
        self.table = [[0] * self.n for _ in range(self.LOG)]
        self.table[0] = nums[:]

        for j in range(1, self.LOG):
            for i in range(self.n - (1 << j) + 1):
                self.table[j][i] = min(
                    self.table[j - 1][i],
                    self.table[j - 1][i + (1 << (j - 1))]
                )

    def query(self, l: int, r: int) -> int:
        """O(1) range minimum query."""
        length = r - l + 1
        k = int(math.log2(length))
        return min(self.table[k][l], self.table[k][r - (1 << k) + 1])
```

**Key insight:** For idempotent operations (min, max, gcd, bitwise OR/AND), overlapping ranges give the correct answer: min(range1) and min(range2) where range1 and range2 together cover [l, r] gives min[l, r].

**Use sparse table when:** The array is static and you need many range min/max queries. Use segment tree when you need updates.

---

### Q13. How do you implement a 2D Fenwick tree?

**Answer:**

A 2D Fenwick tree supports point updates and rectangle sum queries on a matrix.

```python
class FenwickTree2D:
    def __init__(self, rows: int, cols: int):
        self.rows = rows
        self.cols = cols
        self.tree = [[0] * (cols + 1) for _ in range(rows + 1)]

    def update(self, r: int, c: int, delta: int) -> None:
        i = r
        while i <= self.rows:
            j = c
            while j <= self.cols:
                self.tree[i][j] += delta
                j += j & (-j)
            i += i & (-i)

    def prefix_sum(self, r: int, c: int) -> int:
        total = 0
        i = r
        while i > 0:
            j = c
            while j > 0:
                total += self.tree[i][j]
                j -= j & (-j)
            i -= i & (-i)
        return total

    def range_sum(self, r1: int, c1: int, r2: int, c2: int) -> int:
        """Sum of rectangle (r1,c1) to (r2,c2), 1-indexed."""
        return (self.prefix_sum(r2, c2)
                - self.prefix_sum(r1 - 1, c2)
                - self.prefix_sum(r2, c1 - 1)
                + self.prefix_sum(r1 - 1, c1 - 1))
```

Update: O(log(m) * log(n)). Query: O(log(m) * log(n)). Space: O(m * n).

---

### Q14. How do you solve the range update, point query problem?

**Answer:**

Use a Fenwick tree with a difference array. Range update [l, r] with value v: add v at position l and subtract v at position r + 1. Point query at position i: prefix sum up to i.

```python
class RangeUpdatePointQuery:
    def __init__(self, n: int):
        self.bit = FenwickTree(n)
        self.n = n

    def range_update(self, l: int, r: int, val: int) -> None:
        self.bit.update(l, val)
        if r + 1 <= self.n:
            self.bit.update(r + 1, -val)

    def point_query(self, i: int) -> int:
        return self.bit.prefix_sum(i)
```

For range update + range query, use two Fenwick trees.

---

### Q15. How do you merge two Union-Find structures?

**Answer:**

Standard Union-Find does not support splitting (un-union). However, merging two independent Union-Find structures can be done by performing union operations.

```python
def merge_uf(uf1: UnionFind, uf2: UnionFind, n: int) -> UnionFind:
    """Merge connectivity from uf2 into uf1."""
    for i in range(n):
        root2 = uf2.find(i)
        if root2 != i:
            uf1.union(i, root2)
    return uf1
```

**Rollback Union-Find (for offline algorithms):** Use union by rank without path compression, and maintain a stack of union operations for rollback.

```python
class RollbackUnionFind:
    def __init__(self, n: int):
        self.parent = list(range(n))
        self.rank = [0] * n
        self.history = []

    def find(self, x: int) -> int:
        while self.parent[x] != x:
            x = self.parent[x]
        return x

    def union(self, x: int, y: int) -> bool:
        px, py = self.find(x), self.find(y)
        if px == py:
            return False
        if self.rank[px] < self.rank[py]:
            px, py = py, px
        self.history.append((py, self.parent[py], px, self.rank[px]))
        self.parent[py] = px
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1
        return True

    def rollback(self):
        if not self.history:
            return
        py, old_parent, px, old_rank = self.history.pop()
        self.parent[py] = old_parent
        self.rank[px] = old_rank
```

---

### Q16. How do you find the number of distinct values in a range using an offline approach?

**Answer:**

Sort queries by right endpoint and use a Fenwick tree to track the last occurrence of each value.

```python
def count_distinct_in_ranges(nums: list[int],
                              queries: list[tuple[int, int]]) -> list[int]:
    n = len(nums)
    indexed_queries = sorted(enumerate(queries), key=lambda x: x[1][1])
    answers = [0] * len(queries)
    bit = FenwickTree(n)
    last_seen = {}

    qi = 0
    for i in range(1, n + 1):
        val = nums[i - 1]
        if val in last_seen:
            bit.update(last_seen[val], -1)
        last_seen[val] = i
        bit.update(i, 1)

        while qi < len(indexed_queries):
            orig_idx, (l, r) = indexed_queries[qi]
            if r != i:
                break
            answers[orig_idx] = bit.range_sum(l, r)
            qi += 1

    return answers
```

Time: O((n + q) log n) where q is the number of queries.

---

### Q17. How do you implement a persistent segment tree?

**Answer:**

A persistent segment tree creates a new version of the tree for each update, sharing unchanged subtrees with previous versions. This allows querying any historical version.

```python
class PersistentNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right

class PersistentSegTree:
    def __init__(self, nums: list[int]):
        self.n = len(nums)
        self.roots = []
        self.roots.append(self._build(nums, 0, self.n - 1))

    def _build(self, nums, start, end):
        if start == end:
            return PersistentNode(nums[start])
        mid = (start + end) // 2
        left = self._build(nums, start, mid)
        right = self._build(nums, mid + 1, end)
        return PersistentNode(left.val + right.val, left, right)

    def update(self, version: int, idx: int, val: int) -> int:
        """Create new version with updated value. Returns new version index."""
        new_root = self._update(self.roots[version], 0, self.n - 1, idx, val)
        self.roots.append(new_root)
        return len(self.roots) - 1

    def _update(self, node, start, end, idx, val):
        if start == end:
            return PersistentNode(val)
        mid = (start + end) // 2
        if idx <= mid:
            new_left = self._update(node.left, start, mid, idx, val)
            return PersistentNode(new_left.val + node.right.val, new_left, node.right)
        else:
            new_right = self._update(node.right, mid + 1, end, idx, val)
            return PersistentNode(node.left.val + new_right.val, node.left, new_right)

    def query(self, version: int, l: int, r: int) -> int:
        return self._query(self.roots[version], 0, self.n - 1, l, r)

    def _query(self, node, start, end, l, r):
        if r < start or end < l:
            return 0
        if l <= start and end <= r:
            return node.val
        mid = (start + end) // 2
        return (self._query(node.left, start, mid, l, r) +
                self._query(node.right, mid + 1, end, l, r))
```

Each update creates O(log n) new nodes and shares the rest. Space per update: O(log n). This enables time-travel queries.

---

### Q18. How do you solve the "accounts merge" problem using Union-Find?

**Answer:**

Each account has a name and a list of emails. Merge accounts that share any email.

```python
from collections import defaultdict

def accounts_merge(accounts: list[list[str]]) -> list[list[str]]:
    uf = UnionFind(len(accounts))
    email_to_account = {}

    # Map each email to an account index; union accounts sharing emails
    for i, account in enumerate(accounts):
        for email in account[1:]:
            if email in email_to_account:
                uf.union(i, email_to_account[email])
            email_to_account[email] = i

    # Group emails by root account
    groups = defaultdict(set)
    for email, acct in email_to_account.items():
        root = uf.find(acct)
        groups[root].add(email)

    # Build result
    result = []
    for root, emails in groups.items():
        name = accounts[root][0]
        result.append([name] + sorted(emails))

    return result
```

Time: O(n * alpha(n) + n * k * log(k)) where n is total emails and k is max emails per merged account.

---

### Q19. How do you implement a segment tree with interval modification and query?

**Answer:**

A merge-sort tree (segment tree with sorted arrays at each node) supports order-statistic queries on arbitrary ranges.

For simpler interval problems, use a segment tree storing intervals with lazy propagation:

```python
class IntervalSegTree:
    """Segment tree for 'set range to value' and 'query range sum'."""
    def __init__(self, n: int):
        self.n = n
        self.tree = [0] * (4 * n)
        self.lazy = [None] * (4 * n)  # None means no pending update

    def _push_down(self, node, start, end):
        if self.lazy[node] is not None:
            mid = (start + end) // 2
            left, right = 2 * node, 2 * node + 1
            val = self.lazy[node]
            self.tree[left] = val * (mid - start + 1)
            self.tree[right] = val * (end - mid)
            self.lazy[left] = val
            self.lazy[right] = val
            self.lazy[node] = None

    def range_set(self, l: int, r: int, val: int) -> None:
        self._range_set(1, 0, self.n - 1, l, r, val)

    def _range_set(self, node, start, end, l, r, val):
        if r < start or end < l:
            return
        if l <= start and end <= r:
            self.tree[node] = val * (end - start + 1)
            self.lazy[node] = val
            return
        self._push_down(node, start, end)
        mid = (start + end) // 2
        self._range_set(2 * node, start, mid, l, r, val)
        self._range_set(2 * node + 1, mid + 1, end, l, r, val)
        self.tree[node] = self.tree[2 * node] + self.tree[2 * node + 1]

    def query(self, l: int, r: int) -> int:
        return self._query(1, 0, self.n - 1, l, r)

    def _query(self, node, start, end, l, r):
        if r < start or end < l:
            return 0
        if l <= start and end <= r:
            return self.tree[node]
        self._push_down(node, start, end)
        mid = (start + end) // 2
        return (self._query(2 * node, start, mid, l, r) +
                self._query(2 * node + 1, mid + 1, end, l, r))
```

---

### Q20. When should you choose Union-Find vs BFS/DFS vs segment tree?

**Answer:**

| Problem type | Best choice | Why |
|-------------|------------|-----|
| Static connectivity | BFS/DFS | Simple, O(V + E) |
| Dynamic connectivity (add edges) | Union-Find | O(alpha(n)) per operation |
| Dynamic connectivity (add + remove) | Link-Cut Tree | O(log n) per operation |
| Range sum/min/max with updates | Segment Tree | O(log n) query and update |
| Prefix sums with point updates | Fenwick Tree | Simpler, lower constants |
| Static range min/max | Sparse Table | O(1) query after O(n log n) build |
| Cycle detection (undirected) | Union-Find or DFS | Both O(V + E) |
| Cycle detection (directed) | DFS (3-colour) | Union-Find does not work for directed |
| MST (Kruskal's) | Union-Find | Cycle check during edge processing |
| Topological sort | DFS or BFS (Kahn's) | Union-Find not applicable |
| Connected components (static) | DFS/BFS | Simpler |
| Connected components (dynamic) | Union-Find | Handles incremental edges |

**Rule of thumb:** Use the simplest data structure that meets the time complexity requirements. Fenwick tree over segment tree when possible. BFS/DFS over Union-Find for static problems. Segment tree when you need range queries with updates.
