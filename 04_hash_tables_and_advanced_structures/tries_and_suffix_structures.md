# Tries and Suffix Structures

## Overview

Tries (prefix trees) and suffix structures are specialised data structures for efficient string operations. Tries support prefix-based lookups in O(k) time where k is the key length, while suffix trees and suffix arrays enable powerful substring matching and text analysis. This section covers their design, implementation, and applications.

---

### Q1. What is a trie and how does it work?

**Answer:**

A trie (pronounced "try" or "tree") is a tree-like data structure where each node represents a character. Paths from the root to marked nodes represent stored strings. The key advantage is that lookup time depends on the length of the key, not the number of keys stored.

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def search(self, word: str) -> bool:
        node = self.root
        for char in word:
            if char not in node.children:
                return False
            node = node.children[char]
        return node.is_end

    def starts_with(self, prefix: str) -> bool:
        node = self.root
        for char in prefix:
            if char not in node.children:
                return False
            node = node.children[char]
        return True
```

| Operation | Time | Space |
|-----------|------|-------|
| Insert | O(k) | O(k) per word |
| Search | O(k) | O(1) |
| Prefix search | O(k) | O(1) |
| Delete | O(k) | O(1) |

Where k is the length of the key.

---

### Q2. How does a trie compare to a hash table for string storage?

**Answer:**

| Property | Trie | Hash Table |
|----------|------|-----------|
| Lookup | O(k) | O(k) average (hash + compare) |
| Prefix queries | O(k + results) | O(n) scan all keys |
| Ordered iteration | Natural alphabetical order | No ordering |
| Space | Can be large (pointer overhead) | More compact |
| Worst case | O(k) guaranteed | O(nk) with collisions |
| Autocomplete | Natural fit | Requires additional indexing |

**Use a trie when:** You need prefix-based operations (autocomplete, spell check, IP routing), lexicographic ordering, or guaranteed worst-case performance.

**Use a hash table when:** You only need exact lookups, memory is constrained, or the key space is not string-based.

---

### Q3. How do you implement autocomplete using a trie?

**Answer:**

Find the node corresponding to the prefix, then collect all words reachable from that node using DFS.

```python
class AutocompleteTrie(Trie):
    def autocomplete(self, prefix: str, limit: int = 10) -> list[str]:
        node = self.root
        for char in prefix:
            if char not in node.children:
                return []
            node = node.children[char]

        results = []
        self._collect(node, list(prefix), results, limit)
        return results

    def _collect(self, node: TrieNode, path: list[str],
                 results: list[str], limit: int) -> None:
        if len(results) >= limit:
            return
        if node.is_end:
            results.append(''.join(path))
        for char in sorted(node.children):
            path.append(char)
            self._collect(node.children[char], path, results, limit)
            path.pop()
```

For ranked autocomplete, augment each node with a frequency count or maintain a priority queue of top results at each node.

---

### Q4. How do you implement a trie using an array instead of a hash map?

**Answer:**

For a fixed alphabet (e.g., lowercase English), use an array of 26 children per node. This is faster due to direct indexing but uses more memory.

```python
class ArrayTrieNode:
    def __init__(self):
        self.children = [None] * 26
        self.is_end = False

class ArrayTrie:
    def __init__(self):
        self.root = ArrayTrieNode()

    def _char_idx(self, c: str) -> int:
        return ord(c) - ord('a')

    def insert(self, word: str) -> None:
        node = self.root
        for char in word:
            idx = self._char_idx(char)
            if node.children[idx] is None:
                node.children[idx] = ArrayTrieNode()
            node = node.children[idx]
        node.is_end = True

    def search(self, word: str) -> bool:
        node = self.root
        for char in word:
            idx = self._char_idx(char)
            if node.children[idx] is None:
                return False
            node = node.children[idx]
        return node.is_end
```

**Space analysis:** Each node has 26 pointers (8 bytes each on 64-bit) = 208 bytes per node. For sparse tries, the hash map approach is more memory-efficient. For dense tries (many words sharing prefixes), the array approach is better.

---

### Q5. How do you delete a word from a trie?

**Answer:**

Deletion must not affect other words that share the same prefix. Mark the end node as not-end, then remove nodes bottom-up if they have no children and are not end nodes of other words.

```python
def delete(self, word: str) -> bool:
    def _delete(node: TrieNode, word: str, depth: int) -> bool:
        if depth == len(word):
            if not node.is_end:
                return False
            node.is_end = False
            return len(node.children) == 0

        char = word[depth]
        if char not in node.children:
            return False

        should_delete = _delete(node.children[char], word, depth + 1)

        if should_delete:
            del node.children[char]
            return not node.is_end and len(node.children) == 0

        return False

    _delete(self.root, word, 0)
