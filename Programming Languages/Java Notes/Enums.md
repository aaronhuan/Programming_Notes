
```java
public enum EnumName {
    CONSTANT1, CONSTANT2, CONSTANT3
}
```

ie
````java
public enum Day {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
}

public class Main {
    public static void main(String[] args) {
        Day today = Day.MONDAY;

        // basic print
        System.out.println(today);  // MONDAY

        // using enum in if statement
        if (today == Day.MONDAY) {
            System.out.println("ugh its monday");
        }

        // using enum in switch (most common use case)
        switch (today) {
            case MONDAY:
            case TUESDAY:
            case WEDNESDAY:
            case THURSDAY:
            case FRIDAY:
                System.out.println("its a weekday");
                break;
            case SATURDAY:
            case SUNDAY:
                System.out.println("its the weekend");
                break;
        }

        // looping through all enum values
        for (Day d : Day.values()) {
            System.out.println(d);
        }
    }
}
```

**Output:**
```
MONDAY
ugh its monday
its a weekday
MONDAY
TUESDAY
WEDNESDAY
THURSDAY
FRIDAY
SATURDAY
SUNDAY
````

