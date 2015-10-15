Matching cases can be specialized with given conditional or predicate. Then using this capability the case
can be refined on captured data.

``` java
final Matcher<Integer, Boolean> even = Matcher.create();

even.caseOf( var ).when( (Integer v1) -> v1 % 2 == 0 ).then(true);
even.caseOf( __ ).then(false);

even.match(12); // true
even.match(5); // false
```
