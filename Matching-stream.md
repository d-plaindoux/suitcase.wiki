Pattern matching coupled with a `lexer` can bring new approach dedicated term recognition. For
instance an [OCaml Parser](http://caml.inria.fr/pub/docs/tutorial-camlp4/tutorial002.html) is available 
thanks to ocamlp4 tool. Then writing parsers can be natural and directly accessible in the language. This features has also been defined in Scala using so-called [Scala Parsers](http://www.scala-lang.org/api/current/index.html#scala.util.parsing.combinator.Parsers).

The SuitCase generic parse is a set of cases able to match token stream produced by a specialized lexer and this has been used for the [JSON](./Matching-json) structure recognition. When parsing requires different lexers this can be done 
easily setting for each reentrant parser the corresponding lexer. This last case is illustrated for [XML file 
parsing](./Matching-XML-file).

### Lexer

The lexer is able to generate a stream of tokens based on recognizers. Basic recognizers are provided
like `Ident` - for identifiers - `Int`, `Hexa` `Float` - for numbers, `String` (e.g. "Sample") and `QuotedString` (e.g. 'Sample') - for strings. Is addition a lexer
is able to recognize strict string called keyword and skipped elements.

``` java
Lexer lexer = new Lexer().
                  // Number and String
                  tokenizers(Tokenizer.Float(), Tokenizer.Hexa(), Tokenizer.Int()).
                  tokenizers(Tokenizer.String(), Tokenizer.QuotedString()).
                  // Identifier
                  tokenizers(Tokenizer.Ident("([\\p{L}_$][\\p{L}\\p{N}_$]*\\.)*[\\p{L}_$][\\p{L}\\p{N}_$]*")).
                  // Skip spaces
                  skip("\\s+");

lexer.parse("42 Hello 'World'");
// produces on-demand a token stream  << Int(42), Ident("Hello"), String("World") >>
```

Parsing is not meant to parse the whole stream once it has been initiated. In fact the tokenization is performed each time a new token is required calling `nextToken()` method. This is important because this enables the capability to change the lexer on the fly calling `setLexer(lexer)` each time it's required.

``` java
Lexer ints = new Lexer().
                  tokenizers(Tokenizer.Float(), Tokenizer.Hexa(), Tokenizer.Int()).
                  skip("\\s+");

Lexer strings = new Lexer().
                  tokenizers(Tokenizer.String(), Tokenizer.Hexa(), Tokenizer.Int()).
                  skip("\\s+");

Lexer idents = new Lexer().
                  tokenizers(Tokenizer.Ident("[a-zA-Z]+").
                  skip("\\s+");

TokenStream stream = ints.parse("42 Hello 'World'");
stream.nextToken();

stream.setLexer(idents); stream.nextToken();
stream.setLexer(strings); stream.nextToken();

// produces the token stream  << Int(42), Ident("Hello"), String("World") >>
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
Lexer lexer = new Lexer().  
                  tokenizers(Tokenizer.Int()).
                  tokenizers(Tokenizer.Kwd("+"),Tokenizer.Kwd("-"),Tokenizer.Kwd("("),Tokenizer.Kwd(")")).
                  skip("\\s+");

// expr  ::= sexpr '+' expr | sexpr '-' expr | sexpr
// sexpr ::= Int | '(' expr ')'

Match<TokenStream,Integer> expr, sexpr;

expr = parser(Match.create());
sexpr = parser(Match.create());

expr.caseOf(Seq(var.of(sexpr),Kwd("+"),var.of(expr))).then.function((Integer i1, Integer i2) -> i1 + i2);
expr.caseOf(Seq(var.of(sexpr),Kwd("-"),var.of(expr))).then.function((Integer i1, Integer i2) -> i1 - i2);
expr.caseOf(var.of(sexpr)).then.function((Integer i1) -> i1);

sexpr.caseOf(Seq(Kwd("("),var.of(expr),Kwd(")")).then.function((Integer i1) -> i1);
sexpr.caseOf(Int(var)).then.function((Integer i1) -> i1);

expr.match(lexer.parse("-1 - (2 + 1)")); // Produces -4
```