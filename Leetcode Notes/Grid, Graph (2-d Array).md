## Initialize
`int[][] empty = new int[20][10];`
`int[][] dir = {{1,0}, {-1,0}}`

think of 2d Array as this:
1 array going down

| 0   |
| --- |
| 1   |
| 2   |
| 3   |
which are rows 

and within each row there are columns

| 0   | 1   | 2   | 3   |
| --- | --- | --- | --- |
![[Pasted image 20260503222052.png|458]]

to iterate through each cell 
```java
int[][] grid = [2][3]; // rows = 2, col = 3

for(int r=0; r<2; r++){
	for(int c=0; c<3; c++){
		System.out.println(grid[r][c]);
	}
}
```



## Grid Questions 
often we have to do something based on the value of a cell 
and this includes traversing through it 

### Directions
so use this 2-d array for traversal 
`int[][] dir = {{-1,0}, {1,0}, {0,-1}, {0,1}}`
top, bottom left right   respectively

if we wanted diagonal we add
`{-1,-1}, {-1,1}, {1,-1}, {1,1}`
top left, top right, bottom left, bottom right    respectively

### Validity
we have to test validity of a coordinate when looping and recursing
commonly this is used to see that the `[r][c]` are within bounds
```java
if(r<0 || r>=grid.length|| c<0 || c>=grid[0].length) return;
```
