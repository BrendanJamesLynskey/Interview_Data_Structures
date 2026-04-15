# Strings

## Overview

Strings are sequences of characters that appear in nearly every coding interview. This section covers string manipulation, pattern matching, encoding schemes, and common algorithmic patterns including palindromes, anagrams, and substring search.

---

### Q1. How are strings represented in memory and what are the implications?

**Answer:**

String representation varies by language:

- **Python:** Strings are immutable sequences of Unicode code points. Internally, Python uses a compact representation: Latin-1 (1 byte per char), UCS-2 (2 bytes), or UCS-4 (4 bytes) depending on the widest character. String concatenation in a loop creates a new string each time, making it O(n^2) for n concatenations.

- **C:** Null-terminated arrays of `char` (bytes). Length requires O(n) traversal. Buffer overflows are a constant risk.

- **Java:** Immutable `char[]` (UTF-16). Since Java 9, compact strings use `byte[]` with a flag for Latin-1 vs UTF-16.

- **C++:** `std::string` is a mutable, null-terminated dynamic array. Small String Optimization (SSO) stores short strings inline (typically up to 22 bytes) without heap allocation.

**Key implications for interviews:**
1. Immutability in Python/Java means string building should use a list/StringBuilder.
2. Unicode awareness matters: `len("cafe\u0301")` is 5, not 4 (the accent is a combining character).
3. Comparison is O(n) in the worst case because the entire content must be compared.

```python
# Inefficient: O(n^2) due to immutable string concatenation
result = ""
for char in text:
    result += char  # Creates new string each time

# Efficient: O(n)
parts = []
for char in text:
    parts.append(char)
result = "".join(parts)
```

---

### Q2. How do you check if two strings are anagrams of each other?

**Answer:**

Two strings are anagrams if they contain exactly the same characters with the same frequencies.

**Approach 1 — Character counting (O(n) time, O(1) space for fixed alphabet):**

```python
from collections import Counter

def is_anagram(s: str, t: str) -> bool:
    if len(s) != len(t):
        return False
    return Counter(s) == Counter(t)
```

**Approach 2 — Manual counting without Counter:**

```python
def is_anagram(s: str, t: str) -> bool:
    if len(s) != len(t):
        return False
    count = [0] * 26  # assuming lowercase English letters
    for i in range(len(s)):
        count[ord(s[i]) - ord('a')] += 1
        count[ord(t[i]) - ord('a')] -= 1
    return all(c == 0 for c in count)
```

**Approach 3 — Sorting (O(n log n) time):**
```python
def is_anagram(s: str, t: str) -> bool:
    return sorted(s) == sorted(t)
```

The counting approach is preferred for interviews because it is O(n) and clearly demonstrates understanding of the problem. Sorting is simpler to write but slower.

---

### Q3. How do you find the longest palindromic substring?

**Answer:**

**Expand around centre — O(n^2) time, O(1) space:**

A palindrome mirrors around its centre. There are 2n - 1 possible centres (n for single characters, n - 1 for gaps between characters). For each centre, expand outwards while characters match.

```python
def longest_palindrome(s: str) -> str:
    if not s:
        return ""
    start, max_len = 0, 1

    def expand(left: int, right: int) -> None:
        nonlocal start, max_len
        while left >= 0 and right < len(s) and s[left] == s[right]:
            if right - left + 1 > max_len:
                start = left
                max_len = right - left + 1
            left -= 1
            right += 1

    for i in range(len(s)):
        expand(i, i)      # odd-length palindromes
        expand(i, i + 1)  # even-length palindromes

    return s[start:start + max_len]
```

**Manacher's algorithm — O(n) time:** Exploits the symmetry of palindromes to avoid redundant expansions. It maintains an array of palindrome radii and uses previously computed results to skip work. This is rarely expected in interviews but demonstrates deep knowledge.

---

### Q4. How do you check if a string is a valid palindrome considering only alphanumeric characters?

**Answer:**

