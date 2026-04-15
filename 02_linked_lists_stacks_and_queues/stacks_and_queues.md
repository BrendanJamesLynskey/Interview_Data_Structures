# Stacks and Queues

## Overview

Stacks and queues are fundamental abstract data types that restrict how elements are added and removed. Stacks follow LIFO (Last In, First Out) and queues follow FIFO (First In, First Out). This section covers their implementations, variants such as monotonic stacks and deques, and common interview problems.

---

### Q1. What are the fundamental operations and time complexities of stacks and queues?

**Answer:**

**Stack (LIFO):**
| Operation | Time | Description |
|-----------|------|-------------|
| push(x) | O(1) | Add to top |
| pop() | O(1) | Remove from top |
| peek/top() | O(1) | View top element |
| isEmpty() | O(1) | Check if empty |

**Queue (FIFO):**
| Operation | Time | Description |
|-----------|------|-------------|
| enqueue(x) | O(1) | Add to back |
| dequeue() | O(1) | Remove from front |
| front/peek() | O(1) | View front element |
| isEmpty() | O(1) | Check if empty |

In Python, use `list` as a stack (append/pop) and `collections.deque` for queues (append/popleft). Do not use `list` as a queue because `list.pop(0)` is O(n).

```python
from collections import deque

# Stack
stack = []
stack.append(1)   # push
stack.append(2)
top = stack.pop()  # 2

# Queue
queue = deque()
queue.append(1)    # enqueue
queue.append(2)
front = queue.popleft()  # 1
```

---

### Q2. How do you implement a stack using two queues?

**Answer:**

**Approach 1 — Make push O(n), pop O(1):**

On each push, enqueue the element to the secondary queue, then transfer all elements from the primary queue to the secondary queue, then swap the queues. This keeps the stack order in the primary queue.

```python
from collections import deque

class StackUsingQueues:
    def __init__(self):
        self.q1 = deque()
        self.q2 = deque()

    def push(self, x: int) -> None:
        self.q2.append(x)
        while self.q1:
            self.q2.append(self.q1.popleft())
        self.q1, self.q2 = self.q2, self.q1

    def pop(self) -> int:
        return self.q1.popleft()

    def top(self) -> int:
        return self.q1[0]

    def empty(self) -> bool:
        return len(self.q1) == 0
```

**Approach 2 — Single queue:** On each push, rotate all existing elements behind the new element.

```python
class StackUsingSingleQueue:
    def __init__(self):
        self.q = deque()

    def push(self, x: int) -> None:
        self.q.append(x)
        for _ in range(len(self.q) - 1):
            self.q.append(self.q.popleft())

    def pop(self) -> int:
        return self.q.popleft()
```

---

### Q3. How do you implement a queue using two stacks?

**Answer:**

Use an input stack and an output stack. Elements are pushed onto the input stack. When a dequeue is needed and the output stack is empty, transfer all elements from the input to the output (reversing the order).

```python
class QueueUsingStacks:
    def __init__(self):
        self.stack_in = []
        self.stack_out = []

    def enqueue(self, x: int) -> None:
        self.stack_in.append(x)

    def dequeue(self) -> int:
        if not self.stack_out:
            while self.stack_in:
                self.stack_out.append(self.stack_in.pop())
        return self.stack_out.pop()

    def peek(self) -> int:
        if not self.stack_out:
            while self.stack_in:
                self.stack_out.append(self.stack_in.pop())
        return self.stack_out[-1]

    def empty(self) -> bool:
        return not self.stack_in and not self.stack_out
```

Each element is moved between stacks at most once, so the amortised time per operation is O(1).

---

### Q4. How do you design a stack that supports getMin() in O(1) time?

**Answer:**

Maintain an auxiliary stack that tracks the minimum value at each level of the main stack.

```python
class MinStack:
    def __init__(self):
        self.stack = []
        self.min_stack = []

    def push(self, val: int) -> None:
        self.stack.append(val)
        if not self.min_stack or val <= self.min_stack[-1]:
            self.min_stack.append(val)

    def pop(self) -> None:
        if self.stack.pop() == self.min_stack[-1]:
            self.min_stack.pop()

    def top(self) -> int:
        return self.stack[-1]

    def get_min(self) -> int:
        return self.min_stack[-1]
```

