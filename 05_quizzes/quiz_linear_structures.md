# Quiz: Linear Structures

Test your knowledge of arrays, strings, linked lists, stacks, and queues.

---

**1.** What is the amortised time complexity of appending to a Python list?
- A) O(1)
- B) O(log n)
- C) O(n)
- D) O(n log n)

**2.** In the two-pointer technique on a sorted array, what happens when the sum of the two pointed elements is less than the target?
- A) Move the right pointer left
- B) Move the left pointer right
- C) Move both pointers inward
- D) Restart from the beginning

**3.** What is the time complexity of Kadane's algorithm for finding the maximum subarray sum?
- A) O(n^2)
- B) O(n log n)
- C) O(n)
- D) O(1)

**4.** Which technique uses the reversal algorithm to rotate an array in O(1) space?
- A) Prefix sum
- B) Three reversals
- C) Two-pointer
- D) Sliding window

**5.** What does the Boyer-Moore Voting Algorithm find?
- A) The median element
- B) The majority element (appearing > n/2 times)
- C) The most frequent element
- D) The k-th largest element

**6.** What is the time complexity of the KMP string matching algorithm?
- A) O(nm)
- B) O(n + m)
- C) O(n log m)
- D) O(n^2)

**7.** In Floyd's cycle detection algorithm, what happens after the slow and fast pointers meet?
- A) The cycle length is known
- B) Move one pointer to head and advance both at same speed to find cycle start
- C) The meeting point is the cycle start
- D) Reverse the list to break the cycle

**8.** What is the space complexity of reversing a singly linked list iteratively?
- A) O(n)
- B) O(log n)
- C) O(1)
- D) O(n^2)

**9.** In an LRU cache implementation, what data structures are combined?
- A) Array and stack
- B) Hash map and doubly linked list
- C) BST and queue
- D) Trie and heap

**10.** What is a monotonic stack?
- A) A stack that only grows
- B) A stack maintaining elements in non-increasing or non-decreasing order
- C) A stack with O(1) min operation
- D) A stack implemented with two queues

**11.** What is the time complexity of the sliding window maximum using a deque?
- A) O(n log k)
- B) O(nk)
- C) O(n)
- D) O(n^2)

**12.** When implementing a queue using two stacks, what is the amortised time per operation?
- A) O(n)
- B) O(log n)
- C) O(1)
- D) O(sqrt(n))

**13.** What problem does the Dutch National Flag algorithm solve?
- A) Finding duplicates
- B) Three-way partitioning (sorting 0s, 1s, 2s)
- C) Finding the median
- D) Merging sorted arrays

**14.** In the minimum window substring problem, what technique is used?
- A) Dynamic programming
- B) Binary search
- C) Sliding window with hash map
- D) Divide and conquer

**15.** What is the time complexity of merge sort on a linked list?
- A) O(n^2)
- B) O(n log n)
- C) O(n)
- D) O(n log^2 n)

**16.** Why should you NOT use `list.pop(0)` for a queue in Python?
- A) It raises an exception
- B) It is O(n) because all elements must shift
- C) It removes the last element instead
- D) It does not work with integers

---

## Answers

**1. A)** Amortised O(1). Although individual appends may trigger O(n) resizing, the cost is spread across all operations.

**2. B)** Move the left pointer right to increase the sum. Since the array is sorted, moving left increases the sum.

**3. C)** O(n). Kadane's algorithm makes a single pass, maintaining the maximum sum ending at each position.

**4. B)** Three reversals: reverse the whole array, reverse the first k elements, reverse the remaining n-k elements.

**5. B)** The majority element (appearing more than n/2 times). It works by pairing and cancelling different elements.

**6. B)** O(n + m) where n is text length and m is pattern length. The failure function is built in O(m) and the search runs in O(n).

**7. B)** Move one pointer to head and advance both at the same speed. They will meet at the cycle start, proven by the mathematical relationship a = kC - b.

**8. C)** O(1). Iterative reversal only uses three pointers (prev, curr, next) regardless of list size.

**9. B)** Hash map for O(1) key lookup and doubly linked list for O(1) recency reordering.

**10. B)** A stack maintaining elements in sorted (non-increasing or non-decreasing) order, used for next greater/smaller element problems.

**11. C)** O(n). Each element is added to and removed from the deque at most once.

**12. C)** Amortised O(1). Each element is moved between stacks at most once, so the total cost of n operations is O(n).

**13. B)** Three-way partitioning using three pointers (low, mid, high) to sort an array containing only 0s, 1s, and 2s in a single pass.

**14. C)** Sliding window with a hash map tracking character frequencies. Expand right to include characters, shrink left to minimise the window.

**15. B)** O(n log n). Merge sort is the preferred sorting algorithm for linked lists because it does not require random access.

**16. B)** `list.pop(0)` is O(n) because Python's list is an array and all remaining elements must be shifted left. Use `collections.deque.popleft()` for O(1).