Use two pointers from opposite ends, skipping non-alphanumeric characters.

```python
def is_palindrome(s: str) -> bool:
    left, right = 0, len(s) - 1
    while left < right:
        while left < right and not s[left].isalnum():
            left += 1
        while left < right and not s[right].isalnum():
            right -= 1
        if s[left].lower() != s[right].lower():
            return False
        left += 1
        right -= 1
    return True
```

Time: O(n). Space: O(1). This is cleaner and more efficient than filtering the string first (`''.join(c for c in s if c.isalnum()).lower()`) which creates a new string.

---

### Q5. Explain the KMP (Knuth-Morris-Pratt) string matching algorithm.

**Answer:**

KMP finds all occurrences of a pattern P in a text T in O(n + m) time where n = len(T) and m = len(P). The key insight is precomputing a failure function (also called the prefix table or partial match table) that tells us how far back in the pattern we can skip when a mismatch occurs.

**Failure function:** `fail[i]` = length of the longest proper prefix of P[0..i] that is also a suffix of P[0..i].

```python
def kmp_search(text: str, pattern: str) -> list[int]:
    n, m = len(text), len(pattern)
    if m == 0:
        return []

    # Build failure function
    fail = [0] * m
    j = 0
    for i in range(1, m):
        while j > 0 and pattern[i] != pattern[j]:
            j = fail[j - 1]
        if pattern[i] == pattern[j]:
            j += 1
        fail[i] = j

    # Search
    matches = []
    j = 0
    for i in range(n):
        while j > 0 and text[i] != pattern[j]:
            j = fail[j - 1]
        if text[i] == pattern[j]:
            j += 1
        if j == m:
            matches.append(i - m + 1)
            j = fail[j - 1]

    return matches
```

**Why O(n + m):** Building the failure function is O(m). During the search phase, although there is a while loop, the total number of times j is decremented across all iterations is bounded by the number of times it is incremented, which is at most n. Therefore the search is O(n).

---

### Q6. How does the Rabin-Karp algorithm work for string matching?

**Answer:**

Rabin-Karp uses a rolling hash to compare the pattern hash with substring hashes in the text. When hashes match, it performs a character-by-character comparison to confirm (avoiding false positives from hash collisions).

```python
def rabin_karp(text: str, pattern: str) -> list[int]:
    n, m = len(text), len(pattern)
    if m > n:
        return []

    base = 256
    mod = 10**9 + 7
    h = pow(base, m - 1, mod)  # base^(m-1) mod p

    # Compute initial hashes
    p_hash = 0
    t_hash = 0
    for i in range(m):
        p_hash = (p_hash * base + ord(pattern[i])) % mod
        t_hash = (t_hash * base + ord(text[i])) % mod

    matches = []
    for i in range(n - m + 1):
        if p_hash == t_hash:
            if text[i:i + m] == pattern:  # confirm match
                matches.append(i)
        if i < n - m:
            # Roll the hash: remove leading char, add trailing char
            t_hash = (t_hash - ord(text[i]) * h) * base + ord(text[i + m])
            t_hash %= mod

    return matches
```

Average case O(n + m), worst case O(nm) if there are many hash collisions. Rabin-Karp is particularly useful for multi-pattern search: compute the hash of each pattern and store in a set, then roll one hash over the text and check membership.

---

### Q7. How do you group anagrams from a list of strings?

**Answer:**

Two approaches: sort each string as a key, or use a character count tuple as a key.

```python
from collections import defaultdict

# Approach 1: Sorted string as key — O(n * k log k)
def group_anagrams(strs: list[str]) -> list[list[str]]:
    groups = defaultdict(list)
    for s in strs:
        key = ''.join(sorted(s))
        groups[key].append(s)
    return list(groups.values())

# Approach 2: Character count as key — O(n * k)
def group_anagrams_v2(strs: list[str]) -> list[list[str]]:
    groups = defaultdict(list)
    for s in strs:
        count = [0] * 26
        for c in s:
            count[ord(c) - ord('a')] += 1
        groups[tuple(count)].append(s)
    return list(groups.values())
```