```

---

### Q6. What is a compressed trie (radix tree / Patricia tree)?

**Answer:**

A compressed trie merges chains of single-child nodes into single edges labelled with strings instead of individual characters. This dramatically reduces space for sparse tries.

```
Standard trie:        Compressed trie:
    root                  root
    |                     |
    r                    "romane"
    |                   /       \
    o                "us"      "s"
    |                 |
    m               (end)
    |
    a
    |
    n
   / \
  e   s
```

```python
class RadixNode:
    def __init__(self):
        self.children = {}   # first char -> (edge_label, child_node)
        self.is_end = False
        self.value = None

class RadixTree:
    def __init__(self):
        self.root = RadixNode()

    def insert(self, word: str) -> None:
        node = self.root
        i = 0
        while i < len(word):
            char = word[i]
            if char not in node.children:
                node.children[char] = (word[i:], RadixNode())
                node.children[char][1].is_end = True
                return

            edge, child = node.children[char]
            # Find common prefix length
            j = 0
            while j < len(edge) and i + j < len(word) and edge[j] == word[i + j]:
                j += 1

            if j == len(edge):
                # Edge fully matched, continue with child
                i += j
                node = child
            else:
                # Split the edge
                split = RadixNode()
                split.children[edge[j]] = (edge[j:], child)
                if i + j < len(word):
                    new_node = RadixNode()
                    new_node.is_end = True
                    split.children[word[i + j]] = (word[i + j:], new_node)
                else:
                    split.is_end = True
                node.children[char] = (edge[:j], split)
                return

        node.is_end = True
```

**Applications:** IP routing tables (longest prefix match), in-memory databases, file systems.

---

### Q7. How do you find all words in a board (word search / Boggle)?

**Answer:**

Build a trie from the dictionary, then DFS from each cell in the board, following trie paths.

```python
def find_words(board: list[list[str]], words: list[str]) -> list[str]:
    trie = Trie()
    for word in words:
        trie.insert(word)

    rows, cols = len(board), len(board[0])
    result = set()

    def dfs(r: int, c: int, node: TrieNode, path: list[str]):
        if node.is_end:
            result.add(''.join(path))
            node.is_end = False  # avoid duplicates

        if r < 0 or r >= rows or c < 0 or c >= cols:
            return
        char = board[r][c]
        if char not in node.children:
            return

        board[r][c] = '#'  # mark visited
        child = node.children[char]
        path.append(char)

        for dr, dc in [(0, 1), (0, -1), (1, 0), (-1, 0)]:
            dfs(r + dr, c + dc, child, path)

        path.pop()
        board[r][c] = char

    for r in range(rows):
        for c in range(cols):
            dfs(r, c, trie.root, [])

    return list(result)
```

The trie provides efficient pruning: we abandon a path as soon as the current prefix does not exist in any dictionary word.

---

### Q8. What is a suffix tree and what problems does it solve?

**Answer:**

A suffix tree for a string S of length n is a compressed trie of all suffixes of S. It can be built in O(n) time (Ukkonen's algorithm) and enables many string operations in optimal time.

For string "banana$":
- Suffixes: banana$, anana$, nana$, ana$, na$, a$, $
- The suffix tree compactly represents all of these.

**Problems solvable with suffix trees:**
1. **Substring search:** O(m) where m is the pattern length.
2. **Longest repeated substring:** Find the deepest internal node.
3. **Longest common substring of two strings:** Build a generalised suffix tree.
4. **Number of distinct substrings:** Sum of edge lengths in the tree.
5. **Longest palindromic substring:** Using generalised suffix tree of S and reverse(S).

```python
# Simplified suffix tree construction (naive O(n^2))
class SuffixTree:
    def __init__(self, text: str):
        self.text = text + '$'
        self.root = TrieNode()
        self._build()

    def _build(self):
        for i in range(len(self.text)):
            node = self.root
            for j in range(i, len(self.text)):
                char = self.text[j]
                if char not in node.children:
                    node.children[char] = TrieNode()
                node = node.children[char]
            node.is_end = True

    def contains_substring(self, pattern: str) -> bool:
        node = self.root
        for char in pattern:
            if char not in node.children:
                return False
            node = node.children[char]
        return True
