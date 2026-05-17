`size()` - get size/length of collection`map.size()`

## List

`add()` - add an object `al.add("Geeks");`/ `a1.add(1, "B")` (in the one w/ index, it pushes the og to the right and shifts everything down

`set()` - update index `al.set(1, "For");`

`lastIndexOf()` / `IndexOf()` - search `int l = al.lastIndexOf(2);` / `int i = al.indexOf(2);`

`remove()` - remove object`al.remove(1);` / `a1.remove("someString")` / `a1.remove( (Character) 'a')` / `a1.remove( (Integer) 1`

`get()` - get object at index `a1.get(2);`

### ArrayList

Resizable array that stores objects.

Arrays are fixed in size. ArrayLists can change (dynamic)

import it: `import java.util.ArrayList;`

make it: `ArrayList<*type*> list = new ArrayList<>();`

i.e. `ArrayList<Integer> list = new ArrayList<>();`

- you do not need to specify the type again in the second <>, java can infer it

### LinkedList

[Linkedlist](https://www.notion.so/Linkedlist-1f609454a23080b0bbafccfd7760f149?pvs=21)

ONLY Doubly Linked List, has pointer to previous and next node.

import it: `import java.util.LinkedList;`

make it: `LinkedList <*type*> list = new LinkedList<>();`

can treat it as a stack

`.push()`

`.pop()`

```java
LinkedList <String> linkedList = new LinkedList<String>();

linkedList.push("A");
linkedList.push("B"); // at this point linikedList = [B,A]  b is on top
linkedList.push("C");
linkedList.push("D");
linkedList.push("F"); // [F, D, C, B, A] from top to bottom ->
linkedList.pop(); // [D, C, B, A]

```

can treat it as a queue

`.offer();`

`.poll();`

```java
LinkedList <String> linkedList = new LinkedList<String>();

linkedList.offer("A");
linkedList.offer("B"); // at this point linikedList = [B,A]  b is on top
linkedList.offer("C");
linkedList.offer("D");
linkedList.offer("F"); // [F, D, C, B, A] from top to bottom ->
linkedList.poll(); // [D, C, B, A]

```

---

## Set

- use iterator to traverse & get

### HashSet

unordered set (“hashed” all over the place)

`add()` - add to HashSet

`contains()` - return true if object is in, else false

`isEmpty()` - check if its empty

import it: `import java.util.HashSet;`

make it: `HashSet <*type*> list = new HashSet<>();`

i.e. `HashSet<Integer> hashbrowns= new HashSet<>();`

### LinkedHashSet

requires more storage, both hash table and linked list - ordered hashset

### TreeSet

sorted set but not ordered

---

## Map

`put()` - put key value `map.put("apple", 0.50);`

`remove()` - remove key-value `map.remove("apple");`

`get()` - get the value associated with key `map.get("apple");`

`getOrDefault()` - get the value or if it's null return a default value `map.containsKey("apple");`

`containsKey()` - returns bool if key is in `map.containsKey("apple");`

`containsValue()`- returns bool if value is in `map.containsvalue(0.50);`

`keySet()-` get all keys `map.keySet()`

### HashMap

Allows one null key, many null values

key-value pair, key = unique- values can be duplicated

if you write the key again, it will override the previous value

need to parameterize both the key and the value

import it: `import java.util.HashMap;`

make it: `HashMap< *key type, value type*> list = new HashMap<>();`

- ie `HashMap <String, Double> map = new HashMap<>();`

### LinkedHashMap

Allows one null key, many null values

maintains insertion order

import it: `import java.util.LinkedHashMap;`

make it: `LinkedHashMap< *key type, value type*> list = new LinkedHashMap<>();`

### TreeMap

no null keys

sorted keys

import it: `import java.util.TreeMap;`

make it: TreeMap`< *key type, value type*> list = new TreeMap<>();`

---

## Queue/ Deque

*Can use linkedlist when needed 
```Java
// For Stack (LIFO)
Deque<Integer> stack = new ArrayDeque<>(); 
stack.offerFirst(1); // Push to head
stack.pollFirst();   // Pop from head
stack.peekFirst();   // Peek at head

// For Queue (FIFO)
Deque<Integer> queue = new ArrayDeque<>();
queue.offerLast(1);  // Add to tail
queue.pollFirst();   // Remove from head
queue.peekFirst();   // Look at head
```

#### ArrayDeque

combine array and queue, resizable double ended queue

can be used as a stack an a queue (so double ended)

import it: `import java.util.ArrayDeque;`

make it: TreeMap`ArrayDeque<*type*> list = new ArrayDeque<>();`

#### PriorityQueue

Heap-based queue

default is min-heap (smallest has highest priority)

import it: `import java.util.PriorityQueue;`

make it: `PriorityQueue<*type*> list = new PriorityQueue<>();`