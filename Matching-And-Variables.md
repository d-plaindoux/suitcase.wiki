The pattern matching recognizes data using structural decomposition mechanism. During such process
we can decide to capture some sub-terms in order to iterate or to do some computation. For this
purpose cases can be defined using variables and these variables can be used in a code dedicated to
the case. For instance the next example transform data filtered by type to string representation.

### Simple capture

The variable capture is done using `var` predefined term (in `Cases` module).

``` java
final Matcher<String,Integer> sizeOfString = Matcher.create();

sizeOfString.caseOf( var ).then.function( (String s) -> s.size() );

sizeOfString.match("Hello"); // == 5
```

### Capture objects with given pattern

In the second example a variable is linked to a case pattern which must be verified. Once this verification is done the variable can capture the recognized term. For instance in the next example variables have type case patterns.

``` java
final Matcher<Object, String> typeCase = Matcher.create();

typeCase.caseOf( var.of(Integer.class) ).then.function( (Integer i) -> String.valueOf(i) );
typeCase.caseOf( var.of(String.class) ).then.function( (String s) -> s );

typeCase.match(0);       // == "0"
typeCase.match("Hello"); // == "Hello"
```