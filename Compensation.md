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
It is possible to use some instance information in the Cypher query. See the list below for supported values.

Example: `{piid}` lets you use the instance id of a process within the cypher query.

+ Process Instance ID `{piid}`

## Finished Compensation

After the Compensation in the FBS has finished, it will send the ExecutionFlags back to PROtEUS.
To use these flags in the process modeling, just define a BooleanDataType with the name of the flag (e.g. HasBeenSatisfied) on the endport of the process.

The Flags are:
+ HasBeenSatisfied

   `true` if the `satisfiedExpression` returns true.

+ HasBeenFinished

   `true` if the compensation was finished without error. Note: this will return also true, if the given goal could not 
   be reached.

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

### Process Compensation

The process with the given instance id (retrieved via the parameter `{piid}`) should be executed within 10 seconds. If the process was not finished within this time, the feedback-service will assign the process to another peer and then wait 20 seconds till it has finished or not. Assuming the second peer is also failing, the process will be distributed to another peer (if available) and so on...

Note: The `CASE` statements are necessary because the the process context is created dynamically and it is possible that the process is not available when the feedback loop is executed in the beginning. This will raise an exception in the feedback-service.   
Also note that the context expression should return only one row. Returning more than one row will also lead to an exception in the feedback-service.

****GOAL:****
```json
{  
   "name":"process executed",
   "objectives":[  
      {  
         "name":"process executed within 10 seconds",
         "satisfiedExpression":"#state == 'executed'",
         "compensateExpression":"#objective.created.isBefore(#now.minusSeconds(10)) && #lastCommandSendBefore(#objective, 20)",
         "testNodeIdExpression":"#nodeId",
         "contextExpressions":[  
            "OPTIONAL MATCH (n:NeoProcess {processId:{piid}})",
            "RETURN",
            "CASE WHEN n IS NOT NULL THEN n.state ELSE 'unknown' END AS state,",
            "CASE WHEN n IS NOT NULL THEN id(n) ELSE 0 END AS nodeId"
         ]
      }
   ]
}
```

### Robot Battery Compensation

A more complex scenario. The feeback-service will track the battery status for the robot which is moving. If the battery gets too low (assuming the robot will not reach his destination), another robot will start to move. This example assumes, that all robots are know by its name.

****GOAL:****
```json
{  
   "name":"move turtle with enough battery power",
   "objectives":[  
      {  
         "name":"enough power on current executing turtle",
         "satisfiedExpression":"#state == 'executed'",
         "compensateExpression":"#batteryValue < 50 && #lastCommandSendBefore(#objective, 5)",
         "testNodeIdExpression":"#nodeId",
         "contextExpressions":[  
            "OPTIONAL MATCH (process:NeoProcess {processId: {piid}}) ",
            "OPTIONAL MATCH (peer1:NeoPeer {name: 'turtlebot2-X201EP'})-[:HAS_METRIC]->(metric1:NeoPeerMetric) ",
            "OPTIONAL MATCH (peer2:NeoPeer {name: 'tb-Satellite-R630'})-[:HAS_METRIC]->(metric2:NeoPeerMetric) ",
            "OPTIONAL MATCH (process)<-[:REMOTE_FOR]-(remote:NeoProcess)-[runsOn2:RUNS_ON]->(peer2) ",
            "WITH process, remote, ",
            "CASE WHEN runsOn2 IS NOT NULL THEN peer2 ELSE peer1 END AS peer, ",
            "CASE WHEN process IS NOT NULL THEN id(process) ELSE 0 END AS nodeId, ",
            "CASE WHEN runsOn2 IS NOT NULL THEN metric2 ELSE metric1 END AS metric ",
            "RETURN remote.state AS state, peer, nodeId, ",
            "CASE WHEN metric IS NOT NULL AND metric.hasBattery THEN metric.batteryValue ELSE 100 END AS batteryValue"
         ]
      }
   ]
}
```

### Robot Reached Position

In this example, we take use of the flags `HasBeenSatisfied` and `HasBeenFinished` given by the feedback-service.
The feedback-service will not know, how to compensate a false position of the robot. So the compensation has to be modeled within the process itself. If the value in `HasBeenSatisfied` is false, we know that the robot does not reached its position after finishing moving and we will just execute the moving command again to the same robot. 

****GOAL:****
```json
{  
   "name":"Robot Position",
   "objectives":[  
      {  
         "name":"robot reached the desired position",
         "satisfiedExpression":"#robotReachedPosition(#position, 5.8D , 13.0D , 3.1D) == true",
         "compensateExpression":"#movement.contains('ARRIVED')",
         "testNodeIdExpression":"#stateId",
         "contextExpressions":[  
            "MATCH(posNode {name: 'State_proteus_turtle_simplePosition_1'})",
            "MATCH(posNode)-[:hasStateValue]-(posValue)",
            "MATCH(moveNode {name: 'State_proteus_turtle_movement_1'})",
            "MATCH(moveNode)-[:hasStateValue]-(moveValue)",
            "RETURN id(posNode) as stateId, posValue.realStateValue as position, moveValue.realStateValue as movement"
         ]
      }
   ]
}
``` 