**Space-optimised variant:** Store the difference between the value and the current minimum. When the difference is negative, the value is a new minimum.

```python
class MinStackOptimised:
    def __init__(self):
        self.stack = []
        self.min_val = float('inf')

    def push(self, val: int) -> None:
        if not self.stack:
            self.min_val = val
            self.stack.append(0)
        else:
            self.stack.append(val - self.min_val)
            if val < self.min_val:
                self.min_val = val

    def pop(self) -> int:
        diff = self.stack.pop()
        if diff < 0:
            actual = self.min_val
            self.min_val -= diff
            return actual
        return self.min_val + diff

    def get_min(self) -> int:
        return self.min_val
```

---

### Q5. What is a monotonic stack and when is it used?

**Answer:**

A monotonic stack is a stack that maintains elements in either non-increasing or non-decreasing order. It is used to efficiently find the next greater element, next smaller element, or solve histogram-based problems.

**Next Greater Element — O(n):**

```python
def next_greater_element(nums: list[int]) -> list[int]:
    n = len(nums)
    result = [-1] * n
    stack = []  # stores indices, values are in decreasing order

    for i in range(n):
        while stack and nums[i] > nums[stack[-1]]:
            idx = stack.pop()
            result[idx] = nums[i]
        stack.append(i)

    return result
```

**How it works:** We process elements left to right. For each element, we pop all stack elements that are smaller than it (those elements have found their "next greater element"). The stack always contains indices in decreasing order of their values.

**Common applications:**
- Next greater/smaller element (left or right)
- Largest rectangle in histogram
- Trapping rain water
- Stock span problem
- Sum of subarray minimums

---

### Q6. How do you find the largest rectangle in a histogram?

**Answer:**

Use a monotonic stack that stores indices of bars in increasing height order. When we encounter a bar shorter than the stack top, we pop and calculate the area.

```python
def largest_rectangle_area(heights: list[int]) -> int:
    stack = []  # stores indices
    max_area = 0
    heights.append(0)  # sentinel to flush remaining bars

    for i, h in enumerate(heights):
        while stack and heights[stack[-1]] > h:
            height = heights[stack.pop()]
            width = i if not stack else i - stack[-1] - 1
            max_area = max(max_area, height * width)
        stack.append(i)

    heights.pop()  # restore input
    return max_area
```

Time: O(n) because each bar is pushed and popped at most once. Space: O(n).

**The width calculation:** When we pop a bar at index `stack[-1]`, the width extends from `stack[-1] + 1` (the element below in the stack, which is the nearest smaller bar to the left) to `i - 1` (the current bar is the nearest smaller bar to the right).

---

### Q7. How do you evaluate a postfix (Reverse Polish Notation) expression?

**Answer:**

Scan tokens left to right. Push operands onto the stack. When an operator is encountered, pop two operands, apply the operator, and push the result.

```python
def eval_rpn(tokens: list[str]) -> int:
    stack = []
    operators = {
        '+': lambda a, b: a + b,
        '-': lambda a, b: a - b,
        '*': lambda a, b: a * b,
        '/': lambda a, b: int(a / b),  # truncate toward zero
    }

    for token in tokens:
        if token in operators:
            b = stack.pop()
            a = stack.pop()
            stack.append(operators[token](a, b))
        else:
            stack.append(int(token))

    return stack[0]
```

Time: O(n). Space: O(n). Note: `int(a / b)` truncates toward zero as required by the problem, unlike Python's `//` operator which floors.

---

### Q8. How do you check if parentheses are balanced?

**Answer:**

Use a stack to match opening and closing brackets.

```python
def is_valid(s: str) -> bool:
    stack = []
    matching = {')': '(', ']': '[', '}': '{'}

    for char in s:
        if char in matching:
            if not stack or stack[-1] != matching[char]:
                return False
            stack.pop()
        else:
            stack.append(char)

    return len(stack) == 0
```

