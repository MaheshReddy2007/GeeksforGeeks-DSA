## 01. Merge Two Sorted Linked Lists

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/merge-two-sorted-linked-lists/1)

### Problem Description

**Task:** Given the head of two sorted linked lists consisting of nodes respectively. Merge both lists and return the head of the sorted merged list.Examples:Input: Output: 2 - > 3 - > 5 - > 10 - > 15 - > 20 - > 40

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + m)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-22 20:00:31
- **Status:** Correct
- **Marks:** 4

```java
/*  Structure of Linked List Node
class Node
{
    int data;
    Node next;
    Node(int d) {
        data = d;
        next = null;
    }
} */

class Solution {
    Node sortedMerge(Node head1, Node head2) {
        // code here
        Node dummy = new Node(0);
        Node temp = dummy;
        while(head1!=null && head2!=null)
        {
            if(head1.data<=head2.data)
            {
                temp.next = head1;
                head1 = head1.next;
            }
            else
            {
                temp.next = head2;
                head2 = head2.next;
            }
            temp = temp.next;
        }
        while(head1!=null)
        {
            temp.next = head1;
            temp = temp.next;
            head1 = head1.next;
        }
        while(head2!=null)
        {
            temp.next = head2;
            temp = temp.next;
            head2 = head2.next;
        }
        return dummy.next;
    }
}
```

*Generated on: 10/22/2026, 8:03:10 PM*