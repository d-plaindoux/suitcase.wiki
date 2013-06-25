Like Scala the SuitCase proposes a simple method dedicated to object decomposition.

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
public static class Zero implements Case&lt;Integer> {
    public Option&lt;List&lt;Object>> unapply(Integer value) {
        if (value == 0) {
            return new Option.Some&lt;>(Arrays.asList());
        } else {
            return new Option.None&lt;>();
        }
    }
}
```

#### Succ(?) Case

``` java
public static class Succ implements Case&lt;Integer> {
    private final Case<Integer> value;
    public Succ(Object o1) {
        this.value = Cases.fromObject(o1);
    }
    public Option<List<Object>> unapply(Integer value) {
        if (value > 0) {
            return this.value.unapply(value - 1);
        } else {
            return new Option.None&lt;>();
        }
    }
}
```

### Peano decomposition in action

``` java
final Match<Integer,Boolean> isZero = Matcher.create();
isZero.caseOf(Zero()).then.constant(true);
isZero.caseOf(Succ(_)).then.constant(false);
```