```

**Ukkonen's algorithm** builds the suffix tree in O(n) time using three key rules: implicit extensions, active point tracking, and suffix links.

---

### Q9. What is a suffix array and how does it relate to a suffix tree?

**Answer:**

A suffix array is a sorted array of all suffixes of a string, represented by their starting indices. It is a space-efficient alternative to a suffix tree.

```python
def build_suffix_array(text: str) -> list[int]:
    """Build suffix array in O(n log^2 n) using prefix doubling."""
    n = len(text)
    suffixes = list(range(n))
    rank = [ord(c) for c in text]
    tmp = [0] * n
    k = 1

    while k < n:
        def compare(a, b):
            if rank[a] != rank[b]:
                return rank[a] - rank[b]
            ra = rank[a + k] if a + k < n else -1
            rb = rank[b + k] if b + k < n else -1
            return ra - rb

        from functools import cmp_to_key
        suffixes.sort(key=cmp_to_key(compare))

        tmp[suffixes[0]] = 0
        for i in range(1, n):
            tmp[suffixes[i]] = tmp[suffixes[i - 1]]
            if compare(suffixes[i], suffixes[i - 1]) > 0:
                tmp[suffixes[i]] += 1
        rank = tmp[:]
        k *= 2

    return suffixes
```

**Suffix array vs suffix tree:**

| Property | Suffix Array | Suffix Tree |
|----------|-------------|-------------|
| Space | O(n) integers | O(n) nodes + pointers |
| Build time | O(n log n) or O(n) | O(n) (Ukkonen's) |
| Pattern search | O(m log n) with binary search | O(m) |
| Implementation | Simpler | Complex |
| Cache performance | Better (array-based) | Worse (pointer-based) |

A suffix array combined with an LCP (Longest Common Prefix) array can solve the same problems as a suffix tree.

---

### Q10. What is the LCP array and how is it computed?

**Answer:**

The LCP (Longest Common Prefix) array stores the length of the longest common prefix between consecutive suffixes in the sorted suffix array.

```python
def build_lcp_array(text: str, suffix_array: list[int]) -> list[int]:
    """Kasai's algorithm — O(n)."""
    n = len(text)
    rank = [0] * n
    for i, sa in enumerate(suffix_array):
        rank[sa] = i

    lcp = [0] * n
    k = 0
    for i in range(n):
        if rank[i] == 0:
            k = 0
            continue
        j = suffix_array[rank[i] - 1]
        while i + k < n and j + k < n and text[i + k] == text[j + k]:
            k += 1
        lcp[rank[i]] = k
        if k > 0:
            k -= 1

    return lcp
```

**Applications of the LCP array:**
- **Longest repeated substring:** Maximum value in the LCP array.
- **Number of distinct substrings:** n(n+1)/2 - sum(LCP).
- **Longest common substring of two strings:** Build combined suffix array, find max LCP between suffixes from different strings.

---

### Q11. How do you implement a trie-based spell checker?

**Answer:**

Suggest corrections by finding words within a specified edit distance from the input.

```python
class SpellChecker:
    def __init__(self, dictionary: list[str]):
        self.trie = Trie()
        for word in dictionary:
            self.trie.insert(word)

    def suggest(self, word: str, max_distance: int = 2) -> list[str]:
        results = []
        self._search(self.trie.root, word, 0, [], max_distance, results)
        return results

    def _search(self, node: TrieNode, word: str, idx: int,
                path: list[str], remaining: int, results: list[str]):
        if remaining < 0:
            return
        if idx == len(word):
            if node.is_end:
                results.append(''.join(path))
            # Allow deletions at end
            if remaining > 0:
                for char, child in node.children.items():
                    path.append(char)
                    self._search(child, word, idx, path, remaining - 1, results)
                    path.pop()
            return

        for char, child in node.children.items():
            # Match
            if char == word[idx]:
                path.append(char)
                self._search(child, word, idx + 1, path, remaining, results)
                path.pop()
            else:
                # Substitution
                path.append(char)
                self._search(child, word, idx + 1, path, remaining - 1, results)
                path.pop()
                # Insertion (skip trie char)
                path.append(char)
                self._search(child, word, idx, path, remaining - 1, results)
                path.pop()

        # Deletion (skip word char)
        self._search(node, word, idx + 1, path, remaining - 1, results)
