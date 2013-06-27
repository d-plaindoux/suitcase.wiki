### Matching Lists 

The pattern system is open and accept ad-hoc cases. For instance for the `Lists` two patterns are available:
* `Empty()` for the empty list and
* `Cons(?,?)` for lists containing at least one element.

Then a simple function able to check when a list is empty can be proposed.

<pre>
  final Matcher&lt;List&lt;Object>, Boolean> isEmpty = Matcher.create();

  isEmpty.caseOf(Empty()).then.value(true);
  isEmpty.caseOf(_).then.value(false);

  isEmpty.match(Arrays.&lt;Object>asList());            // == true
  isEmpty.match(Arrays.&lt;Object>asList(1));           // == false
</pre>

It's also possible to capture list elements like the head and the tail. For instance we can propose a matcher
able to add all integers in a given list.

<pre>
  final Matcher&lt;List&lt;Integer>, Boolean> addAll = Matcher.create();

  addAll.caseOf(Empty()).then.value(0);
  addAll.caseOf(Cons(var,var)).then.function(
        new Function2&lt;Integer, List&lt;Integer>, Integer>() {
            public Integer apply(Integer i, List&lt;Integer> l) {
                return i + allAdd.match(l);
            }
        });

  addAll.match(Arrays.&lt;Integer>asList());          // == 0
  addAll.match(Arrays.&lt;Integer>asList(1,2,3,4,5)); // == 15
</pre>

Such matcher using Java 8 can be expressed differently using lambda expressions.

<pre>
  ...
  addAll.caseOf(Cons(var,var)).then.function((Integer i, List&lt;Integer> l) -> i + allAdd.match(l));
  ...
</pre>

Of course such approach is not efficient for one reason: a stack overflow can occurs if the list contains
to many integers.
