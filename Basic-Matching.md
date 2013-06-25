### Matching any Object

The first simple pattern is the one able to accept any object without condition. This is proposed in
SuitCase by the pattern `_`.

### Matching and Equality

This pattern matching offers a simple mechanism for simple object selection based on intrinsic equality.
This is available for basic values like boolean, integers etc. and POJOs.

For instance the following sample checks if an integer is <tt>O</tt> or not.

``` java
final Match<Integer, Boolean> isZero = Match.match();

isZero.caseOf(0).then.constant(true);
isZero.caseOf(_).then.constant(false);
    
isZero.match(0); // == true
```

### Matching and Typing

This pattern matching also offers a simple mechanism able to discriminate objects using their types.

For instance the following sample checks if an object is an integer or a string.

``` java
final Matcher<Object, String> typeCase = Matcher.create();

typeCase.caseOf(Integer.class).then.constant("int");
typeCase.caseOf(String.class).then.constant("string");

typeCase.match(0);       // == "int"
typeCase.match("Hello"); // == "string"
```
