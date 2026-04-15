# Hash Tables

## Overview

A hash table (hash map) is a data structure that maps keys to values using a hash function for near-constant-time lookups. This section covers hash function design, collision resolution strategies, load factor management, and common interview problems involving hash maps and hash sets.

---

### Q1. How does a hash table work internally?

**Answer:**

A hash table stores key-value pairs in an array of "buckets." The process works as follows:

1. **Hash:** Compute `hash(key)` to get an integer.
2. **Index:** Map the hash to an array index: `index = hash(key) % table_size`.
3. **Store/Retrieve:** Place or find the key-value pair at that index, handling collisions.

```python
class SimpleHashMap:
    def __init__(self, capacity=16):
        self.capacity = capacity
        self.size = 0
        self.buckets = [[] for _ in range(capacity)]

    def _hash(self, key) -> int:
        return hash(key) % self.capacity

    def put(self, key, value) -> None:
        idx = self._hash(key)
        for i, (k, v) in enumerate(self.buckets[idx]):
            if k == key:
                self.buckets[idx][i] = (key, value)
                return
        self.buckets[idx].append((key, value))
        self.size += 1
        if self.size / self.capacity > 0.75:
            self._resize()

    def get(self, key):
        idx = self._hash(key)
        for k, v in self.buckets[idx]:
            if k == key:
                return v
        raise KeyError(key)

    def delete(self, key) -> None:
        idx = self._hash(key)
        for i, (k, v) in enumerate(self.buckets[idx]):
            if k == key:
                self.buckets[idx].pop(i)
                self.size -= 1
                return
        raise KeyError(key)

    def _resize(self):
        old_buckets = self.buckets
        self.capacity *= 2
        self.buckets = [[] for _ in range(self.capacity)]
        self.size = 0
        for bucket in old_buckets:
            for key, value in bucket:
                self.put(key, value)
```

| Operation | Average | Worst |
|-----------|---------|-------|
| Insert | O(1) | O(n) |
| Search | O(1) | O(n) |
| Delete | O(1) | O(n) |

---

### Q2. What makes a good hash function?

**Answer:**

A good hash function has these properties:

1. **Deterministic:** Same key always produces the same hash.
2. **Uniform distribution:** Keys are spread evenly across buckets, minimising collisions.
3. **Efficient:** Computable in O(1) or O(k) where k is the key size.
4. **Avalanche effect:** Small changes in the key produce large changes in the hash.

**Common hash functions:**

```python
# String hashing — polynomial rolling hash
def string_hash(s: str, base=31, mod=10**9 + 7) -> int:
    h = 0
    for char in s:
        h = (h * base + ord(char)) % mod
    return h

# Python's built-in hash for integers
# For int n: hash(n) = n (for small n)
# For strings: uses SipHash (randomised for security)

# FNV-1a hash (widely used)
def fnv1a_hash(data: bytes) -> int:
    h = 0xcbf29ce484222325  # FNV offset basis
    for byte in data:
        h ^= byte
        h = (h * 0x100000001b3) & 0xFFFFFFFFFFFFFFFF  # FNV prime
    return h
```

**Bad hash functions:** Using only part of the key (e.g., first character of a string), or hash functions that cluster outputs (e.g., `key % 10` for decimal numbers).

---

### Q3. What is the difference between chaining and open addressing?

**Answer:**

**Chaining (separate chaining):** Each bucket stores a linked list (or other collection) of entries that hash to the same index.

- Pros: Simple implementation, load factor can exceed 1, deletion is easy.
- Cons: Extra memory for pointers, poor cache locality (pointer chasing).

**Open addressing:** All entries are stored in the hash table array itself. When a collision occurs, probe for the next available slot.

- Pros: Better cache locality, no extra pointer memory.
- Cons: Load factor must stay below 1, clustering problems, deletion requires tombstones.

**Open addressing probe sequences:**

1. **Linear probing:** `h(k, i) = (h(k) + i) % m`. Simple but suffers from primary clustering.
2. **Quadratic probing:** `h(k, i) = (h(k) + c1*i + c2*i^2) % m`. Reduces primary clustering but can cause secondary clustering.
3. **Double hashing:** `h(k, i) = (h1(k) + i * h2(k)) % m`. Best distribution but more computation.

