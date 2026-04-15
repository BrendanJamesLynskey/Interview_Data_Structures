# Quiz: Trees and Hashing

Test your knowledge of trees, graphs, hash tables, and advanced structures.

---

**1.** What is the time complexity of searching in a balanced BST?
- A) O(1)
- B) O(log n)
- C) O(n)
- D) O(n log n)

**2.** What property distinguishes an AVL tree from a regular BST?
- A) Every node stores a colour (red or black)
- B) The height difference between left and right subtrees is at most 1 for every node
- C) Every leaf is at the same depth
- D) Each node has at most one child

**3.** Which traversal of a BST produces elements in sorted order?
- A) Preorder
- B) Postorder
- C) Inorder
- D) Level-order

**4.** What is the time complexity of building a heap from an unsorted array using bottom-up construction?
- A) O(n log n)
- B) O(n)
- C) O(n^2)
- D) O(log n)

**5.** In a min-heap stored as an array (0-indexed), what is the index of the left child of node at index i?
- A) i + 1
- B) 2i
- C) 2i + 1
- D) 2i + 2

**6.** What is the space complexity of an adjacency list representation for a graph with V vertices and E edges?
- A) O(V)
- B) O(V^2)
- C) O(V + E)
- D) O(E^2)

**7.** Which algorithm finds shortest paths in an unweighted graph?
- A) Dijkstra's
- B) Bellman-Ford
- C) BFS
- D) DFS

**8.** What is a DAG?
- A) A doubly-adjacent graph
- B) A directed acyclic graph
- C) A dynamically allocated graph
- D) A depth-augmented graph

**9.** What is the expected time complexity of hash table lookup?
- A) O(1)
- B) O(log n)
- C) O(n)
- D) O(n log n)

**10.** What is the load factor of a hash table?
- A) The number of collisions
- B) The ratio of stored elements to table size
- C) The average chain length
- D) The maximum probe distance

**11.** Which collision resolution strategy stores all elements directly in the hash table array?
- A) Separate chaining
- B) Open addressing
- C) Perfect hashing
- D) Cuckoo hashing (partially)

**12.** What is the time complexity of insert and search in a trie with key length k?
- A) O(log n)
- B) O(k)
- C) O(n)
- D) O(k log n)

**13.** What optimisation does a compressed trie (radix tree) apply?
- A) Uses arrays instead of hash maps for children
- B) Merges single-child chains into single edges
- C) Stores keys in sorted order
- D) Uses hashing for child lookup

**14.** What is the amortised time complexity of Union-Find operations with path compression and union by rank?
- A) O(1)
- B) O(log n)
- C) O(alpha(n)), effectively constant
- D) O(n)

**15.** What is the time complexity of a segment tree range query?
- A) O(1)
- B) O(log n)
- C) O(n)
- D) O(sqrt(n))

**16.** What does a Fenwick tree's `i & (-i)` operation compute?
- A) The parent index
- B) The lowest set bit of i
- C) The tree height
- D) The sibling index

---

## Answers

**1. B)** O(log n). A balanced BST guarantees height O(log n), so search follows a single path from root to leaf.

**2. B)** The height difference between left and right subtrees of every node is at most 1. This is the AVL balance condition, enforced through rotations.

**3. C)** Inorder traversal (Left, Root, Right) visits BST nodes in ascending sorted order because all left subtree values are smaller and all right subtree values are larger.

**4. B)** O(n). Although it seems like it should be O(n log n), most nodes are near the bottom and require few swaps. The mathematical sum converges to O(n).

**5. C)** 2i + 1. In 0-indexed arrays, the left child is at 2i + 1 and the right child is at 2i + 2. The parent of node i is at (i - 1) // 2.

**6. C)** O(V + E). Each vertex stores a list, and across all lists the total entries equal 2E (undirected) or E (directed).

**7. C)** BFS. It naturally explores vertices level by level, guaranteeing shortest paths in unweighted graphs. Dijkstra's is needed for weighted graphs.

**8. B)** A directed acyclic graph — a directed graph with no directed cycles. DAGs support topological sorting and efficient shortest/longest path computation.

**9. A)** O(1) expected/average time. Worst case is O(n) if all keys hash to the same bucket, but this is rare with good hash functions.

**10. B)** The ratio n/m where n is the number of stored elements and m is the table size. It determines when to resize (typically at 0.75 for chaining).

**11. B)** Open addressing stores all elements in the table array itself, probing for alternative slots on collision. Chaining uses external linked lists.

**12. B)** O(k) where k is the key length. The operation traverses one node per character, independent of the total number of keys stored.

**13. B)** Merges chains of single-child nodes into single edges labelled with substrings, dramatically reducing node count for sparse tries.

**14. C)** O(alpha(n)) where alpha is the inverse Ackermann function. This grows so slowly that alpha(n) <= 4 for all practical values of n, making it effectively constant.

**15. B)** O(log n). The query traverses at most two paths from root to leaves, visiting O(log n) nodes total.

**16. B)** The lowest set bit of i. For i = 12 (binary 1100), `i & (-i)` = 4 (binary 0100). This determines the range of elements covered by each Fenwick tree node.
