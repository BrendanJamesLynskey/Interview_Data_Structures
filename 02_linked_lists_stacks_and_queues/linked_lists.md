# Linked Lists

## Overview

Linked lists are linear data structures where each element (node) contains a value and a pointer to the next node. Unlike arrays, linked lists do not require contiguous memory and support efficient insertion and deletion at any position. This section covers singly, doubly, and circular linked lists, along with the fast/slow pointer technique and common interview problems.

---

### Q1. What are the differences between singly linked lists, doubly linked lists, and circular linked lists?

**Answer:**

**Singly linked list:** Each node has a value and a `next` pointer. Traversal is forward-only. Uses less memory per node but cannot traverse backwards.

**Doubly linked list:** Each node has `prev` and `next` pointers. Supports bidirectional traversal. Deletion of a known node is O(1) without needing a reference to the predecessor. Python's `collections.deque` and Java's `LinkedList` use doubly linked lists internally.

**Circular linked list:** The last node's `next` pointer points back to the head (singly circular) or the head's `prev` points to the tail (doubly circular). Useful for round-robin scheduling, circular buffers, and problems involving cyclic traversal.

```python
class SinglyNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

class DoublyNode:
    def __init__(self, val=0, prev=None, next=None):
        self.val = val
        self.prev = prev
        self.next = next
```

| Operation | Singly | Doubly |
|-----------|--------|--------|
| Access by index | O(n) | O(n) |
| Insert at head | O(1) | O(1) |
| Insert at tail (with tail ptr) | O(1) | O(1) |
| Delete given node | O(n)* | O(1) |
| Search | O(n) | O(n) |
| Memory per node | value + 1 ptr | value + 2 ptrs |

*O(n) because we need to find the predecessor in a singly linked list.

---

### Q2. How do you reverse a singly linked list iteratively and recursively?

**Answer:**

**Iterative — O(n) time, O(1) space:**

```python
def reverse_list(head: SinglyNode) -> SinglyNode:
    prev = None
    curr = head
    while curr:
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node
    return prev
```

**Recursive — O(n) time, O(n) space (call stack):**

```python
def reverse_list_recursive(head: SinglyNode) -> SinglyNode:
    if not head or not head.next:
        return head
    new_head = reverse_list_recursive(head.next)
    head.next.next = head
    head.next = None
    return new_head
```

The iterative approach is preferred in interviews because it uses constant space. The recursive approach demonstrates understanding of recursion but risks stack overflow for very long lists.

---

### Q3. How do you detect a cycle in a linked list?

**Answer:**

**Floyd's cycle detection (tortoise and hare) — O(n) time, O(1) space:**

Use two pointers: slow advances one step at a time, fast advances two steps. If there is a cycle, they will eventually meet inside the cycle.

```python
def has_cycle(head: SinglyNode) -> bool:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            return True
    return False
```

**Why it works:** If there is no cycle, fast reaches the end. If there is a cycle of length C, once both pointers are in the cycle, the fast pointer closes the gap by one node per step, so they must meet within C steps.

**Finding the cycle start:** After detection, move one pointer to the head and advance both at the same speed. They meet at the cycle start.

```python
def detect_cycle_start(head: SinglyNode) -> SinglyNode:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            # Find cycle start
            slow = head
            while slow is not fast:
                slow = slow.next
                fast = fast.next
            return slow
    return None
```

**Mathematical proof:** Let the distance from head to cycle start be `a`, the distance from cycle start to meeting point be `b`, and the cycle length be `C`. When they meet: slow has travelled `a + b`, fast has travelled `a + b + kC` for some integer k. Since fast moves twice as fast: `2(a + b) = a + b + kC`, so `a + b = kC`, meaning `a = kC - b`. Moving a pointer from head `a` steps and from meeting point `a = kC - b` steps both land at the cycle start.

---

### Q4. How do you find the middle node of a linked list in one pass?

**Answer:**

