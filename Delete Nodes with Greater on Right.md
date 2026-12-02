## 01. Delete Nodes with Greater on Right

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/delete-nodes-having-greater-value-on-right/1)

### Problem Description

**Task:** Given a singly linked list, remove all nodes that have a node with a greater value anywhere to their right in the list. Return the head of the modified linked list.Examples:Input: LinkedList = 12- > 15- > 10- > 11- > 5- > 6- > 2- > 3

#### Examples

##### Example 1

- **Output:**
```text
15- > 11- > 6- > 3
```
- **Explanation:** Since, 12, 10, 5 and 2 are the elements which have greater elements on the following nodes. So, after deleting them, the linked list would like be 15, 11, 6, 3.

##### Example 2

- **Input:**
```text
LinkedList = 10- > 20- > 30- > 40- > 50- > 60
```
- **Output:**
```text
60Explanation: All the nodes except the last node has a greater value node on its right, so all the nodes except the last node must be removed.
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-02 19:41:34
- **Status:** Correct
- **Marks:** 4

```java
/* Structure of linked list node
class Node {
class Solution {
    Node compute(Node head) {
        // code here
        
    }
}
    int data;
    Node next;

    Node(int d) {
        data = d;
        next = null;
    }
}
*/
class Solution {
    Node compute(Node head) {
        Stack<Integer> originalStack = new Stack<>();
        Stack<Integer> monotonicStack = new Stack<>();

        Node currentNode = head;

        while (currentNode != null) {
            originalStack.push(currentNode.data);
            currentNode = currentNode.next;
        }

        Node dummyNode = new Node(0);
        currentNode = dummyNode;

        while (!originalStack.isEmpty()) {
            if (monotonicStack.isEmpty() ||
                originalStack.peek() >= monotonicStack.peek()) {

                monotonicStack.push(originalStack.pop());

                currentNode.next = new Node(monotonicStack.peek());
                currentNode = currentNode.next;

            } else {
                originalStack.pop();
            }
        }

        Node previousNode = null;
        currentNode = dummyNode.next;

        while (currentNode != null) {
            Node nextNode = currentNode.next;
            currentNode.next = previousNode;
            previousNode = currentNode;
            currentNode = nextNode;
        }

        return previousNode;
    }
}
```

*Generated on: 12/2/2026, 7:42:09 PM*