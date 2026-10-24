## 01. Triplet Sum in Array

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/triplet-sum-in-array-1587115621/1)

### Problem Description

**Task:** Given an array arr[] and an integer target, determine if there exists a triplet in the array whose sum equals the given target.Return true if such a triplet exists, otherwise, return false.Examples: Input: arr[] = [1, 4, 45, 6, 10, 8], target = 13Output: true Explanation: The triplet {1, 4, 8} sums up to 13.Input: arr[] = [1, 2, 4, 3, 6, 7], target = 10Output: true Explanation: The triplets {1, 3, 6} and {1, 2, 7} both sum to 10. Input: arr[] = [40, 20, 10, 3, 6, 7], target = 24Output: false Explanation: No triplet in the array sums to 24.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n^2)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-24 14:37:22
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public boolean hasTripletSum(int arr[], int target) {
        // code Here
        Arrays.sort(arr);
        for(int i=0;i<arr.length-2;i++)
        {
            int left = i+1;
            int right = arr.length-1;
            while(left<right)
            {
                int sum = arr[i]+arr[left]+arr[right];
                if(sum == target)
                {
                    return true;
                }
                else if(sum>target) right--;
                else left++;
            }
        }
        return false;
    }
}
```

*Generated on: 10/24/2026, 2:37:59 PM*