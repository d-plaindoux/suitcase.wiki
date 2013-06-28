In Akka the pattern matching is mainly used when messages received by an actor must be 
managed or routed or something else. In Scala this is naturally proposed by case classes
but in Java there is no specific solution except `instanceof` or equals. 

``` java
import akka.actor.UntypedActor;
import akka.event.Logging;
import akka.event.LoggingAdapter;

import org.smallibs.suitcase.matching.Matcher;
import org.smallibs.suitcase.utils.Function;
import org.smallibs.suitcase.utils.Function0;
 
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