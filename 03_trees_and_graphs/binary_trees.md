# Binary Trees

## Overview

Binary trees are hierarchical data structures where each node has at most two children. This section covers binary tree fundamentals, binary search trees (BSTs), self-balancing trees (AVL and red-black), tree traversals, and common interview problems.

---

### Q1. What is a binary tree and what are the key terminology and properties?

**Answer:**

A binary tree is a tree data structure where each node has at most two children, called the left child and the right child.

**Key terminology:**
- **Root:** The topmost node with no parent.
- **Leaf:** A node with no children.
- **Internal node:** A node with at least one child.
- **Depth of a node:** Number of edges from the root to that node. Root has depth 0.
- **Height of a node:** Number of edges on the longest path from that node to a leaf.
- **Height of the tree:** Height of the root node.
- **Level:** Set of all nodes at the same depth.

**Properties:**
- A binary tree with height h has at most 2^(h+1) - 1 nodes.
- A binary tree with n nodes has height at least floor(log2(n)).
- A **complete** binary tree has all levels fully filled except possibly the last, which is filled from left to right.
- A **full** binary tree has every node with either 0 or 2 children.
- A **perfect** binary tree has all internal nodes with exactly 2 children and all leaves at the same level.

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right
```

---

### Q2. What are the four standard tree traversal orders and how do you implement them?

**Answer:**

**1. Inorder (Left, Root, Right):** Visits BST nodes in sorted order.

**2. Preorder (Root, Left, Right):** Useful for serialisation and creating a copy.

**3. Postorder (Left, Right, Root):** Useful for deletion and evaluating expressions.

**4. Level-order (BFS):** Visits nodes level by level from left to right.

```python
from collections import deque

# Recursive implementations
def inorder(root: TreeNode) -> list[int]:
    if not root:
        return []
    return inorder(root.left) + [root.val] + inorder(root.right)

def preorder(root: TreeNode) -> list[int]:
    if not root:
        return []
    return [root.val] + preorder(root.left) + preorder(root.right)

def postorder(root: TreeNode) -> list[int]:
    if not root:
        return []
    return postorder(root.left) + postorder(root.right) + [root.val]

# Iterative inorder using a stack
def inorder_iterative(root: TreeNode) -> list[int]:
    result = []
    stack = []
    curr = root
    while curr or stack:
        while curr:
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()
        result.append(curr.val)
        curr = curr.right
    return result

# Level-order using a queue
def level_order(root: TreeNode) -> list[list[int]]:
    if not root:
        return []
    result = []
    queue = deque([root])
    while queue:
        level = []
        for _ in range(len(queue)):
            node = queue.popleft()
            level.append(node.val)
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
        result.append(level)
    return result
```

All traversals are O(n) time and O(h) space for recursive/stack-based (O(n) worst case for skewed trees, O(log n) for balanced). Level-order uses O(w) space where w is the maximum width.

---

### Q3. What is a Binary Search Tree (BST) and what are its properties?

**Answer:**

A BST is a binary tree where for every node: all values in the left subtree are less than the node's value, and all values in the right subtree are greater. This property enables efficient searching, insertion, and deletion.

| Operation | Average | Worst (skewed) |
|-----------|---------|----------------|
| Search | O(log n) | O(n) |
| Insert | O(log n) | O(n) |
| Delete | O(log n) | O(n) |
| Min/Max | O(log n) | O(n) |

```python
class BST:
    def __init__(self):
        self.root = None

    def insert(self, val: int) -> None:
        self.root = self._insert(self.root, val)

    def _insert(self, node: TreeNode, val: int) -> TreeNode:
        if not node:
            return TreeNode(val)
        if val < node.val:
            node.left = self._insert(node.left, val)
        elif val > node.val:
            node.right = self._insert(node.right, val)
        return node

    def search(self, val: int) -> bool:
        node = self.root
        while node:
            if val == node.val:
                return True
            elif val < node.val:
                node = node.left
            else:
                node = node.right
        return False

    def delete(self, val: int) -> None:
        self.root = self._delete(self.root, val)

    def _delete(self, node: TreeNode, val: int) -> TreeNode:
        if not node:
            return None
        if val < node.val:
            node.left = self._delete(node.left, val)
        elif val > node.val:
            node.right = self._delete(node.right, val)
        else:
            # Node to delete found
            if not node.left:
                return node.right
            if not node.right:
                return node.left
            # Two children: replace with inorder successor
            successor = node.right
            while successor.left:
                successor = successor.left
            node.val = successor.val
            node.right = self._delete(node.right, successor.val)
        return node