```python
class OpenAddressHashMap:
    EMPTY = None
    DELETED = object()  # tombstone

    def __init__(self, capacity=16):
        self.capacity = capacity
        self.size = 0
        self.keys = [self.EMPTY] * capacity
        self.values = [self.EMPTY] * capacity

    def _probe(self, key):
        idx = hash(key) % self.capacity
        while True:
            if self.keys[idx] is self.EMPTY or self.keys[idx] is self.DELETED:
                return idx, False
            if self.keys[idx] == key:
                return idx, True
            idx = (idx + 1) % self.capacity  # linear probing

    def put(self, key, value):
        if self.size / self.capacity > 0.5:
            self._resize()
        idx, found = self._probe(key)
        if not found:
            self.size += 1
        self.keys[idx] = key
        self.values[idx] = value

    def get(self, key):
        idx = hash(key) % self.capacity
        while self.keys[idx] is not self.EMPTY:
            if self.keys[idx] == key:
                return self.values[idx]
            idx = (idx + 1) % self.capacity
        raise KeyError(key)
```

---

### Q4. What is the load factor and why does it matter?

**Answer:**

The load factor is `alpha = n / m` where n is the number of entries and m is the number of buckets.

**For chaining:**
- Expected chain length = alpha.
- Average search time = O(1 + alpha).
- Works well even for alpha > 1 but degrades linearly.

**For open addressing:**
- Expected probes for successful search = (1/alpha) * ln(1/(1-alpha)).
- Expected probes for unsuccessful search = 1/(1-alpha).
- Performance degrades rapidly as alpha approaches 1.

| Load factor | Chaining (avg chain) | Open addressing (avg probes) |
|-------------|---------------------|------------------------------|
| 0.5 | 0.5 | 1.5 |
| 0.75 | 0.75 | 2.5 |
| 0.9 | 0.9 | 5.5 |
| 0.95 | 0.95 | 10.5 |

**In practice:**
- Java HashMap resizes at alpha = 0.75 (chaining).
- Python dict resizes at alpha = 2/3 (open addressing with perturbation).
- C++ unordered_map defaults to alpha = 1.0 (chaining).

---

### Q5. How does Python's dict work internally?

**Answer:**

Python's dict uses open addressing with a perturbation-based probing scheme. Key implementation details:

1. **Compact dict (Python 3.6+):** Separates the hash table indices from the key-value storage. The hash table stores indices into a dense key-value array, improving memory efficiency and preserving insertion order.

2. **Hash function:** Python uses SipHash-2-4 for strings (to prevent hash collision DoS attacks) and identity hash for small integers.

3. **Probing:** `next_index = (5 * index + perturb + 1) % table_size; perturb >>= 5`. This combines aspects of quadratic probing with additional mixing.

4. **Resize:** When load factor exceeds 2/3, the table doubles in size (or quadruples for small tables).

5. **Key sharing:** Class instances sharing the same set of attribute names share the key portion of their `__dict__`, saving memory significantly.

```python
# Python dict time complexities
d = {}
d[key] = value       # O(1) average, O(n) worst
value = d[key]        # O(1) average, O(n) worst
key in d              # O(1) average, O(n) worst
del d[key]            # O(1) average, O(n) worst
len(d)                # O(1)
d.keys()              # O(1) (view object)
list(d.keys())        # O(n)
```

---

### Q6. How do you handle hash collisions in practice?

**Answer:**

Beyond basic chaining and open addressing, modern hash tables use several techniques:

**Robin Hood hashing:** A variant of open addressing where elements with longer probe distances displace elements with shorter probe distances. This equalises probe lengths and reduces variance.

**Cuckoo hashing:** Uses two hash functions and two tables. Each key can be in exactly one of two positions. On collision, the existing element is "kicked out" to its alternative position. Provides O(1) worst-case lookups.

```python
class CuckooHashTable:
    def __init__(self, capacity=16):
        self.capacity = capacity
        self.table1 = [None] * capacity
        self.table2 = [None] * capacity

    def _h1(self, key):
        return hash(key) % self.capacity

    def _h2(self, key):
        return (hash(key) // self.capacity) % self.capacity

    def put(self, key, value):
        entry = (key, value)
        for _ in range(self.capacity):
            idx = self._h1(entry[0])
            if self.table1[idx] is None or self.table1[idx][0] == key:
                self.table1[idx] = entry
                return
            entry, self.table1[idx] = self.table1[idx], entry

            idx = self._h2(entry[0])
            if self.table2[idx] is None or self.table2[idx][0] == key:
                self.table2[idx] = entry
                return
            entry, self.table2[idx] = self.table2[idx], entry

        self._resize()
        self.put(*entry)
```

