## 01. Palindrome Number

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/palindrome0746/1)

### Problem Description

**Task:** You are given an integer n. Your task is to find if it is a palindrome. Examples:Input: n = 555

#### Examples

##### Example 1

- **Output:**
```text
trueExplanation: if number is palindrome, mainly ignore sign.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(d), d is number of digits in nAuxiliary Space: O(1)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-20 21:52:28
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    static boolean paliCheck(String n,int left,int right)
    {
        if(left>=right)
        {
            return true;
        }
        if(n.charAt(left) != n.charAt(right)) return false;
        return paliCheck(n,left+1,right-1);
    }
    public boolean isPalindrome(int n) {
        // code here
        n = Math.abs(n);
        String str = String.valueOf(n);
        return paliCheck(str,0,str.length()-1);
    }
}
```

*Generated on: 10/20/2026, 9:53:55 PM*