# Examples for Modelling Process Steps with Compensation

## Prerequisites

+ Set the _Feedback-Service URI_ and the _Context URI_ in the _server.conf_.
+ Be sure that FBS has been started and a context was imported. For more infos visit the [FBS](https://github.com/IoTUDresden/feedback-service).
+ Checkout the [Cypher Manual](https://neo4j.com/docs/developer-manual/current/cypher/functions/) for  a better understanding 

```
################################################
# Settings for Feedbackservice and Mape-K      #
################################################
FEEDBACK_CONTEXT_URI = http://localhost:9000/contexts/0
FEEDBACK_SERVICE_URI = http://localhost:9000
```

## Querying With Parameters
It is possible to use some instance informations in the Cypher query. See the list below for supported values.

Example: _$pid_ lets you use the instance id of a process within the cypher query.

+ Process Instance ID (_$pid_)

## Finished Compensation

After the Compensation in the FBS has finished, it will send the ExecutionFlags back to PROtEUS.

The Flags are:
+ HasBeenSatisfied

    TODO description
+ HasBeenFinished

    TODO description

## Examples

### Light Intensity

Light Intensity should be above 700 lux within five seconds after the goal was send to the FBS.

****GOAL:****
```json    
{  
   "name":"enough light for cooking2",
   "objectives":[  
      {  
         "name":"kitchen light intensity > 700 lux within five seconds",
         "satisfiedExpression":"#lightIntensity > 700",
         "compensateExpression":"#objective.created.isBefore(#now.minusSeconds(5))",
         "testNodeIdExpression":"#stateId",
         "contextExpressions":[  
            "MATCH (thing)-[:type]->(sensor {name: 'LightSensor'})",
            "MATCH (thing)-[:isIn]->(room {name: 'Kitchen_Mueller'})",
            "MATCH (thing)-[:hasState]->(state:LightIntensityState)",
            "MATCH (state)-[:hasStateValue]->(value)",
            "WHERE toFloat(value.realStateValue) > 0",
            "RETURN avg(toFloat(value.realStateValue)) AS lightIntensity, head(collect(id(state))) AS stateId"
         ]
      }
   ]
}
```