```

---

### Q4. How do AVL trees maintain balance and what are the rotation operations?

**Answer:**

An AVL tree is a self-balancing BST where the heights of the left and right subtrees of every node differ by at most 1. This guarantees O(log n) height and therefore O(log n) operations.

**Balance factor:** `balance(node) = height(left) - height(right)`. A node is balanced if its balance factor is in {-1, 0, 1}.

**Four rotation cases:**

1. **Left-Left (LL) — Right rotation:** Left child is heavy, left grandchild causes the imbalance.
2. **Right-Right (RR) — Left rotation:** Right child is heavy, right grandchild causes the imbalance.
3. **Left-Right (LR) — Left rotation on left child, then right rotation:** Left child is heavy, right grandchild causes the imbalance.
4. **Right-Left (RL) — Right rotation on right child, then left rotation:** Right child is heavy, left grandchild causes the imbalance.

```python
class AVLNode:
    def __init__(self, val=0):
        self.val = val
        self.left = None
        self.right = None
        self.height = 1

def height(node: AVLNode) -> int:
    return node.height if node else 0

def balance_factor(node: AVLNode) -> int:
    return height(node.left) - height(node.right) if node else 0

def right_rotate(y: AVLNode) -> AVLNode:
    x = y.left
    t2 = x.right
    x.right = y
    y.left = t2
    y.height = 1 + max(height(y.left), height(y.right))
    x.height = 1 + max(height(x.left), height(x.right))
    return x

def left_rotate(x: AVLNode) -> AVLNode:
    y = x.right
    t2 = y.left
    y.left = x
    x.right = t2
    x.height = 1 + max(height(x.left), height(x.right))
    y.height = 1 + max(height(y.left), height(y.right))
    return y

def avl_insert(node: AVLNode, val: int) -> AVLNode:
    if not node:
        return AVLNode(val)
    if val < node.val:
        node.left = avl_insert(node.left, val)
    elif val > node.val:
        node.right = avl_insert(node.right, val)
    else:
        return node

    node.height = 1 + max(height(node.left), height(node.right))
    bf = balance_factor(node)

    # Left-Left
    if bf > 1 and val < node.left.val:
        return right_rotate(node)
    # Right-Right
    if bf < -1 and val > node.right.val:
        return left_rotate(node)
    # Left-Right
    if bf > 1 and val > node.left.val:
        node.left = left_rotate(node.left)
        return right_rotate(node)
    # Right-Left
    if bf < -1 and val < node.right.val:
        node.right = right_rotate(node.right)
        return left_rotate(node)

    return node
```

---

### Q5. How do red-black trees differ from AVL trees?

**Answer:**

Red-black trees are self-balancing BSTs that use node colouring (red or black) with specific rules to maintain approximate balance.

**Red-black tree rules:**
1. Every node is either red or black.
2. The root is black.
3. Every leaf (NIL) is black.
4. If a node is red, both its children are black (no two consecutive reds).
5. For each node, all paths from that node to its descendant leaves have the same number of black nodes (black-height).

**Comparison with AVL trees:**

| Property | AVL | Red-Black |
|----------|-----|-----------|
| Balance strictness | Height difference <= 1 | Loose (height <= 2 * log(n+1)) |
| Search | Slightly faster (shorter height) | Slightly slower |
| Insertion | More rotations (up to O(log n)) | At most 2 rotations |
| Deletion | More rotations (up to O(log n)) | At most 3 rotations |
| Use cases | Read-heavy workloads | Write-heavy workloads |
| Examples | Databases | Java TreeMap, C++ std::map, Linux CFS |

Red-black trees are preferred in standard libraries because they require fewer rotations on insertion and deletion, making them better for workloads with frequent modifications.

---

### Q6. How do you find the height of a binary tree?

**Answer:**

```python
def tree_height(root: TreeNode) -> int:
    if not root:
        return -1  # or 0, depending on convention
    return 1 + max(tree_height(root.left), tree_height(root.right))
