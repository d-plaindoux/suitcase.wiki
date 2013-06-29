Since basic equality is enable a simple pattern matching using String can be proposed.

### Matching string

We can design for instance a simple predicate able to check whether a string has a specific value.
In the next example this value must be <tt>Hello, World!"</tt>

``` java
  final Matcher<String, Boolean> stringCase = Matcher.create();

  typeCase.caseOf("Hello, World!").then.value(true);
  typeCase.caseOf(_).then.value(false);

  typeCase.match("Hello, World!");   // == true
  typeCase.match("Bob, Hello");     // == false
```


### Matching using Regular Expressions

Indeed a string can be matched using inherited equality predicate but the selection can also be performed using
more complex structure like regular expressions. In the next example each sentence starting with <tt>Hello,</tt>
and ending with <tt>!</tt> are matched returning <tt>true</tt>. Any other sentences are not matched and then the
result is <tt>false</tt>.

``` java
  final Matcher<String, Boolean> typeCase = Matcher.create();

  typeCase.caseOf(Regex("Hello,.*!")).then.value(true);
  typeCase.caseOf(_).then.value(false);

  typeCase.match("Hello, World!");   // == true
  typeCase.match("Bob, Hello");     // == false
```
