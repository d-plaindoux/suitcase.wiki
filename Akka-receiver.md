/!\ Page in constructor

``` java
import akka.actor.UntypedActor;
import akka.event.Logging;
import akka.event.LoggingAdapter;

import org.smallibs.suitcase.matching.Matcher;
import org.smallibs.suitcase.utils.Function;
import org.smallibs.suitcase.utils.Function0;
 
public class MyUntypedActor extends UntypedActor {
  LoggingAdapter log = Logging.getLogger(getContext().system(), this);
 
  public void onReceive(Object message) throws Exception {
    Matcher<String,Void>.create().
      caseOf(String.class).then.function(new Function<String,Void> {
        public void apply(String message) {
          log.info("Received String message: {}", message);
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