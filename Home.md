In this document we cover problematic linked to structural decomposition like:
* [Type checking and object equality](./wiki/Basic-Matching),
* [Defining and using variables](./wiki/Matching-And-Variables)
* [Matching string and Regular expressions](./wiki/Matching-String)
* [List decomposition](./wiki/Matching-List),
* [Map decomposition](./wiki/Matching-Map),
* [Matching XML](./wiki/Matching-XML) or
* [Matching Object](./wiki/Matching-Object).

In addition matching can be done with [conditionals](./wiki/Conditional-Matching). Then matching case can be specialized using predicates.

A description explaining how case class is designed is given in the [Case class design](./wiki/Case-class).

Using this mechanism [Akka actors receiver](./wiki/Matching-Actor-Message) can be done easily for Java implementation of course since Scala already provides case class paradigm in the language.

Finally a [Generic Parser mechanism](./wiki/Matching-Stream) based on expression synthesis using tokens recognition can be done (in progress).