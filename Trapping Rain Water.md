## 01. Trapping Rain Water

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/trapping-rain-water-1587115621/1)

### Problem Description

**Task:** Given an array arr[] with non-negative integers representing the height of blocks. If the width of each block is 1, compute how much water can be trapped between the blocks during the rainy season. Examples:Input: arr[] = [3, 0, 1, 0, 4, 0, 2]

#### Examples

##### Example 1

- **Output:**
```text
7
```
- **Explanation:** Total water trapped = 0 + 3 + 1 + 3 + 0 = 7 units.

##### Example 2

- **Input:**
```text
arr[] = [1, 2, 3, 4]
```
- **Output:**
```text
9
```
- **Explanation:** Total water trapped = 0 + 1 + 0 + 1 + 3 + 4 + 0 = 9 units.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-24 20:12:11
- **Status:** Correct
- **Marks:** 8

```java
class Solution {
    public int maxWater(int arr[]) {
        // code here
        int left = 0;
               int right = arr.length-1;

               int water = 0;
               int leftMax = arr[left],rightMax = arr[right];
               while(left<right)
               {
                   if(leftMax<rightMax)
                   {
                       left++;
                       leftMax = Math.max(leftMax,arr[left]);
                       water += leftMax - arr[left];
                   }
                   else
                   {
                       right--;
                       rightMax = Math.max(rightMax,arr[right]);
                       water += rightMax - arr[right];
                   }
               }
               return water;
    }
}
```

*Generated on: 10/24/2026, 8:12:48 PM*