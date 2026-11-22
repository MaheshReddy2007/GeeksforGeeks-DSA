## 01. Smallest Window with All

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/smallest-window-in-a-string-containing-all-the-characters-of-another-string-1587115621/1)

### Problem Description

**Task:** Given two strings s and p, find the smallest substring in s consisting of all the characters (including duplicates) of the string p. Return empty string in case no such substring is present. If there are multiple such substring of the same length found, return the one with the least starting index.Examples:Input: s = "timetopractice", p = "toc"

#### Examples

##### Example 1

- **Output:**
```text
"toprac"
```
- **Explanation:** "toprac" is the smallest substring in which "toc" can be found.

##### Example 2

- **Input:**
```text
s = "zoomlazapzo", p = "oza"
```
- **Output:**
```text
""
```
- **Explanation:** No substring is present containing all characters of p.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-22 14:31:48
- **Status:** Correct
- **Marks:** 8

```java
class Solution {
    public String minWindow(String s, String t) {
        if (t.isEmpty() || s.isEmpty()) {
            return "";
        }
        HashMap<Character, Integer> tMap = new HashMap<>();
        HashMap<Character, Integer> sMap = new HashMap<>();
        for (int i = 0; i < t.length(); i++) {
            tMap.put(t.charAt(i), tMap.getOrDefault(t.charAt(i), 0) + 1);
        }
        String result = "";
        int left = 0, tracker = t.length();
        for (int right = 0; right < s.length(); right++) {
            char ch = s.charAt(right);
            if (tMap.containsKey(ch) && tMap.get(ch) > sMap.getOrDefault(ch, 0)) {
                tracker--;
            }
            sMap.put(ch, sMap.getOrDefault(ch, 0) + 1);
            while (tracker == 0) {
                if (result.isEmpty() || right - left + 1 < result.length()) {
                    result = s.substring(left, right + 1);
                }
                char leftChar = s.charAt(left);

                sMap.put(leftChar, sMap.get(leftChar) - 1);

                if (tMap.containsKey(leftChar) && tMap.get(leftChar) > sMap.get(leftChar)) {
                    tracker++;
                }

                left++;
            }
        }
        return result;
    }
}
```

*Generated on: 11/22/2026, 2:32:13 PM*