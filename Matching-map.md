The pattern system is open and accept ad-hoc cases. For instance for the `Maps` two patterns are available:
* `Entry(?,?)` for a single entry of
* `Map(?)` for a set of entries

### Matching one entry

``` java
final Matcher<Map<String,Integer>, Integer> matcher = Matcher.create();

matcher.caseOf( Entry("A",var) ).then.function( (Integer i) -> i );
matcher.caseOf( _ ).then.value(-1);
```

### Matching more than one entry

Matching two entries at the same time can be done using `Map(?)` case.

``` java
final Matcher<Map<String,Integer>, Integer> matcher = Matcher.create();

matcher.caseOf( Map(Entry("B",var), Entry("A",var)) ).then.function( (Integer vb, Integer va) -> va + vb );
matcher.caseOf(_).then.value(-1);
```

### Combining matches

Indeed case combination can be done easily since entry parameters are also cases.

``` java
final Matcher<Map<String,Integer>, Integer> matcher = Matcher.create();

matcher.caseOf( Entry(var.of(Regex("B|A")),var)) ).then.function( (List<String> n, Integer v) -> v );
matcher.caseOf(_).then.value(-1);
```
