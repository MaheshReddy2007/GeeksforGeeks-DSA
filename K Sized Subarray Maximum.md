## 01. K Sized Subarray Maximum

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/maximum-of-all-subarrays-of-size-k3101/1)

### Problem Description

**Task:** Given an array arr[] of positive integers and an integer k. Find the maximum value for each contiguous subarray of size k. Return an array of maximum values corresponding to each contiguous subarray.Examples:Input: arr[] = [1, 2, 3, 1, 4, 5, 2, 3, 6], k = 3

#### Examples

##### Example 1

- **Output:**
```text
[5, 1, 3, 4, 2]
```
- **Explanation:** When k = 1, each element in the array is its own subarray, so the output is simply the same array

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(k)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-01 22:12:30
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public ArrayList<Integer> maxOfSubarrays(int[] arr, int k) {
        // code here
        ArrayDeque<Integer> deque = new ArrayDeque<>();
        ArrayList<Integer> list = new ArrayList<>();
        for(int right = 0;right < arr.length; right++)
        {
            while(!deque.isEmpty() && deque.peekFirst() <= right - k)
            {
                deque.pollFirst();
            }
            while(!deque.isEmpty() && arr[deque.peekLast()] < arr[right])
            {
                deque.pollLast();
            }
            deque.addLast(right);
            if(right >= k-1)
            {
                list.add(arr[deque.peekFirst()]);
            }
        }
        return list;
    }
}
```

*Generated on: 11/1/2026, 10:23:32 PM*