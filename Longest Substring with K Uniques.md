## 01. Longest Substring with K Uniques

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/longest-k-unique-characters-substring0853/1)

### Problem Description

**Task:** You are given a string s consisting only lowercase alphabets and an integer k. Your task is to find the length of the longest substring that contains exactly k distinct characters.Note : If no such substring exists, return -1. Examples:Input: s = "aabacbebebe", k = 3

#### Examples

##### Example 1

- **Output:**
```text
7
```
- **Explanation:** The longest substring with exactly 3 distinct characters is "cbebebe", which includes 'c', 'b', and 'e'.

##### Example 2

- **Input:**
```text
s = "aaaa", k = 2
```
- **Output:**
```text
7
```
- **Explanation:** The entire string "aabaaab" has exactly 2 unique characters 'a' and 'b', making it the longest valid substring.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-10 22:39:27
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
	public int longestKSubstr(String s, int k) {
		// code here
		HashMap<Character, Integer> map = new HashMap<>();
		int maxLength = 0, left = 0;
		for (int right = 0; right<s.length(); right++)
			{
			char ch = s.charAt(right);
			map.put(ch, map.getOrDefault(ch, 0) + 1);
			while (map.size()>k)
				{
				map.put(s.charAt(left), map.get(s.charAt(left)) - 1);
				if (map.get(s.charAt(left)) == 0)
					{
					map.remove(s.charAt(left));
				}
				left++;
			}
			if (map.size() == k) {
				maxLength = Math.max(maxLength, right - left + 1);
			}
		}
		return maxLength == 0 ? -1:maxLength;
	}
}
```

*Generated on: 11/10/2026, 10:39:57 PM*