Use the fast/slow pointer technique. When fast reaches the end, slow is at the middle.

```python
def find_middle(head: SinglyNode) -> SinglyNode:
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    return slow
```

For even-length lists, this returns the second of the two middle nodes. To return the first middle node, check `fast.next and fast.next.next` instead.

This technique is a building block for merge sort on linked lists: split at the middle, recursively sort both halves, and merge.

---

### Q5. How do you merge two sorted linked lists?

**Answer:**

Use a dummy head node and compare elements from both lists.

```python
def merge_two_lists(l1: SinglyNode, l2: SinglyNode) -> SinglyNode:
    dummy = SinglyNode(0)
    curr = dummy
    while l1 and l2:
        if l1.val <= l2.val:
            curr.next = l1
            l1 = l1.next
        else:
            curr.next = l2
            l2 = l2.next
        curr = curr.next
    curr.next = l1 if l1 else l2
    return dummy.next
```

Time: O(m + n). Space: O(1) since we reuse existing nodes.

**Recursive variant:**

```python
def merge_recursive(l1: SinglyNode, l2: SinglyNode) -> SinglyNode:
    if not l1:
        return l2
    if not l2:
        return l1
    if l1.val <= l2.val:
        l1.next = merge_recursive(l1.next, l2)
        return l1
    else:
        l2.next = merge_recursive(l1, l2.next)
        return l2
```

---

### Q6. How do you remove the n-th node from the end of a linked list in one pass?

**Answer:**

Use two pointers separated by n nodes. When the front pointer reaches the end, the back pointer is just before the target node.

```python
def remove_nth_from_end(head: SinglyNode, n: int) -> SinglyNode:
    dummy = SinglyNode(0, head)
    front = back = dummy
    # Advance front by n + 1 steps
    for _ in range(n + 1):
        front = front.next
    # Move both until front reaches the end
    while front:
        front = front.next
        back = back.next
    # Remove the target node
    back.next = back.next.next
    return dummy.next
```

The dummy node handles the edge case where the head itself needs to be removed.

---

### Q7. How do you check if a linked list is a palindrome?

**Answer:**

Find the middle, reverse the second half, compare, then optionally restore.

```python
def is_palindrome(head: SinglyNode) -> bool:
    # Find middle
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next

    # Reverse second half
    prev = None
    while slow:
        next_node = slow.next
        slow.next = prev
        prev = slow
        slow = next_node

    # Compare
    left, right = head, prev
    while right:
        if left.val != right.val:
            return False
        left = left.next
        right = right.next
    return True
```

Time: O(n). Space: O(1). This combines three fundamental linked list operations: find middle, reverse, and compare.

---

### Q8. How do you add two numbers represented as linked lists?

**Answer:**

Each node contains a single digit. Numbers are stored in reverse order (least significant digit first).

```python
def add_two_numbers(l1: SinglyNode, l2: SinglyNode) -> SinglyNode:
    dummy = SinglyNode(0)
    curr = dummy
    carry = 0

    while l1 or l2 or carry:
        val = carry
        if l1:
            val += l1.val
            l1 = l1.next
        if l2:
            val += l2.val
            l2 = l2.next
        carry = val // 10
        curr.next = SinglyNode(val % 10)
        curr = curr.next

    return dummy.next
```

Time: O(max(m, n)). Space: O(max(m, n)) for the result.

**Forward-order variant:** If digits are stored in forward order (most significant first), either reverse both lists first, or use a stack/recursion to process from the end.

---

### Q9. How do you find the intersection point of two linked lists?

**Answer:**

**Two-pointer approach — O(m + n) time, O(1) space:**

Traverse both lists simultaneously. When one pointer reaches the end, redirect it to the head of the other list. If the lists intersect, both pointers will meet at the intersection node after at most m + n steps.