```

Time: O(n). Space: O(h) for the recursion stack.

**Iterative using level-order:**

```python
from collections import deque

def tree_height_iterative(root: TreeNode) -> int:
    if not root:
        return -1
    queue = deque([root])
    height = -1
    while queue:
        height += 1
        for _ in range(len(queue)):
            node = queue.popleft()
            if node.left:
                queue.append(node.left)
            if node.right:
                queue.append(node.right)
    return height
```

---

### Q7. How do you check if a binary tree is balanced?

**Answer:**

A tree is balanced if the height difference between left and right subtrees is at most 1 for every node. A naive approach checks height at each node (O(n^2)). The optimal approach combines height computation with balance checking in a single pass.

```python
def is_balanced(root: TreeNode) -> bool:
    def check(node: TreeNode) -> int:
        """Returns height if balanced, -1 if unbalanced."""
        if not node:
            return 0
        left = check(node.left)
        if left == -1:
            return -1
        right = check(node.right)
        if right == -1:
            return -1
        if abs(left - right) > 1:
            return -1
        return 1 + max(left, right)

    return check(root) != -1
```

Time: O(n). Space: O(h). The early termination (-1 propagation) ensures we stop as soon as an imbalance is detected.

---

### Q8. How do you validate a Binary Search Tree?

**Answer:**

Check that every node's value falls within a valid range defined by its ancestors.

```python
def is_valid_bst(root: TreeNode) -> bool:
    def validate(node: TreeNode, min_val: float, max_val: float) -> bool:
        if not node:
            return True
        if node.val <= min_val or node.val >= max_val:
            return False
        return (validate(node.left, min_val, node.val) and
                validate(node.right, node.val, max_val))

    return validate(root, float('-inf'), float('inf'))
```

**Alternative — inorder traversal must produce sorted sequence:**

```python
def is_valid_bst_inorder(root: TreeNode) -> bool:
    prev = float('-inf')
    stack = []
    curr = root
    while curr or stack:
        while curr:
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()
        if curr.val <= prev:
            return False
        prev = curr.val
        curr = curr.right
    return True
```

---

### Q9. How do you find the Lowest Common Ancestor (LCA) of two nodes?

**Answer:**

**For a general binary tree:**

```python
def lowest_common_ancestor(root: TreeNode, p: TreeNode, q: TreeNode) -> TreeNode:
    if not root or root == p or root == q:
        return root
    left = lowest_common_ancestor(root.left, p, q)
    right = lowest_common_ancestor(root.right, p, q)
    if left and right:
        return root  # p and q are in different subtrees
    return left if left else right
```

**For a BST (exploit ordering):**

```python
def lca_bst(root: TreeNode, p: TreeNode, q: TreeNode) -> TreeNode:
    while root:
        if p.val < root.val and q.val < root.val:
            root = root.left
        elif p.val > root.val and q.val > root.val:
            root = root.right
        else:
            return root
```

The BST version is O(h) time and O(1) space. The general version is O(n) time and O(h) space.

---

### Q10. How do you serialize and deserialize a binary tree?

**Answer:**

Convert a tree to a string and reconstruct it. Use preorder traversal with null markers.

```python
class Codec:
    def serialize(self, root: TreeNode) -> str:
        vals = []
        def dfs(node):
            if not node:
                vals.append('#')
                return
            vals.append(str(node.val))
            dfs(node.left)
            dfs(node.right)
        dfs(root)
        return ','.join(vals)

    def deserialize(self, data: str) -> TreeNode:
        vals = iter(data.split(','))

        def dfs() -> TreeNode:
            val = next(vals)
            if val == '#':
                return None
            node = TreeNode(int(val))
            node.left = dfs()
            node.right = dfs()
            return node

        return dfs()
