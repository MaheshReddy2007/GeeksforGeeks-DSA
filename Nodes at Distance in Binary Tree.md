## 01. Nodes at Distance in Binary Tree

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/nodes-at-given-distance-in-binary-tree/1)

### Problem Description

**Task:** Given the root of a binary tree, the value of a target node, and an integer k, return all the nodes that are exactly k edges away from the target node. Return the node values in sorted order.
The tree does not contain parent pointers.
All node values are unique.
The target node is guaranteed to be present in the tree.

#### Examples

##### Example 1

- **Input:**
```text
root = [1, 2, 3, 4, 5], target = 2, k = 2
```
- **Output:**
```text
[3]
```
- **Explanation:** Nodes at a distance 2 from the given node 2 is 3.

##### Example 2

- **Input:**
```text
root = [1, 2, 3, 4, 5, 6, 7], target = 3, k = 1 Output: [1, 6, 7]Explanation: Nodes at a distance 1 from the given target node 3 are 1, 6 & 7.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-12-31 13:58:55
- **Status:** Correct
- **Marks:** 0

```java
/* Structure of Binary Tree Node
class Node {
    public int data;
    public Node left;
    public Node right;

    public Node(int val) {
        data = val;
        left = null;
        right = null;
    }
};
*/
class Solution {
    HashMap<Node,Node> map = new HashMap<>();
    Node myTarget = null;
    public ArrayList<Integer> kDistanceNodes(Node root, int target, int k) {
        buildParent(root,null,target);
        ArrayList<Integer> list = new ArrayList<>();
        ArrayDeque<Node> queue = new ArrayDeque<>();
        HashSet<Node> visited = new HashSet<>();
        visited.add(myTarget);
        queue.offer(myTarget);
        while(!queue.isEmpty())
        {
            if(k == 0) break;
            int size = queue.size();
            for(int i=0;i<size;i++)
            {
                Node current = queue.poll();
                if(current.left!=null && visited.add(current.left)) queue.offer(current.left);
                if(current.right!=null && visited.add(current.right)) queue.offer(current.right);
                if(map.get(current)!=null && visited.add(map.get(current))) queue.offer(map.get(current));
            }
            k--;
        }
        while(!queue.isEmpty())
        {
            list.add(queue.poll().data);
        }
        Collections.sort(list);
        return list;
    }
    private void buildParent(Node root,Node parent,int target)
    {
        if(root == null) return;
        if(root.data == target) myTarget = root;
        map.put(root,parent);
        buildParent(root.left,root,target);
        buildParent(root.right,root,target);
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-12-29 20:09:09
- **Status:** Correct
- **Marks:** 8

```java
/* Structure of Binary Tree Node
class Node {
    public int data;
    public Node left;
    public Node right;

    public Node(int val) {
        data = val;
        left = null;
        right = null;
    }
};
*/

class Solution {

    HashMap<Node, Node> map = new HashMap<>();

    public ArrayList<Integer> kDistanceNodes(Node root, int target, int k) {

        ArrayList<Integer> list = new ArrayList<>();

        buildParent(root, null);

        Node start = findTarget(root, target);

        ArrayDeque<Node> queue = new ArrayDeque<>();
        HashSet<Node> visited = new HashSet<>();

        queue.offer(start);
        visited.add(start);

        while (!queue.isEmpty() && k > 0) {

            int size = queue.size();

            while (size-- > 0) {

                Node current = queue.poll();

                if (current.left != null && visited.add(current.left))
                    queue.offer(current.left);

                if (current.right != null && visited.add(current.right))
                    queue.offer(current.right);

                Node parent = map.get(current);

                if (parent != null && visited.add(parent))
                    queue.offer(parent);
            }

            k--;
        }

        while (!queue.isEmpty()) {
            list.add(queue.poll().data);
        }

        Collections.sort(list);

        return list;
    }

    private void buildParent(Node root, Node parent) {

        if (root == null) return;

        map.put(root, parent);

        buildParent(root.left, root);
        buildParent(root.right, root);
    }

    private Node findTarget(Node root, int target) {

        if (root == null) return null;

        if (root.data == target) return root;

        Node left = findTarget(root.left, target);

        if (left != null) return left;

        return findTarget(root.right, target);
    }
}
```

*Generated on: 12/31/2026, 1:59:49 PM*