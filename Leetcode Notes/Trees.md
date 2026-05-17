## What is a Tree?
**Root**: The top node (has no parent)
**Leaf**: Nodes at the very bottom (have ==no== children)
**Edge**: The link between two nodes
**Height**: The ==number of edges== from a node to the <u>deepest leaf</u>. (root's height is the tree's height)
**Depth**: The ==number of edges== from the <u>root</u> to that specific node 

## Structural Constraints

### Generic Tree 
no constraints
### Binary Tree
Every node has **at most** two children (Left and Right)

### Binary Search Tree (BST)
- **Left** child is always smaller than the parent
- **Right** child is always greater than the parent
- *Why?* makes searching *O(log n)*, similar to Binary Search in an array *when balanced*

`root.left.val < root.val < root.right.val`

^ this is not ONLY the parent child relationship 
```
      20
     /  \
    10   30
      \
       25   ← ❌ problem

10<25✅
BUT 20<25 ❌
this 25 should be on the right subtree from 20 
```

## Traversals 
![[Pasted image 20260330223203.png]]
These 3 traversals can be implemented using recursion 
(add help method `public __ void (TreeNode, List)` and recurse by calling `TreeNode.left` `TreeNode.right` and `List.add(TreeNode)` in different orders 


| **Traversal Type**    | **Order of Visit**                                 | **Best Use Case**                                      |
| --------------------- | -------------------------------------------------- | ------------------------------------------------------ |
| **Pre-Order** (DFS)   | Root $\rightarrow$ Left $\rightarrow$ Right        | Copying a tree or prefix notation.                     |
| **In-Order** (DFS)    | Left $\rightarrow$ Root $\rightarrow$ Right        | **Crucial:** Returns values in sorted order for a BST. |
| **Post-Order** (DFS)  | Left $\rightarrow$ Right $\rightarrow$ Root        | Deleting a tree (delete children before parent).       |
| **Level-Order** (BFS) | Top $\rightarrow$ Bottom, Left $\rightarrow$ Right | Finding the shortest path or processing "layers."      |

Level order needs a queue to iterate through
-> get the size of the level -> iterate through the queue through the size -> add children / add value to list when needed


## Recursion
Almost every tree problem can be solved by saying
> I don't know how to solve this for whole tree, but i can solve it if i know the answer for the **left** child and the **right** child.

Example (find max value):
1. base case: if node is null, $- \infty$
2. recursive step: $MAX = max (node.val, findMax(left), findMax(right))$

do i need to go deep (DFS) or wide (BFS)
leaf /height = DFS
neighbors /layers = BFS



## Trie
>Trie ("try", from re**trie**val) is similar to tree & stores strings 
>each node represents a single character.

Insert, Delete, & Search are fast

-> common prefixes share the same path. "cat", "car" and "card" all share c->a path.

makes Tries ideal for 
- Prefix-based search ("autocomplete")
- Word existence checks
- Longest common prefix problems
- Dictionary/spell-check problems

![[Pasted image 20260406100202.png]]

the `TrieNode Class`
```java
class TrieNode {
    TrieNode[] children;
    boolean isEnd;

    public TrieNode() {
        // 26 slots, one per lowercase letter a-z
        // children[0] = 'a', children[1] = 'b', ..., children[25] = 'z'
        children = new TrieNode[26];
        isEnd = false;
    }
}
```

* The root is an "empty" node -> holds no character itself.
* You don't store the actual character inside a node but is represented as one of it's children indexed
	i.e. `insert("cat")`
		store 'c' via `root.children[2]`
		`index 2 = 'c'-'a'`
		`null`= child doesn't exist
* `isEnd` stores a boolean meant to signify if it's the end of a word or not   (

```java
class Trie {
    private TrieNode root;

    public Trie() {
        root = new TrieNode();
    }

    // O(m) where m = length of word
    public void insert(String word) {
        TrieNode curr = root;
        for (char ch : word.toCharArray()) {
            int idx = ch - 'a';
            if (curr.children[idx] == null) {
                curr.children[idx] = new TrieNode(); // create node if missing
            }
            curr = curr.children[idx];              // walk down
        }
        curr.isEnd = true; // mark end of word
    }

    // O(m) — exact word lookup
    public boolean search(String word) {
        TrieNode curr = root;
        for (char ch : word.toCharArray()) {
            int idx = ch - 'a';
            if (curr.children[idx] == null) return false; // path doesn't exist
            curr = curr.children[idx];
        }
        return curr.isEnd; // must be a complete word, not just a prefix
    }

    // O(m) — prefix lookup (autocomplete check)
    public boolean startsWith(String prefix) {
        TrieNode curr = root;
        for (char ch : prefix.toCharArray()) {
            int idx = ch - 'a';
            if (curr.children[idx] == null) return false;
            curr = curr.children[idx];
        }
        return true; // don't care if it's a word end — just that the path exists
    }
}
```


| Operation    | Time | Notes                       |
| ------------ | ---- | --------------------------- |
| `insert`     | O(m) | m = word length             |
| `search`     | O(m) | walks at most m nodes       |
| `startsWith` | O(m) | same walk, different return |


## Heap / Priority Queue
>A binary tree that satisfies one rule - heap property:
>  - Min-heap: every parent is smaller than or equal to its children. The minimum element is always at the top.
>  - Max-heap: every parent is larger than or equal to its children. The maximum element is always at the top. 

-> can always grab min (or max) in O(1), and insert/remove in O(log n)
![[Pasted image 20260409103803.png]]

A heap looks like a tree but stored as a flat array.
a complete binary tree, there are no gaps - can compute parent/child positions w/ math

for node in index `i`:
- Left child -> `2 * i + 1`
- Right child -> `2 * i + 2`
- Parent -> `(i - 1) / 2`
![[Pasted image 20260409104000.png]]
Under the hood, Java's `PriorityQueue` is this exact array.

`PriorityQueue` in java is min-heap by default. To get max-heap, pass a comparator.
```java
import java.util.PriorityQueue;
import java.util.Collections;

// MIN-HEAP (default) — smallest element at top
PriorityQueue<Integer> minHeap = new PriorityQueue<>();

// MAX-HEAP — largest element at top
PriorityQueue<Integer> maxHeap = new PriorityQueue<>(Collections.reverseOrder());

// or with a lambda (same thing):
PriorityQueue<Integer> maxHeap = new PriorityQueue<>((a, b) -> b - a);
```

Core operations:
```java
PriorityQueue<Integer> pq = new PriorityQueue<>();

pq.offer(5);   // insert — O(log n)
pq.offer(1);
pq.offer(3);

pq.peek();     // look at top WITHOUT removing — O(1)  → returns 1
pq.poll();     // remove AND return top — O(log n)      → returns 1
pq.size();     // number of elements
pq.isEmpty();  // true/false
```
How is offer and poll O(log n)? 
**Insert (offer):** Add to the end of the array, then "bubble up" — swap with parent if smaller (min-heap).

**Remove (poll):** Swap root with last element, remove last, then "bubble down" — swap with smaller child repeatedly.

insert visualization:
![[Pasted image 20260409104525.png]]
![[Pasted image 20260409104538.png]]
![[Pasted image 20260409104547.png]]

remove visualization:


### More on Comparator
comparators go inside the () while initializing 
using lambda:
```java
PriorityQueue<Integer> maxHeap = new PriorityQueue<>((a, b) -> b - a);
```
in this case `(a,b)` is the established order 

the subtraction reinforces the rule
negative = keep the order `(a,b)` 
positive = flip the order `(b,a)`


priority heap = naturally min heap (1,2,3,4,5,6) so we order the smaller one in the front
	using this logic 1-2 = negative, so `(a,b) -> a - b` = negative

this also means `(a,b) -> b-a` : w/ `b-a` = negative when `b<a` so it would be a -> b 

concise:
`(a,b)` is the established order 
what math can i do to reinforce that?

- negative = keep `a,b` 
- positive = switch order, `b,a`

so we want ascending `1,2,3,4,5,6,7,8,9`
say `(a,b)` = 1,2
what we we need to keep the order?
`a-b` 
1-2 = -1 (negative)

and if we want descending `8,4,1`
`(a,b)` = 8,4
its `b-a` 

 4-8 = -4 (negative)
