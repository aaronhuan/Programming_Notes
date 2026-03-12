## What problem does OOP solve?

w/o OOP = global data, tight coupling (change 1 = break others), messy, hard to debug

w/ OOP

structure around data & behaviors

- Encapsulation
- Abstraction
- Modularity
- Local Reasoning
## Class & Method  
### Calling Outside Classes
If I have a class JimmyJohns for Jimmy John's pizza 
``
```java
public class JimmyJohns {  
    //code…  
    public String getPizzaOrder(int id) {...}

}
```
and I want to access it from the Customer class. All I would need to do is this.
```java

public class Customer {  
    //code..  
    public void requestOrder() {  
      JimmyJohns connection = new JimmyJohns();  
      this.recentOrder = connection.getPizzaOrder(this.id);  
    }
}
```

---
### Static vs Non-Static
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

- static methods = python functions (**not tied to an object**)
- non-static methods/instance = python methods (**tied to an object**)
---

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

## Encapsulation
Encapsulation regulates the users ability to access certain fields/ make changes outside the intended use.

Encapsulation enforced invariants 
>invariant (something that is true) protection aka enforce correctness

ie

`account.balance = -1_000_000; // perfectly legal`

vs

```java
public boolean withdraw(int amount) {
        if (amount > balance) return false;
        balance -= amount;
        return true;
    }
```

## Inheritance
> Inheritance - quite literally to receive that is passed down from another 

In programming sense Methods and/or fields are passed down. 

| Inheritance                                          | Composition                                               |
| ---------------------------------------------------- | --------------------------------------------------------- |
| is-a                                                 | has-a                                                     |
| cannot change the class we are inheriting at runtime | more flexible, only define a type we use                  |
| cannot extend from a final class                     | reuse even from final classes                             |
| need parent to test child class                      | allows test the implementation of the classes independent |
| extend only 1 class                                  | allows use functionality from different classes           |
Conceptual example
A teacher or student IS-A Human.
A student HAS-a major, a teacher HAS-A student

### Parent and Child Class
Also can be referenced as Super & Sub-class respectively

```java
class Animal {
    String name;
    int age;
    
    Animal(String name, int age) {
        this.name = name;
        this.age = age;
    }
}

class Dog extends Animal {
    String breed;
    
    Dog(String name, int age, String breed) {
        super(name, age);    // sets up the Animal part first
        this.breed = breed;  // then sets up the Dog specific stuff
    }
}
```
In this case Animal is the parent class and Dog is the child class

So when you do:

java

```java
Dog d = new Dog("Rex", 3, "Husky");
```

The order of what happens is:

1. `super(name, age)` runs → Animal constructor sets `name = "Rex"`, `age = 3`
2. `this.breed = "Husky"` runs → Dog sets its own field

so Dog get ALL the things animal has 




````java
class Animal {
    String name;
    int age;
    String type = "Animal";
    String habitat = "Earth";  // only in Animal, Dog never redefines this

    Animal(String name, int age) {
        this.name = name;
        this.age = age;
    }

    void eat() {
        System.out.println(name + " is eating");
    }

    void speak() {
        System.out.println("Some animal sound");
    }

    void breathe() {
        System.out.println(name + " is breathing");  // only in Animal
    }
}

class Dog extends Animal {
    String breed;
    String type = "Dog";  // conflicts with Animal's type field

    Dog(String name, int age, String breed) {
        super(name, age);        // calls Animal constructor to set name and age
        this.breed = breed;
    }

    @Override
    void speak() {
        super.speak();           // calls Animal's speak() first
        System.out.println(name + " says: Woof!");
    }

    @Override
    void eat() {
        super.eat();             // calls Animal's eat() first
        System.out.println(name + " is chewing a bone specifically");
    }

    void printTypes() {
        System.out.println(type);        // Dog (child field)
        System.out.println(super.type);  // Animal (parent field)
    }

    void fetch() {
        breathe();               // no super needed, only Animal has it, Java finds it automatically
        System.out.println(habitat);    // no super needed, only Animal has it
        System.out.println(name + " fetched the ball!");
    }
}

