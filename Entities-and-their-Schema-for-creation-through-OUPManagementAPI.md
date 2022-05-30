Entities and their Schema for creation through OUPManagementAPI

# Connector
 ------------- 
  ```
  {

    "description": {
     "name" : "SampleConnectorTest"
     },
    "sensors": []
  }
```
# EventType
--------------
```
	{
			  "name": "sampleEventType",
			  "description": {
				"heading": "heading of the event",
				"latitude": "latitude of the event",
				"longitude": "longitude of the event"           
				
			   },
			  "config": {
				"heading": "string",
				"latitude": "double",
				"longitude": "double",
				"timestamp": "java.util.Date",
			"SID": "string"
			  }
	}
```
# Category
----------------
```
{

    "name": "TestCategoryFirst",

    "description": { "Category Desc": "Category for charging point and parking slot both are occupied for more than 2 hours"}

  }

```


# Sensor
-------------------------
```

{
    "eventtype": "02cac630-13e6-41e3-ab20-1a203451a82e",
    "senderid": "31701581-5766-4f61-a846-c3803b7ae97b",
    "categories": ["2b386d2b-b5d2-4b91-9b8a-07a54b1c764e"],
    "description": {},
    "location": {
		"type": "lon/lat",
		"latitude": 13.5234,
		"longitude": 9.5643
	}
}

```


# Creating Statement
-------------------
```

{
      "name": "sampleEventTypeStatement",
      "query": "select * from sampleEventType"
}
```
# Creating the update listeners
-------------------------------
```

{
  "target": "wss://localhost:3210/OutboundInterfaces/outbound/sampleEventTypeStatement"
}
```
# Virtual Sensor
----------------
```
{
  "statements": [
    {
      "name": "testStatementVSEventType",
      "query": "select * from TestEventType1"
    }
  ],             
       "targets": [], &&thePersistence && wss>outbound & 
       "eventTypes": [],
        "resultEventType": {
            "name": "testVSEvent",
            "config": {    
              "countrycode": "string",
                "timestamp": "java.util.Date",
                "SID": "string" 
            }, 
        "description": { 
                "countrycode": "country code of sensor",
                "timestamp": "timestamp of data retrieva",
                 "SID": "SIDs of the Virtual Sensor collecting events - is mandatory"                  
            }
        },
        "description": {
            "Virtual Sensor": "Returns trial virtual sensor"
        },
        "category": "38fce754-3302-4943-a95f-9c8a9dc01413" 
}
```

User Creation
---------------
```
{
  "name": "TestUser",
  "password": "pass",  
  "permissions": [
    "f4525252-8428-4ae6-ba89-390e7259c363"
  ]
}
```
User permission
---------------
```

{
  
  "permissions": [
    "f4525252-8428-4ae6-ba89-390e7259c363"
  ]
}
```
