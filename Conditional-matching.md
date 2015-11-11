Matching cases can be specialized with given conditional or predicate. Then using this capability the case
can be refined on captured data.

``` java
final Matcher<Integer, Boolean> even = Matcher.create();

even.caseOf(Var()).when(v1 -> v1 % 2 == 0 ).then(true);
even.caseOf(Any()).then(false);

even.match(12); // true
even.match(5); // false
```