```python
def get_intersection(headA: SinglyNode, headB: SinglyNode) -> SinglyNode:
    if not headA or not headB:
        return None
    a, b = headA, headB
    while a is not b:
        a = a.next if a else headB
        b = b.next if b else headA
    return a
```

**Why it works:** Pointer A traverses list A then list B (length a + b). Pointer B traverses list B then list A (length b + a). If the lists share a common tail of length c, both pointers reach the intersection after `a + b - c` steps.

---

### Q10. How do you implement a linked list with O(1) access to the k-th element?

**Answer:**

You cannot achieve O(1) arbitrary access with a pure linked list. However, you can combine a linked list with other data structures:

**Skip list:** A probabilistic data structure that adds multiple layers of forward pointers. Expected O(log n) search, insert, and delete. Used by Redis for sorted sets.

```python
import random

class SkipNode:
    def __init__(self, val, level):
        self.val = val
        self.forward = [None] * (level + 1)

class SkipList:
    MAX_LEVEL = 16

    def __init__(self):
        self.header = SkipNode(-1, self.MAX_LEVEL)
        self.level = 0

    def random_level(self) -> int:
        lvl = 0
        while random.random() < 0.5 and lvl < self.MAX_LEVEL:
            lvl += 1
        return lvl

    def search(self, target: int) -> bool:
        curr = self.header
        for i in range(self.level, -1, -1):
            while curr.forward[i] and curr.forward[i].val < target:
                curr = curr.forward[i]
        curr = curr.forward[0]
        return curr is not None and curr.val == target
```

**Indexed linked list (order-statistic):** Augment each node with a subtree size count. This is more commonly done with balanced BSTs.

---

### Q11. How do you sort a linked list in O(n log n) time?

**Answer:**

