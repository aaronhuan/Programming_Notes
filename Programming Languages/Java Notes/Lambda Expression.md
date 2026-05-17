>A **lambda expression** is a short block of code that takes in parameters and returns a value.

A lambda is just **a function without a name**.
## Syntax
Single parameter and an expression:
```java
parameter -> expression
```

More than one parameter:
```java
(parameter1, parameter2) -> expression
```

More complex work:
*if it returns something use `return`*
```java
(parameter1, parameter2) -> {
  // code block
  return result;
}
```

basically
```java
(s) -> s + "!"
 ^       ^
 |       └── body (what it does)
 └────────── parameters (what it takes)
```
## Code Examples

Lambdas are often passed as arguments to methods
i.e.
```java
 ArrayList<Integer> numbers = new ArrayList<Integer>();
    numbers.add(5);
    numbers.add(1);
    numbers.forEach((n) -> { System.out.println(n); });
```


A lambda expression can be stored in a variable.
The variable's ==type== must be ==an interface with exactly one method== (a **functional interface**). 
The lambda must match that method's parameters and return type.

```java
interface Greeter {
    String greet(String name);
}

public class Main {
    public static void main(String[] args) {

        // 1. Create a variable that holds the lambda
        Greeter g = (name) -> "Hello, " + name + "!";

        // 2. Call the method directly on that variable
        String result = g.greet("Alice");

        System.out.println(result); // Hello, Alice!
    }
}
```
b/c it's only 1 method in the interface java assumes the lambda function ur defining IS the function