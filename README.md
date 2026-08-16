# Merge Two Sorted Lists — Python Solution

A clean and optimized solution for **Merge Two Sorted Lists** (Linked List - Easy).

## Problem Overview
Merge two sorted linked lists and return it as a sorted list by splicing together nodes.

## Solution
```python
class ListNode:
    def __init__(self, val=0, next=None):
        self.val = val
        self.next = next

class Solution:
    def mergeTwoLists(self, list1: [ListNode], list2: [ListNode]) -> [ListNode]:
        dummy = ListNode(-1)
        curr = dummy
        while list1 and list2:
            if list1.val <= list2.val:
                curr.next = list1
                list1 = list1.next
            else:
                curr.next = list2
                list2 = list2.next
            curr = curr.next
        curr.next = list1 if list1 else list2
        return dummy.next
```

## Complexity Analysis
Time Complexity: O(n + m)
Space Complexity: O(1)

---
Published as part of my coding practice and algorithm study journal.