**Extension — minimum removals to make valid:**

```python
def min_remove_to_make_valid(s: str) -> str:
    chars = list(s)
    stack = []
    for i, c in enumerate(chars):
        if c == '(':
            stack.append(i)
        elif c == ')':
            if stack:
                stack.pop()
            else:
                chars[i] = ''
    for i in stack:
        chars[i] = ''
    return ''.join(chars)
```

---

### Q9. What is a deque and how is it implemented?

**Answer:**

A deque (double-ended queue) supports insertion and removal at both ends in O(1) time. Python's `collections.deque` is implemented as a doubly-linked list of fixed-size blocks (arrays of 64 elements), giving it both O(1) operations at both ends and reasonable cache performance.

```python
from collections import deque

d = deque()
d.append(1)       # add to right
d.appendleft(0)   # add to left
d.pop()            # remove from right
d.popleft()        # remove from left
d.rotate(1)        # rotate right by 1
d.rotate(-1)       # rotate left by 1
```

**Array-based deque (circular buffer):**

```python
class ArrayDeque:
    def __init__(self, capacity=8):
        self.data = [None] * capacity
        self.front = 0
        self.size = 0

    def _resize(self, new_cap: int) -> None:
        new_data = [None] * new_cap
        for i in range(self.size):
            new_data[i] = self.data[(self.front + i) % len(self.data)]
        self.data = new_data
        self.front = 0

    def append(self, val) -> None:
        if self.size == len(self.data):
            self._resize(len(self.data) * 2)
        idx = (self.front + self.size) % len(self.data)
        self.data[idx] = val
        self.size += 1

    def appendleft(self, val) -> None:
        if self.size == len(self.data):
            self._resize(len(self.data) * 2)
        self.front = (self.front - 1) % len(self.data)
        self.data[self.front] = val
        self.size += 1

    def pop(self):
        self.size -= 1
        idx = (self.front + self.size) % len(self.data)
        val = self.data[idx]
        self.data[idx] = None
        return val

    def popleft(self):
        val = self.data[self.front]
        self.data[self.front] = None
        self.front = (self.front + 1) % len(self.data)
        self.size -= 1
        return val
```

---

### Q10. How do you implement a sliding window maximum using a deque?

**Answer:**

Maintain a deque of indices where corresponding values are in decreasing order. The front of the deque is always the index of the maximum in the current window.

```python
from collections import deque

def max_sliding_window(nums: list[int], k: int) -> list[int]:
    dq = deque()  # stores indices
    result = []

    for i in range(len(nums)):
        # Remove elements outside the window
        while dq and dq[0] < i - k + 1:
            dq.popleft()

        # Remove elements smaller than current
        while dq and nums[dq[-1]] < nums[i]:
            dq.pop()

        dq.append(i)

        if i >= k - 1:
            result.append(nums[dq[0]])

    return result
```

Time: O(n) because each element is added and removed from the deque at most once. Space: O(k) for the deque.

---

### Q11. What is a priority queue and how does it differ from a regular queue?

**Answer:**

A priority queue dequeues elements based on priority rather than insertion order. The highest-priority element (typically the smallest for a min-priority queue or largest for a max-priority queue) is served first.

**Common implementations:**
- **Binary heap:** O(log n) insert and extract, O(1) peek. Most common implementation.
- **Fibonacci heap:** O(1) amortised insert and decrease-key, O(log n) extract. Theoretically optimal but complex.
- **Sorted array/list:** O(n) insert, O(1) extract. Simple but slow for large collections.

```python
import heapq

# Min-priority queue (Python's heapq is a min-heap)
pq = []
heapq.heappush(pq, (priority, item))
priority, item = heapq.heappop(pq)

# Max-priority queue (negate priorities)
heapq.heappush(pq, (-priority, item))
neg_priority, item = heapq.heappop(pq)
priority = -neg_priority
```

**Applications:** Dijkstra's algorithm, Huffman coding, task scheduling, merge k sorted lists, event-driven simulation.

---

### Q12. How do you implement a circular queue (ring buffer)?

