## 01. Max Same Consecutive

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/max-consecutive-one/1)

### Problem Description

**Task:** Given an array arr[] consisting of only 0’s and 1’s, return count of the maximum number of consecutive 1’s or 0’s present in the array. Examples:Input: arr[] = [0, 1, 0, 1, 1, 1, 1]Output: 4Explanation: The maximum number of consecutive 1’s in the array is 4 from index 3-6.Input: arr[] = [0, 0, 1, 0, 1, 0]Output: 2Explanation: The maximum number of consecutive 0’s in the array is 2 from index 0-1.Input: arr[] = [0, 0, 0, 0]Output: 4Explanation: The maximum number of consecutive 0’s in the array is 4.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-26 22:58:55
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public int maxConsecBits(int[] arr) {
        // code here
        int maxOne = 0,maxZero =0;
        int currentOne = 0,currentZero = 0;
        for(int i=0;i<arr.length;i++)
        {
            if(arr[i] == 1)
            {
                currentZero = 0;
                currentOne++;
                maxOne = Math.max(maxOne,currentOne);
            }
            else
            {
                currentOne = 0;
                currentZero++;
                maxZero = Math.max(maxZero,currentZero);
            }
        }
        return Math.max(maxOne,maxZero);
    }
}
```

*Generated on: 10/26/2026, 10:59:23 PM*