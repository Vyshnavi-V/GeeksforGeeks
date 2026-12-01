**Difficulty:** Basic  
**Platform:** [GeeksforGeeks](https://www.geeksforgeeks.org/problems/search-in-linked-list-1664434326/1)  
**Average Time:** 10m  

---

## Problem Statement

Given the `head` of a singly linked list and an integer `key`, check if the `key` is present in the linked list or not.

---

## Examples

### Example 1
* **Input:** `Linked List = 1 -> 2 -> 3 -> 4 -> 5`, `key = 3`
* **Output:** `true`
* **Explanation:** `3` is present in the Linked List.

### Example 2
* **Input:** `Linked List = 1 -> 5 -> 2 -> 9`, `key = 4`
* **Output:** `false`
* **Explanation:** `4` is not present in the Linked List.

---

## Constraints

* $1 \\le \\text{size of linked list}, \\text{key} \\le 10^5$

---

## Approach: Recursive Traversal

1. **Base Case 1 (Empty / End of List):** If `head == null`, the `key` was not found in the list, so return `false`.
2. **Base Case 2 (Match Found):** If `head.data == key`, return `true`.
3. **Recursive Step:** Otherwise, recursively search the rest of the list by calling `searchKey(head.next, key)`.

---

## Complexity Analysis

* **Time Complexity:** $\\mathcal{O}(N)$ — In the worst case, every node in the linked list of size $N$ is visited once.
* **Space Complexity:** $\\mathcal{O}(N)$ — Due to the recursion call stack proportional to the length of the linked list. *(Note: An iterative approach reduces auxiliary space to $\\mathcal{O}(1)$.)*

---

## Java Solution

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

// Recursive Approach
class Solution {
    public boolean searchKey(Node head, int key) {
        // Base condition 1: If the linked list is empty, key is not found
        if (head == null) {
            return false;
        }
        // Base condition 2: If the current node's data matches the key, return true
        if (head.data == key) {
            return true;
        }
        // Recursive call: Move to the next node and search for the key
        return searchKey(head.next, key);
    }
}