**Answer:**

A circular queue uses a fixed-size array with `front` and `rear` pointers that wrap around using modular arithmetic.

```python
class CircularQueue:
    def __init__(self, k: int):
        self.data = [None] * k
        self.front = 0
        self.rear = -1
        self.size = 0
        self.capacity = k

    def enqueue(self, val) -> bool:
        if self.is_full():
            return False
        self.rear = (self.rear + 1) % self.capacity
        self.data[self.rear] = val
        self.size += 1
        return True

    def dequeue(self) -> int:
        if self.is_empty():
            return -1
        val = self.data[self.front]
        self.front = (self.front + 1) % self.capacity
        self.size -= 1
        return val

    def front_val(self) -> int:
        return -1 if self.is_empty() else self.data[self.front]

    def rear_val(self) -> int:
        return -1 if self.is_empty() else self.data[self.rear]

    def is_empty(self) -> bool:
        return self.size == 0

    def is_full(self) -> bool:
        return self.size == self.capacity
```

Circular queues avoid the wasted space problem of a linear array-based queue where dequeued slots cannot be reused. They are used in operating system buffers, network packet queues, and producer-consumer patterns.

---

### Q13. How do you sort a stack using only another stack?

**Answer:**

Use a temporary stack to maintain sorted order. Pop from the input stack, then insert into the sorted position in the temp stack.

```python
def sort_stack(stack: list[int]) -> list[int]:
    temp = []
    while stack:
        val = stack.pop()
        while temp and temp[-1] > val:
            stack.append(temp.pop())
        temp.append(val)
    return temp  # sorted in ascending order (top is smallest)
```

Time: O(n^2) worst case. Space: O(n). This is the best you can achieve using only stack operations without access to the underlying array.

---

### Q14. How do you implement a stack using a linked list?

**Answer:**

Push and pop at the head for O(1) operations.

```python
class LinkedStack:
    class _Node:
        def __init__(self, val, next_node=None):
            self.val = val
            self.next = next_node

    def __init__(self):
        self._top = None
        self._size = 0

    def push(self, val) -> None:
        self._top = self._Node(val, self._top)
        self._size += 1

    def pop(self):
        if self.is_empty():
            raise IndexError("pop from empty stack")
        val = self._top.val
        self._top = self._top.next
        self._size -= 1
        return val

    def peek(self):
        if self.is_empty():
            raise IndexError("peek from empty stack")
        return self._top.val

    def is_empty(self) -> bool:
        return self._size == 0

    def __len__(self) -> int:
        return self._size
```

**Array vs linked list stack tradeoffs:**
- Array: better cache locality, no per-element pointer overhead, but may waste memory from overallocation.
- Linked list: no wasted space, constant-time operations guaranteed (no amortisation), but worse cache performance and pointer overhead.

---

### Q15. How do you design a max frequency stack?

**Answer:**

A frequency stack pops the most frequent element. If there is a tie, pop the element closest to the top.

```python
from collections import defaultdict

class FreqStack:
    def __init__(self):
        self.freq = defaultdict(int)      # val -> frequency
        self.group = defaultdict(list)     # frequency -> stack of vals
        self.max_freq = 0

    def push(self, val: int) -> None:
        self.freq[val] += 1
        f = self.freq[val]
        self.group[f].append(val)
        self.max_freq = max(self.max_freq, f)

    def pop(self) -> int:
        val = self.group[self.max_freq].pop()
        self.freq[val] -= 1
        if not self.group[self.max_freq]:
            self.max_freq -= 1
        return val
```

Both push and pop are O(1). The key insight is grouping elements by frequency and maintaining a stack within each frequency group to break ties by recency.

---

### Q16. How do you generate all valid combinations of n pairs of parentheses?

**Answer:**

Use a stack-based backtracking approach. At each step, we can add an opening bracket if we have not used all n, or a closing bracket if it would not create an imbalance.

