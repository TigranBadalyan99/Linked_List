# SingleLinkedList in C#

A generic singly linked list implementation with various utility methods,  
including insertion, deletion, search, cycle detection, and merge sort.

## Features
- Add elements:
  - `Push_Front(value)`
  - `Push_Back(value)`
  - `Insert(position, value)`
  - `AddBefore(node, value)`
  - `AddAfter(node, value)`
- Remove elements:
  - `Pop_Front()`
  - `Pop_Back()`
  - `DeleteByValue(value)`
  - `Empty()`
- Searching & traversal:
  - `GetMiddleElement(head)`
  - `hasCycle()`
  - `Print()`
- Sorting & merging:
  - `Merge(list1, list2)`
  - `MergeSort(head)`

## Example Usage
```csharp
var list = new SingleLinkedList<int>();

list.Push_Back(1);
list.Push_Back(2);
list.Push_Front(0);

list.Print(); // 0 1 2

list.DeleteByValue(1);
list.Print(); // 0 2


---


```markdown
# DoublyLinkedList in C#

A generic doubly linked list implementation supporting bidirectional traversal,  
insertions, deletions, and searching.

## Features
- Add elements:
  - `AddFirst(value)`
  - `AddLast(value)`
  - `AddBefore(node, value)`
  - `AddAfter(node, value)`
- Remove elements:
  - `RemoveFirst()`
  - `RemoveLast()`
- Traversal:
  - `PrintForward()`
  - `PrintBackward()`
- Search:
  - `Find(value)` – returns `true`/`false`
  - `FindNode(value)` – returns the node
- Utilities:
  - `GetCount()`
  - `isEmpty()`
  - `Clear()`
  - Implements `IEnumerable<T>` for `foreach` support

## Example Usage
```csharp
var list = new DoublyLinkedList<string>();

list.AddFirst("B");
list.AddFirst("A");
list.AddLast("C");

list.PrintForward(); // A -> B -> C -> null
list.PrintBackward(); // C -> B -> A -> null
