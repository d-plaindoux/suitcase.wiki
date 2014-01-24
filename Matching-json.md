Using SuitCase and GenLex module the JSon parsing be achieved using dedicated stream token and parse cases
like the one designed using [Scala combinator parsing](http://booksites.artima.com/programming_in_scala_2ed/examples/html/ch33.html). The principle here is based on a recursive descent parser approach which backtracks when it's necessary. Finally, combinators like choices, sequences are not monadic implying more complex pipelining.

The [JSON](http://json.org) grammar is defined below. 

```
main    ::= object | array
object  ::= '{' members? '}'
array   ::= '[' values? ']'
members ::= member (',' members)?
member  ::= String ':' value
values  ::= value (',' values)?
value   ::= main | String | Int | Float | 'null' | 'false' | 'true'
```

### JSon Lexer

The JSon can be easily defined using lexer capability. One important remark was the recognizers order 
which is relevant. In fact the lexer tries each recognizer. No global automata is provided.

``` java
final Lexer jsonLexer = new Lexer().
        skip("\\s+").
        tokenizers(Tokenizer.Kwd("["), Tokenizer.Kwd("]"), Tokenizer.Kwd("{"), Tokenizer.Kwd("}")).
        tokenizers(Tokenizer.Kwd(":"), Tokenizer.Kwd(",")).
        tokenizers(Tokenizer.Kwd("null"), Tokenizer.Kwd("true"), Tokenizer.Kwd("false")).
        tokenizers(Tokenizer.Float(), Tokenizer.Int(), Tokenizer.String());
```

### JSon Validation Parser

The parser using the Generic Lexer is a direct transcriptions of the previous set of rules.
The following example provides a simple and effective process for JSon validation.

``` java
final Matcher<Lexer.Stream, Boolean> main, value, object, array, members, member, values;

main    = parser(Matcher.create());
object  = parser(Matcher.create());
value   = parser(Matcher.create());
array   = parser(Matcher.create());
members = parser(Matcher.create());
member  = parser(Matcher.create());
values  = parser(Matcher.create());

main.caseOf(Alt(object, array)).then.value(true);
object.caseOf(Seq(Kwd("{"), Opt(members), Kwd("}"))).then.value(true);
array.caseOf(Seq(Kwd("["), Opt(values), Kwd("]"))).then.value(true);
members.caseOf(Seq(member, Opt(Kwd(","), members))).then.value(true);
member.caseOf(Seq(String, Kwd(":"), value)).then.value(true);
values.caseOf(Seq(value, Opt(Kwd(","), values))).then.value(true);
value.caseOf(Alt(main, String, Int, Float, Kwd("null"), Kwd("true"), Kwd("false")))).then.value(true);
```

Therefore such functionality can be called easily in order to parse and validate a sequence of characters.

``` java
main.match(jsonLexer.parse("{\"hello\":\"World:\"}"));
```

### Generic JSon parser

Such previous parser only valid the syntax and do nothing more. In reality the provided library is able to parse and build in parallel a result using specific driver implementing `JSonHandler`. Previous validation can be done calling validation function.

```java
JSON.validate(JSon.stream("{\"hello\":\"World:\"}"));
```

For instance a Json representation can be parsed and as a result a [Gson element](http://code.google.com/p/google-gson/) is built using a specific handler `GSonBuilder`.

``` java
JSon.withHandler(new GSonBuilder()).match(JSon.stream("{\"hello\":\"World:\"}"));
```