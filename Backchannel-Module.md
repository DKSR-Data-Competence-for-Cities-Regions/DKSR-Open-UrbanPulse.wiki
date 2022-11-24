The Backchannel Module of the OUP allows Southbound access to the persisted OUP Data. The data on the peristence layer is stored permanently allowing for historic lookup i.e. lookup of the stored data. For this purpose, the Backchannel module allows authorized users to access this stored data via a REST API. In the current version, the module allows to query aggregation functions (such as mean , average of field values) from stored data. 

##  **Creating Users for Backchannel Access**

The authorisation for the Backchannel module for authentication needs to be provided in the PostgreSQL Database as a separate configuration for the Backchannel module. Using these credentials, users can use the REST APIs to query required data. 

In order to do this:

1. Create a table in Postgres database called "up_backchannel_setup"
2. Copy the required admin username and the password hash from the "up_users" table and paste them 

![up_users table](https://user-images.githubusercontent.com/102658834/202442518-da1c9561-1e2b-4f1b-ae3a-4c743d9afdfa.png)

![up_backchannel table](https://user-images.githubusercontent.com/102658834/202442546-01cc17db-8f23-4753-8d84-d6b4fd65b917.png)

3. In case, other user have to be created for Backchannel module, then a separate username and password has to be created for it in "up_users" table. Then an tool like https://bcrypt.online/ with 10 as cost factor can be used to generate the password hash. Or else, code and libraries such as here https://dzone.com/articles/hashing-passwords-in-java-with-bcrypt can be used to generate the hash for the given password- 

##  **Backchannel Module Build and Deploy**

After checking out the Backchannel module code using Git or builtin Git tools on IDEs, build and install the code using the below maven command:

**mvn clean install**

![image](https://user-images.githubusercontent.com/102675978/203584132-12bf912b-5457-4f3d-91e1-ffc88529749e.png)

After building the module run the module by using the below command.

java -Dvertx.hazelcast.config=..\default-cluster.xml -jar target\backchannel-module-11.0.29-SNAPSHOT.jar -conf config.json --cluster -SMinClusterSize=3

![image](https://user-images.githubusercontent.com/102675978/203584726-0e664830-bdad-4367-8696-7863d9aa44b6.png)

After the module is run, the module APIs can be accessed at the link below:

**URL** : https://localhost:8181/backchannel/queries



##  **REST API for Backchannel Use**

**URL** : https://localhost:8181/backchannel/queries

**HTTP Request Type**: GET

**Authorization**: Same as configured for the Backchannel module i.e. username and password.  

-----------------------------------------------------------------

**JSON Body for queries**

```
{
"senderID" : " ID of the sender ",
"eventType" : "the event type for which the data is to be queried",
"operationType" : "type of operation for the query",
"parameter" : ---- Parameters to be specified
    {
        "since" : "Date from which the codes need to be queried",
        "until" : " Date until which the codes need to be queried where Until>=Since ",
        "fields" : [fields or properties for which the calculation is to be done]
    },
"condition" : { "Field_name" : [ List of field names from the database for calculation ] } --- is optional
}
```


**Example Query 1**: calculates mean for speed and size observed for a traffic event for the given time slots. Here the traffic event contains all the vehicles passing through a city recorded by a traffic sensor which senses the speed of the vehicles and the size of the vehicles.

```
{
"senderID" : "SenderUser",
"eventType" : "TrafficEvent",
"operationType" : "meanCalculation",
"parameter" :
    {
        "since" : "2022-11-11T08:31:00.000Z",
        "until" : "2022-11-11T11:34:00.000Z",
        "fields" : ["speed","size"]
    }
}
```


**Example Response**: 
```
{"mean_speed":{"value":34.5},"mean_size":{"value":6.0}}
```

**Example Query 2**: calculates mean for speed and size observed for the database key fields for the given time slots. Here the condition specified is the vehicle ID of one vehicle which passes through the traffic sensor frequently. The traffic event contains all the vehicles passing through a city recorded by a traffic sensor which senses the speed of the vehicles and the size of the vehicles.

```
{
"senderID" : "SenderUser",
"eventType" : "ExampleEvent",
"operationType" : "meanCalculation",
"parameter" :
    {
        "since" : "2022-11-11T08:31:00.000Z",
        "until" : "2022-11-11T11:34:00.000Z",
        "fields" : ["speed","size"]
    },
    "condition": {
         "DatabaseField" : ["Vehicle_Id"]
    }
}
```
**Example Response**: 
```
{"mean_speed":{"value":30.0},"mean_size":{"value":5.0}}
```

***
Note: The usage of Backchannel Module requires use of ElasticSearch Database as the second level of Persistence which would be published in the next release.


***
