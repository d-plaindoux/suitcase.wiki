One repetitive painful task is the data extraction from an XML file. For this purpose a set of 
libraries or processes exist like XPath, XSLT or abstract representation like Document Object 
Model aka DOM.

In parallel works have done based on XML document management using regular types in dedicate languages
[XDuce](http://xduce.sourceforge.net), [CDuce](http://www.cduce.org) or XML data type and specific matching process [Scala](http://www.scala-lang.org) or a java extension proposition [Java AxE](http://www2002.org/CDROM/poster/132/).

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

