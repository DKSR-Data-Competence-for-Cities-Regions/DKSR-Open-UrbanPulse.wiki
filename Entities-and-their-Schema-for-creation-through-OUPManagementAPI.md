Entities and their Schema for creation through OUPManagementAPI

# Connector

A Connector connects the end data sources (sensors) to the OUP by sending data. Below is a sample schema for creating a connector. 
 ------------- 
POST request: https://localhost:8181/UrbanPulseManagement/api/connectors

  ```
  {
    "description": {
     "name" : "SampleConnectorTest" //Name of the Connector
     },
    "sensors": [] //List of the Sensors that a Connector has. Can ab added later using the PUT request for Connectors
  }
```

# EventType

An EventType records the data coming from the Connectors. For this, a JSON formatted Schema needed to be provided for the event to record the incoming data in a specific format.
--------------
```
	{
			  "name": "sampleEventType",
			  "description": { //String description of the event fields				
				"temperature": "temperature recorded by the sensor",
                                "latitude": "latitude of the event",
				"longitude": "longitude of the event"           
				
			   },
			  "config": { //Data Type of the event fields: Supported types float, double, long, string, java.util.Date				
				"temperature": "double",
                                "latitude": "double",
				"longitude": "double",
				"timestamp": "java.util.Date", //Mandatory
			         "SID": "string" //Mandatory
			  }
	}
```
# Category

Used to group Sensors together. For example, Connectors report data from different Sensors where different Sensors having their own SIDs report data for temperature and pressue. These Sensors having Temeperature and Pressure values can be grouped together in individual categories.
----------------

```
{

    "name": "TestCategoryFirst",

    "description": { "Category Desc": "Category for all temperature sensors"}

  }

```


# Sensor

The actual entity sending data through the Connector to the OUP.
-------------------------

```
{
    "eventtype": "02cac630-13e6-41e3-ab20-1a203451a82e", //ID of the eventtype created above 
    "senderid": "31701581-5766-4f61-a846-c3803b7ae97b", //ID of the connector created above 
    "categories": ["2b386d2b-b5d2-4b91-9b8a-07a54b1c764e"], //ID of the Category created above 
    "description": {"Sample Sensor to test"}, //String description,
    "temperature": 25, 
    "location": { //Event data fields as provided in the event schema
		"type": "lon/lat",
		"latitude": 13.5234,
		"longitude": 9.5643
	}
}
```


# Creating Statement

Statements in OUP Context are EsperTech based SQL Statements, that are used to retrieve and manipulate data stored in the persistence modules.
-------------------

```
{
      "name": "sampleEventTypeStatement",
      "query": "select * from sampleEventType" // select all fields from the event type created 
}
```
# Creating the update listeners

Update Listeners allow data recorded by the Statements to be exposed through Websockets as streaming data. 
-------------------------------

```
{
  "target": "wss://localhost:3210/OutboundInterfaces/outbound/sampleEventTypeStatement"
}
```
# Virtual Sensor

Virual Sensors expose the Complex Event 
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
