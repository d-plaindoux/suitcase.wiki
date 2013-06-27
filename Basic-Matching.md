### Matching any Object

The first simple pattern is the one able to accept any object without condition. This is proposed in
SuitCase by the pattern `_`.

### Matching and Equality

This pattern matching offers a simple mechanism for simple object selection based on intrinsic equality.
This is available for basic values like boolean, integers etc. and POJOs.

For instance the following sample checks if an integer is <tt>O</tt> or not.

``` java
final Match<Integer, Boolean> isZero = Match.match();

isZero.caseOf(0).then.value(true);
isZero.caseOf(_).then.value(false);
    
isZero.match(0); // == true
```

### Matching using Regular Expressions

Indeed a string can be matched using inherited equality predicate but the selection can also be performed using
more complex structure like regular expressions. In the next example each sentence starting with <tt>Hello,</tt>
and ending with <tt>!</tt> are matched returning <tt>true</tt>. Any other sentences are not matched and then the
result is <tt>false</tt>.

<pre>
  final Matcher&lt;String, Boolean> typeCase = Matcher.create();

  typeCase.caseOf(Regex("Hello,.*!")).then.value(true);
  typeCase.caseOf(_).then.value(false);

  typeCase.match("Hello, World!);   // == true
  typeCase.match("Bob, Hello");     // == false
</pre>

### Matching and Typing

This pattern matching also offers a simple mechanism able to discriminate objects using their types.

For instance the following sample checks if an object is an integer or a string.

``` java
final Matcher<Object, String> typeCase = Matcher.create();

typeCase.caseOf(Integer.class).then.value("int");
typeCase.caseOf(String.class).then.value("string");

typeCase.match(0);       // == "int"
typeCase.match("Hello"); // == "string"
```