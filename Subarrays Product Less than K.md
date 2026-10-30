## 01. Subarrays Product Less than K

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/count-the-subarrays-having-product-less-than-k1708/1)

### Problem Description

**Task:** Given an integer array arr[] of positive numbers, the task is to find the number of possible contiguous subarrays having product less than k. Examples:Input : k = 10, arr[] = [1, 2, 3, 4]

#### Examples

##### Example 1

- **Output:**
```text
16Explanation: There are 16 contiguous subarrays whose product of elements is strictly less than 100.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-30 22:25:56
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int countSubarray(int[] arr, int k) {
        // code here
        if(k<=1) return 0;
        int count = 0, product = 1, left = 0;
        for(int right = 0;right < arr.length; right++)
        {
            product *= arr[right];
            while(product>=k)
            {
                product/=arr[left];
                left++;
            }
            count += right - left + 1;
        }
        return count;
    }
}
```

*Generated on: 10/30/2026, 10:26:24 PM*