Like Scala the SuitCase proposes a simple method dedicated to object decomposition. This pattern
matching operation works with `Case` object able to capture and decompose object in order to 
check and highlight encapsulated data hold by object internal states.

### Case specification

The object decomposition capability is given by a class implementing the following interface. 

``` java
@FunctionalInterface
public interface Case<T> {
    Optional<MatchResult> unapply(T t);

    default List<Class> variableTypes() {
        return Collections.emptyList();
    }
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
@CaseType(Integer.class)
public class Zero implements Case<Integer> {
    public Optional<MatchResult> unapply(Integer value) {
        if (value == 0) {
            return new Optional.of(new MatchResult(value));
        }
         
        return new Optional.empty();
    }
}
```

#### Succ(_) Case

``` java
@CaseType(Integer.class)
public class Succ implements Case<Integer> {
    private final Case<Integer> value;

    public Succ(Object o1) {
        this.value = Cases.fromObject(o1);
    }

    public Optional<MatchResult> unapply(Integer value) {
        if (value > 0) {
            final Optional<MatchResult> result = this.value.unapply(value - 1);
            if (result.isPresent()) {
                return new MatchResult(value).with(result.value());
            }
        }

        return new Optional.empty();
    }

    public List<Class> variableTypes() {
        return value.variableTypes();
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

The naming convention dedicated to Java is not respected here in particular for `Zero` and `Succ` 
which start with an uppercase! Nevertheless this provides the same syntactic formulation and expressiveness
has the one used on functional languages or Scala.

### Peano decomposition in action

Using these definitions we can therefore propose matchers. 
The following examples are given using Java 8 lambda expressions.

#### Checking integers

``` java
public boolean isZero(int value) {
    return Matcher.<Integer,Boolean>create().
               caseOf( Zero ).then( true ).
               caseOf( __ ).then( false).
               match(value);
}
```

#### Even integers

``` java
public int isEven(int value) {
    final Matcher<Integer,Boolean> isEven = Matcher.create();

    isEven.caseOf( Zero ).then( true );
           caseOf( Succ(Succ(var)) ).then( isEven::match );
           caseOf( __ ).then( false );

    return isEven.match(value);
}
```