```

---

### Q12. How do you count the number of distinct substrings of a string?

**Answer:**

**Using a trie — O(n^2) time and space:**

Insert all suffixes into a trie. The number of nodes (excluding root) equals the number of distinct substrings.

```python
def count_distinct_substrings_trie(s: str) -> int:
    root = TrieNode()
    count = 0
    for i in range(len(s)):
        node = root
        for j in range(i, len(s)):
            if s[j] not in node.children:
                node.children[s[j]] = TrieNode()
                count += 1
            node = node.children[s[j]]
    return count
```

**Using suffix array + LCP — O(n log n) time, O(n) space:**

```python
def count_distinct_substrings_sa(s: str) -> int:
    n = len(s)
    sa = build_suffix_array(s)
    lcp = build_lcp_array(s, sa)
    total = n * (n + 1) // 2  # total possible substrings
    return total - sum(lcp)
```

---

### Q13. How do you implement a ternary search tree (TST)?

**Answer:**

A TST is a trie variant where each node has three children: less-than, equal-to, and greater-than. It combines the time efficiency of tries with the space efficiency of BSTs.

```python
class TSTNode:
    def __init__(self, char):
        self.char = char
        self.left = None   # characters less than this
        self.mid = None    # characters equal (continue down)
        self.right = None  # characters greater than this
        self.is_end = False

class TernarySearchTree:
    def __init__(self):
        self.root = None

    def insert(self, word: str) -> None:
        self.root = self._insert(self.root, word, 0)

    def _insert(self, node, word, idx):
        char = word[idx]
        if node is None:
            node = TSTNode(char)
        if char < node.char:
            node.left = self._insert(node.left, word, idx)
        elif char > node.char:
            node.right = self._insert(node.right, word, idx)
        elif idx + 1 < len(word):
            node.mid = self._insert(node.mid, word, idx + 1)
        else:
            node.is_end = True
        return node

    def search(self, word: str) -> bool:
        node = self._search(self.root, word, 0)
        return node is not None and node.is_end

    def _search(self, node, word, idx):
        if node is None:
            return None
        char = word[idx]
        if char < node.char:
            return self._search(node.left, word, idx)
        elif char > node.char:
            return self._search(node.right, word, idx)
        elif idx + 1 < len(word):
            return self._search(node.mid, word, idx + 1)
        return node
```

TSTs use less space than standard tries (no wasted child pointers) while retaining O(k + log n) lookup where k is key length and n is the number of keys.

---

### Q14. How do you implement a trie that supports wildcard search?

**Answer:**

Support `.` as a wildcard matching any single character.

```python
class WildcardTrie:
    def __init__(self):
        self.root = TrieNode()

    def insert(self, word: str) -> None:
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True

    def search(self, word: str) -> bool:
        return self._search(self.root, word, 0)

    def _search(self, node: TrieNode, word: str, idx: int) -> bool:
        if idx == len(word):
            return node.is_end
        char = word[idx]
        if char == '.':
            for child in node.children.values():
                if self._search(child, word, idx + 1):
                    return True
            return False
        if char not in node.children:
            return False
        return self._search(node.children[char], word, idx + 1)
```

Wildcard search is O(26^w * k) in the worst case where w is the number of wildcards and k is the word length. In practice, the trie structure prunes most branches.

---

### Q15. What are the applications of tries in networking?

**Answer:**

**1. IP routing (Longest Prefix Match):** Routers use binary tries (or multi-bit tries) to find the longest matching prefix for an IP address.

```python
class IPTrie:
    def __init__(self):
        self.root = TrieNode()
        self.root.value = None

    def insert(self, prefix: str, next_hop: str) -> None:
        """prefix is a binary string like '11000000.10101000'"""
        node = self.root
        for bit in prefix:
            if bit not in node.children:
                node.children[bit] = TrieNode()
                node.children[bit].value = None
            node = node.children[bit]
        node.value = next_hop

    def longest_prefix_match(self, ip: str) -> str:
        node = self.root
        last_match = node.value
        for bit in ip:
            if bit not in node.children:
                break
            node = node.children[bit]
            if hasattr(node, 'value') and node.value is not None:
                last_match = node.value
        return last_match
```

**2. DNS resolution:** Tries for domain name lookups (in reverse: com -> example -> www).

**3. Packet classification:** Multi-dimensional tries for firewall rules.

---

### Q16. How do you find the longest common prefix of an array of strings?

**Answer:**

**Using a trie:**

```python
def longest_common_prefix_trie(strs: list[str]) -> str:
    if not strs:
        return ""
    trie = Trie()
    for s in strs:
        trie.insert(s)

    prefix = []
    node = trie.root
    while len(node.children) == 1 and not node.is_end:
        char = next(iter(node.children))
        prefix.append(char)
        node = node.children[char]
    return ''.join(prefix)

