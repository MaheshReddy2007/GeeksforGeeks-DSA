## 01. Merge K Sorted Linked Lists

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/merge-k-sorted-linked-lists/1)

### Problem Description

**Task:** Given an array arr[] of n sorted linked lists of different sizes. Your task is to merge all these lists into a single sorted linked list and return the head of the merged list.Examples:Input:

#### Examples

##### Example 1

- **Output:**
```text
1 - > 2 - > 3 - > 4 - > 7 - > 8 - > 9Explanation: The arr[] has 3 sorted linked list of size 3, 3, 1.1st list: 1 - > 3 - > 72nd list: 2 - > 4 - > 83rd list: 9The merged list will be: Input: Output: 1 - > 3 - > 4 - > 5 - > 6 - > 8Explanation: The arr[] has 3 sorted linked list of size 2, 1, 3.1st list: 1 - > 32nd list: 83rd list: 4 - > 5 - > 6The merged list will be:
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n log n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-10-22 23:15:43
- **Status:** Correct
- **Marks:** 4

```java
/* Linked List Node Structure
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
    private Node merge(Node l1,Node l2)
    {
        Node dummy = new Node(0);
        Node temp = dummy;
        while(l1!=null && l2!=null)
        {
            if(l1.data<=l2.data)
            {
                temp.next = l1;
                l1 = l1.next;
            }
            else
            {
                temp.next = l2;
                l2 = l2.next;
            }
            temp = temp.next;
        }
        while(l1!=null)
        {
            temp.next = l1;
            l1 = l1.next;
            temp = temp.next;
        }
        while(l2!=null)
        {
            temp.next = l2;
            l2 = l2.next;
            temp = temp.next;
        }
        return dummy.next;
    }
    public Node mergeKLists(Node[] arr) {
        // code here
        if(arr == null || arr.length == 0) return null;
        
        Node result = arr[0];
        for(int i = 1;i<arr.length;i++)
        {
            result = merge(result,arr[i]);
        }
        return result;
    }
}
```

*Generated on: 10/22/2026, 11:16:30 PM*