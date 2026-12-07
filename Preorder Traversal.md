## 01. Preorder Traversal

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/preorder-traversal/1)

### Problem Description

**Task:** Given the root of a binary tree, return its preorder traversal. A preorder traversal first visits the node, then recursively visits the left subtree, and finally recursively visits the right subtree.Examples:Input: root = [1, 4, N, 4, 2]

#### Examples

##### Example 1

- **Output:**
```text
[6, 3, 1, 2, 2] Explanation: The preorder traversal of the given binary tree is [6, 3, 1, 2, 2]
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-07 20:18:54
- **Status:** Correct
- **Marks:** 1

```java
/* Structure of Tree Node
class Node {
    int data;
    Node left;
    Node right;

    Node(int data) {
        this.data = data;
        left = right = null;
    }
}*/

class Solution {
    public ArrayList<Integer> preOrder(Node root) {
        //  code here
        ArrayList<Integer> list = new ArrayList<>();
        preOrder(root,list);
        return list;
    }
    private void preOrder(Node root,ArrayList<Integer> list)
    {
        if(root == null) return;
        list.add(root.data);
        preOrder(root.left,list);
        preOrder(root.right,list);
    }
}
```

*Generated on: 12/7/2026, 8:19:25 PM*