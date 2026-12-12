## 01. 💡 Diameter of a Binary Tree (C++)

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/diameter-of-binary-tree/1)

### Problem Description

**Task:** Given the root of a binary tree, find the diameter of the binary tree. The diameter of a binary tree is defined as the number of edges on the longest path between any two nodes. Note that this path may or may not pass through the root of the tree.Examples:Input: root = [1, 2, N, 3, 4]Output: 2Explanation: The longest path has 2 edges (node 3 - > node 2 - > node 4).Input: root = [5, 8, 6, 3, 7, 9, N]Output: 4Explanation: The longest path has 4 edges (node 3 - > node 8 - > node 5 - > node 6 - > node 9).

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(h)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-12 20:00:26
- **Status:** Correct
- **Marks:** 0

```java
/*Structure of binary tree Node
class Node {
    int data;
    Node left;
    Node right;
    Node(int data) {
        this.data = data;
        left = right = null;
    }
};*/

class Solution {
    int diameter = 0;
    public int diameter(Node root) {
        // code here
        height(root);
        return diameter;
    }
    private int height(Node root)
    {
        if(root == null) return 0;
        int left = height(root.left);
        int right = height(root.right);
        diameter = Math.max(diameter,left+right);
        return Math.max(left,right)+1;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-09 16:16:49
- **Status:** Correct
- **Marks:** 4

```java
/*Structure of binary tree Node
class Node {
    int data;
    Node left;
    Node right;
    Node(int data) {
        this.data = data;
        left = right = null;
    }
};*/

class Solution {
    public int diameter(Node root) {
        // code here
        if(root == null) return 0;
        ArrayDeque<Node> queue = new ArrayDeque<>();
        queue.offer(root);
        int maxDiameter = 0;
        while(!queue.isEmpty())
        {
            Node current = queue.poll();
            int left = height(current.left);
            int right = height(current.right);
            maxDiameter = Math.max(maxDiameter,left+right);
            if(current.left!=null) queue.offer(current.left);
            if(current.right!=null) queue.offer(current.right);
        }
        return maxDiameter;
    }
    private int height(Node root)
    {
        if(root == null) return 0;
        ArrayDeque<Node> queue = new ArrayDeque<>();
        queue.offer(root);
        int heightCount = 0;
        while(!queue.isEmpty())
        {
            int size = queue.size();
            for(int i=1;i<=size;i++)
            {
                Node temp = queue.poll();
                if(temp.left!=null) queue.offer(temp.left);
                if(temp.right!=null) queue.offer(temp.right);
            }
            heightCount++;
        }
        return heightCount;
    }
}
```

*Generated on: 12/12/2026, 8:01:51 PM*