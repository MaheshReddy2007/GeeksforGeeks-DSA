## 01. Reverse a Linked List

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/reverse-a-linked-list/1)

### Problem Description

**Task:** Given the head of a singly linked list. Reverse the linked list and return the head of the reversed list.Examples:Input:

#### Examples

##### Example 1

- **Output:**
```text
8 - > 9 - > 10 - > 7 - > 2Explanation: After reversing the linked listInput: Output: 8
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-09 22:34:13
- **Status:** Correct
- **Marks:** 2

```java
/* Structure of Linked List Node
class Node {
    int data;
    Node next;

    Node(int x) {
        data = x;
        next = null;
    }
}
*/

class Solution {
    Node reverseList(Node head) {
        // code here
        Node prev = null;
        Node current = head;
        while(current != null)
        {
            Node next = current.next;
            current.next = prev;
            prev = current;
            current = next;
        }
        return prev;
    }
}
```

*Generated on: 10/9/2026, 10:34:50 PM*