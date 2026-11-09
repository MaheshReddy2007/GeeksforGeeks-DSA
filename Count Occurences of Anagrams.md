## 01. Count Occurences of Anagrams

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-occurences-of-anagrams5839/1)

### Problem Description

**Task:** Given a word pat and a text txt. Return the count of the occurrences of anagrams of the word in the text.Example 1:Input: txt = "forxxorfxdofr", pat = "for"

#### Examples

##### Example 1

- **Output:**
```text
3
```
- **Explanation:** for, orf and ofr appears in the txt, hence answer is 3.

##### Example 2

- **Input:**
```text
txt = "aabaabaa", pat = "aaba"
```
- **Output:**
```text
4
```
- **Explanation:** aaba is present 4 times in txt.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-09 07:54:47
- **Status:** Correct
- **Marks:** 4

```java
class Solution {

    int search(String pat, String txt) {
        // code here
       int count = 0;
               HashMap<Character,Integer> map1 = new HashMap<>();
               HashMap<Character,Integer> map2 = new HashMap<>();
               for(int i=0;i<pat.length();i++)
               {
                   map1.put(pat.charAt(i),map1.getOrDefault(pat.charAt(i),0)+1);
               }
               int left = 0,k = pat.length(),currentSize=0;
               for(int right=0;right<txt.length();right++)
               {
                   map2.put(txt.charAt(right),map2.getOrDefault(txt.charAt(right),0)+1);
                   currentSize++;
                   while(currentSize>k)
                   {
                       map2.put(txt.charAt(left),map2.get(txt.charAt(left))-1);
                       if(map2.get(txt.charAt(left)) == 0)
                       {
                           map2.remove(txt.charAt(left));
                       }
                       left++;
                       currentSize--;
                   }
                   if(map1.equals(map2))
                   {
                       count++;
                   }
               }
               return count;
    }
}
```

*Generated on: 11/9/2026, 7:55:33 AM*