Entities and their Schema for creation through OUPManagementAPI

> Remove the comments from the JSON Objects before using

### Connector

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

### EventType

An EventType records the data coming from the Connectors. For this, a JSON formatted Schema needed to be provided for the event to record the incoming data in a specific format.

--------------
POST Request: https://localhost:8181/UrbanPulseManagement/api/eventtypes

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
### Category

Used to group Sensors together. For example, Connectors report data from different Sensors where different Sensors having their own SIDs report data for temperature and pressue. These Sensors having Temeperature and Pressure values can be grouped together in individual categories.

----------------
POST request: https://localhost:8181/UrbanPulseManagement/api/categories
```
{
    "name": "TestCategoryFirst",
    "description": { "Category Desc": "Category for all temperature sensors"}
  }

```


### Sensor

The actual entity sending data through the Connector to the OUP.

-------------------------
POST request: https://localhost:8181/UrbanPulseManagement/api/sensors
```
{
    "eventtype": "02cac630-13e6-41e3-ab20-1a203451a82e", //ID of the eventtype created above 
    "senderid": "31701581-5766-4f61-a846-c3803b7ae97b", //ID of the connector created above 
    "categories": ["2b386d2b-b5d2-4b91-9b8a-07a54b1c764e"], //ID of the Category created above 
    "description": {"name":"Sample Sensor to test"}, //String description,
    "temperature": 25, 
    "location": { //Event data fields as provided in the event schema
		"type": "lon/lat",
		"latitude": 13.5234,
		"longitude": 9.5643
	}
}
```
This adds the Sensor's Unique ID or registers the created Sensor to the respective Connector, Event and Category. By using following GET requests this registration can be observed: 


### Creating Statement

Statements in OUP Context are EsperTech based SQL Statements, that are used to retrieve and manipulate data stored in the persistence modules.

-------------------
POST request: https://localhost:8181/UrbanPulseManagement/api/statements
```
{
      "name": "sampleEventTypeStatement",
      "query": "select * from sampleEventType" // select all fields from the event type created 
}
```
### Creating the update listeners and accessing live streaming data

Update Listeners allow data recorded by the Statements to be exposed through Websockets as streaming data. 

-------------------------------
POST request: https://localhost:8181/UrbanPulseManagement/api/statements/cef35b15-acb8-40bd-a000-539ce8baf1b9/update-listeners 

Here "cef35b15-acb8-40bd-a000-539ce8baf1b9" is the Unique ID of the Statement "sampleEventTypeStatement" created.
![image](https://user-images.githubusercontent.com/102675978/171033182-6a1b4006-9f08-44a5-a672-b0663e75798c.png)

```
{
  "target": "wss://localhost:3210/OutboundInterfaces/outbound/sampleEventTypeStatement"
}
```


### Virtual Sensor

Virual Sensors expose the Complex Event Processing mechanism of OUP. It uses EsperTech SQL based queries to retrieve, filter, aggregate and analyse data. 

----------------
POST request: https://localhost:8181/UrbanPulseManagement/api/virtualsensors
```
{
  "statements": [
    {
      "name": "testStatementVSEventType",
      "query": "select temperature from sampleEventType"
    }
  ],             
       "targets": [], //leave blank or add a wss listener URL for realtime streaming data or add thePersistence if the result is to be stored in persistence(historic data for future retrieval)
       "eventTypes": [],
        "resultEventType": {
            "name": "testVSEvent",
            "config": {    
              "temperature ": "double",
                "timestamp": "java.util.Date",
                "SID": "string" 
            }, 
        "description": { 
                "temperature ": "temperature value recorded",
                "timestamp": "timestamp of data retrieval",
                 "SID": "SIDs of the Virtual Sensor collecting events" //is mandatory
            }
        },
        "description": {
            "Virtual Sensor": "Returns trial virtual sensor"
        },
        "category": "38fce754-3302-4943-a95f-9c8a9dc01413" //category ID created above
}
```

### User Creation

Creation of a new user on the OUPManagement 

Prerequisite: Get the permissions available using the GET Request: https://localhost:8181/UrbanPulseManagement/api/permissions

Then use the permission IDs to be used in the user creation

---------------
POST request: https://localhost:8181/UrbanPulseManagement/api/users
```
{
  "name": "TestUser",
  "password": "pass",  
  "permissions": [
    "f4525252-8428-4ae6-ba89-390e7259c363" // use the IDs of the permissions as provided by the permissions API https://localhost:8181/UrbanPulseManagement/api/permissions
  ]
}
```

### Updating existing User Permission

---------------
POST request: https://localhost:8181/UrbanPulseManagement/api/permissions
![image](https://user-images.githubusercontent.com/102675978/171109197-d250ee70-f0be-49c4-b8a6-183e75193ee1.png)

```

{  
  "permissions": [
    "f4525252-8428-4ae6-ba89-390e7259c363"
  ]
}
```

Live data being sent by the connectors can be accesses by secure web sockets (WSS) protocol. 

### Historic Data API 

REST APIs to retrieve historic data from the persistence. Please use browser or some other Web Service consuming application to use the APIs. They are not available on OUPManagementAPI URL.

Using the below GET query retrives the list of historic API calls possible:
![image](https://user-images.githubusercontent.com/102675978/171025848-66651c7b-0469-48ad-8324-91304ab5c7c3.png)

***

GET Request: https://localhost:4443/UrbanPulseData/historic/sensordata?sid=575357&since=2022-05-17T05:24:47.362Z&until=2022-05-18T10:24:47.362Z

Use SID created for the Sensor

***

GET Request: https://localhost:4443/UrbanPulseData/historic/sensordata?eventtypeName=sampleEventType&since=2022-05-17T05:24:47.362Z&until=2022-05-18T10:24:47.362Z

Use the eventname created

***

GET Request: https://localhost:4443/UrbanPulseData/historic/sensordata?eventtype=254255&since=2022-05-17T05:24:47.362Z&until=2022-05-18T10:24:47.362Z

Use the ID of the Event Created 