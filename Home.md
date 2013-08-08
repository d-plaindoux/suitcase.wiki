In this document we cover problematic linked to structural decomposition done using `Pattern Matching`.

#### Basic Cases, Capture and Conditional

* [Type checking and object equality](./wiki/Basic-Matching),
* [Defining and using variables](./wiki/Matching-And-Variables)

In addition matching can be done with [conditionals](./wiki/Conditional-Matching). Then matching case can be specialized using predicates.

#### Matching core Java objects

* [Matching string and Regular expressions](./wiki/Matching-String)
* [List decomposition](./wiki/Matching-List),
* [Map decomposition](./wiki/Matching-Map),

#### Complex cases for XML and POJOs

* [Matching XML](./wiki/Matching-XML) or
* [Matching Object](./wiki/Matching-Object).

#### [<font color="red">new</font>] Generic Lexer 

A [Generic Parser mechanism](./wiki/Matching-Stream) based on expression synthesis using tokens recognition is available. This has been used for the [JSON](./wiki/Matching-JSON) structure recognition like the [Scala one](http://booksites.artima.com/programming_in_scala_2ed/examples/html/ch33.html).

#### Ad-Hoc cases: Design on demand

A description explaining how case class is designed is given in the [Case class design](./wiki/Case-class).

#### Pattern Matching in action: Akka event handler

Using this mechanism [Akka actors receiver](./wiki/Matching-Actor-Message) can be done easily for Java implementation of course since Scala already provides case class paradigm in the language.