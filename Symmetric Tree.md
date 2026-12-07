## 01. Symmetric Tree

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/symmetric-tree/1)

### Problem Description

**Task:** Given a root of binary tree, check whether it is symmetric, i.e., whether the tree is a mirror image of itself.

> **Note:** A binary tree is symmetric if the left subtree is a mirror reflection of the right subtree.

#### Examples

##### Example 1

- **Input:**
```text
root = [10, 5, 5, 2, N, N, 2]
```
- **Output:**
```text
true
```
- **Explanation:** As the left and right half of the above tree is mirror image, the tree is symmetric.

##### Example 2

- **Input:**
```text
root = [8, 4, 4, N, 6, N, 6]
```
- **Output:**
```text
falseExplanation: As the left and right half of the above tree is not the mirror image, the tree is not symmetric.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(h)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-07 20:38:45
- **Status:** Correct
- **Marks:** 2

```java
/* Structure of binary tree node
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
    public boolean isSymmetric(Node root) {
        // code here
        if(root == null) return true;
        return check(root.left,root.right);
    }
    private boolean check(Node l,Node r)
    {
        if(l==null && r==null) return true;
        if(l==null || r==null) return false;
        if(l.data != r.data) return false;
        return check(l.left,r.right);
    }
}
```

*Generated on: 12/7/2026, 8:39:11 PM*