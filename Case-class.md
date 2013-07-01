Like Scala the SuitCase proposes a simple method dedicated to object decomposition. This pattern
matching operation works with `Case` object able to capture and decompose object in order to 
check and highlight encapsulated data hold by object internal states.

### Case specification

The object decomposition capability is given by a class implementing the following interface. 

``` java
public interface Case<T> {
    Option<MatchResult> unapply(T t);
}
```

The generic type <tt>T</tt> is the datatype which may be decomposed by the implementation.
The decomposition is done calling the <tt>unapply</tt> method which may returns a list
of data captured by the pattern matching process. The <tt>Option</tt> result may denotes the success of 
the extractor or not. When it's a success the value is a `MatchResult` which provides cumulated variable
bindgins and the object matched.

### Natural integer denoted by Peano axioms

Since natural integers already exist in the language we propose two case classes able to denote
integer in [the model of Peano axioms](http://en.wikipedia.org/wiki/Peano_axioms)

#### Zero Case

``` java
public class Zero implements Case<Integer> {
    public Option<MatchResult> unapply(Integer value) {
        if (value == 0) {
            return new Option.Some<>(new MatchResult(value));
        } else {
            return new Option.None<>();
        }
    }
}
```

#### Succ(_) Case

``` java
public class Succ implements Case<Integer> {
    private final Case<Integer> value;
    public Succ(Object o1) {
        this.value = Cases.fromObject(o1);
    }
    public Option<MatchResult> unapply(Integer value) {
        if (value > 0) {
            final Option<MatchResult> result = this.value.unapply(value - 1);
            if (!result.isNone()) {
                return new MatchResult(value).with(result.value());
            }
        }

        return new Option.None<>();
    }
}
```

### Putting all together ...

From these definitions a specific class enabling peano pattern can be proposed in order to
mimic Scala case classes and case object. 

For instance such case classes can be designed as follow where Zero is an object.

``` scala
trait Peano
case object Zero extends Peano
case class Succ(Peano p) extends Peano
```

With Java this can be done naturally by the following factory where Zero is a case object.

``` java
public final class Peano {
    static public Case<Integer> Zero = new Zero();
    static public Case<Integer> Succ(Object object) {
        return new Succ(object);
    }
}
```

### Peano decomposition in action

Using these definitions we can therefore propose matchers. 
The following examples are given using Java 8 lambda expressions.

#### Checking integers

``` java
// Peano static import ...

public boolean isZero(int value) {
    return Matcher.<Integer,Boolean>create().
               caseOf(Zero).then.value(true).
               caseOf(_).then.value(false).
               match(value);
}
```

#### Adding integers

``` java
public int add(int left, int right) {
    return Matcher.<Integer,Integer>create().
               caseOf(Zero).then.value(right).
               caseOf(Succ(var)).then.function((Integer var) -> 1 + add(var,right)).
               match(left);
}
```

#### Even integers

``` java
public int isEven(int value) {
    final Matcher<Integer,Boolean> isEven = Matcher.create();

    isEven.caseOf(Zero).then.value(true);
    isEven.caseOf(Succ(Succ(var))).then.function((Integer var) -> isEven.match(var));
    isEven.caseOf(Succ(_)).then.value(false);

    return isEven.match(value);
}
```