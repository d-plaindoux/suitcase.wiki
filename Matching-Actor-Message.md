In Akka the pattern matching is mainly used when messages received by an actor must be 
managed or routed or something else. In Scala this is naturally proposed by case classes
but in the Java side there is no specific solution except `instanceof` or equals which is
simply hideous! SuitCase pattern matching can be a solution for the design of actors 
receivers.

``` java
import akka.actor.UntypedActor;
import akka.event.Logging;
import akka.event.LoggingAdapter;

import smallibs.suitcase.matching.Matcher;
import smallibs.suitcase.utils.Function;
import smallibs.suitcase.utils.Function0;
 
public class MyActor extends UntypedActor {
  public void onReceive(Object message) throws Exception {
    Matcher<String,Void>.create().
      caseOf(String.class).then.function(new Function<String,Void> {
        public void apply(String message) {
          // Do something with the message
        }
      }).
      caseOf(_).then.function(new Function0<Void> {
        public void apply() {
          unhandled(message);
        }
      }).
      match(message);
  }
}
```