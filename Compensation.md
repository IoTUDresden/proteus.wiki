# Examples for Modelling Process Steps with Compensation

## Light Intensity

Light Intensity should be above 700 lux within five seconds after the goal was send to the FBS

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