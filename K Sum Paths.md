## 01. K Sum Paths

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/k-sum-paths/1)

### Problem Description

**Task:** Given the root of a binary tree and an integer k, count the number of downward-only paths where the sum of the node values in the path equals k.

> **Note:** A path can start and end at any node within the tree but must always move downward (from parent to child).

#### Examples

##### Example 1

- **Input:**
```text
root = [8, 4, 5, 3, 2, N, 2, 3, -2, N, 1], k = 7Output: 3
```
- **Explanation:** The following paths sum to k

##### Example 2

- **Input:**
```text
root = [1, 2, 3], k = 3Output: 2 Explanation: The following paths sum to k
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(h)

### Accepted Solutions (1)

#### Solution 1 (Java)

- **Submitted:** 2026-12-25 15:19:17
- **Status:** Correct
- **Marks:** 4

```java
import java.util.*;

class Solution {

    public int countAllPaths(Node root, int k) {
        Map<Long, Integer> map = new HashMap<>();

        map.put(0L, 1);

        return dfs(root, 0L, k, map);
    }

    private int dfs(Node root, long sum, int k,
                    Map<Long, Integer> map) {

        if (root == null) return 0;

        sum += root.data;

        int count = map.getOrDefault(sum - k, 0);

        map.put(sum, map.getOrDefault(sum, 0) + 1);

        count += dfs(root.left, sum, k, map);
        count += dfs(root.right, sum, k, map);

        map.put(sum, map.get(sum) - 1);

        return count;
    }
}
```

*Generated on: 12/25/2026, 3:19:46 PM*