UrbanPulse has a scalable microservice architecture for data processing and analysis, with a dedicated connector framework for easy integration of sensors and other urban management systems. Ultimately, OUP provides fully integrated access to urban sensor data from the different urban domains based on smart services. Thus, OUP combines the multiple data sources of a city to better visualize and understand them and to better respond to all the needs of a city. Municipal administration, companies and individuals can use the information collected, generated and provided by OUP to optimize their individual decisions and improve their digitalized services and processes.

The core services are written in Java and can run on different [virtual] infrastructures. The platform consists of different types of modules that provide specific services to the other modules of the platform. To provide a service, the modules can leverage existing Software-as-a-Service [SaaS] technologies [e.g., databases, storage, and connectivity]. Due to its modular architecture, the platform supports a scale-up strategy by increasing the virtual resources of a node [CPU, memory, etc.] as well as a scale-out strategy where individual modules can be deployed multiple times on different nodes. The main functional requirements are a holistic view of the data of different [urban] domains [mobility, energy, environment and administration], in order to identify optimization opportunities.

Below is a diagram depicting the main architectural components of the OUP:

![OUP Core Architectural Components]
![DKSR OUP Arch Basic](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Open-UrbanPulse/assets/102658834/89ada422-da33-4268-adcc-75f28b02d04e)
)

###  **Connector Layer**

The Connector layer is the data injestion layer for OUP Platform. It enables consumption of data from the various IoT platforms, Management Systems and Web-based Services. Using HTTPs it communicates the data to the core OUP.

###  **Integration Layer**

This layer is the interconnection for the Connector layer which using the HTTPs connections enables the OUP Core to consume the data and events coming from the Connector layer.

###  **Aggregation Layer**

This layer enables to store the data consumed in a database that is built into the platform. It allows for querying, processing and exposing the data stored. Further, using Complex Event Processing mechanisms, it allows for further analysis, manipulation, aggregation and refinement of data stored. 

###  **Outbound Layer**

Once the data is stored, the Outbound Layer enables the data to be accessed using the REST and WebSocket interfaces. The OUP Mananagement API allows for accessing the various modules and entities exposed by the OUP and the Historic Data API allows for queriyng the historic data stored. The real-time Data stored on the platform is accessible via WSS and HTTPs interfaces while the Historic Data is avialable through HTTP interfaces. 

## Model
OUP defines a distinct data flow architecture for more flexibility in modeling and data processing. The data flow is described and describe and build:

![image](https://user-images.githubusercontent.com/102658834/171012556-c7b96a38-7277-496f-99f4-4dbaf7b5802e.png)

### Sensor
An device or entity that has data to send is considered as a Sensor in the OUP context. It can be a single source of data like a single physical sensor sending temperature data, or just web API sending data from multiple data sources that it binds to. Each Sensor is assigned an unique ID which is automatically generated and registered on the platform.

### Connector
A connector represents a software component that converts the message of a sensor system into a homogeneous message format and identifies the data source [sensor]. A connector forwards the measured values individually or in bulk in JS0N format to the OUP event interface. Each Connector is assigned an unique ID which is automatically generated and registered on the platform.

### Event Type
Whenever a sensor creates and sends the data to the OUP through the Connector Component, it is called an event. Based on the type of data that each sensor creates like temperature, pressure -> the related tempeartre and pressure event types are created and registered on the OUP with their unique IDs.

### Statement
Based on the data sets created and stored from the events, a Statement can select, aggregate, register and trigger events. For example, from all the temperature events recorded, a statement can select, filter, aggregate and expose the events where temperature was found to be more than 40 °C. 

### Listener
A Listener is an entity that is needed to listen to the resulting events from statements. It can be an URI that is registered on the OUP which allows the events recorded to be accessed as a file.

### Data Consumer
It is the end application that consumes the output data from the OUP through the Listener entity. The URI that the Listener creates can be used in the end application to consume the required data. 

Further details about these entities about thier creation and specification is provided in the follwing [page](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Open-UrbanPulse/wiki/Entities-and-their-Schema-for-creation-through-OUPManagementAPI)