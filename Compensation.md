Examples for Modelling Process Steps with Compensation

Goal:
    {  
       "name":"enough light for cooking2",
       "objectives":[  
          {  
             "name":"kitchen light intensity > 700 lux within two seconds",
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