**Swiss table (used by Abseil, Rust):** Uses SIMD instructions to probe multiple slots simultaneously, achieving excellent cache performance.

---

### Q7. How do you design a hash set?

**Answer:**

A hash set stores unique keys without associated values. It is a simplified hash table.

```python
class HashSet:
    def __init__(self, capacity=1024):
        self.capacity = capacity
        self.buckets = [[] for _ in range(capacity)]

    def _hash(self, key: int) -> int:
        return key % self.capacity

    def add(self, key: int) -> None:
        idx = self._hash(key)
        if key not in self.buckets[idx]:
            self.buckets[idx].append(key)

    def remove(self, key: int) -> None:
        idx = self._hash(key)
        if key in self.buckets[idx]:
            self.buckets[idx].remove(key)

    def contains(self, key: int) -> bool:
        idx = self._hash(key)
        return key in self.buckets[idx]
```

Python's `set` is implemented similarly to `dict` but stores only keys. Operations: `add`, `remove`, `discard`, `in` — all O(1) average.

---

### Q8. How do you find the first non-repeating character in a string?

**Answer:**

Use a hash map to count frequencies, then scan for the first character with count 1.

```python
from collections import Counter

def first_unique_char(s: str) -> int:
    count = Counter(s)
    for i, char in enumerate(s):
        if count[char] == 1:
            return i
    return -1
```

Time: O(n). Space: O(1) since the alphabet size is bounded (at most 26 lowercase letters).

**Follow-up — streaming version (finding the first non-repeating character in a stream):**

```python
from collections import OrderedDict

class FirstUnique:
    def __init__(self):
        self.order = OrderedDict()
        self.seen = set()

    def add(self, char: str):
        if char in self.seen:
            self.order.pop(char, None)
        else:
            self.seen.add(char)
            self.order[char] = True

    def first_unique(self):
        if self.order:
            return next(iter(self.order))
        return None
```

---

### Q9. How do you find two numbers that sum to a target using a hash map?

**Answer:**

The classic Two Sum problem. For each number, check if its complement (target - num) is in the hash map.

```python
def two_sum(nums: list[int], target: int) -> list[int]:
    seen = {}
    for i, num in enumerate(nums):
        complement = target - num
        if complement in seen:
            return [seen[complement], i]
        seen[num] = i
    return []
```

Time: O(n). Space: O(n). One pass is sufficient because when we find a match, the complement was already stored.

---

### Q10. How do you check if two strings are isomorphic?

**Answer:**

Two strings are isomorphic if characters in s can be mapped to characters in t one-to-one.

```python
def is_isomorphic(s: str, t: str) -> bool:
    if len(s) != len(t):
        return False
    s_to_t = {}
    t_to_s = {}
    for cs, ct in zip(s, t):
        if cs in s_to_t:
            if s_to_t[cs] != ct:
                return False
        else:
            if ct in t_to_s:
                return False
            s_to_t[cs] = ct
            t_to_s[ct] = cs
    return True
```

Both mappings are needed to ensure the function is bijective (one-to-one and onto). Time: O(n). Space: O(k) where k is the alphabet size.

---

### Q11. How do you implement an LFU (Least Frequently Used) cache?

**Answer:**

LFU evicts the element with the lowest access frequency. On ties, evict the least recently used among the least frequent.

```python
from collections import defaultdict, OrderedDict

class LFUCache:
    def __init__(self, capacity: int):
        self.capacity = capacity
        self.min_freq = 0
        self.key_val = {}          # key -> value
        self.key_freq = {}         # key -> frequency
        self.freq_keys = defaultdict(OrderedDict)  # freq -> OrderedDict of keys

    def get(self, key: int) -> int:
        if key not in self.key_val:
            return -1
        self._update_freq(key)
        return self.key_val[key]

    def put(self, key: int, value: int) -> None:
        if self.capacity <= 0:
            return
        if key in self.key_val:
            self.key_val[key] = value
            self._update_freq(key)
            return
        if len(self.key_val) >= self.capacity:
            # Evict LFU (and LRU among ties)
            evict_key, _ = self.freq_keys[self.min_freq].popitem(last=False)
            del self.key_val[evict_key]
            del self.key_freq[evict_key]

        self.key_val[key] = value
        self.key_freq[key] = 1
        self.freq_keys[1][key] = None
        self.min_freq = 1

    def _update_freq(self, key: int):
        freq = self.key_freq[key]
        self.key_freq[key] = freq + 1
        del self.freq_keys[freq][key]
        if not self.freq_keys[freq]:
            del self.freq_keys[freq]
            if self.min_freq == freq:
                self.min_freq += 1
        self.freq_keys[freq + 1][key] = None
```

