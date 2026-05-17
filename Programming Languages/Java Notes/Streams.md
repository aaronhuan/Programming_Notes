Lambda ->[[Lambda Expression]]

# Streams
example class usage:
```java
package com.example.sales;

public class Sale {
	private String item; 
	private double price; 
	
	public String getItem() {
		return item;
	} 
	
	public void setItem(String item) { 
		this.item = item;
	} 
	
	public double getPrice() {
		return price;
	} 
	
	public void setPrice(double price) {
		this.price = price; 
	}
	
	 public Sale(String item, double price) {
		this.item = item; 
		this.price = price; 
	} 
}
```

```java
double total = sales.stream()
				.filter((sale) -> sale.getItem().equals("DVD"))
				.map((sale) -> sale.getPrice()) 
				.reduce(0.0, (price1, price2) -> price1 + price2);
```

Every stream has two kinds of methods: *intermediate* and *terminal*. 
- *intermediate method* returns another stream. 
- terminal method either returns something other than a stream or returns nothing (void).

## Filter
Parameter(s): Predicate
Result Type: Stream (new stream containing values which returns true)

take boolean-valued function    i.e. `age -> age > 18`
and applies it to each value in a stream

i.e.
`.filter((sale) -> sale.getItem().equals("DVD"))`

*each sale object, get the item string and check if it equals DVD*
*create a return Stream with only sale objects = DVD*

## Map
Parameter(s): Function
Result Type: Stream (new stream containing results)

take function as input and applies it to each value in a stream

i.e.
`.map((sale) -> sale.getPrice())`

*each sale object get the price* 
## Reduce
Parameter(s): initial value, BinaryOperator[^1]
Result Type: The type used by the Binary Operator
			(result of combining all values in the incoming stream)

starts w/ the initial value then does BinaryOperator to initial value and all values inside the Stream

i.e.
`.reduce((price1, price2) -> price1 + price2)`

does + operation w/ 2 elements at a time until 1 value is left 

![[Pasted image 20260410174701.png]]


## Collect 
Parameter(s): A Collector 
Result Type: A collections DS specified 

starts w/ the initial value then does BinaryOperator to initial value and all values inside the Stream

i.e.
``` java
List<Double> dvdPrices = sales.stream()
    .filter((sale) -> sale.getItem().equals("DVD"))
    .map((sale) -> sale.getPrice())
    .collect(Collectors.toList()); // converts stream back to a List

```

store the result stream as a List/Set/Map


## Other Methods
| Method               | Type         | Input                 | Output  | What it does                                  |
| -------------------- | ------------ | --------------------- | ------- | --------------------------------------------- |
| `sorted()`[^2]<br>   | intermediate | Comparator (optional) | Stream  | sorts the stream                              |
| `distinct()`[^3]<br> | intermediate | none                  | Stream  | removes duplicates                            |
| `count()`[^4]        | terminal     | none                  | long    | returns how many elements                     |
| `forEach()`[^5]      | terminal     | lambda                | Void    | runs action on each, returns void             |
| `anyMatch()`[^6]     | terminal     | Predicate             | boolean | returns true if any element matches predicate |


# Parallel Stream
more on threads MultiThreading

same as Stream syntax 
```java
sales.parallelStream() 
	.filter((sale) -> sale.getItem().equals("DVD")) 
	.map((sale) -> sale.getPrice()) 
	.reduce(0.0, (price1, price2) -> price1 + price2);
```

based on # of cores in your computer 
good for large work loads (i.e. in thousands+)

splits the workload into even number based on cores
(i.e. if u have 4 cores and 4000 files, splits 1k files per worker)

Drawbacks: smaller workloads is not cost effective with `parallelStream`, doing the splitting might take more time than the actual workload.


[^1]: Binary operators operate on **two operands** to perform arithmetic, logical, relational, or bitwise operations. They are fundamental in most programming languages and are used for calculations, comparisons, and data manipulation.
	
	**Common Categories:**
	
	- **Arithmetic:** _+_, _-_, _*_, _/_, _%_ for basic math operations.
	    
	- **Relational:**  == , _!=_, _<_, _>_, _<=_, _>=_ for comparisons.
	    
	- **Logical:** _&&_ / _and_, _||_ / _or_ for combining Boolean expressions.
	    
	- **Bitwise:** _&_, _|_, _^_, _<<_, _>>_ for bit-level manipulation.

[^2]: ```Java
.sorted() // natural order
.sorted((a, b) -> a.getPrice() - b.getPrice()) // custom: cheapest first```

[^3]: ```Java
.distinct()
// [1, 2, 2, 3, 3] → [1, 2, 3]```

[^4]: ```java
long total = sales.stream()
	    .filter((sale) -> sale.getItem().equals("DVD"))
	    .count(); // → how many DVD sales```

[^5]: ```java
	sales.stream()
	    .forEach((sale) -> System.out.println(sale.getItem()));
	```

[^6]: ```java
	boolean hasDVD = sales.stream()
	    .anyMatch((sale) -> sale.getItem().equals("DVD")); // → true or false
	```
	
