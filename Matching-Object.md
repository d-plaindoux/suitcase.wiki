Theses cases match object based on attributes definition and value. For this purpose this matching
proceed checking fields first and methods if nothing matches.

### Extracting values from core objects

The following example matches the string object using `String#getBytes()` accessor. This method is viewed as a simple  attribute getter.

``` java
final Matcher<Object, Integer> matcher = Matcher.create();

matcher.caseOf( Obj(Att("bytes", var)) ).then.value( (byte[] b) -> b.length );
matcher.caseOf( _ ).then.value(0);

matcher.match("Hello, World!"); // == 13
```
