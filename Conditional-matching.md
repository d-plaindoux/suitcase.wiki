``` java
final Matcher<Map<String, Integer>, Boolean> matcher = Matcher.create();

matcher.caseOf( Map(Entry("a", var), Entry("b", var)) ).when( (Integer v1, Integer v2) -> v1 == v2*2 ).then.value(true);
matcher.caseOf( _ ).then.value(false);

final HashMap<String, Integer> map = new HashMap<>();
map.put("a", 42);
map.put("b", 84);

matcher.match(map); // true
```
