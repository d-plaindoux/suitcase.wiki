Like Scala the SuitCase proposes a simple method dedicated to object decomposition. This pattern
matching operation works with `Case` object able to capture and decompose object in order to 
check and highlight encapsulated data hold by object internal states.

### Case specification

The object decomposition capability can proposed designing a class implementing the
following interface. 

``` java
public interface Case<T> {
    Option<List<Object>> unapply(T t);
}
```
The generic type <tt>T</tt> is the datatype which may be decomposed by the implementation.
The decomposition is done calling the <tt>unapply</tt> method which may returns a list
of data captured by the pattern matching process.

### Peano Extractors

#### Zero Case

``` java
public class Zero implements Case<Integer> {
    public Option<List<Object>> unapply(Integer value) {
        if (value == 0) {
            return new Option.Some<>(Arrays.asList());
        } else {
            return new Option.Non<>();
        }
    }
}
```

#### Succ(?) Case

``` java
public class Succ implements Case<Integer> {
    private final Case<Integer> value;
    public Succ(Object o1) {
        this.value = Cases.fromObject(o1);
    }
    public Option<List<Object>> unapply(Integer value) {
        if (value > 0) {
            return this.value.unapply(value - 1); // Unapply inner case
        } else {
            return new Option.None<>();
        }
    }
}
```

### All together ...

``` java
public final class Peano {
    public static Case<Integer> Zero() {
        return new Zero();
    }
    public static Case<Integer> Succ(Object object) {
        return new Succ(object);
    }
}
```

### Peano decomposition in action

``` java
// Peano static import ...

public boolean isZero(int value) {
    return Matcher.<Integer,Boolean>create().
               isZero.caseOf(Zero()).then.constant(true).
               isZero.caseOf(Succ(_)).then.constant(false).
               match(value);
}
```