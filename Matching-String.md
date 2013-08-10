Since basic equality is enable a simple pattern matching using String can be proposed.

### Matching string

We can design for instance a simple predicate able to check whether a string has a specific value.
In the next example this value must be <tt>Hello, World!"</tt>

``` java
  final Matcher<String, Boolean> stringCase = Matcher.create();

  stringCase.caseOf( "Hello, World!" ).then.value(true);
  stringCase.caseOf( _ ).then.value(false);

  stringCase.match("Hello, World!");   // == true
  stringCase.match("Bob, Hello");     // == false
```

Such predicate is pointless since Java provides basic and efficient code for string comparison.
This comparison can be a little bit more complex if we want to perform some string pattern matching.

### Matching using Regular Expressions

Indeed a string can be matched using inherited equality predicate but the selection can also be performed using more complex structure like [regular expressions](http://docs.oracle.com/javase/tutorial/essential/regex/). In the next example each sentence starting with <tt>Hello,</tt> and ending with <tt>!</tt> are matched and returns <tt>true</tt>. Any other sentences are not matched and then the result is <tt>false</tt>.

``` java
  final Matcher<String, Boolean> regexpCase = Matcher.create();

  regexpCase.caseOf( Regex("Hello, .*!") ).then.value(true);
  regexpCase.caseOf( _ ).then.value(false);

  regexpCase.match("Hello, World!");   // == true
  regexpCase.match("Bob, Hello");     // == false
```

One important feature with regular expression is the capability to retrieve string fragment matched by 
groups. This is done using the variable binding proposed by the pattern matching and groups in the 
regular expression. Then when the matching is done value attached to the variable is a list of string.

``` java
  ...
  regexpCase.caseOf( var.of(Regex("Hello, (.*)!")) ).then.function( (List<String> s) -> s.get(1).equals("World") );
  ...
```