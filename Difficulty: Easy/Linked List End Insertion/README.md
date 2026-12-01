**Difficulty:** Basic  
**Platform:** [GeeksforGeeks](https://www.geeksforgeeks.org/problems/linked-list-insertion-1587115620/1)  
**Company Tags:** Hike, Wipro, TCS  

---

## Problem Statement

Given the `head` of a Singly Linked List and a value `x`, insert that value `x` at the end of the Linked List and return the `head` of the modified Linked List.

### Examples

#### Example 1
* **Input:** `LinkedList = 1 -> 2 -> 3 -> 4 -> 5`, `x = 6`
* **Output:** `1 -> 2 -> 3 -> 4 -> 5 -> 6`
* **Explanation:** `6` is inserted at the end of the linked list.

#### Example 2
* **Input:** `LinkedList = 4 -> 5`, `x = 1`
* **Output:** `4 -> 5 -> 1`
* **Explanation:** `1` is inserted at the end of the linked list.

### Constraints
* $0 \\le \\text{size of linked list}, \\text{Node.data}, x \\le 10^5$

---

## Approach: Recursive Traversal

1. **Base Case:** If `head == null` (either the list is initially empty or we have reached past the last node), create a new `Node(x)` and return it.
2. **Recursive Step:** Recursively call `insertAtEnd(head.next, x)` and assign the returned node reference to `head.next`.
3. **Return:** Return the current `head` back up the call stack so the list remains linked from the original root.

### Dry Run
* **List:** `10 -> 20 -> 30 -> null`, **Insert:** `40`
* `insertAtEnd(10, 40)` calls `insertAtEnd(20, 40)`
* `insertAtEnd(20, 40)` calls `insertAtEnd(30, 40)`
* `insertAtEnd(30, 40)` calls `insertAtEnd(null, 40)`
* `insertAtEnd(null, 40)` creates and returns `Node(40)`
* `30.next` is set to `Node(40)`, returning `30 -> 40 -> null` up the stack.

---

## Solution (Java)

```java
/*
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
    public Node insertAtEnd(Node head, int x) {
        // Base condition: If the list is empty or end is reached,
        // create a new node and return it
        if (head == null) {
            return new Node(x);
        }

        // Recursive call: Move to the next node
        // The returned node is connected to the current node
        head.next = insertAtEnd(head.next, x);

        // Return the current node to the previous recursive call
        return head;
    }
}
