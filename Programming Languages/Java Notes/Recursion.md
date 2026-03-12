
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


## Recursive Backtracking