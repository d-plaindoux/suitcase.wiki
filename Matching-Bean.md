Theses cases match bean object based on their attributes definition and value. For this purpose this matching
proceed checking fields first and methods if nothing matches.

``` java
final Matcher<Object, byte[]> matcher = Matcher.create();

matcher.caseOf( Bean(Att("bytes", var)) ).then.value( (byte[] b) -> b );
matcher.caseOf( _ ).then.value(false);

matcher.match("Hello, World!"); // == 13
```
