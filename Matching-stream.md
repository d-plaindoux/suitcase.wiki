Pattern matching coupled with a `lexer` can bring new approach dedicated term recognition. For
instance in OCaml a `parser` is available thanks to ocamlp4 tool. Then writing parser can be 
natural and directly accessible in the language itself. This features has also been defined
in Scala using so-called Scala `Parsers`.

### JSON Validator

Using SuitCase this can be achieved using dedicated stream token and parse cases.

The JSON grammar is defined below. 

```
main    ::= object | array
object  ::= '{' members? '}'
array   ::= '[' values? ']'
members ::= member (',' members)?
member  ::= String ':' value
values  ::= value (',' values)?
value   ::= main | String | Int | Float | 'null' | 'false' | 'true'
```

The parser using the Generic Lexer is a direct transcriptions of the previous set of 
rules.

``` java
final Matcher<Lexer.Stream, Boolean> main, value, object, array, members, member, values;

main = parser(Matcher.create()),
object = parser(Matcher.create()),
value = parser(Matcher.create()),
array = parser(Matcher.create()),
members = parser(Matcher.create()),
member = parser(Matcher.create()),
values = parser(Matcher.create());

main.caseOf(Alt(object, array)).then.value(true);

object.caseOf(Seq(Kwd("{"), Opt(members), Kwd("}"))).then.value(true);
array.caseOf(Seq(Kwd("["), Opt(values), Kwd("]"))).then.value(true);

members.caseOf(Seq(member, Opt(Kwd(","), members))).then.value(true);
member.caseOf(Seq(String, Kwd(":"), value)).then.value(true);

values.caseOf(Seq(value, Opt(Kwd(","), values))).then.value(true);
value.caseOf(Alt(main, String, Int, Float, Kwd(Regex("null|true|false")))).then.value(true);
```