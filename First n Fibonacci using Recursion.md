## 01. First n Fibonacci using Recursion

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/print-first-n-fibonacci-numbers1002/1)

### Problem Description

**Task:** Given a number n, return an array containing the first n Fibonacci numbers.
The first two Fibonacci numbers are 0 and 1.
Each subsequent Fibonacci number is obtained by adding the previous two numbers.

#### Examples

##### Example 1

- **Input:**
```text
n = 5
```
- **Output:**
```text
[0, 1, 1, 2, 3]Explanation: The first 5 Fibonacci numbers are 0, 1, 1, 2, 3.
```

##### Example 2

- **Input:**
```text
n = 7
```
- **Output:**
```text
[0, 1, 1, 2, 3, 5, 8]Explanation: The first 7 Fibonacci numbers are 0, 1, 1, 2, 3, 5, 8.
```

##### Example 3

- **Input:**
```text
n = 2Output: [0, 1]Explanation: The first 2 Fibonacci numbers are 0 and 1.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-21 17:51:59
- **Status:** Correct
- **Marks:** 1

```java
class Solution {
    public ArrayList<Integer> fibonacciNumbers(int n) {
 
        ArrayList<Integer> list = new ArrayList<>();
        if(n<=1)
        {
            list.add(0);
            return list;
        }
        int f1 = 0;
        int f2 = 1;
        list.add(f1);
        for(int i=2;i<=n;i++)
        {
            list.add(f2);
            int temp = f1+f2;
            f1 = f2;
            f2 = temp;
        }
        return list;
    }
}
```

*Generated on: 10/21/2026, 5:52:39 PM*