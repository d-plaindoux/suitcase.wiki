Theses cases match bean object based on their attributes definition and value. For this purpose this matching
proceed checking fields first and methods if nothing matches.

### Extracting values from core values

The following example matches the content using `String#getBytes()` accessor. This method is viewed as a simple  attribute getter.

``` java
final Matcher<Object, Integer> matcher = Matcher.create();

matcher.caseOf( Bean(Att("bytes", var)) ).then.value( (byte[] b) -> b.length );
matcher.caseOf( _ ).then.value(0);

matcher.match("Hello, World!"); // == 13
```