public class Main {
    public static void main(String[] args) {
        Dog d = new Dog("Rex", 3, "Husky");

        d.speak();
        System.out.println("---");
        d.eat();
        System.out.println("---");
        d.printTypes();
        System.out.println("---");
        d.fetch();       // calls breathe() and uses habitat directly, no super needed
        System.out.println("---");

        // heap/GC demo
        Dog d2 = new Dog("Max", 5, "Poodle");
        d2 = null;  // Max now unreachable, eligible for GC
    }
}
```

**Output:**
```
Some animal sound
Rex says: Woof!
---
Rex is eating
Rex is chewing a bone specifically
---
Dog
Animal
---
Rex is breathing
Earth
Rex fetched the ball!
---
````
---
key points:
- `super()` calls parent constructor <- if not specified it will just call super() first w/o args
	- *needs to be the first line in the constructor of the child class*
- `super.method()` calls the parent's version of the method
	- doesn't need `super` if only the parent has it in that case just call it i.e. `breathe()`
- `super.field` accesses the parent's field
	- doesn't need `super` if it is not overriden in subclass, just call the field i.e.`habitat`


## Polymorphism
> "Poly" =many, "morph" =forms

- Multiple Behaviors: same method can behave differently depending on the object that calls this method

Advantages:
- code reusability
- flexibility
- abstraction
- dynamic behavior

Disadvantages:
- more difficult to understand the behavior of an object
- performance issues, polymorphic behavior may require additional computations at runtime

In java polymorphism is mainly divided into 2 techniques:
![[image.png]]

### Compile-Time Polymorphism (method overloading)
Multiple methods in same class have the same name but different parameters

*Resolved at compile time based on the arguments passed

==*The compiler picks the correct method during compile time based on the arguments. Hence Compile-Time Polymorphism==

```java
// Class 1
// Helper class
class Helper {

    // Method with 2 integer parameters
    static int Multiply(int a, int b)
    {
        // Returns product of integer numbers
        return a * b;
    }

    // Method 2
    // With same name but with 2 double parameters
    static double Multiply(double a, double b)
    {
        // Returns product of double numbers
        return a * b;
    }
}

// Class 2
// Main class
class Geeks
{
    // Main driver method
    public static void main(String[] args) {
      
        // Calling method by passing
        // input as in arguments
        System.out.println(Helper.Multiply(2, 4));
        System.out.println(Helper.Multiply(5.5, 6.3));
    }
}
```

### Runtime Polymorphism (method overriding)

Multiple methods of the same name and parameter but  the method does different things in each subclasses/parent classes 

*Resolved at runtime based on the class it is currently on

==*The correct method is picked in runtime based on the associated class used to call the method. Hence Run-Time Polymorphism==


```java
// Class 1
// Helper class
class Parent {

    // Method of parent class
    void Print() {
        System.out.println("parent class");
    }
}

// Class 2
// Helper class
class subclass1 extends Parent {

    // Method
    void Print() { 
      System.out.println("subclass1"); 
    }
}

// Class 3
// Helper class
class subclass2 extends Parent {

    // Method
    void Print() {
        System.out.println("subclass2");
    }
}

// Class 4
// Main class
class Geeks {

    // Main driver method
    public static void main(String[] args) {

        // Creating object of class 1
        Parent a;

        // Now we will be calling print methods
        // inside main() method
        a = new subclass1();
        a.Print();

        a = new subclass2();
        a.Print();
    }
}
```
## Abstraction

### Summary
- Abstract Classes = IS-A (i.e. Toyota is a car )
- Interface = HAS-A (i.e. refuel -> car can be electric/gas fueled )
- Can only extend **one** abstract class
- Can implement **as many** interfaces as you want
- Always `extends` before `implements`
### Abstract Classes 
(Partial Abstraction)
- Can have **mix of abstract and concrete methods**
- Can have **fields/constructors**
- A class can only extend **one** abstract class (can only extend to 1 class in general)

```java
abstract class Animal {
    String name;  // can have fields
    
    abstract void speak();  // must be implemented by subclass
    
    void breathe() {  // concrete method, inherited as is
        System.out.println("breathing");
    }
}
```


### Interface
(Abstraction for behavior- may contain default or static methods)
- All methods are **abstract by default** (no implementation)
- No fields (only constants)
- A class can implement **multiple** interfaces


```java
interface Swimmable {
    void swim();  // abstract by default
}

interface Runnable {
    void run();
}

class Dog extends Animal implements Swimmable, Runnable {
    void speak() { System.out.println("Woof"); }
    void swim() { System.out.println("swimming"); }
    void run() { System.out.println("running"); }
}
```