```python
def generate_parentheses(n: int) -> list[str]:
    result = []

    def backtrack(current: list[str], open_count: int, close_count: int):
        if len(current) == 2 * n:
            result.append(''.join(current))
            return
        if open_count < n:
            current.append('(')
            backtrack(current, open_count + 1, close_count)
            current.pop()
        if close_count < open_count:
            current.append(')')
            backtrack(current, open_count, close_count + 1)
            current.pop()

    backtrack([], 0, 0)
    return result
```

The number of valid combinations is the n-th Catalan number: C(n) = (2n)! / ((n+1)! * n!). For n=3, there are 5 combinations.

---

### Q17. How do you simplify a Unix-style file path using a stack?

**Answer:**

Split the path by `/`, process each component, and use a stack to handle `..` (go up) and `.` (stay).

```python
def simplify_path(path: str) -> str:
    stack = []
    components = path.split('/')

    for comp in components:
        if comp == '' or comp == '.':
            continue
        elif comp == '..':
            if stack:
                stack.pop()
        else:
            stack.append(comp)

    return '/' + '/'.join(stack)
```

---

### Q18. How do you implement a browser's back/forward navigation?

**Answer:**

Use two stacks: one for back history and one for forward history. Visiting a new URL clears the forward stack.

```python
class BrowserHistory:
    def __init__(self, homepage: str):
        self.current = homepage
        self.back_stack = []
        self.forward_stack = []

    def visit(self, url: str) -> None:
        self.back_stack.append(self.current)
        self.current = url
        self.forward_stack.clear()

    def back(self, steps: int) -> str:
        while steps > 0 and self.back_stack:
            self.forward_stack.append(self.current)
            self.current = self.back_stack.pop()
            steps -= 1
        return self.current

    def forward(self, steps: int) -> str:
        while steps > 0 and self.forward_stack:
            self.back_stack.append(self.current)
            self.current = self.forward_stack.pop()
            steps -= 1
        return self.current
```

---

### Q19. What is the stock span problem and how do you solve it with a stack?

**Answer:**

The stock span for day i is the number of consecutive days (ending at day i) where the price was less than or equal to the price on day i.

```python
def calculate_span(prices: list[int]) -> list[int]:
    n = len(prices)
    span = [0] * n
    stack = []  # stores indices

    for i in range(n):
        while stack and prices[stack[-1]] <= prices[i]:
            stack.pop()
        span[i] = i + 1 if not stack else i - stack[-1]
        stack.append(i)

    return span
```

Time: O(n). This is essentially finding the "previous greater element" using a monotonic stack. The span is the distance from the current index to the nearest previous index with a greater price.

---

### Q20. How do you implement a queue that supports O(1) amortised operations using a dynamic array?

**Answer:**

A naive array-based queue has O(n) dequeue because elements must be shifted. A circular buffer avoids this. For a fully dynamic implementation, use the two-stack queue from Q3 or a linked list.

```python
class EfficientQueue:
    """Queue using circular dynamic array with amortised O(1) operations."""
    def __init__(self):
        self.data = [None] * 4
        self.front = 0
        self.size = 0

    def enqueue(self, val) -> None:
        if self.size == len(self.data):
            self._resize(len(self.data) * 2)
        rear = (self.front + self.size) % len(self.data)
        self.data[rear] = val
        self.size += 1

    def dequeue(self):
        if self.size == 0:
            raise IndexError("dequeue from empty queue")
        val = self.data[self.front]
        self.data[self.front] = None
        self.front = (self.front + 1) % len(self.data)
        self.size -= 1
        # Shrink if too sparse
        if self.size > 0 and self.size <= len(self.data) // 4:
            self._resize(len(self.data) // 2)
        return val

    def _resize(self, new_cap: int) -> None:
        new_data = [None] * new_cap
        for i in range(self.size):
            new_data[i] = self.data[(self.front + i) % len(self.data)]
        self.data = new_data
        self.front = 0

    def peek(self):
        if self.size == 0:
            raise IndexError("peek from empty queue")
        return self.data[self.front]

    def __len__(self) -> int:
        return self.size
```

The resize strategy (double on full, halve on quarter-full) ensures amortised O(1) for both enqueue and dequeue while keeping memory usage within a constant factor of the actual size.
