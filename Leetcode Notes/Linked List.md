> different from` java.util.linkedlist` which is an implementation

## Conceptually:
### Singly linked List
```java 
/*Definition for singly-linked list. */
public class ListNode {
	int val;
	ListNode next;
	ListNode() {}
	ListNode(int val) { this.val = val; }
	ListNode(int val, ListNode next) {
		 this.val = val;
		 this.next = next;
	}
}
  
```
*note : * `ListNode()` -> creates a new `ListNode` w/ value =0 

basic singly linked list looks like this 
a -> b -> c ->null 

`.next` = to get next node 
`.val` = to get the value of node

how you would iterate: `ListNode cur = cur.next;`

common steps:
find middle: iterate through the LL to get the length -> length/2
this finds the middle (odd), 2nd middle/right middle (even)

### Doubly linked list 



### Circular Linked List


### Skip List



## Algorithms:
### Fast-slow pointer: Floyd's tortoise and hare
> Have 1 pointer iterate 1 step while the other iterate 2 steps in the linked list

meaning `fast` does `slow` # of steps + an additional cycle
->  `fast` does 1 more loop relative to `slow`

### Usage:
#### Cycle detection
-> guarantees to meet in 1 point if there is a cycle 

conceptually: 
>the fast pointer gets "away" from the slow pointer further by 1 each step. This also means it gets "closer" to "catching up" with the slow pointer if there is a cycle and it is "behind" the slow pointer


sample implementation:
```java
public class Solution {
    public boolean hasCycle(ListNode head) {
        ListNode fast = head;
        ListNode slow = head;

        while(fast!=null && fast.next!=null){
            fast = fast.next.next;
            slow = slow.next;
            if(fast==slow){
                return true;
            }
        }
        
        return false;
    }
}
```

#### Getting a nth node from the tail
->can use fast & slow to get the __ __# node from the tail

conceptually:
> iterate through the linked list with the fast pointer __# and then iterate fast and slow by 1 step until fast `==null`

this gets u the __# node from the tail 
	i.e. get 2nd node from the tail 
		is just increment fast from a `dummy head -> head` 
		2+1 (include dummy head) 	
		and then increment fast & slow by 1 until fast `==null`

```java
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        ListNode aheadPtr = head;
        ListNode dummyhead = new ListNode(0,head);
        ListNode prevPtr = dummyhead;

        for(int i=0; i<n; i++){
            aheadPtr= aheadPtr.next;
        }

        while(aheadPtr!=null){
            aheadPtr= aheadPtr.next;
            prevPtr =prevPtr.next;
        }
        prevPtr.next= prevPtr.next.next;

        return dummyhead.next;
    }
}
```


#### Cycle start detection
-> first determine if there is a cycle [[Linked List#Cycle detection]]

we know `fast` = `slow`+cycle
when they meet `fast` position = slow 

say slow travels 
`h= steps from head to cycle start` 
`i= steps inside the cycle`

that means fast is 
`c = a whole cycle`
`h+i+c`
algebraically that is `c = h+i`

if we want to find the start of the cycle then we need to find `h`
`h+i+c`

algebraically that is 
`h = c-i`

so fast pointer needs to take `c-i` steps from current position to get to the start of the cycle

what is `c-i`? `c-i = h+i-i =h`
so u just need to take `h` number of steps from the current position to get to the start of the cycle 

this is why u put a pointer to the head node 
and increment both pointers by 1 until they meet
since they both take `h` steps to get to the start of the cycle

```java
/**

 * Definition for singly-linked list.

 * class ListNode {

 *     int val;

 *     ListNode next;

 *     ListNode(int x) {

 *         val = x;

 *         next = null;

 *     }

 * }

 */

  

 /**

 given head of ll

 return node where cycle begins

  

 first find the intersection after slow and fast first intersections

 -> move fast into the head of the ll-> increment both until they meet again

  

 1. make sure to do edge cases : []

 2. if there is no cycle (check using slow fast pointer intersect)

 3. then do the above

  

  */

public class Solution {

    public ListNode detectCycle(ListNode head) {

        if (head ==null) return null;

  

        ListNode fast = head;

        ListNode slow = head;

  

        Boolean cycle = false;

  

        while(fast!=null && fast.next!=null){

            fast=fast.next.next;

            slow = slow.next;

  

            if(fast==slow){

                cycle=true;

                break;

            }

        }

  

        if(cycle==false){

            return null; //no node

        }

  

        fast=head;

  

        while(fast!=slow){

            fast=fast.next;

            slow=slow.next;

        }

  

        return fast;

    }

}
```