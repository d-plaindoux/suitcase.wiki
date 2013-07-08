The pattern system is open and accept ad-hoc cases. For instance for the `Lists` two patterns are available:
* `Empty` for the empty list and
* `Cons(?,?)` for lists containing at least one element.

### Matching Empty list

Then a simple function able to check when a list is empty can be proposed using `Empty` case.

``` java
final Matcher<List<Object>, Boolean> isEmpty = Matcher.create();

isEmpty.caseOf(Empty).then.value(true);
isEmpty.caseOf(_).then.value(false);

isEmpty.match(Arrays.&lt;Object>asList());            // == true
isEmpty.match(Arrays.&lt;Object>asList(1));           // == false
```

### Recursive List Matcher

It's also possible to capture list elements like the head and the tail. For instance we can propose a matcher
able to add all integers in a given list.

``` java
final Matcher<List<Integer>, Boolean> addAll = Matcher.create();

addAll.caseOf(Empty).then.value(0);
addAll.caseOf(Cons(var,var)).then.function( (Integer i, List<Integer> l) -> i + allAdd.match(l) );

addAll.match(Arrays.&lt;Integer>asList());          // == 0
addAll.match(Arrays.&lt;Integer>asList(1,2,3,4,5)); // == 15
```

Of course such approach is not efficient for one reason: a stack overflow can occurs if the list contains
to many integers.
