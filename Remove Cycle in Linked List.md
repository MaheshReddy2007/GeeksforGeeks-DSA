## 01. Remove Cycle in Linked List

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/remove-loop-in-linked-list/1)

### Problem Description

**Task:** Given the head of a singly linked list. A cycle exists if the last node points back to a previous node, forming a loop. Remove the loop from the linked list if it exists.Internally, the driver code uses a variable x (1-based indexing) to represent the position of the node to which the last node is connected.The driver code will print "true" if the linked list is correctly modified, otherwise it will print "false".Examples:Input:Output: true

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** The linked list contains a loop that begins at node x = 1. After removing the loop, the driver code prints true.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-02 17:58:35
- **Status:** Correct
- **Marks:** 4

```java
/* Structure of Linked List Node
class Node {
    int data;
    Node next;
    Node(int val) {
        data = val;
        next = null;
    }
} */
class Solution {
    public static void removeLoop(Node head) {
        // code here
        Node slow = head;
        Node fast = head;
        while(fast!=null && fast.next!=null)
        {
            slow = slow.next;
            fast = fast.next.next;
            if(slow == fast)
            {
                Node newNode = head;
                while(slow != newNode)
                {
                    slow = slow.next;
                    newNode = newNode.next;
                }
                Node temp = slow;
                while(temp.next!=slow)
                {
                    temp =temp.next;
                }
                temp.next = null;
                return;
            }
            
        }
    }
}
```

*Generated on: 10/2/2026, 5:59:12 PM*