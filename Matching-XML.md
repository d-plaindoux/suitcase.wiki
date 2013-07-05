One repetitive painful task is the data extraction from an XML file. For this purpose a set of libraries or processes exist like XPath, XSLT or abstract representation like Document Object Model aka DOM or standards like JAXB has been proposed.

In parallel works have been done based on XML document management using regular types in dedicated languages like [XDuce](http://xduce.sourceforge.net), [CDuce](http://www.cduce.org) or XML data type and specific matching process [Scala](http://www.scala-lang.org) or a java extension proposition [Java AxE](http://www2002.org/CDROM/poster/132/).

### Case classes for XML matching - A pseudo grammar

Xml pattern matching can expressed by a set of case classes. Xml case can be either
a tag, a text, a sequence of xml case, an optional xml case, repeatable xml case or both.

``` 
XmlCase ::=
 Tag( StringCase , XmlCase... )
 Text( StringCase )
 Seq( XmlCase... )
 Opt( XmlCase... )
 Rep( XmlCase... )
 OptRep( XmlCase... )
```

### Full example using Xml Pattern Matching

The following example compute the number of characters which is contained in a XML document.

``` java
final Matcher<XmlTerm, Integer> numberOfChars = Matcher.<>create();

numberOfChars.
    // #PCDATA
    caseOf( Text(var) ).then.function(
                    new Function<String, Integer>() {
                        public Integer apply(String o) {
                            return o.length();
                        }
                    }).
    // <?> _* </?>
    caseOf( Tag(_, var.of(OptRep(_))) ).then.function(
                    new Function<XmlTerm, Integer>() {
                        public Integer apply(XmlTerm o) {
                            return numberOfChars.match(o);
                        }
                    }).
    // _ _+
    caseOf( Seq(var, var.of(Rep(_))) ).then.function(
                    new Function2<XmlTerm, XmlTerm, Integer>() {
                        public Integer apply(XmlTerm o1, XmlTerm o2) {
                            return numberOfChars.match(o1) + numberOfChars.match(o2);
                        }
                    }).
    // EMPTY
    caseOf( Empty ).then.value(0);

final DocumentBuilder builder = DocumentBuilderFactory.newInstance().newDocumentBuilder();
final Document document;

try (InputStream resourceAsStream = XmlMatcherTest.class.getResourceAsStream(file)) {
    document = builder.parse(resourceAsStream);
}

numberOfChars.match(Dom.toXmlTerm(document.getDocumentElement()));
```