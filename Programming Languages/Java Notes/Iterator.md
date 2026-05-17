> An object that lets you walk through a collection one element at a time/

problem iterators solve:
- Replace loops
- Can iterate through any collection including `HashSet`
- Safely remove elements while iterating

Java's `Iterator` has exactly 3 methods:

| Method         | Returns | What it does                                      |
| -------------- | ------- | ------------------------------------------------- |
| `hasNext()`    | boolean | is there another element?                         |
| `next()`       | T       | gives you the next element, advances the bookmark |
| `remove()`[^1] | void    | removes the last element returned by `next()`     |

Iterator interface
```java
interface Iterable<T> {
    Iterator<T> iterator(); // must return an iterator
}
```

code example:
```java
ArrayList<String> names = new ArrayList<>();
names.add("Alice");
names.add("Bob");
names.add("Charlie");

Iterator<String> it = names.iterator(); // get the iterator

while (it.hasNext()) {          // is there a next?
    String name = it.next();    // grab it, advance bookmark
    System.out.println(name);
}

// safely removing elements while looping
Iterator<String> it = names.iterator();
while (it.hasNext()) {
    String name = it.next();
    if (name.equals("Bob")) {
        it.remove(); // safe — doing names.remove() here would crash
    }
}

```




[^1]: Rules for safely calling removal:
	1. You must call `.next()` first (`remove()` always deletes the last element returned by `next()`)
	2. You can only call `remove()` once per `.next()`:  you cannot remove something twice, you have to move the cursor using `.next()`
