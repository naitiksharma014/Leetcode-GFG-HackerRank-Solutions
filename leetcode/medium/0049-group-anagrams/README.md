# Group Anagrams

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

Given an array of strings `strs`, group the anagrams together. You can return the answer in **any order**.

 

Original
Java
 **Example 1:** 

 **Input:** strs = ["eat","tea","tan","ate","nat","bat"]

 **Output:** [["bat"],["nat","tan"],["ate","eat","tea"]]

 **Explanation:** 

- There is no string in strs that can be rearranged to form `"bat"`.
- The strings `"nat"` and `"tan"` are anagrams as they can be rearranged to form each other.
- The strings `"ate"`, `"eat"`, and `"tea"` are anagrams as they can be rearranged to form each other.

 **Example 2:** 

 **Input:** strs = [""]

 **Output:** [[""]]

 **Example 3:** 

 **Input:** strs = ["a"]

 **Output:** [["a"]]

 

 **Constraints:** 

- `1 <= strs.length <= 104`
- `0 <= strs[i].length <= 100`
- `strs[i]` consists of lowercase English letters.

## Solution

**Language:** Java  
**Runtime:** 7 ms (beats 84.92%)  
**Memory:** 49.3 MB (beats 39.37%)  
**Submitted:** 2026-12-29T09:39:17.812Z  

```java
        for(String str: strs) {

        Map<String, List<String>> map = new HashMap<>();
        int n = strs.length;

            char[] arr = str.toCharArray();
            Arrays.sort(arr);

            String word = new String(arr);

    public List<List<String>> groupAnagrams(String[] strs) {
// TC: O(N * K log K)
class Solution {

            if(!map.containsKey(word)) {

```

---

[View on LeetCode](https://leetcode.com/problems/group-anagrams/)