Use merge sort, which is the preferred sorting algorithm for linked lists because it does not require random access (unlike quicksort's partition) and can be done in O(1) extra space.

```python
def sort_list(head: SinglyNode) -> SinglyNode:
    if not head or not head.next:
        return head

    # Split into two halves
    slow, fast = head, head.next
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
    mid = slow.next
    slow.next = None

    # Recursively sort both halves
    left = sort_list(head)
    right = sort_list(mid)

    # Merge
    dummy = SinglyNode(0)
    curr = dummy
    while left and right:
        if left.val <= right.val:
            curr.next = left
            left = left.next
        else:
            curr.next = right
            right = right.next
        curr = curr.next
    curr.next = left if left else right
    return dummy.next
```

Time: O(n log n). Space: O(log n) for recursion stack. Bottom-up merge sort can achieve O(1) space by iteratively merging sublists of increasing size.

---

### Q12. How do you flatten a multilevel doubly linked list?

**Answer:**

Some nodes have a `child` pointer to another doubly linked list. Flatten so all nodes are in a single-level doubly linked list using DFS order.

```python
class MultiNode:
    def __init__(self, val=0, prev=None, next=None, child=None):
        self.val = val
        self.prev = prev
        self.next = next
        self.child = child

def flatten(head: MultiNode) -> MultiNode:
    curr = head
    while curr:
        if curr.child:
            child_head = curr.child
            # Find the tail of the child list
            child_tail = child_head
            while child_tail.next:
                child_tail = child_tail.next
            # Connect child tail to curr.next
            child_tail.next = curr.next
            if curr.next:
                curr.next.prev = child_tail
            # Connect curr to child head
            curr.next = child_head
            child_head.prev = curr
            curr.child = None
        curr = curr.next
    return head
```

Time: O(n) where n is total number of nodes. Space: O(1).

---

### Q13. How do you implement an LRU cache using a linked list?

**Answer:**

An LRU (Least Recently Used) cache combines a hash map with a doubly linked list. The hash map provides O(1) lookup and the doubly linked list maintains access order, with the most recently used item at the head and the least recently used at the tail.

```python
class LRUNode:
    def __init__(self, key=0, val=0):
        self.key = key
        self.val = val
        self.prev = None
        self.next = None

class LRUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.cache = {}  # key -> LRUNode
        # Sentinel nodes
        self.head = LRUNode()
        self.tail = LRUNode()
        self.head.next = self.tail
        self.tail.prev = self.head

    def _remove(self, node: LRUNode) -> None:
        node.prev.next = node.next
        node.next.prev = node.prev

    def _add_to_front(self, node: LRUNode) -> None:
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node

    def get(self, key: int) -> int:
        if key not in self.cache:
            return -1
        node = self.cache[key]
        self._remove(node)
        self._add_to_front(node)
        return node.val

    def put(self, key: int, value: int) -> None:
        if key in self.cache:
            self._remove(self.cache[key])
        node = LRUNode(key, value)
        self.cache[key] = node
        self._add_to_front(node)
        if len(self.cache) > self.capacity:
            lru = self.tail.prev
            self._remove(lru)
            del self.cache[lru.key]
```

All operations are O(1). This is one of the most commonly asked linked list problems in interviews. The sentinel nodes eliminate edge cases for empty list operations.

---

### Q14. How do you rotate a linked list by k positions?

**Answer:**

Connect the tail to the head to form a circle, then break at the appropriate position.

```python
def rotate_right(head: SinglyNode, k: int) -> SinglyNode:
    if not head or not head.next or k == 0:
        return head

    # Find length and tail
    length = 1
    tail = head
    while tail.next:
        tail = tail.next
        length += 1

    k %= length
    if k == 0:
        return head

    # Connect tail to head (make circular)
    tail.next = head

    # Find new tail (length - k - 1 steps from current head)
    # which is the node before the new head
    steps = length - k
    new_tail = head
    for _ in range(steps - 1):
        new_tail = new_tail.next

    new_head = new_tail.next
    new_tail.next = None
    return new_head
```

Time: O(n). Space: O(1).

---

### Q15. How do you copy a linked list with random pointers?

**Answer:**

Each node has a `next` pointer and a `random` pointer that points to any node in the list. Create a deep copy.

**Approach: Interleave copies — O(n) time, O(1) extra space:**

```python
class RandomNode:
    def __init__(self, val=0, next=None, random=None):
        self.val = val
        self.next = next
        self.random = random

def copy_random_list(head: RandomNode) -> RandomNode:
    if not head:
        return None

    # Step 1: Create interleaved copies (A -> A' -> B -> B' -> ...)
    curr = head
    while curr:
        copy = RandomNode(curr.val, curr.next)
        curr.next = copy
        curr = copy.next

    # Step 2: Set random pointers for copies
    curr = head
    while curr:
        if curr.random:
            curr.next.random = curr.random.next
        curr = curr.next.next

    # Step 3: Separate the two lists
    dummy = RandomNode(0)
    copy_curr = dummy
    curr = head
    while curr:
        copy_curr.next = curr.next
        copy_curr = copy_curr.next
        curr.next = curr.next.next
        curr = curr.next

    return dummy.next
```

The interleaving trick avoids using a hash map by placing each copy directly after its original, allowing O(1) lookup of the copy of any node via `original.next`.

---

### Q16. What is an XOR linked list and how does it save memory?

**Answer:**

An XOR linked list stores `prev XOR next` in a single pointer field instead of separate `prev` and `next` pointers, halving the pointer overhead for a doubly linked list.

Given the address of the previous node and the XOR field, we can compute the next node: `next = prev XOR xor_field`. Similarly, `prev = next XOR xor_field`.

```
Node A: npx = 0 XOR addr(B) = addr(B)
Node B: npx = addr(A) XOR addr(C)
Node C: npx = addr(B) XOR addr(D)
Node D: npx = addr(C) XOR 0 = addr(C)
```

**Limitations:**
- Cannot be implemented in garbage-collected languages (Python, Java) because the GC cannot see pointers hidden in XOR values.
- Debugging is extremely difficult.
- Not cache-friendly compared to arrays.
- Rarely used in practice but demonstrates bit manipulation knowledge in interviews.

---

### Q17. How do you reverse nodes in groups of k?

**Answer:**

Reverse every k consecutive nodes. If the remaining nodes are fewer than k, leave them as-is.

```python
def reverse_k_group(head: SinglyNode, k: int) -> SinglyNode:
    # Check if there are at least k nodes
    count = 0
    node = head
    while node and count < k:
        node = node.next
        count += 1
    if count < k:
        return head

    # Reverse k nodes
    prev = None
    curr = head
    for _ in range(k):
        next_node = curr.next
        curr.next = prev
        prev = curr
        curr = next_node

    # head is now the tail of the reversed group
    # Recursively reverse the rest and connect
    head.next = reverse_k_group(curr, k)
    return prev
```

Time: O(n). Space: O(n/k) for recursion. An iterative version can achieve O(1) space.

---

### Q18. How do you implement a doubly linked list from scratch?

**Answer:**

```python
class DoublyLinkedList:
    def __init__(self):
        self.head = DoublyNode()  # sentinel head
        self.tail = DoublyNode()  # sentinel tail
        self.head.next = self.tail
        self.tail.prev = self.head
        self.size = 0

    def add_first(self, val) -> DoublyNode:
        node = DoublyNode(val)
        node.next = self.head.next
        node.prev = self.head
        self.head.next.prev = node
        self.head.next = node
        self.size += 1
        return node

    def add_last(self, val) -> DoublyNode:
        node = DoublyNode(val)
        node.prev = self.tail.prev
        node.next = self.tail
        self.tail.prev.next = node
        self.tail.prev = node
        self.size += 1
        return node

    def remove(self, node: DoublyNode) -> None:
        node.prev.next = node.next
        node.next.prev = node.prev
        self.size -= 1

    def __len__(self) -> int:
        return self.size

    def __iter__(self):
        curr = self.head.next
        while curr is not self.tail:
            yield curr.val
            curr = curr.next
```

Sentinel nodes (dummy head and tail) simplify all insertion and deletion operations by eliminating null checks. This is the standard pattern used in production-quality implementations.

---

### Q19. When should you use a linked list versus an array?

**Answer:**

**Prefer linked lists when:**
- Frequent insertions/deletions at arbitrary positions (O(1) if you have a reference to the node).
- The size is highly variable and you want to avoid the overhead of dynamic array resizing.
- You need to implement structures like LRU caches, adjacency lists, or free lists.

**Prefer arrays when:**
- You need random access (O(1) vs O(n)).
- Cache locality matters (array elements are contiguous in memory; linked list nodes are scattered).
- Memory efficiency matters (no pointer overhead per element).
- You primarily access elements sequentially or by index.

**In practice,** arrays (and dynamic arrays) are almost always preferred for general-purpose use because of superior cache performance. Modern CPUs rely heavily on cache prefetching, which works well for contiguous memory but poorly for pointer-chasing through linked list nodes. Linked lists are reserved for specific use cases where their O(1) insertion/deletion advantage is critical.

---

### Q20. How do you detect and remove a loop in a linked list?

**Answer:**

Use Floyd's algorithm to detect the cycle, find the start of the loop, then remove the loop by setting the last node's `next` to `None`.

```python
def remove_loop(head: SinglyNode) -> None:
    slow = fast = head
    # Detect cycle
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow is fast:
            break
    else:
        return  # No cycle

    # Find loop start
    slow = head
    if slow is fast:
        # Special case: loop starts at head
        while fast.next is not slow:
            fast = fast.next
    else:
        while slow.next is not fast.next:
            slow = slow.next
            fast = fast.next

    # Remove loop
    fast.next = None
```

Time: O(n). Space: O(1). The key is finding the node whose `next` pointer closes the loop, which is the node just before the loop start when traversing around the cycle.
