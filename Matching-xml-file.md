Some languages relies on complex grammar where tokens are not identified in the same way. For instance in the 
XML definition text has two different definitions. First one was a sequence of characters without `<` and the second one is in an encapsulated blocs `<![CDATA[ ... ]]>`. For this purpose token streams are not produced in the same manner because token recognizers are different. For this purpose each reentrant parser can be defined with a specific lexer in order to provide flexible and adaptable generic parsers.

#### Naive XML Lexers

``` java
Lexer elementLexer = new Lexer().
        skip("\\s+").
        recognizers(Keyword("</"), Keyword("/>"), Keyword("<"), Keyword(">"), Keyword("=")).
        recognizers(TokenRecognizer.String(), TokenRecognizer.QuotedString(), JavaLexer.IDENT);

Lexer textLexer = new Lexer().
        recognizers(TextRecognizer("[^<]+"));

Lexer cdataLexer = new Lexer().
        recognizers(Keyword("<![CDATA["), Keyword("]]>")).
        recognizers(TextRecognizer(".*?(?=]]>)"));

Lexer commentLexer = new Lexer().
        recognizers(Keyword("<!--"), Keyword("-->")).
        recognizers(TextRecognizer(".*?(?=--)"));
```

### Naive XML Parsers

``` java
Matcher<TokenStream, Boolean> main, elements, comment, element, text, cdata, attributes;

main = parser(Matcher.<TokenStream, Boolean>create(), elementLexer);
elements = parser(Matcher.<TokenStream, Boolean>create(), elementLexer);
comment = parser(Matcher.<TokenStream, Boolean>create(), commentLexer);
element = parser(Matcher.<TokenStream, Boolean>create(), elementLexer);
text = parser(Matcher.<TokenStream, Boolean>create(), textLexer);
cdata = parser(Matcher.<TokenStream, Boolean>create(), cdataLexer);
attributes = parser(Matcher.<TokenStream, Boolean>create(), elementLexer);

main.caseOf(Seq(Opt(comment),element,Opt(comment)).then.value(true);

elements.caseOf(Seq(Alt(comment, cdata, text, element), Opt(elements))).then.value(true);

comment.caseOf(Seq(Kwd("<!--"), Text, Kwd("-->"),Opt(comment))).then.value(true);
cdata.caseOf(Seq(Kwd("<![CDATA["), Text, Kwd("]]>"))).then.value(true);
text.caseOf(Text).then.value(true);
element.caseOf(Seq(Kwd("<"), Ident, Opt(attributes), Kwd("/>"))).then.value(true);
element.caseOf(Seq(Kwd("<"), Ident(var), Opt(attributes), Kwd(">"), Opt(content), Kwd("</"), Ident(var), Kwd(">"))).
                then.function((String o1, String o2) -> o1.equals(o2));

attributes.caseOf(Seq(Ident, Kwd("="), String, Opt(attributes))).then.value(true);

main.match(elementLexer.parse("<say> Hello World ! </say>");
```