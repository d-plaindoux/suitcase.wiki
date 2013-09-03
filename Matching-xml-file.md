Some languages relies on complex grammar where tokens are not identified in the same way. For instance in the 
XML definition text has two different definitions. First one was a sequence of characters without `<` and the second one is in an encapsulated blocs `<![CDATA[ ... ]]>`. For this purpose token streams are not produced in the same manner because token recognizers are different. For this purpose each reentrant parser can be defined with a specific lexer in order to provide flexible and adaptable generic parsers.

#### Naive XML Lexers

``` java
Lexer elementLexer = new Lexer().
        skip("\\s+").
        tokenizers(Tokenizer.Kwd("</"), Tokenizer.Kwd("/>"), Tokenizer.Kwd("<"), Tokenizer.Kwd(">"), Tokenizer.Kwd("=")).
        tokenizers(Tokenizer.String(), Tokenizer.QuotedString(), JavaLexer.IDENT);

Lexer textLexer = new Lexer().
        tokenizers(TextTokenizer("[^<]+"));

Lexer cdataLexer = new Lexer().
        tokenizers(Tokenizer.Kwd("<![CDATA["), Tokenizer.Kwd("]]>")).
        tokenizers(TextTokenizer(".*?(?=]]>)"));

Lexer commentLexer = new Lexer().
        tokenizers(Tokenizer.Kwd("<!--"), Tokenizer.Kwd("-->")).
        tokenizers(TextTokenizer(".*?(?=--)"));
```

### Naive XML Parsers

``` java
Matcher<TokenStream, Boolean> main, elements, comment, element, text, cdata, attributes;

main = parser(Matcher.<TokenStream, Boolean>create(), elementLexer);
elements = parser(Matcher.<TokenStream, Boolean>create(), elementLexer);
comment = parser(Matcher.<TokenStream, Boolean>create(), commentLexer);
text = parser(Matcher.<TokenStream, Boolean>create(), textLexer);
cdata = parser(Matcher.<TokenStream, Boolean>create(), cdataLexer);
element = parser(Matcher.<TokenStream, Boolean>create(), elementLexer);
attributes = parser(Matcher.<TokenStream, Boolean>create(), elementLexer);

// main       ::= comment* element comment*
// elements   ::= (comment | cdata | text | element) elements?
// comment    ::= "<!--" (char* - "--") "-->"
// cdata      ::= "<![CDATA[" (char* - "]]>") "]]>
// text       ::= (char+ - "<")
// element    ::= "<" Ident attributes? "/>" | "<" Ident attributes? ">" elements? "</" Ident ">"
// attributes ::= Ident "=" String attributes?

main.caseOf(Seq(Opt(comment),element,Opt(comment)).then.value(true);
elements.caseOf(Seq(Alt(comment, cdata, text, element), Opt(elements))).then.value(true);
comment.caseOf(Seq(Kwd("<!--"), Text, Kwd("-->"),Opt(comment))).then.value(true);
cdata.caseOf(Seq(Kwd("<![CDATA["), Text, Kwd("]]>"))).then.value(true);
text.caseOf(Text).then.value(true);
element.caseOf(Seq(Kwd("<"), Ident, Opt(attributes), Kwd("/>"))).then.value(true);
element.caseOf(Seq(Kwd("<"), Ident(var), Opt(attributes), Kwd(">"), Opt(elements), Kwd("</"), Ident(var), Kwd(">"))).
                when((String o1, String o2) -> o1.equals(o2)).then.value(true);
attributes.caseOf(Seq(Ident, Kwd("="), String, Opt(attributes))).then.value(true);

main.match(elementLexer.parse("<say> Hello World ! </say>");
```