The count-based approach avoids the O(k log k) sorting cost per string but creates longer keys. In practice, for short strings (typical in interviews), sorting is fine.

---

### Q8. How do you find the longest common substring of two strings?

**Answer:**

**Dynamic programming — O(nm) time and space:**

Build a 2D table where `dp[i][j]` = length of the longest common suffix of `s1[0..i-1]` and `s2[0..j-1]`.

```python
def longest_common_substring(s1: str, s2: str) -> str:
    m, n = len(s1), len(s2)
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    max_len = 0
    end_idx = 0

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if s1[i - 1] == s2[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
                if dp[i][j] > max_len:
                    max_len = dp[i][j]
                    end_idx = i
            # else dp[i][j] remains 0

    return s1[end_idx - max_len:end_idx]
```

Note the distinction from longest common subsequence (LCS): substring requires contiguity, subsequence does not. LCS uses a different recurrence: `dp[i][j] = dp[i-1][j-1] + 1` if characters match, else `max(dp[i-1][j], dp[i][j-1])`.

---

### Q9. How do you implement string compression?

**Answer:**

Replace consecutive repeated characters with the character followed by the count. Only use the compressed version if it is shorter.

```python
def compress(s: str) -> str:
    if not s:
        return s
    result = []
    count = 1
    for i in range(1, len(s)):
        if s[i] == s[i - 1]:
            count += 1
        else:
            result.append(s[i - 1])
            if count > 1:
                result.append(str(count))
            count = 1
    result.append(s[-1])
    if count > 1:
        result.append(str(count))
    compressed = ''.join(result)
    return compressed if len(compressed) < len(s) else s
```

**In-place variant (LeetCode 443):** Modify the input array and return the new length. Use a read pointer and a write pointer.

---

### Q10. How do you find the minimum window substring containing all characters of a target?

**Answer:**

This is a classic sliding window problem. Maintain a window that contains all characters of t, then try to shrink it.

```python
from collections import Counter

def min_window(s: str, t: str) -> str:
    if not t or not s:
        return ""

    need = Counter(t)
    have = {}
    formed = 0
    required = len(need)

    left = 0
    min_len = float('inf')
    min_start = 0

    for right in range(len(s)):
        char = s[right]
        have[char] = have.get(char, 0) + 1

        if char in need and have[char] == need[char]:
            formed += 1

        while formed == required:
            # Update minimum window
            if right - left + 1 < min_len:
                min_len = right - left + 1
                min_start = left

            # Shrink from left
            left_char = s[left]
            have[left_char] -= 1
            if left_char in need and have[left_char] < need[left_char]:
                formed -= 1
            left += 1

    return "" if min_len == float('inf') else s[min_start:min_start + min_len]
```

Time: O(|s| + |t|). Space: O(|s| + |t|). Each character is visited at most twice (once by right, once by left).

---

### Q11. How do you convert between different number bases using string manipulation?

**Answer:**

```python
def int_to_base(num: int, base: int) -> str:
    if num == 0:
        return "0"
    digits = "0123456789ABCDEF"
    negative = num < 0
    num = abs(num)
    result = []
    while num:
        result.append(digits[num % base])
        num //= base
    if negative:
        result.append('-')
    return ''.join(reversed(result))

def base_to_int(s: str, base: int) -> int:
    return int(s, base)  # Python built-in

# Manual implementation
def base_to_int_manual(s: str, base: int) -> int:
    digits = "0123456789ABCDEF"
    result = 0
    for char in s.upper():
        result = result * base + digits.index(char)
    return result
```

Common interview variant: convert from one arbitrary base to another. Convert to base 10 first, then to the target base.

---

### Q12. How do you implement `atoi` (string to integer conversion)?

**Answer:**

Handle whitespace, sign, overflow, and invalid characters.

