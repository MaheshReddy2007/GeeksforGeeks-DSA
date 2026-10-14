## 01. Rotate a Linked List

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/rotate-a-linked-list/1)

### Problem Description

**Task:** Given a singly linked list, you need to left rotate the linked list k times. Return the head of the modified linked list.Examples:Input: k = 4, Output: 50 - > 10 - > 20 - > 30 - > 40

#### Examples

##### Example 1

- **Explanation:** Rotate 1: 20 - > 30 - > 40 - > 50 - > 10Rotate 2: 30 - > 40 - > 50 - > 10 - > 20Rotate 3: 40 - > 50 - > 10 - > 20 - > 30Rotate 4: 50 - > 10 - > 20 - > 30 - > 40 Input: k = 6, Output: 30 - > 40 - > 10 - > 20

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-14 21:14:01
- **Status:** Correct
- **Marks:** 4

```java
/* Linked List Node Structure
class Node {
    int data;
    Node next;
    Node(int d){
        data=d;
        next=null;
   }
} */

class Solution {
    public Node rotate(Node head, int k) {
        // code here
        if(head == null || head.next == null) return head;
        int size = 0;
        Node temp = head;
        Node prev = null;
        while(temp!=null)
        {
            size++;
            prev = temp;
            temp = temp.next;
        }
        k %= size;
        if(k == 0) return head;
        prev.next = head;
        temp = head;
        for(int i=0;i<k-1;i++)
        {
            temp = temp.next;
        }
        head = temp.next;
        temp.next = null;
        return head;
    }
}
```

*Generated on: 10/14/2026, 9:14:33 PM*