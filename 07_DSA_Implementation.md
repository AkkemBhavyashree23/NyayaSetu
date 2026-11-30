# 07 — DSA Implementation Plan

## 1. Objective

Demonstrate that data structures are relevant to NyayaSetu and provide a separate interactive DSA Lab for academic evaluation.

Implement readable, beginner-friendly versions with comments. Do not over-engineer.

## 2. Array

### Portal integration
Use an array/list to hold the current set of legal article cards or search results for display, filtering and traversal.

### DSA Lab operations
- Display array.
- Insert at an index.
- Delete at an index.
- Traverse.
- Search for a value.

### Complexity notes
- Access by index: O(1).
- Search: O(n).
- Insert/delete in the middle: O(n) due to shifting.

Validate indices and show clear error messages.

## 3. Stack

### Portal integration
Maintain a bounded recently-viewed page history in browser memory or session storage. The most recently visited page is at the top. Provide a clear-history option.

Do not describe this as a full browser history replacement.

### DSA Lab operations
- Push.
- Pop.
- Peek.
- Display stack.
- Reset.

### Complexity notes
- Push: O(1) amortized.
- Pop: O(1).
- Peek: O(1).

Show underflow when popping or peeking an empty stack.

## 4. Queue

### Portal integration
Use a simple first-in-first-out queue in the DSA demonstration to illustrate how feedback records could be processed in arrival order. Actual feedback must be validated and stored in SQLite. Do not imply the queue sends feedback to a real authority.

### DSA Lab operations
- Enqueue.
- Dequeue.
- Front/peek.
- Display queue.
- Reset.

### Complexity notes
Use a circular queue or an efficient queue implementation so enqueue/dequeue can be O(1).

Show empty-queue messages.

## 5. Singly linked list

### Portal integration
Use a linked-list demonstration for traversing a chain of related legal topics. It may be a simulated relationship view and should be labelled as such if actual content relationships are not stored as a linked list.

### DSA Lab operations
- Insert at beginning.
- Insert at end.
- Delete by value.
- Traverse/display.
- Search.
- Reset.

### Complexity notes
- Insert at beginning: O(1).
- Insert at end: O(n), unless a tail pointer is maintained.
- Search: O(n).
- Delete by value: O(n).

## 6. User interface for DSA Lab

Provide tabs or sections for Array, Stack, Queue and Linked List.

Each section should show:
- A visual representation of the current structure.
- Input field(s).
- Operation buttons.
- Current state.
- A short explanation of the operation.
- Complexity information.
- Reset button.

All controls must work. Validate empty input, invalid indexes and empty structures.

## 7. Code organization

- Browser interactions: `static/js/dsa-lab.js`.
- Python educational implementations: `dsa/array_demo.py`, `dsa/stack.py`, `dsa/queue.py`, `dsa/linked_list.py`.
- Tests: `tests/test_dsa.py`.

Avoid maintaining two inconsistent implementations. Add tests for the Python implementations and manually verify the browser visualizations.

## 8. Evaluation demonstration

Suggested sequence:
1. Show the article list as an array and search an item.
2. Visit multiple portal pages and demonstrate recently viewed history as a stack.
3. Add sample feedback to the demonstration queue and process it FIFO.
4. Show related topics as a linked list and traverse them.
5. Open DSA Lab and repeat the operations interactively.

Explain that these are educational and selected application-level uses, not a claim that the entire website is built on these four structures.
