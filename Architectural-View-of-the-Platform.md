UrbanPulse has a scalable microservice architecture for data processing and analysis, with a dedicated connector framework for easy integration of sensors and other urban management systems. Ultimately, OUP provides fully integrated access to urban sensor data from the different urban domains based on smart services. Thus, OUP combines the multiple data sources of a city to better visualize and understand them and to better respond to all the needs of a city. Municipal administration, companies and individuals can use the information collected, generated and provided by OUP to optimize their individual decisions and improve their digitalized services and processes.

The core services are written in Java and can run on different [virtual] infrastructures. The platform consists of different types of modules that provide specific services to the other modules of the platform. To provide a service, the modules can leverage existing Software-as-a-Service [SaaS] technologies [e.g., databases, storage, and connectivity]. Due to its modular architecture, the platform supports a scale-up strategy by increasing the virtual resources of a node [CPU, memory, etc.] as well as a scale-out strategy where individual modules can be deployed multiple times on different nodes. The main functional requirements are a holistic view of the data of different [urban] domains [mobility, energy, environment and administration], in order to identify optimization opportunities.

Below is a diagram depicting the main architectural components of the OUP:

![OUP Core Architectural Components](https://github.com/DKSR-Data-Competence-for-Cities-Regions/Pictures-Repo/blob/c899b88a9bd5613e243641c0592c20361c9267b3/DKSR%20OUP%20Arch%20Basic.png)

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

<img width="800" alt="image" src="https://user-images.githubusercontent.com/102658834/171011321-7d21ff96-8a22-43fd-9436-5d73667182bd.png">

