Like Scala the SuitCase proposes a simple method dedicated to object decomposition.

### Case specification

The object decomposition capability can proposed designing a class implementing the
following interface. 

<pre>
public interface Case&lt;T> {
    Option&lt;List&lt;Object>> unapply(T t);
}
</pre>

The generic type <tt>T</tt> is the datatype which may be decomposed by the implementation.
The decomposition is done calling the <tt>unapply</tt> method which may returns a list
of data captured by the pattern matching process.

### Peano Extractors

#### Zero Case

<pre>
    public static class Zero implements Case&lt;Integer> {
        public Option&lt;List&lt;Object>> unapply(Integer integer) {
            if (integer == 0) {
                return new Option.Some&lt;>(Arrays.asList());
            } else {
                return new Option.None&lt;>();
            }
        }
    }
</pre>