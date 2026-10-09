## 01. Palindrome Linked List

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/check-if-linked-list-is-pallindrome/1)

### Problem Description

**Task:** You are given the head of a singly linked list of positive integers. You have to check if the given linked list is palindrome or not.Examples:Input:

#### Examples

##### Example 1

- **Output:**
```text
true
```
- **Explanation:** The given linked list is 1 - > 2 - > 1 - > 1 - > 2 - > 1, which is a palindrome.

##### Example 2

- **Output:**
```text
false
```
- **Explanation:** The given linked list is 10 - > 20 - > 30 - > 40 - > 50, which is not a palindrome.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-09 23:43:57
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
}*/

class Solution {
    public boolean isPalindrome(Node head) {
        // code here
        Node slow = head;
        Node fast = head;
        while(fast!=null && fast.next!=null)
        {
            slow = slow.next;
            fast = fast.next.next;
        }
        Node prev = null;
        while(slow!=null)
        {
            Node next = slow.next;
            slow.next = prev;
            prev = slow;
            slow = next;
        }
        while(prev!=null){
            if(head.data!=prev.data) return false;
            head = head.next;
            prev = prev.next;
        }
        return true;
    }
}
```

*Generated on: 10/9/2026, 11:44:47 PM*