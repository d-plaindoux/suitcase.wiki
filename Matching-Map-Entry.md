The pattern system is open and accept ad-hoc cases. For instance for the `Maps` the following patterns is available:
* `Entry(?,?)` for a map entry

### Matching one entry

``` java
final Matcher<Map<String,Integer>, Integer> matcher = Matcher.create();

matcher.caseOf( Entry("A",Var()) ).then( i -> i );
matcher.caseOf( Any() ).then(-1);
```
