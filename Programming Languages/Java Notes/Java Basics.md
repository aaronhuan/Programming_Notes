PascalNamingConvention for Classes
camelNamingConvention for Methods

### Variables
initialize variables w/ ``` type var_name``` 
```java
public class Main{
	public static void main(string[] args){
		byte age = 30;
		int viewsCount = 123_456_789; //can use _ like , to seperate numbers
		long viewsCountExtra = 3_123_456_789L; // L in suffix to denote long
		double price = 10.99; //works but too big 
		float actualPrice = 10.99F; //F in suffix for float
		char letter ='A';
		boolean isEligible = false;
	}
}
```

### Constants
```final``` before initializing variable
i.e. ```final float PI = 3.14F```

### Types
Primitive types 

| Type    | Byte | Range                |
| ------- | ---- | -------------------- |
| byte    | 1    | [-128, 127]          |
| short   | 2    |                      |
| int     | 4    |                      |
| long    | 8    |                      |
| float   | 4    | 6-7 decimal digits   |
| double  | 8    | 15-16 decimal digits |
| char    | 2    |                      |
| boolean | 1    | true/false           |

#### Type Casting 
widening (implicit): smaller -> bigger
(byte -> short -> int -> long -> float -> double)

narrowing (explicit): bigger -> smaller
need to use ```()```
i.e. 
```java
long bigNum = 10000L;
int same = (int) bigNum;
```

#### Reference Types
Stores the address of the object, not the actual value
will need to allocate memory
[[OOP]] [[Collections Framework]]

i.e.
```java
public class Main{
	public static void main(String[] args){
		Date now = new Date();
	}
}
```

##### Primitive Wrapper Class
Wrapper Classes allow Data structures like `ArrayList` to hold an `Integer`
 *also allows additional built-in methods such as `Integer.MAX_VALUE` and `Integer.parseInt("42")`*

will have to use `.equals` and not `==`/`!=`

boxing = convert primitive → wrapper class

autoboxing = automatic conversion (boxing)

unboxing= reverse boxing, wrapper class → primitive

auto-unboxing = automatic conversion (unboxing)

```java
int i =5;
Integer ii = new Integer(i); //boxing 
Integer jj = i; // autoboxing

int i = ii.intValue(); //unboxing
int i = ii; // auto-unboxing 

```

##### Strings
Strings are reference type
``` String message = new String("Hello World")``` is redundant 
do: ```String message = "Hello World"```

if 2 variables = same string, the reference will be the same 
use ```new String()``` this time to get a new String object
i.e.
```java
String message = "Hello World";
String message2 = "Hello World"; 

// message and message2 will reference same address 
String message = "Hello World";
String message2 = new String("Hello World"); // different address 
```

###### Some String Methods 
modifications will always return new string object (so redefine it if u want to keep modification)

`.equals()` → check equivalence
`.equalsIgnoreCase()` → check equivalence and ignore case
`.contains()` → check if substring is in a string (like an in in python)
`.length()` → get length
`.substring( , )` → get substring of a string can have 1 or 2 inputs if 2: (inclusive, exclusive]
`.toUpperCase()` →upper case
`.toLowerCase()` → lower case
`.charAt()` → get char in the index position
`.indexOf()` → get the index of char
`.replace(,)` → replace target w/ replacement
`.trim()` → remove white space

###### String Builder
manipulating String without having to remake -> reassign b/c Java Strings are immutable 
	`StringBuilder sb = newStringBuilder();` ← init

	note if you know the max characters u need write it since its more expensive for java to dynamically resize it for u

	`StringBuilder sb = newStringBuilder(32);`

 `.append()` ← to add a String or anything
`.toString()` ← to turn a string builder to a string
`.delete(i,j)`← to delete all characters from the string from index i to j-1
`.deleteCharAt(i)`← to delete one character from the string at index i


## If statements & switch

```java
if(cond){

}else if {

}else{
}
```

if it’s only 1 line of code per condition then that particular block does not need {}

```java
switch (value) {
	case cond:
		..
		break;
		
	case cond:
		..
		break;
	default:
		..
		// no need for break; b/c we are at the end
			
}
```

