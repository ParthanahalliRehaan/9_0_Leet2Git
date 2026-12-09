# Find the Index of the First Occurrence in a String

**Difficulty:** Easy
**Data Structures / Topics:** Two Pointers, String, String Matching, Z Algorithm, Knuth–Morris–Pratt Algorithm, Boyer–Moore String-Search Algorithm
**Language submitted:** cpp
**Solved on:** 2026-12-08T17:00:06.000Z

## Problem

Given two strings needle and haystack, return the index of the first occurrence of needle in haystack, or -1 if needle is not part of haystack.

 
Example 1:


Input: haystack = &quot;sadbutsad&quot;, needle = &quot;sad&quot;
Output: 0
Explanation: &quot;sad&quot; occurs at index 0 and 6.
The first occurrence is at index 0, so we return 0.


Example 2:


Input: haystack = &quot;leetcode&quot;, needle = &quot;leeto&quot;
Output: -1
Explanation: &quot;leeto&quot; did not occur in &quot;leetcode&quot;, so we return -1.


 
Constraints:


	1 <= haystack.length, needle.length <= 104
	haystack and needle consist of only lowercase English characters.

## Solution

```cpp
// PASTE: your actual accepted solution here
```

## Alternative Approaches

_PASTE: LLM-generated alternatives here, or fill manually._

## Reasoning

_PASTE: LLM output here, or fill manually._

## Data Structure / Algorithm Behind This

_PASTE: LLM output here, or fill manually._

---
<details>
<summary>LLM Prompt (click to expand)</summary>

```
Solve the following LeetCode problem in cpp.

Problem: Find the Index of the First Occurrence in a String (Difficulty: Easy)
Topics: Two Pointers, String, String Matching, Z Algorithm, Knuth–Morris–Pratt Algorithm, Boyer–Moore String-Search Algorithm

Given two strings needle and haystack, return the index of the first occurrence of needle in haystack, or -1 if needle is not part of haystack.

 
Example 1:


Input: haystack = &quot;sadbutsad&quot;, needle = &quot;sad&quot;
Output: 0
Explanation: &quot;sad&quot; occurs at index 0 and 6.
The first occurrence is at index 0, so we return 0.


Example 2:


Input: haystack = &quot;leetcode&quot;, needle = &quot;leeto&quot;
Output: -1
Explanation: &quot;leeto&quot; did not occur in &quot;leetcode&quot;, so we return -1.


 
Constraints:


	1 <= haystack.length, needle.length <= 104
	haystack and needle consist of only lowercase English characters.

Provide your answer in exactly this structure:
1. Optimal Solution (code block, cpp)
2. Any alternative/brute-force approaches worth mentioning (code block, brief)
3. Reasoning — why this approach, what makes it correct, what's the complexity
4. Core Data Structure / Algorithm — name it explicitly and explain why it fits this problem
```

</details>
