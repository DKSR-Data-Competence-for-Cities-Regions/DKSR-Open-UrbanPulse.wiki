The Backchannel Module of the OUP allows Southbound access to the persisted OUP Data. The data on the peristence layer is stored permanently allowing for historic lookup i.e. lookup of the stored data. For this purpose, the Backchannel module allows authorized users to access this stored data via a REST API.

##  **Creating Users for Backchannel Access**

The authorisation for the Backchannel module for authentication needs to be provided in the PostgreSQL Database as a separate configuration for the Backchannel module. Using these credentials, users can use the REST APIs to query required data. 

In order to do this:

1. Create a table in Postgres database called "up_backchannel_setup"
2. Copy the required admin username and the password hash from the "up_users" table and paste them 
![up_users table](https://user-images.githubusercontent.com/102658834/202442518-da1c9561-1e2b-4f1b-ae3a-4c743d9afdfa.png)

![up_backchannel table](https://user-images.githubusercontent.com/102658834/202442546-01cc17db-8f23-4753-8d84-d6b4fd65b917.png)

3. In case, other user have to be created for Backchannel module, then a separate username and password has to be created for it in "up_users" table. Then an tool like https://bcrypt.online/ with 10 as cost factor can be used to generate the password hash. Or else, code and libraries such as here "https://dzone.com/articles/hashing-passwords-in-java-with-bcrypt" can be used to generate the hash for the given password- 

##  **Backchannel Setup**

##  **REST API for Backchannel Use **

Query 1: calculates mean for speed and length observed for the 2 cameras for the given time slots

```
{
"senderID" : "SenderUser",
"eventType" : "ExampleEvent",
"operationType" : "meanCalculation",
"parameter" :
    {
        "since" : "2022-11-11T08:31:00.000Z",
        "until" : "2022-11-11T11:34:00.000Z",
        "fields" : ["speed","distance"]
    }
}
```

Query 2: calculates mean for speed and length observed for the 1/2 cameras for the given time slots --- here the condition specified is the host IP of the camera 

```
{
"senderID" : "SenderUser",
"eventType" : "ExampleEvent",
"operationType" : "meanCalculation",
"parameter" :
    {
        "since" : "2022-11-11T08:31:00.000Z",
        "until" : "2022-11-11T11:34:00.000Z",
        "fields" : ["speed","distance"]
    },
    "condition": {
         "DatabaseField" : ["Key_identifier"]
    }
}
```