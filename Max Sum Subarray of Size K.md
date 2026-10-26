## 01. Max Sum Subarray of Size K

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1)

### Problem Description

**Task:** Given an array of integers arr[] and a number k. Return the maximum sum of a subarray of size k.Note: A subarray is a contiguous part of any given array.Examples:Input: arr[] = [100, 200, 300, 400], k = 2

#### Examples

##### Example 1

- **Output:**
```text
400
```
- **Explanation:** arr_3 = 400, which is maximum.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-26 15:40:52
- **Status:** Correct
- **Marks:** 2

```java
class Solution {
    public int maxSubarraySum(int[] arr, int k) {
        // Code here
        int maxSum = Integer.MIN_VALUE;
        int currentSum = 0;
        for(int i=0;i<k;i++)
        {
            currentSum+=arr[i];
        }
        maxSum = currentSum;
        for(int i=k;i<arr.length;i++)
        {
            currentSum+=arr[i];
            currentSum-=arr[i-k];
            maxSum = Math.max(currentSum,maxSum);
        }
        return maxSum;
    }
}
```

*Generated on: 10/26/2026, 3:41:27 PM*