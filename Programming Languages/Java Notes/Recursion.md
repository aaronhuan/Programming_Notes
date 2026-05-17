
## Recursion
[CodingBat Java](https://codingbat.com/java)
Recursive program the solution to the base case is provided and the solution to the bigger problem is expressed in steps from the base case.

The main 3 points of coding/knowing a function that is recursive is 
1. **Base case** – when to stop
2. **Tracked parameter** – what's changing each call
	- This can be a parameter, global variable, instance variable
	- just something that keeps track of the state
3. **Progress toward base case** – modifying the parameter so you eventually hit it

```java
int fact(int n)  
{  
    if (n < = 1) // base case  
        return 1;  
    else      
        return n*fact(n-1);      
}
```


usually -> return the recursive call when u need the return value
don't return it when u don't (i.e. the function writes directly on a list)

## Recursive Backtracking
~brute force try every possible choice

pattern:
```java
void backtrack(...) {
    if (return case) { //return case
        collect result;
        return;
    }
    
    if (stop case){
	    return
    }

    for (each option) {       // loop tries all siblings
        pick(option);
        backtrack(...);       // go deeper (children)
        unpick(option);       // undo so next sibling starts clean
    }
}
```

[[Combinatorics]]

### Subsets 
give me all subsets of `[1,2,3]` -> `[], [1], [2], [3], [1,2], [1,3], [2,3]`

| Start index | Collect When?   |
| ----------- | --------------- |
| yes (i+1)   | when size `==k` |

### Combinations (order doesn't matter)
i.e. give me all possible combinations of 3 unique characters in the alphabet.

| Start index | Collect When? |
| ----------- | ------------- |
| yes (i+1)   | every call    |

if NOT unique (i.e. Combination Sum), when u can reuse a value

| Start index                         | Collect When?                  |
| ----------------------------------- | ------------------------------ |
| yes (i for reuse, i+1 for no reuse) | when `==sum` or `remaining =0` |


![[Pasted image 20260421232145.png]]
###  Permutations (order does matter)
can have the same "combination" but different ordering i.e. `[1,2], [2,1]` is valid

| Start index | Used Array? | Collect when?    |
| ----------- | ----------- | ---------------- |
| always 0    | yes         | when `size == n` |
Mainly logic to think about here:
say array `[1,2,3]`

in permutations for this array there's only 3 spots `[_,_,_]`
and the options dwindle as you pick each spot 
`[1,(2/3),(whatever's left)]` as an example

we CAN use `contains()` but it runs O(n) b/c it checks every place
Instead we can have a boolean used array `boolean[]` 
after we pick an option we write `arr[i] = true`, letting the backtracking know we already used this 

example
```java
 public void backtrack (int[] nums, boolean[] used,
 List<Integer> curr){

        if(curr.size() == nums.length){ //return condition
            result.add(new ArrayList<>(curr)); //add a new arraylist w/ same values
            return; //stop recursing
        }

  
		//i=0 b/c order mastter so its fair to use the ones that were already used but in another placement
        for(int i=0; i<nums.length;i++){
            if(used[i]==true) continue; //skip if it is already used
            
            //add the [1.2.3]
            curr.add(nums[i]);
            used[i] = true; //limit it now ie [2,3]
            
            backtrack(nums, used, curr); //backtracking aspect
            
            used[i]= false; //remove it 
            curr.remove(curr.size()-1);
        }

    }
```




| Problem type    | Start index?                            | Used array? | Collect when?         |     |
| --------------- | --------------------------------------- | ----------- | --------------------- | --- |
| Subsets         | yes (`i+1`)                             | no          | every call            |     |
| Combinations    | yes (`i+1`)                             | no          | when `size == k`      |     |
| Combination Sum | yes (`i` for reuse, `i+1` for no reuse) | no          | when `remaining == 0` |     |
| Permutations    | no (always 0)                           | yes         | when `size == n`      | )   |
### Pruning — What Makes It Fast

Without pruning, backtracking is pure brute force. Pruning means: before recursing, check if this path could possibly work. If not, skip it entirely.

```java
// combination sum — prune if we've already exceeded target
if (remaining < 0) return; // this one line eliminates entire subtrees

// permutations — prune if element already used
if (used[i]) continue;

// subsets with duplicates (LC 90) — prune duplicate branches
if (i > start && nums[i] == nums[i-1]) continue;
```


| Problem         | Time       | Notes                                    |
| --------------- | ---------- | ---------------------------------------- |
| Subsets         | O(n × 2ⁿ)  | 2ⁿ subsets, each costs O(n) to copy      |
| Permutations    | O(n × n!)  | n! permutations, each costs O(n) to copy |
| Combination Sum | O(n^(t/m)) | t=target, m=min candidate — exponential  |


### with/without start index visualization
say array `[1,2,3]`
with start index 
`[], [1], [2], [3], [1,2], [1,3], [2,3], [1,2,3]`
w/o start index 
`[],[1],[2],[3], [1,2], [1,3], [2,1], [3,1]` etc 