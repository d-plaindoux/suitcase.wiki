Pattern matching coupled with a `lexer` can bring new approach dedicated term recognition. For
instance an [OCaml Parser](http://caml.inria.fr/pub/docs/tutorial-camlp4/tutorial002.html) is available 
thanks to ocamlp4 tool. Then writing parsers can be natural and directly accessible in the language. This features has also been defined in Scala using so-called [Scala Parsers](http://www.scala-lang.org/api/current/index.html#scala.util.parsing.combinator.Parsers).

GenLex is a set of cases able to match token stream produced by a specialized lexer and this has been used for the [JSON](./Matching-json) structure recognition.

### Lexer

The lexer is able to generate a stream of tokens based on recognizers. Basic recognizers are provided
like `Ident` - for identifiers - `Int`, `Hexa` `Float` - for numbers, `String` (e.g. "Sample") and `QuotedString` (e.g. 'Sample') - for strings. Is addition a lexer
is able to recognize strict string called keyword and skipped elements.

``` java
Lexer lexer = new Lexer().
                  // Number and String
                  recognizers(Float(), Hexa(), Int(), String(), QuotedString()).
                  // Identifier
                  recognizers(Ident("([\\p{L}_$][\\p{L}\\p{N}_$]*\\.)*[\\p{L}_$][\\p{L}\\p{N}_$]*")).
                  // Skip spaces
                  skip("\\s+");

lexer.parse("42 Hello 'World'");
// produces a stream  << Int(42), Ident("Hello"), String("World") >>
```

### Parser

A set of cases able to match such token stream is proposed. These cases can be:

* `Kwd` or `Kwd( ? )` for keywords,
* `Ident` or `Ident( ? )` for identifiers,
* `Int` or `Int( ? )`for integers,
* `Float` or `Float( ? )`for floats,
* `String` or `String( ? )` for strings like "..." or '...'
* `Seq( ?, ...)`for sequences,
* `Opt( ?, ...)` for optional parts and
* `Alt( ?, ...)` for choices.

Finally reentrant parser can be defined and used as a case matcher. Then using such cases 
we are able to build generic stream parser with a given lexer.

#### Example: Arithmetic expressions

``` java
Lexer lexer = new Lexer().recognizers(Int()).keywords("+","-","(",")").skip("\\s+");

// expr ::= Int '+' expr | Int '-' expr | '(' expr ')'

Match<TokenStream,Integer> expr = parser(Match.create());
expr.caseOf(Seq(Int(var),Kwd("+"),var.of(expr))).then.function((Integer i1, Integer i2) -> i1 + i2);
expr.caseOf(Seq(Int(var),Kwd("-"),var.of(expr))).then.function((Integer i1, Integer i2) -> i1 - i2);
expr.caseOf(Seq(Kwd("("),var.of(expr),Kwd(")")).then.function((Integer i1) -> i1);
expr.caseOf(Int(var)).then.function((Integer i1) -> i1);

expr.match(lexer.parse("-1 - (2 + 1)")); // Produces -4
```

### Parser with more than one Lexer

Some grammars relies on complex grammar where token are not identified in the same way. 

#### Naive XML Parser

``` Java
Lexer elementLexer = new Lexer().
        skip("\\s+").
        keywords("<", ">", "</", "/>", "=").
        recognizers(TokenRecognizer.String(), TokenRecognizer.QuotedString(), JavaLexer.IDENT);

Lexer contentLexer = new Lexer().
        keywords("<", "</").
        recognizers(CDataRecognizer("[^<]+")); // Dedicated token recognizer has been designed

final Matcher<TokenStream, Boolean> element, content, attributes;

element = parser(Matcher.<TokenStream, Boolean>create(), elementLexer);
content = parser(Matcher.<TokenStream, Boolean>create(), contentLexer);
attributes = parser(Matcher.<TokenStream, Boolean>create(), elementLexer);

element.caseOf(Seq(Kwd("<"), Ident(var), attributes, Kwd("/>"))).then.value(true);
element.caseOf(Seq(Kwd("<"), Ident(var), attributes, Kwd(">"), content, Kwd("</"), Ident(var), Kwd(">"))).
                then.function((String o1, String o2) -> o1.equals(o2));

content.caseOf(Opt(Seq(Alt(CData, element), content))).then.value(true);

attributes.caseOf(Opt(Seq(Ident, Kwd("="), String, attributes))).then.value(true);
```