# Simpler approach without trie
def longest_common_prefix(strs: list[str]) -> str:
    if not strs:
        return ""
    prefix = strs[0]
    for s in strs[1:]:
        while not s.startswith(prefix):
            prefix = prefix[:-1]
            if not prefix:
                return ""
    return prefix
```

---

### Q17. How do you implement a trie-based word frequency counter?

**Answer:**

Augment each end node with a count.

```python
class FrequencyTrie:
    def __init__(self):
        self.root = TrieNode()
        self.root.count = 0

    def add_word(self, word: str) -> None:
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
                node.children[char].count = 0
            node = node.children[char]
        node.is_end = True
        node.count = getattr(node, 'count', 0) + 1

    def get_frequency(self, word: str) -> int:
        node = self.root
        for char in word:
            if char not in node.children:
                return 0
            node = node.children[char]
        return getattr(node, 'count', 0) if node.is_end else 0

    def top_k_words(self, k: int) -> list[tuple[str, int]]:
        results = []
        self._collect_all(self.root, [], results)
        results.sort(key=lambda x: -x[1])
        return results[:k]

    def _collect_all(self, node, path, results):
        if node.is_end and getattr(node, 'count', 0) > 0:
            results.append((''.join(path), node.count))
        for char, child in node.children.items():
            path.append(char)
            self._collect_all(child, path, results)
            path.pop()
```

---

### Q18. What is a generalised suffix tree?

**Answer:**

A generalised suffix tree is a suffix tree built from multiple strings simultaneously. Each leaf is annotated with which string the suffix belongs to. It enables efficient multi-string operations.

**Construction:** Concatenate all strings with unique separator characters (e.g., s1$s2#) and build a suffix tree, or use Ukkonen's algorithm extended for multiple strings.

**Applications:**
- **Longest common substring of k strings:** Find the deepest internal node whose subtree contains leaves from at least k different strings.
- **Common substrings across documents:** Information retrieval.
- **Genome comparison:** Finding shared sequences across multiple genomes.

---

### Q19. How do you solve the word break problem using a trie?

**Answer:**

Given a string and a dictionary, determine if the string can be segmented into dictionary words.

```python
def word_break(s: str, word_dict: list[str]) -> bool:
    trie = Trie()
    for word in word_dict:
        trie.insert(word)

    n = len(s)
    dp = [False] * (n + 1)
    dp[0] = True

    for i in range(n):
        if not dp[i]:
            continue
        node = trie.root
        for j in range(i, n):
            if s[j] not in node.children:
                break
            node = node.children[s[j]]
            if node.is_end:
                dp[j + 1] = True

    return dp[n]
```

Time: O(n^2) in the worst case. The trie enables early termination when a prefix does not match any dictionary word, which is more efficient than checking each word individually.

---

### Q20. How do you implement an efficient text index using a suffix array?

**Answer:**

A suffix array enables O(m log n) pattern matching via binary search, where m is the pattern length and n is the text length.

```python
class TextIndex:
    def __init__(self, text: str):
        self.text = text
        self.sa = self._build_suffix_array(text)

    def _build_suffix_array(self, text: str) -> list[int]:
        n = len(text)
        suffixes = sorted(range(n), key=lambda i: text[i:])
        return suffixes

    def search(self, pattern: str) -> list[int]:
        """Find all occurrences of pattern in text."""
        n = len(self.text)
        m = len(pattern)

        # Binary search for lower bound
        lo, hi = 0, n - 1
        while lo < hi:
            mid = (lo + hi) // 2
            if self.text[self.sa[mid]:self.sa[mid] + m] < pattern:
                lo = mid + 1
            else:
                hi = mid
        start = lo

        # Binary search for upper bound
        hi = n - 1
        while lo < hi:
            mid = (lo + hi + 1) // 2
            if self.text[self.sa[mid]:self.sa[mid] + m] <= pattern:
                lo = mid
            else:
                hi = mid - 1
        end = hi

        if self.text[self.sa[start]:self.sa[start] + m] != pattern:
            return []
        return sorted(self.sa[start:end + 1])

    def count(self, pattern: str) -> int:
        return len(self.search(pattern))
```

This is the foundation of full-text search engines. In practice, the suffix array is built using SA-IS or DC3 algorithm in O(n) time, and search is enhanced with the LCP array for O(m + log n) queries.