```

---

### Q11. How do you find the diameter of a binary tree?

**Answer:**

The diameter is the longest path between any two nodes (measured in edges). The path may or may not pass through the root.

```python
def diameter_of_binary_tree(root: TreeNode) -> int:
    diameter = 0

    def depth(node: TreeNode) -> int:
        nonlocal diameter
        if not node:
            return 0
        left = depth(node.left)
        right = depth(node.right)
        diameter = max(diameter, left + right)
        return 1 + max(left, right)

    depth(root)
    return diameter
```

Time: O(n). Space: O(h). At each node, the potential diameter through that node is `left_depth + right_depth`.

---

### Q12. How do you construct a binary tree from inorder and preorder traversals?

**Answer:**

Preorder gives us the root (first element). Inorder tells us which elements are in the left vs right subtree (everything left of the root in inorder is in the left subtree).

```python
def build_tree(preorder: list[int], inorder: list[int]) -> TreeNode:
    if not preorder or not inorder:
        return None

    inorder_map = {val: idx for idx, val in enumerate(inorder)}
    pre_idx = [0]

    def build(in_left: int, in_right: int) -> TreeNode:
        if in_left > in_right:
            return None
        root_val = preorder[pre_idx[0]]
        pre_idx[0] += 1
        root = TreeNode(root_val)
        in_idx = inorder_map[root_val]
        root.left = build(in_left, in_idx - 1)
        root.right = build(in_idx + 1, in_right)
        return root

    return build(0, len(inorder) - 1)
```

Time: O(n). Space: O(n) for the hash map.

---

### Q13. How do you find the maximum path sum in a binary tree?

**Answer:**

A path can start and end at any node. At each node, we have two choices: extend the path through the parent (return the max single branch) or form a complete path through this node (update the global max).

```python
def max_path_sum(root: TreeNode) -> int:
    max_sum = float('-inf')

    def dfs(node: TreeNode) -> int:
        nonlocal max_sum
        if not node:
            return 0
        left = max(dfs(node.left), 0)   # ignore negative contributions
        right = max(dfs(node.right), 0)
        # Path through this node
        max_sum = max(max_sum, node.val + left + right)
        # Return max branch for parent
        return node.val + max(left, right)

    dfs(root)
    return max_sum
```

Time: O(n). Space: O(h).

---

### Q14. How do you find all root-to-leaf paths that sum to a target?

**Answer:**

Use DFS with backtracking.

```python
def path_sum(root: TreeNode, target: int) -> list[list[int]]:
    result = []

    def dfs(node: TreeNode, remaining: int, path: list[int]):
        if not node:
            return
        path.append(node.val)
        if not node.left and not node.right and remaining == node.val:
            result.append(path[:])  # copy the path
        else:
            dfs(node.left, remaining - node.val, path)
            dfs(node.right, remaining - node.val, path)
        path.pop()  # backtrack

    dfs(root, target, [])
    return result
```

---

### Q15. How do you flatten a binary tree to a linked list in-place?

**Answer:**

Flatten using preorder. The right pointer acts as `next` and left is always None.

```python
def flatten(root: TreeNode) -> None:
    curr = root
    while curr:
        if curr.left:
            # Find the rightmost node of the left subtree
            predecessor = curr.left
            while predecessor.right:
                predecessor = predecessor.right
            # Rewire: predecessor's right points to curr's right subtree
            predecessor.right = curr.right
            # Move left subtree to right
            curr.right = curr.left
            curr.left = None
        curr = curr.right
