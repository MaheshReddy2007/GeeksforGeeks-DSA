## 01. Sort 0s, 1s and 2s

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sort-an-array-of-0s-1s-and-2s4231/1)

### Problem Description

**Task:** Given an array arr[] containing only 0s, 1s, and 2s. Sort the array in ascending order. Examples:Input: arr[] = [0, 1, 2, 0, 1, 2]

#### Examples

##### Example 1

- **Output:**
```text
[0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 2, 2]
```
- **Explanation:** 0s, 1s and 2s are segregated into ascending order.Follow up: Could you come up with a one-pass algorithm using only constant extra space?

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-24 15:18:19
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public void sort012(int[] arr) {
        // code here
        int zeroCount =0,oneCount =0,twoCount =0;
        for(int i=0;i<arr.length;i++)
        {
            if(arr[i] == 0) zeroCount++;
            else if(arr[i] == 1) oneCount++;
            else twoCount++;
        }
        int i=0;
        while(zeroCount >0){
            arr[i] = 0;
            zeroCount--;
            i++;
        }
        while(oneCount>0){
            arr[i] = 1;
            oneCount--;
            i++;
        }
        while(twoCount >0)
        {
            arr[i] = 2;
            twoCount--;
            i++;
        }
    }
}
```

*Generated on: 10/24/2026, 3:19:03 PM*