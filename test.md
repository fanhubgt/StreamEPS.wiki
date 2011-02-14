# Event Aggregation Functions
## Average 
     This is an event average aggregation function for a stream on unbound data from an event processing network.
     Sample Code:
 ```java
   public class AvgPatternTest extends TestCase {
    
    public AvgPatternTest(String testName) {
        super(testName);
    }


    public void testThresholdAvgPE() {
        ThresholdAveragePE averagePE = new ThresholdAveragePE();
        averagePE.setDispatcher(new Dispatcher());
        averagePE.getMatchListeners().add(new TestPatternMatchListener());
        PatternParameter pp = new PatternParameter("value", ">=", 6.0);
        averagePE.getParameters().add(pp);
        for (int i = 0; i < 50; i++) {
            TestEvent event = new TestEvent("E" + i, (double) i);
            averagePE.processEvent(event);
            if(i%5==0){
            averagePE.output();
            }
        }   
    }
}
 ```
## Distinct Concatenation 
```java
 public class AggregationTest extends TestCase {

    public AggregationTest(String testName) {
        super(testName);
    }
    public void testDAggregation() {
        String[] value = {"23", "10", "5", "45", "23", "15", "6", "5", "5"};
        DistinctConcatAggregation aggregation = new DistinctConcatAggregation();
        StringAggregateSetValue agg = new StringAggregateSetValue();
        for (String v : value) {
            aggregation.process(agg, v);
        }
        assertEquals("[23,10,5,45,15,6]", aggregation.getValue());
    }
}
```