## Loops

### For Loops

```java
// runs 5 times
        for (int i = 0; i < 5; i++) {
            System.out.println("sparkling water is spicy water");
        }

```

### For Each

```java
for (String fruit: fruitlist){
	system.out.println(fruit);
}
```

### While Loops

```java

// runs 5 times
int i = 0;
while (i < 5) {
    System.out.println("sparkling water is spicy water");
    i++;
}

```

### Do-While

```java
i = 0;
do {
    System.out.println("sparkling water is spicy water");
    i++;
} while (i < 5);
```



## User input

use `Scanner` class by `*import java.util.**`

`Scanner console = new Scanner (System.in);`

`System.out.println("Age: ");` ← prompts input

`console.next()` method to get the input

- `.nextInt()` - read an integer and return it
- `.nextDouble()` - read in a floating-point value and return it
- `.next()` - read in a single” word” and return it (ie aaron huang, it only reads aaron)
- `.nextLine()` - read in a “line” of input and return it


## Arrays

must be same data type

- fixed data structure (cannot shrink/expand after declared)
- contiguous allocation in consecutive memory cells
    - can create offset after knowing address of first element

### Declare & Initialize

declare in a method

`*datatype[] *arrayname`

ie

```java
public static void printArray(int[] array){
	...
}
```

initialize in method-

```java
int[] intArray =  new int[5]; // specifify size in []

int[] intArray = {1, 2, 3, 4, 5};
//or
// int[] intArray = {1, 2, 3, 4, 5};
int[] intArray;
intArray = new int[]{1, 2, 3, 4, 5};
```

multidimensional array

```java
//int [][] numbers = new int[2][3];
//numbers[0][0] = 1; // everything else is init to 0
//[row][column]
// or 
int[][] numbers = { {1, 2, 3}, {4, 5, 6 } };

```

### Attributes

length is an attribute `.length` , don’t use it like a method `~~.length()~~`

### Methods

- `Arrays.toString(arr_name)` - puts it into a string so u can use or print
- `Arrays.deepToString(arr_name)` - same as above but for multi-dimensional arrays
- `Arrays.equals(arr1,arr2)` - to check the equality of the contents
- `Arrays.deepEquals(arr1,arr2)`- same as equals but for 2d/+
- `Arrays.sort(*arr_name)` - sorts the array

### Iterating

```java
for (int i = 0; i < intArray.length; i++) {
  System.out.println(intArray[i]);
}
```

or use element base loop

## Stack & Heap JVM
Stack is used to store local variables & function call information
Heap is used to store objects created with the ==new== keyword.

Stack managed by JVM.
Heap managed by the garbage collector.
![[Pasted image 20260310221204.png]]

[Java Visualizer](https://cscircles.cemc.uwaterloo.ca/java_visualize/#mode=edit)
### Garbage Collector
- Java automatically **frees heap memory** for objects that are no longer referenced
- You don't manually free memory like in C/C++

**How it works roughly:**
- GC runs periodically in the background
- It finds objects with **no references** pointing to them and deletes them
- You can't control exactly _when_ it runs, but you can suggest it with `System.gc()` (not guaranteed)

## Generic Types

## Generic Types
use T as a placeholder of a type 

```java
// T is the placeholder
public class Box<T> {
    T item;
    
    void put(T item) {
        this.item = item;
    }
    
    T get() {
        return item;
    }
}

public class Main {
    public static void main(String[] args) {
        // T gets replaced with Integer
        Box<Integer> intBox = new Box<>();
        intBox.put(42);
        System.out.println(intBox.get());  // 42
        
        // same class, T gets replaced with String
        Box<String> strBox = new Box<>();
        strBox.put("hello");
        System.out.println(strBox.get());  // hello
        
        // same class, T gets replaced with Dog
        Box<Dog> dogBox = new Box<>();
        dogBox.put(new Dog("Rex"));
        System.out.println(dogBox.get().name);  // Rex
    }
}
```
Same class, works for any type. 
Without generics you'd need `IntBox`, `StringBox`, `DogBox` as separate classes which is obviously impractical.

class name = what the thing is 
<type> = what the thing holds/works with



