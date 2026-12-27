# Search Suggestions System

![Difficulty](https://img.shields.io/badge/Difficulty-Medium-yellow)

## Problem

You are given an array of strings `products` and a string `searchWord`.

Design a system that suggests at most three product names from `products` after each character of `searchWord` is typed. Suggested products should have common prefix with `searchWord`. If there are more than three products with a common prefix return the three lexicographically minimums products.

Return *a list of lists of the suggested products after each character of* `searchWord` *is typed*.

 

Original
Java
 **Example 1:** 

```
Input: products = ["mobile","mouse","moneypot","monitor","mousepad"], searchWord = "mouse"
Output: [["mobile","moneypot","monitor"],["mobile","moneypot","monitor"],["mouse","mousepad"],["mouse","mousepad"],["mouse","mousepad"]]
Explanation: products sorted lexicographically = ["mobile","moneypot","monitor","mouse","mousepad"].
After typing m and mo all products match and we show user ["mobile","moneypot","monitor"].
After typing mou, mous and mouse the system suggests ["mouse","mousepad"].

```

 **Example 2:** 

```
Input: products = ["havana"], searchWord = "havana"
Output: [["havana"],["havana"],["havana"],["havana"],["havana"],["havana"]]
Explanation: The only word "havana" will be always suggested while typing the search word.

```

 

 **Constraints:** 

- `1 <= products.length <= 1000`
- `1 <= products[i].length <= 3000`
- `1 <= sum(products[i].length) <= 2 * 104`
- All the strings of `products` are **unique**.
- `products[i]` consists of lowercase English letters.
- `1 <= searchWord.length <= 1000`
- `searchWord` consists of lowercase English letters.

## Solution

**Language:** Java  
**Runtime:** 17 ms (beats 63.54%)  
**Memory:** 51.6 MB (beats 26.48%)  
**Submitted:** 2026-12-27T16:11:26.866Z  

```java
class Solution {
    class Node {
        Node[] children = new Node[26];
        List<String> suggestions = new ArrayList<>();
    }

    Node root = new Node();

    public List<List<String>> suggestedProducts(String[] products, String searchWord) {
        Arrays.sort(products);

        // Build Trie
        for(String word: products) {

            Node curr = root;

            for(char ch: word.toCharArray()) {

                int idx = ch - 'a';

                if(curr.children[idx] == null) {
                    curr.children[idx] = new Node();
                }

                curr = curr.children[idx];

                if(curr.suggestions.size() < 3) {
                    curr.suggestions.add(word);
                }
            }
        }

        // Search Trie
        List<List<String>> ans = new ArrayList<>();
        Node curr = root;

        for(char ch: searchWord.toCharArray()) {

            int idx = ch - 'a';

            if(curr != null) {
                curr = curr.children[idx];
            }

            if(curr == null) {
                ans.add(new ArrayList<>());
            } else {
                ans.add(curr.suggestions);
            }
        }

        return ans;   
    }
}
```

---

[View on LeetCode](https://leetcode.com/problems/search-suggestions-system/)