The pattern matching recognizes data using structural decomposition mechanism. During such process
we can decide to capture some sub-terms in order to iterate or to do some computation. For this
purpose cases can be defined using variables.

``` java
final Matcher<Object, String> typeCase = Matcher.create();

typeCase.caseOf(var.of(Integer.class)).then.function((Integer i) -> String.valueOf(i));
typeCase.caseOf(var.of(String.class)).then.function((String s) -> s);

typeCase.match(0);       // == "0"
typeCase.match("Hello"); // == "Hello"
```