## 01. Add Number Linked Lists

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/add-two-numbers-represented-by-linked-lists/1)

### Problem Description

**Task:** You are given the head of two singly linked lists head1 and head2 representing two non-negative integers. You need to return the head of the linked list representing the sum of these two numbers.Note: There can be leading zeros in the input lists, but there should not be any leading zeros in the output list.Examples:Input: Output: 1 - > 1 - > 2 - > 2

#### Examples

##### Example 1

- **Explanation:** Given numbers are 123 and 999. There sum is 1122. Input: Output: 7 - > 0 Explanation: Given numbers are 63 and 7. There sum is 70.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + m)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-11-30 21:48:15
- **Status:** Correct
- **Marks:** 4

```java
/*
class Node {
    int data;
    Node next;

    Node(int d) {
        data = d;
        next = null;
    }
}
*/

class Solution {
    public Node addTwoLists(Node head1, Node head2) {
        // code here
        Node prev = null;
        Node current = head1;
        while(current!=null)
        {
            Node next = current.next;
            current.next = prev;
            prev = current;
            current = next;
        }
        head1 = prev;
        prev = null;
        current = head2;
        while(current!=null)
        {
            Node next = current.next;
            current.next = prev;
            prev = current;
            current = next;
        }
        head2 = prev;
        Node dummy = new Node(0);
        current = dummy;
        int carry = 0;
        while(head1!=null || head2!=null || carry!=0)
        {
            int sum = carry;
            if(head1!=null)
            {
                sum+=head1.data;
                head1 = head1.next;
            }
            if(head2!=null)
            {
                sum+=head2.data;
                head2 = head2.next;
            }
            carry = sum/10;
            current.next = new Node(sum%10);
            current = current.next;
        }
        prev = null;
        current = dummy.next;
        while(current!=null)
        {
            Node next = current.next;
            current.next = prev;
            prev = current;
            current = next;
        }
        while(prev != null && prev.data == 0)
        {
            prev = prev.next;
        }

        if(prev == null)
        {
            return new Node(0);
        }

        return prev;
    }
}
```

*Generated on: 11/30/2026, 9:48:47 PM*