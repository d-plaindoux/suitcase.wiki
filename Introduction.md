If you want to manipulate object based on types in Java the dedicated design pattern is the visitor.
Unfortunately even if such pattern is well known its implementation is always painful because it implies
code dissemination and finally brakes incremental compilation approach.

In addition such mechanism only enables selection based on types and does not provides a simple and
intuitive mechanism filtering objects using their values i.e. attributes.

For this purpose a simple pattern matching inspired by Scala [extractor object](http://www.scala-lang.org/node/112) has been designed.

In this document we cover problematic linked to structural decomposition of objects using standard 
mechanisms like dynamic type checking and object equality [see Basic Matching](https://github.com/d-plaindoux/suitcase/wiki/Basic-Matching). The SuitCase library also accept ad-hoc case pattern 
[see Case Extractor](https://github.com/d-plaindoux/suitcase/wiki/Case-Extractor).