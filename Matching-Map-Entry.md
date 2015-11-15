The pattern system is open and accept ad-hoc cases. For instance for the `Maps` the following patterns is available:
* `Entry(?,?)` for a map entry

### Matching one entry

``` java
final Matcher<Map<String,Integer>, Integer> matcher = Matcher.create();

matcher.caseOf( Entry("A",Var()) ).then( i -> i );
matcher.caseOf( Any() ).then(-1);
```

### Combining matches

Indeed case combination can be done easily since entry parameters are also cases.

``` java
final Matcher<Map<String,Integer>, Integer> matcher = Matcher.create();

matcher.caseOf( Entry(Var(Regex("B|A")),Var())) ).then( (n,v) -> v );
matcher.caseOf( Var() ).then(-1);
```
