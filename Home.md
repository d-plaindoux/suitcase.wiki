In this document we cover problematic linked to structural decomposition done using `Pattern Matching`.

## Core Pattern Matching

### Basic Cases, Capture and Conditional

* [Type checking and object equality](./Basic-Matching),
* [Defining and using variables](./Matching-And-Variables)

In addition matching can be done with [conditionals](./Conditional-Matching). Then matching case can be specialized using predicates.

### Matching core Java objects

* [Matching string and Regular expressions](./Matching-String)
* [List decomposition](./Matching-List),
* [Map decomposition](./Matching-Map),

### Complex cases for XML and POJOs

* **deprecated** [Matching XML](./Matching-XML) or
* [Matching Object](./Matching-Object).

### Ad-Hoc cases: Design on demand

A description explaining how case class is designed is given in the [Case class design](./Case-class).

### Pattern Matching in action: Akka event handler

Using this mechanism [Akka actors receiver](./Matching-Actor-Message) can be done easily for Java implementation of course since Scala already provides case class paradigm in the language.

## Generic Parser 

A [Generic Parser mechanism](./Matching-Stream) based on expression synthesis using tokens recognition is available. 

See also:

* **deprecated** the [JSON](./Matching-JSON) structure recognition.
* **deprecated** the [XML](./Matching-XML-file) structure recognition