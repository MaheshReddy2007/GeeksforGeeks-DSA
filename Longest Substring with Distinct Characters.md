## 01. Longest Substring with Distinct Characters

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/longest-distinct-characters-in-string5848/1)

### Problem Description

**Task:** Given a string s, find the length of the longest substring with all distinct characters.

#### Examples

##### Example 1

- **Input:**
```text
s = "geeksforgeeks"
```
- **Output:**
```text
7
```
- **Explanation:** "eksforg" is the longest substring with all distinct characters.

##### Example 2

- **Input:**
```text
s = "aaa"
```
- **Output:**
```text
1
```
- **Explanation:** "a" is the longest substring with all distinct characters.

##### Example 3

- **Input:**
```text
s = "abcdefabcbb"
```
- **Output:**
```text
6
```
- **Explanation:** The longest substring with all distinct characters is "abcdef", which has a length of 6.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-09 10:16:24
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int longestUniqueSubstr(String s) {
        // code here
        HashMap<Character,Integer> map = new HashMap<>();
        int maxLength = 0, left = 0;
        for(int right =0;right<s.length();right++)
        {
            char ch = s.charAt(right);
            if(map.containsKey(ch))
            {
                left = Math.max(left,map.get(ch)+1);
            }
            map.put(ch,right);
            maxLength = Math.max(maxLength,right-left+1);
        }
        return maxLength;
    }
}
```

*Generated on: 11/9/2026, 10:16:55 AM*