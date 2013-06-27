One repetitive painful task is the data extraction from an XML file. For this purpose a set of 
libraries or processes exist like XPath, XSLT or abstract representation like Document Object 
Model aka DOM.

In parallel works have done based on XML document management using Pattern Matching with dedicate languages
[XDuce](http://xduce.sourceforge.net), [CDuce](http://www.cduce.org) or XML data type and specific matching process [Scala](http://www.scala-lang.org) or a java extension proposition [Java AxE](http://www2002.org/CDROM/poster/132/).

### Case classes for XML matching

Xml contents can be:

* `Tag(`Name`,` Contents`)` 
* `Text(`String`)`
* `Seq(`Contents`)`
* `Opt(`Contents`)`
* `Rep(`Contents`)`
* `OptRep(`Contents`)`