```python
def my_atoi(s: str) -> int:
    INT_MAX = 2**31 - 1
    INT_MIN = -2**31

    i = 0
    n = len(s)

    # Skip whitespace
    while i < n and s[i] == ' ':
        i += 1

    if i == n:
        return 0

    # Handle sign
    sign = 1
    if s[i] == '+':
        i += 1
    elif s[i] == '-':
        sign = -1
        i += 1

    # Parse digits
    result = 0
    while i < n and s[i].isdigit():
        digit = int(s[i])
        # Check for overflow before multiplying
        if result > (INT_MAX - digit) // 10:
            return INT_MAX if sign == 1 else INT_MIN
        result = result * 10 + digit
        i += 1

    return sign * result
```

---

### Q13. How do you find all permutations of a string?

**Answer:**

Use backtracking. For a string of length n with all unique characters, there are n! permutations.

```python
def permutations(s: str) -> list[str]:
    result = []
    chars = list(s)

    def backtrack(start: int) -> None:
        if start == len(chars):
            result.append(''.join(chars))
            return
        seen = set()
        for i in range(start, len(chars)):
            if chars[i] in seen:  # skip duplicates
                continue
            seen.add(chars[i])
            chars[start], chars[i] = chars[i], chars[start]
            backtrack(start + 1)
            chars[start], chars[i] = chars[i], chars[start]

    backtrack(0)
    return result
```

Time: O(n! * n). The `seen` set handles duplicate characters without requiring the input to be sorted.

---

### Q14. How do you check if one string is a rotation of another?

**Answer:**

String `s2` is a rotation of `s1` if and only if `s2` is a substring of `s1 + s1` (and they have equal length).

```python
def is_rotation(s1: str, s2: str) -> bool:
    if len(s1) != len(s2):
        return False
    return s2 in (s1 + s1)
```

**Why it works:** If `s1 = "abcde"`, then `s1 + s1 = "abcdeabcde"`. Any rotation (e.g., "cdeab") will appear as a contiguous substring. The `in` operator uses an efficient substring search algorithm internally.

---

### Q15. How do you decode a run-length encoded string like "3[a2[c]]"?

**Answer:**

Use a stack to handle nested encodings. Push characters onto the stack until we encounter a closing bracket, then decode the innermost group.

```python
def decode_string(s: str) -> str:
    stack = []
    current_num = 0
    current_str = []

    for char in s:
        if char.isdigit():
            current_num = current_num * 10 + int(char)
        elif char == '[':
            stack.append((''.join(current_str), current_num))
            current_str = []
            current_num = 0
        elif char == ']':
            prev_str, num = stack.pop()
            current_str = list(prev_str + ''.join(current_str) * num)
        else:
            current_str.append(char)

    return ''.join(current_str)
```

Time: O(n * max_k) where max_k is the maximum nesting depth multiplied by repetition count. Space: O(n) for the stack.

---

### Q16. How do you find the longest palindromic subsequence?

**Answer:**

Unlike longest palindromic substring (which requires contiguity), the subsequence version uses dynamic programming. `dp[i][j]` = length of the longest palindromic subsequence in `s[i..j]`.

```python
def longest_palindrome_subseq(s: str) -> int:
    n = len(s)
    dp = [[0] * n for _ in range(n)]

    for i in range(n):
        dp[i][i] = 1

    for length in range(2, n + 1):
        for i in range(n - length + 1):
            j = i + length - 1
            if s[i] == s[j]:
                dp[i][j] = dp[i + 1][j - 1] + 2
            else:
                dp[i][j] = max(dp[i + 1][j], dp[i][j - 1])

    return dp[0][n - 1]
```

Time: O(n^2). Space: O(n^2), reducible to O(n) since each row depends only on the row below.

---

### Q17. What is the difference between ASCII, UTF-8, and UTF-16?

**Answer:**

**ASCII:** 7-bit encoding, 128 characters (0-127). Covers English letters, digits, and control characters. One byte per character.

