## 01. Max Consecutive 1's with K Flips

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximize-number-of-1s0905/1)

### Problem Description

**Task:** Given a binary array arr[] containing only 0s and 1s and an integer k, you are allowed to flip at most k 0s to 1s. Find the maximum number of consecutive 1's that can be obtained in the array after performing the operation at most k times.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [1, 0, 1], k = 1
```
- **Output:**
```text
3
```
- **Explanation:** By flipping the zero at index 1, we get the longest subarray from index 0 to 2 containing all 1’s.

##### Example 2

- **Input:**
```text
arr[] = [1, 0, 0, 1, 0, 1, 0, 1], k = 2
```
- **Output:**
```text
5
```
- **Explanation:** By flipping the zeroes at indices 4 and 6, we get the longest subarray from index 3 to 7 containing all 1’s.

##### Example 3

- **Input:**
```text
arr[] = [1, 1], k = 2
```
- **Output:**
```text
2
```
- **Explanation:** Since the array is already having the max consecutive 1's, hence we dont need to perform any operation. Hence the answer is 2.

#### Constraints

- **1.** `1 ≤ arr.size() ≤ 10⁵⁰ ≤ k ≤ arr.size()0 ≤ arr[i] ≤ 1`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-27 18:09:56
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int maxOnes(int arr[], int k) {
        // code here
        int max = 0,left = 0;
        int currentK = 0;
        for(int right = 0;right<arr.length;right++)
        {
            if(arr[right] == 0)
            {
                currentK++;
            }
            while(currentK>k)
            {
                if(arr[left] == 0)
                {
                    currentK--;
                }
                left++;
            }
            max = Math.max(max,right-left+1);
        }
        return max;
    }
}
```

*Generated on: 10/27/2026, 6:10:26 PM*