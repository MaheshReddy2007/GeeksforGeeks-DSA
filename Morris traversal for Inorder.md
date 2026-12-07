## 01. Morris traversal for Inorder

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/inorder-traversal/1)

### Problem Description

**Task:** Given a root of a Binary Tree, your task is to return its Inorder Traversal.

> **Note:** An inorder traversal first visits the left child (including its entire subtree), then visits the node, and finally visits the right child (including its entire subtree).

#### Examples

##### Example 1

- **Input:**
```text
root = [1, 2, 3, 4, 5]
```
- **Output:**
```text
[4, 2, 5, 1, 3]Explanation: The inorder traversal of the given binary tree is [4, 2, 5, 1, 3].
```

##### Example 2

- **Input:**
```text
root = [8, 1, 5, N, 7, 10, 6, N, 10, 6]
```
- **Output:**
```text
[1, 7, 10, 8, 6, 10, 5, 6]Explanation: The inorder traversal of the given binary tree is [1, 7, 10, 8, 6, 10, 5, 6].
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-07 20:15:03
- **Status:** Correct
- **Marks:** 1

```java
/* Structure of Binary Tree Node
class Node {
    int data;
    Node left, right;
    Node(int item){
        data = item;
        left = right = null;
    }
}*/

class Solution {
    public ArrayList<Integer> inOrder(Node root) {
        // code here
        ArrayList<Integer> list = new ArrayList<>();
        inorder(root,list);
        return list;
    } 
    private void inorder(Node root,ArrayList<Integer> list)
    {
        if(root == null) return;
        inorder(root.left,list);
        list.add(root.data);
        inorder(root.right,list);
    }
}
```

*Generated on: 12/7/2026, 8:15:55 PM*