All operations are O(1). The key insight is using `OrderedDict` to maintain both frequency groups and insertion order within each group.

---

### Q12. What is consistent hashing and why is it used in distributed systems?

**Answer:**

Consistent hashing distributes keys across nodes in a way that minimises reassignment when nodes are added or removed.

**Standard hashing problem:** With `hash(key) % n` nodes, adding or removing a node changes almost every key's assignment (approximately n-1/n fraction of keys move).

**Consistent hashing:**
1. Map both keys and nodes to positions on a circular hash ring (0 to 2^32 - 1).
2. Each key is assigned to the first node found by walking clockwise from the key's position.
3. When a node is added, only keys between the new node and its predecessor are reassigned.
4. When a node is removed, only its keys move to the next node clockwise.

```python
import hashlib
from bisect import bisect_right

class ConsistentHash:
    def __init__(self, nodes=None, replicas=100):
        self.replicas = replicas
        self.ring = {}        # hash_value -> node
        self.sorted_keys = []
        if nodes:
            for node in nodes:
                self.add_node(node)

    def _hash(self, key: str) -> int:
        return int(hashlib.md5(key.encode()).hexdigest(), 16)

    def add_node(self, node: str) -> None:
        for i in range(self.replicas):
            h = self._hash(f"{node}:{i}")
            self.ring[h] = node
            self.sorted_keys.append(h)
        self.sorted_keys.sort()

    def remove_node(self, node: str) -> None:
        for i in range(self.replicas):
            h = self._hash(f"{node}:{i}")
            del self.ring[h]
            self.sorted_keys.remove(h)

    def get_node(self, key: str) -> str:
        if not self.ring:
            return None
        h = self._hash(key)
        idx = bisect_right(self.sorted_keys, h) % len(self.sorted_keys)
        return self.ring[self.sorted_keys[idx]]
```

**Virtual nodes (replicas)** ensure even distribution. Without them, nodes with few hash positions may get disproportionate load. Used by: DynamoDB, Cassandra, Memcached, CDNs.

---

### Q13. How do you find the longest consecutive sequence in an unsorted array?

**Answer:**

Use a hash set. For each number, check if it is the start of a sequence (num - 1 not in set). If so, count the length of the consecutive sequence starting from that number.

```python
def longest_consecutive(nums: list[int]) -> int:
    num_set = set(nums)
    max_len = 0

    for num in num_set:
        # Only start counting from the beginning of a sequence
        if num - 1 not in num_set:
            length = 1
            while num + length in num_set:
                length += 1
            max_len = max(max_len, length)

    return max_len
```

Time: O(n). Although there is a nested while loop, each number is visited at most twice (once in the outer loop, once in the while loop). Space: O(n).

---

### Q14. How do you implement a hash map that supports O(1) random access to a random element?

**Answer:**

Combine a hash map with a dynamic array. The hash map maps values to their indices in the array.

```python
import random

class RandomizedSet:
    def __init__(self):
        self.val_to_idx = {}
        self.values = []

    def insert(self, val: int) -> bool:
        if val in self.val_to_idx:
            return False
        self.val_to_idx[val] = len(self.values)
        self.values.append(val)
        return True

    def remove(self, val: int) -> bool:
        if val not in self.val_to_idx:
            return False
        idx = self.val_to_idx[val]
        last = self.values[-1]
        self.values[idx] = last
        self.val_to_idx[last] = idx
        self.values.pop()
        del self.val_to_idx[val]
        return True

    def get_random(self) -> int:
        return random.choice(self.values)
```

Insert, remove, and getRandom are all O(1). The trick for O(1) removal is swapping the target with the last element before popping.

---

### Q15. What is a Bloom filter and how does it relate to hashing?

**Answer:**

A Bloom filter is a space-efficient probabilistic data structure that tests whether an element is in a set. It can have false positives but never false negatives.

**Structure:** A bit array of m bits, initialised to 0, and k independent hash functions.

**Insert:** Hash the element with each of the k hash functions and set the corresponding bits to 1.

**Query:** Hash the element and check if all k bits are 1. If yes, "probably in set." If any bit is 0, "definitely not in set."

