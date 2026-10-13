## 01. 75 DAYS GFG POTD ARTICLE CHALLENGE CHALLENGE(DAY 44/75)

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/pairwise-swap-elements-of-a-linked-list-by-swapping-data/1)

### Problem Description

**Task:** Given the head of a singly linked list, swap every two adjacent nodes and return the new head.

> **Note:** Try to swap the nodes, not only the data.

#### Examples

##### Example 1

- **Input:**
```text
head = 1 - > 2 - > 3 - > 4 - > 5 Output: 2 - > 1 - > 4 - > 3 - > 5
```
- **Explanation:** The list has 5 nodes, so we form pairs from the front: [1, 2], [3, 4], and 5 remains unpaired (odd node count). Swapping each pair gives: [2, 1], [4, 3], and 5 stays as is. Final list: 2 - > 1 - > 4 - > 3 - > 5.

##### Example 2

- **Input:**
```text
head = 8 - > 7 - > 5 - > 2 - > 1
```
- **Output:**
```text
7 - > 8 - > 2 - > 5 - > 1
```
- **Explanation:** The list has 5 nodes, so we form pairs from the front: [8, 7], [5, 2], and 1 remains unpaired (odd node count). Swapping each pair gives: [7, 8], [2, 5], and 1 stays as is. Final list: 7 - > 8 - > 2 - > 5 - > 1.

#### Constraints

- **1.** `1 ≤ size of linked list ≤ 10⁶¹ ≤ elements of linked list ≤ 10⁶^`

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-13 19:38:56
- **Status:** Correct
- **Marks:** 2

```java
/* Structure of linked list Node
class Node {
    int data;
    Node next;
    Node(int x) {
        data = x;
        next = null;
    }
};*/
class Solution {
    public Node pairwiseSwap(Node head) {
        // code here
        Node dummy = new Node(0);
        dummy.next = head;
        Node prev = dummy;
        while(prev.next!=null && prev.next.next!=null)
        {
            Node first = prev.next;
            Node second = first.next;
            
            first.next = second.next;
            second.next = first;
            prev.next = second;
            
            prev = first;
        }
        return dummy.next;
    }
}
```

*Generated on: 10/13/2026, 7:41:44 PM*