**UTF-8:** Variable-length encoding for all Unicode code points. Uses 1 to 4 bytes per character. ASCII-compatible: code points 0-127 use a single byte identical to ASCII. Most common encoding on the web.

| Code point range | Byte 1 | Byte 2 | Byte 3 | Byte 4 |
|-----------------|--------|--------|--------|--------|
| U+0000-U+007F | 0xxxxxxx | | | |
| U+0080-U+07FF | 110xxxxx | 10xxxxxx | | |
| U+0800-U+FFFF | 1110xxxx | 10xxxxxx | 10xxxxxx | |
| U+10000-U+10FFFF | 11110xxx | 10xxxxxx | 10xxxxxx | 10xxxxxx |

**UTF-16:** Variable-length encoding using 2 or 4 bytes. Code points in the Basic Multilingual Plane (U+0000-U+FFFF) use 2 bytes. Code points above U+FFFF use surrogate pairs (4 bytes). Used internally by Java and JavaScript.

**Interview relevance:** When counting "characters" in a string, clarify whether you mean bytes, code units, or code points. `len()` in Python counts code points, `strlen()` in C counts bytes.

---

### Q18. How do you implement a basic regular expression matcher?

**Answer:**

Support `.` (any character) and `*` (zero or more of the preceding character).

```python
def is_match(s: str, p: str) -> bool:
    m, n = len(s), len(p)
    dp = [[False] * (n + 1) for _ in range(m + 1)]
    dp[0][0] = True

    # Handle patterns like a*, a*b*, etc. matching empty string
    for j in range(2, n + 1):
        if p[j - 1] == '*':
            dp[0][j] = dp[0][j - 2]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if p[j - 1] == '*':
                # Zero occurrences of preceding char
                dp[i][j] = dp[i][j - 2]
                # One or more occurrences
                if p[j - 2] == '.' or p[j - 2] == s[i - 1]:
                    dp[i][j] = dp[i][j] or dp[i - 1][j]
            elif p[j - 1] == '.' or p[j - 1] == s[i - 1]:
                dp[i][j] = dp[i - 1][j - 1]

    return dp[m][n]
```

Time: O(mn). Space: O(mn). This is a classic DP problem where the recurrence handles the `*` operator by choosing between zero matches (`dp[i][j-2]`) or one more match (`dp[i-1][j]`).

---

### Q19. How do you find the longest substring with at most k distinct characters?

**Answer:**

Use a sliding window with a hash map tracking character frequencies.

```python
def longest_k_distinct(s: str, k: int) -> int:
    if k == 0:
        return 0
    char_count = {}
    left = 0
    max_len = 0
    for right in range(len(s)):
        char_count[s[right]] = char_count.get(s[right], 0) + 1
        while len(char_count) > k:
            char_count[s[left]] -= 1
            if char_count[s[left]] == 0:
                del char_count[s[left]]
            left += 1
        max_len = max(max_len, right - left + 1)
    return max_len
```

Time: O(n). Space: O(k). This generalises the "longest substring without repeating characters" problem (which is the special case where the window condition is that all characters are unique).

---

### Q20. How do you multiply two numbers represented as strings?

**Answer:**

Simulate long multiplication digit by digit. The product of an m-digit number and an n-digit number has at most m + n digits.

```python
def multiply(num1: str, num2: str) -> str:
    if num1 == "0" or num2 == "0":
        return "0"

    m, n = len(num1), len(num2)
    result = [0] * (m + n)

    for i in range(m - 1, -1, -1):
        for j in range(n - 1, -1, -1):
            mul = (ord(num1[i]) - ord('0')) * (ord(num2[j]) - ord('0'))
            p1, p2 = i + j, i + j + 1
            total = mul + result[p2]
            result[p2] = total % 10
            result[p1] += total // 10

    # Remove leading zeros
    start = 0
    while start < len(result) - 1 and result[start] == 0:
        start += 1

    return ''.join(str(d) for d in result[start:])
```

Time: O(m * n). This avoids integer overflow issues that arise with very large numbers and is the approach expected in interviews.
