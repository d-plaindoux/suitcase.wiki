If you want to manipulate object based on types in Java the dedicated design pattern is the visitor.
Unfortunately even if such pattern is well known its implementation is always painful because it implies
code dissemination and finally brakes incremental compilation approach.

In addition such mechanism only enables selection based on types and does not provides a simple and
intuitive mechanism filtering objects using their values i.e. attributes.

For this purpose a simple pattern matching inspired by Scala [extractor object](http://www.scala-lang.org/node/112) has been designed.

In this document we cover problematic linked to structural decomposition like:
* [Type checking and object equality](./wiki/Basic-Matching),
* [List decomposition](./wiki/Matching-List),
* [Case class design](./wiki/Case-class) and
* [Matching XML](./wiki/Matching-XML).

Using this mechanism [Akka actors receiver](./wiki/Matching-Actor-Message) can be done easily for Java implementation of course since Scala
already provides case class paradigm in the language.