```python
import hashlib

class BloomFilter:
    def __init__(self, size: int, num_hashes: int):
        self.size = size
        self.num_hashes = num_hashes
        self.bits = [False] * size

    def _hashes(self, item: str) -> list[int]:
        results = []
        for i in range(self.num_hashes):
            h = hashlib.sha256(f"{item}{i}".encode()).hexdigest()
            results.append(int(h, 16) % self.size)
        return results

    def add(self, item: str) -> None:
        for h in self._hashes(item):
            self.bits[h] = True

    def might_contain(self, item: str) -> bool:
        return all(self.bits[h] for h in self._hashes(item))
```

**False positive rate:** approximately (1 - e^(-kn/m))^k where n is the number of inserted elements.

**Used in:** Databases (avoid disk lookups for non-existent keys), CDNs, spell checkers, network routers, cryptocurrency (Bitcoin SPV nodes).

---

### Q16. How do you find all duplicate subtrees in a binary tree?

**Answer:**

Serialize each subtree and use a hash map to count occurrences.

```python
from collections import defaultdict

def find_duplicate_subtrees(root) -> list:
    count = defaultdict(int)
    result = []

    def serialize(node) -> str:
        if not node:
            return "#"
        key = f"{node.val},{serialize(node.left)},{serialize(node.right)}"
        count[key] += 1
        if count[key] == 2:
            result.append(node)
        return key

    serialize(root)
    return result
```

Time: O(n^2) in the worst case due to string concatenation. Can be optimised to O(n) using hash-based IDs instead of string serialisation.

---

### Q17. How do you implement a hash map with expiring keys (TTL)?

**Answer:**

Store expiration timestamps alongside values and check on access.

```python
import time

class TTLHashMap:
    def __init__(self):
        self.store = {}  # key -> (value, expiry_time)

    def put(self, key, value, ttl_seconds: float) -> None:
        expiry = time.time() + ttl_seconds
        self.store[key] = (value, expiry)

    def get(self, key):
        if key not in self.store:
            return None
        value, expiry = self.store[key]
        if time.time() > expiry:
            del self.store[key]
            return None
        return value

    def cleanup(self) -> None:
        """Remove all expired keys (lazy cleanup)."""
        now = time.time()
        expired = [k for k, (_, exp) in self.store.items() if now > exp]
        for k in expired:
            del self.store[k]
```

**Active vs lazy expiration:** Redis uses a combination: lazy deletion on access plus periodic random sampling to proactively remove expired keys.

---

### Q18. What is perfect hashing and when is it useful?

**Answer:**

Perfect hashing guarantees O(1) worst-case lookups with no collisions. It requires knowing the key set in advance (static dictionary).

**FKS (Fredman-Koml\u00f3s-Szemer\u00e9di) perfect hashing:**
1. First level: Hash n keys into n buckets. Some buckets will have collisions.
2. Second level: For each bucket with k keys, use a table of size k^2 with a carefully chosen hash function that guarantees no collisions within that bucket.

The total space is O(n) in expectation because the sum of k_i^2 is O(n) when the first-level hash function is chosen well.

**Minimal perfect hashing:** Maps n keys to exactly {0, 1, ..., n-1} with no collisions and no gaps. Useful for compact static dictionaries where memory is critical.

**Use cases:** Compiler keyword tables, static configuration lookups, network routing tables.

---

### Q19. How do you detect if a linked list cycle exists using hashing?

**Answer:**

Store visited node references in a hash set. If we encounter a node already in the set, a cycle exists.

```python
def has_cycle_hash(head) -> bool:
    seen = set()
    curr = head
    while curr:
        if id(curr) in seen:
            return True
        seen.add(id(curr))
        curr = curr.next
    return False
```

Time: O(n). Space: O(n). This is simpler than Floyd's algorithm but uses O(n) extra space. Floyd's tortoise-and-hare approach achieves the same result in O(1) space.

---

### Q20. How do you count distinct elements in a sliding window?

**Answer:**

Maintain a hash map of element frequencies within the window. Update as the window slides.

```python
def distinct_in_window(nums: list[int], k: int) -> list[int]:
    if k > len(nums):
        return []

    freq = {}
    result = []

    # Build initial window
    for i in range(k):
        freq[nums[i]] = freq.get(nums[i], 0) + 1

    result.append(len(freq))

    # Slide the window
    for i in range(k, len(nums)):
        # Add new element
        freq[nums[i]] = freq.get(nums[i], 0) + 1
        # Remove old element
        old = nums[i - k]
        freq[old] -= 1
        if freq[old] == 0:
            del freq[old]
        result.append(len(freq))

    return result
```

Time: O(n). Space: O(k). Each slide operation is O(1) amortised.
