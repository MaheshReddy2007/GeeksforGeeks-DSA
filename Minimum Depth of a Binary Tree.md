## 01. Minimum Depth of a Binary Tree

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/minimum-depth-of-a-binary-tree/1)

### Problem Description

**Task:** Given a binary tree, find its minimum depth. The minimum depth is the number of nodes along the path from the root node down to the nearest leaf node.

#### Examples

##### Example 1

- **Input:**
```text
root = [1, 3, 2, 4]
```
- **Output:**
```text
2
```
- **Explanation:** Minimum depth is on the path from 1 to 2.

##### Example 2

- **Input:**
```text
root = [10, 20, 30, N, 40, N, 60, N, N, 2] Output: 3 Explanation: Minimum depth is on the path 10, 20 and 40
```

#### Constraints

- **1.** `1 ≤ number of nodes ≤ 10⁵`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O (height of the tree)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-12 20:52:16
- **Status:** Correct
- **Marks:** 2

```java
/*
class Node{
    int data;
    Node left;
    Node right;
    Node(int data){
        this.data = data;
        left=null;
        right=null;
    }
}
*/

class Solution {
    int minDepth(Node root) {
        if(root == null) return 0;
        int left = minDepth(root.left);
        int right = minDepth(root.right);
        if(left == 0) return right+1;
        if(right == 0) return left+1;
        return Math.min(left,right)+1;
    }
}
```

*Generated on: 12/12/2026, 9:13:21 PM*