Pattern matching coupled with a `lexer` can bring new approach dedicated term recognition. For
instance an [OCaml Parser](http://caml.inria.fr/pub/docs/tutorial-camlp4/tutorial002.html) is available 
thanks to ocamlp4 tool. Then writing parser can be natural and directly accessible in the language itself. This features has also been defined in Scala using so-called [Scala Parsers](http://www.scala-lang.org/api/current/index.html#scala.util.parsing.combinator.Parsers).

GenLex is a set of cases able to match token stream produced by a specialized lexer 

### Lexer

The lexer is able to generate a stream of tokens based on recognizers. Basic recognizers are provided
like `Ident` - for identifiers - `Int`, `Hexa` `Float` - for numbers, `String` (e.g. "Sample") and `QuotedString` (e.g. 'Sample') - for strings. Is addition a lexer
is able to recognize strict string called keyword and skipped elements.

``` java
Lexer lexer = new Lexer().
                  // Number
                  recognizers(Float(), Hexa(), Int()).
                  // Strings
                  recognizers(String(), QuotedString()).
                  // Identifier
                  recognizers(Ident("([\\p{L}_$][\\p{L}\\p{N}_$]*\\.)*[\\p{L}_$][\\p{L}\\p{N}_$]*")).
                  // Skip spaces
                  skip("\\s+");

lexer.parse("42 Hello 'World'");
// produces a stream  << Int(42), Ident("Hello"), String("World") >>
```

### Parser <font color="red">In progress</font>

A set of case able to match such token stream is proposed. Then using such cases we are able to build
generic lexer.

