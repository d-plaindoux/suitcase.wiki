**WORK IN PROGRESS**

Inspired by OCaml generic lexer and Scala parser.

``` java
final Matcher<Stream, Boolean> main = parser(Matcher.create()),
                               object = parser(Matcher.create()),
                               value = parser(Matcher.create()),
                               array = parser(Matcher.create()),
                               members = parser(Matcher.create()),
                               member = parser(Matcher.create()),
                               values = parser(Matcher.create());

main.caseOf(Choice(object, array)).then.value(true);

object.caseOf(Seq(Kwd("{"), Opt(members), Kwd("}"))).then.value(true);
array.caseOf(Seq(Kwd("["), Opt(values), Kwd("]"))).then.value(true);

members.caseOf(Seq(member, Opt(Kwd(","), members))).then.value(true);
member.caseOf(Seq(String, Opt(Kwd(":"), value))).then.value(true);

value.caseOf(Choice(main, String, Int, Float, Kwd("null|true|false"))).then.value(true);
values.caseOf(Seq(value, Opt(Kwd(","), values))).then.value(true);
```