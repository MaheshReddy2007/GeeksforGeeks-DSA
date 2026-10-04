## 01. Next Greater Element

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/next-larger-element-1587115620/1)

### Problem Description

**Task:** You are given an array arr[] of integers, the task is to find the next greater for each element of the array in order of their appearance in the array. Next greater element of an element in the array is the nearest element on the right which is greater than the current element.If there does not exist next greater of current element, then next greater element for current element is -1.ExamplesInput: arr[] = [1, 3, 2, 4]

#### Examples

##### Example 1

- **Output:**
```text
[3, 4, 4, -1]
```
- **Explanation:** The next larger element to 1 is 3, 3 is 4, 2 is 4 and for 4, since it doesn't exist, it is -1.

##### Example 2

- **Input:**
```text
arr[] = [6, 8, 0, 1, 3]
```
- **Output:**
```text
[-1, -1, -1, -1]
```
- **Explanation:** There is no next greater element for any of the elements in the array, so all are -1.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-04 16:55:08
- **Status:** Correct
- **Marks:** 4

```java
class Solution {
    public ArrayList<Integer> nextLargerElement(int[] arr) {
        // code here
        Stack<Integer> stack = new Stack<>();
        ArrayList<Integer> list = new ArrayList<>();
        for(int i=0;i<arr.length;i++){
            list.add(-1);
        }
        for(int i=0;i<arr.length;i++)
        {
            while(!stack.isEmpty() && arr[stack.peek()]<arr[i]){
                list.set(stack.pop(),arr[i]);
            }
            stack.push(i);
        }
        while(!stack.isEmpty()){
            list.set(stack.pop(),-1);
        }
        return list;
    }
}
```

*Generated on: 10/4/2026, 4:55:42 PM*