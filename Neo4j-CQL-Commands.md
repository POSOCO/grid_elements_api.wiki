## Create and return a node/relationship
### Using *CREATE* Command
```cql
CREATE (Node:Label{properties. . . . }) RETURN Node 

CREATE (Dhawan:person:player{name: "Shikar Dhawan", YOB: 1985, POB: "Delhi"}) RETURN Dhawan
```

### Using *MERGE* Command to create/find a node
``` cql
MERGE (node:label {properties . . . . . . . . . . .}) 
ON CREATE SET property.isCreated ="true" 
ON MATCH SET property.isFound ="true"

MERGE (Jadeja:player {name: "Ravindra Jadeja", YOB: 1988, POB: "NavagamGhed"}) 
ON CREATE SET Jadeja.isCreated = "true" 
ON MATCH SET Jadeja.isFound = "true" 
RETURN Jadeja
```
### Using *MERGE* Command to create/find a relationship
```cql
MATCH (a:Country), (b:Tournament) 
   WHERE a.name = "India" AND b.name = "ICC Champions Trophy 2013" 
   MERGE (a)-[r:WINNERS_OF]->(b) 
RETURN a, b
```

## Set/Remove multiple properties/labels using *SET* clause
### Setting multiple properties using SET clause
```cql
MATCH (node:label {properties}) 
SET node.property1 = value, node.property2 = value 
RETURN node

MATCH (Jadeja:player {name: "Ravindra Jadeja", YOB: 1988})  
SET Jadeja.POB: "NavagamGhed", Jadeja.HS = "90" 
RETURN Jadeja
```
### Setting multiple labels using SET clause
```cql
MATCH (n {properties . . . . . . . }) 
SET n :label1:label2 
RETURN n 

MATCH (Ishant {name: "Ishant Sharma", YOB: 1988, POB: "Delhi"}) 
SET Ishant: player:person 
RETURN Ishant 
```

### Remove multiple properties using SET clause
```cql
MATCH (node:label {properties}) 
SET node.property = NULL 
RETURN node

MATCH (Jadeja:player {name: "Ravindra Jadeja", YOB: 1988, POB: "NavagamGhed"}) 
SET Jadeja.POB = NULL 
RETURN Jadeja
```