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

#### Strings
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

##### Some String Methods 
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

##### String Builder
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


## Basic Class/Functions/Methods

in both cases java calls them methods

- static methods = python functions (**not tied to an object**)
- non-static methods/instance = python methods (**tied to an object**)

format of most static methods (signature)

`public static *return-type* *method-name* (*parameters*)`

declaration of main method

- `public static void main (String[] args){...}` // entry point of Java programs
    - `String[] args` is for command-line arguments passed to the program

call static methods by their name and their inputs
```java
public class Main {
  static void myMethod() {
    System.out.println("I just got executed!");
  }

  public static void main(String[] args) {
    myMethod();
  }
}

// Outputs "I just got executed!"
```


Access Modifiers for Class and Methods 
*note* top-level class can only be public/no modifier (package restricted)

| Modifier    | **Class** | **Package** | **Subclass** | **World** |
| ----------- | --------- | ----------- | ------------ | --------- |
| Public      | Y         | Y           | Y            | Y         |
| Protected   | Y         | Y           | Y            | N         |
| No Modifier | Y         | Y           | N            | N         |
| Private     | Y         | N           | N            | N         |
### Method Modifiers (Overriding)

Narrowing/widening **does** apply here. Subclass can widen or keep the same, but **never narrow**:

java

```java
class Animal {
    protected void speak() { }
}

class Dog extends Animal {
    public void speak() { }    // ✅ widening
    private void speak() { }   // ❌ narrowing — breaks Animal's contract
}
```

The reason: if someone holds an `Animal` reference, Java guarantees `speak()` is at least `protected`. Narrowing it breaks that promise.

---

### Class Modifiers (Extending)

Narrowing/widening **does not** apply here. The subclass picks its own modifier freely — the only requirement is that it can **see** the parent:

java

```java
// package: animals
class Animal { }           // package-private

// same package
public class Dog extends Animal { }  // ✅ Dog is public, Animal is package-private — fine

// different package
public class Bird extends Animal { } // ❌ can't see Animal, won't compile
```

And once extended, each class is governed by its **own** modifier independently:

java

```java
// different package, using Dog
Dog d = new Dog();   // ✅ Dog is public
Animal a;            // ❌ Animal is package-private, invisible here
```

---

### The Core Distinction

- **Methods** → narrowing/widening matters because overriding creates a **contract**
- **Classes** → no contract, just ask **"can I see the parent?"** — if yes, extend it with whatever modifier you want

___
### Other Key Words
`static` - Belongs to the **class itself**, not to any instance. You don't need to create an object to use it:

```java
class MathHelper {
    static int add(int a, int b) { return a + b; }
}

MathHelper.add(2, 3);  // ✅ no object needed
```

`non-static` - Belongs to instances, each object has its own copy
```java
class Dog {
    String name;  // each Dog object has its own name
}

Dog d1 = new Dog();
d1.name = "Rex";
Dog d2 = new Dog();
d2.name = "Buddy";  // d1.name is still "Rex"
```

`void`- Just means the method **returns nothing**:
```java
void bark() { System.out.println("woof"); }  // no return statement needed
int getAge() { return 5; }                   // must return an int
```

`final` - Means **can't be changed** — but what "changed" means depends on context:
```java
// final variable — can't be reassigned
final int x = 5;
x = 10;  // ❌ compile error

// final method — can't be overridden by subclass
class Animal {
    final void breathe() { }
}
class Dog extends Animal {
    void breathe() { }  // ❌ can't override a final method
}

// final class — can't be extended at all
final class Animal { }
class Dog extends Animal { }  // ❌ can't extend a final class
```

| Keyword            | Means                                 |
| ------------------ | ------------------------------------- |
| `static`           | belongs to the class, not an instance |
| `void`             | method returns nothing                |
| `final` (variable) | can't be reassigned                   |
| `final` (method)   | can't be overridden                   |
| `final` (class)    | can't be extended                     |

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
- `Arrays.sort(*arr_name)` - sorts the array

### Iterating

```java
for (int i = 0; i < intArray.length; i++) {
  System.out.println(intArray[i]);
}
```

or use element base loop