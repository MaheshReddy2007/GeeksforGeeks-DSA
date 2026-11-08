## 01. Longest Subarray with Atmost Two Distinct

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/longest-subarray-with-atmost-two-distinct-integers/1)

### Problem Description

**Task:** Given an array arr[] consisting of positive integers, your task is to find the length of the longest subarray that contains at most two distinct integers.

#### Examples

##### Example 1

- **Input:**
```text
arr[] = [2, 1, 2]Output: 3Explanation: The entire array [2, 1, 2] contains at most two distinct integers (2 and 1). Hence, the length of the longest subarray is 3.
```

##### Example 2

- **Input:**
```text
arr[] = [3, 1, 2, 2, 2, 2]Output: 5Explanation: The longest subarray containing at most two distinct integers is [1, 2, 2, 2, 2], which has a length of 5.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-08 15:22:46
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public int totalElements(int[] arr) {
        // code here
        HashMap<Integer,Integer> map = new HashMap<>();
        int left = 0, maxLength = 0, currentK = 0;
        for(int right = 0;right<arr.length;right++)
        {
            if(!map.containsKey(arr[right]))
            {
                currentK++;
                map.put(arr[right],0);
            }
            map.put(arr[right],map.getOrDefault(arr[right],0)+1);
            while(currentK>2)
            {
                map.put(arr[left],map.get(arr[left])-1);
                if(map.get(arr[left]) == 0)
                {
                    map.remove(arr[left]);
                    currentK--;
                }
                left++;
            }
            maxLength = Math.max(maxLength,right-left+1);
        }
        return maxLength;
    }
}
```

*Generated on: 11/8/2026, 3:23:18 PM*