```

Time: O(n). Space: O(1). This is the Morris traversal approach adapted for flattening. Each node is visited at most twice.

---

### Q16. What is a segment tree and how does it relate to binary trees?

**Answer:**

A segment tree is a complete binary tree used for range queries and point updates in O(log n) time. Each leaf represents an array element, and each internal node stores an aggregate (sum, min, max) of its children's values.

```python
class SegmentTree:
    def __init__(self, nums: list[int]):
        self.n = len(nums)
        self.tree = [0] * (4 * self.n)
        self._build(nums, 1, 0, self.n - 1)

    def _build(self, nums, node, start, end):
        if start == end:
            self.tree[node] = nums[start]
            return
        mid = (start + end) // 2
        self._build(nums, 2 * node, start, mid)
        self._build(nums, 2 * node + 1, mid + 1, end)
        self.tree[node] = self.tree[2 * node] + self.tree[2 * node + 1]

    def update(self, idx, val, node=1, start=0, end=None):
        if end is None:
            end = self.n - 1
        if start == end:
            self.tree[node] = val
            return
        mid = (start + end) // 2
        if idx <= mid:
            self.update(idx, val, 2 * node, start, mid)
        else:
            self.update(idx, val, 2 * node + 1, mid + 1, end)
        self.tree[node] = self.tree[2 * node] + self.tree[2 * node + 1]

    def query(self, l, r, node=1, start=0, end=None):
        if end is None:
            end = self.n - 1
        if r < start or end < l:
            return 0
        if l <= start and end <= r:
            return self.tree[node]
        mid = (start + end) // 2
        return (self.query(l, r, 2 * node, start, mid) +
                self.query(l, r, 2 * node + 1, mid + 1, end))
```

Build: O(n). Query and update: O(log n). Space: O(n).

---

### Q17. How do you find the k-th smallest element in a BST?

**Answer:**

Inorder traversal of a BST visits nodes in sorted order. Stop at the k-th node.

```python
def kth_smallest(root: TreeNode, k: int) -> int:
    stack = []
    curr = root
    count = 0
    while curr or stack:
        while curr:
            stack.append(curr)
            curr = curr.left
        curr = stack.pop()
        count += 1
        if count == k:
            return curr.val
        curr = curr.right
```

Time: O(h + k). For frequent k-th element queries, augment each node with a subtree size count for O(h) queries.

---

### Q18. How do you check if two binary trees are identical?

**Answer:**

Two trees are identical if they have the same structure and the same node values.

```python
def is_same_tree(p: TreeNode, q: TreeNode) -> bool:
    if not p and not q:
        return True
    if not p or not q:
        return False
    return (p.val == q.val and
            is_same_tree(p.left, q.left) and
            is_same_tree(p.right, q.right))
```

**Symmetric tree (mirror image of itself):**

```python
def is_symmetric(root: TreeNode) -> bool:
    def is_mirror(t1: TreeNode, t2: TreeNode) -> bool:
        if not t1 and not t2:
            return True
        if not t1 or not t2:
            return False
        return (t1.val == t2.val and
                is_mirror(t1.left, t2.right) and
                is_mirror(t1.right, t2.left))
    return is_mirror(root, root)
```

---

### Q19. What is Morris traversal and how does it achieve O(1) space?

**Answer:**

Morris traversal uses threaded binary trees to achieve inorder traversal in O(n) time and O(1) space (no stack, no recursion). It temporarily modifies the tree by creating threads (links from inorder predecessors to their successors).

```python
def morris_inorder(root: TreeNode) -> list[int]:
    result = []
    curr = root
    while curr:
        if not curr.left:
            result.append(curr.val)
            curr = curr.right
        else:
            # Find inorder predecessor
            predecessor = curr.left
            while predecessor.right and predecessor.right is not curr:
                predecessor = predecessor.right

            if not predecessor.right:
                # Create thread
                predecessor.right = curr
                curr = curr.left
            else:
                # Remove thread (second visit)
                predecessor.right = None
                result.append(curr.val)
                curr = curr.right
    return result
```

Each node is visited at most three times (once when creating the thread, once when following the thread back, and once more when removing the thread), so the time complexity remains O(n). The tree is restored to its original state after traversal.

---

### Q20. How do you convert a sorted array to a balanced BST?

**Answer:**

Choose the middle element as the root to ensure balanced subtrees. Recursively do the same for left and right halves.

```python
def sorted_array_to_bst(nums: list[int]) -> TreeNode:
    if not nums:
        return None

    def build(left: int, right: int) -> TreeNode:
        if left > right:
            return None
        mid = (left + right) // 2
        node = TreeNode(nums[mid])
        node.left = build(left, mid - 1)
        node.right = build(mid + 1, right)
        return node

    return build(0, len(nums) - 1)
```

Time: O(n). Space: O(log n) for recursion. This produces a height-balanced BST with minimum possible height floor(log2(n)).
