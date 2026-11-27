## 01. Rearrange linked list in-place

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/rearrange-linked-list-in-place/1)

### Problem Description

**Task:** Given a singly linked list L0 - > L1 - > … - > Ln-1 - > Ln. Rearrange the nodes in the list so that the newly formed list is: L0 - > Ln - > L1 - > Ln-1 - > L2 - > Ln-2......Examples :Input: head: 1 - > 2 - > 3 - > 4Output: 1 - > 4 - > 2 - > 3Explanation: After rearranging the linked list as required, we have 1 - > 4 - > 2 - > 3 as the elements of the linked list.

#### Examples

##### Example 1

- **Input:**
```text
head: 1 - > 2 - > 3 - > 4 - > 5Output: 1 - > 5 - > 2 - > 4 - > 3Explanation: After rearranging the linked list as required, we have 1 - > 5 - > 2 - > 4 - > 3 as the elements of the linked list.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (2)

#### Solution 1 (Java)

- **Submitted:** 2026-11-27 21:31:47
- **Status:** Correct
- **Marks:** 0

```java
/* Structure of linked list Node
class Node {
int data;
Node next;
    Node(int key)
    {
        data = key;
        next = null;
    }
}*/
class Solution {
    public Node inPlace(Node root) {
        // Code Here//Position this line where user code will be pasted.
        if(root.next == null || root.next.next == null) return root;
        Node slow = root;
        Node fast = root;
        while(fast!=null && fast.next!=null)
        {
            slow = slow.next;
            fast = fast.next.next;
        }
        Node prev = null;
        Node current = slow.next;
        slow.next = null;
        while(current!=null)
        {
            Node next = current.next;
            current.next = prev;
            prev = current;
            current = next;
        }
        Node left = root;
        Node right = prev;
        while(right!=null)
        {
            Node next1 = left.next;
            Node next2 = right.next;
            left.next = right;
            right.next = next1;
            left = next1;
            right = next2;
        }
        return root;
    }
}
```

#### Solution 2 (Java)

- **Submitted:** 2026-11-27 12:23:34
- **Status:** Correct
- **Marks:** 4

```java
/* Structure of linked list Node
class Node {
int data;
Node next;
    Node(int key)
    {
        data = key;
        next = null;
    }
}*/
class Solution {
    public Node inPlace(Node root) {
        // Code Here//Position this line where user code will be pasted.
        if(root.next == null || root.next.next == null) return root;
        ArrayList<Node> list = new ArrayList<>();
        Node current = root;
        while(current!=null)
        {
            list.add(current);
            current = current.next;
        }
        int left = 0, right = list.size()-1;
        while(left<right)
        {
            list.get(left).next = list.get(right);
            left++;
            if(left == right) break;
            list.get(right).next = list.get(left);
            right--;
        }
        list.get(left).next = null;
        return root;
    }
}
```

*Generated on: 11/27/2026, 9:32:20 PM*