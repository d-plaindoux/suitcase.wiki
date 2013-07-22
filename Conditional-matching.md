Matching cases can be specialized with given conditional or predicate. Then using this capability the case
can be refined on captured data.

``` java
final Matcher<Integer, Boolean> even = Matcher.create();

even.caseOf( var.of(Integer.class) ).when( (Integer v1) -> v1 % 2 == 0 ).then.value(true);
even.caseOf( _ ).then.value(false);

matcher.match(12); // true
matcher.match(5); // false
```
