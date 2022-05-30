UrbanPulse has a scalable microservice architecture for data processing and analysis, with a dedicated connector framework for easy integration of sensors and other urban management systems. Ultimately, OUP provides fully integrated access to urban sensor data from the different urban domains based on smart services. Thus, OUP combines the multiple data sources of a city to better visualize and understand them and to better respond to all the needs of a city. Municipal administration, companies and individuals can use the information collected, generated and provided by OUP to optimize their individual decisions and improve their digitalized services and processes.

The core services are written in Java and can run on different [virtual] infrastructures. The platform consists of different types of modules that provide specific services to the other modules of the platform. To provide a service, the modules can leverage existing Software as a Service [SaaS] technologies [e.g., databases, storage, and connectivity]. Due to its modular architecture, the platform supports a scale-up strategy by increasing the virtual resources of a node [CPU, memory, etc.] as well as a scale-out strategy where individual modules can be deployed multiple times on different nodes. The main functional requirements are a holistic view of the data of different [urban] domains [mobility, energy, environment and administration], in order to identify optimization opportunities.

Below is a diagram depicting the main architectural components of the OUP:
![OUP Core Architectural Components](https://github.com/DKSR-Data-Competence-for-Cities-Regions/Pictures-Repo/blob/c899b88a9bd5613e243641c0592c20361c9267b3/DKSR%20OUP%20Arch%20Basic.png)

![VertX and OUP](https://github.com/DKSR-Data-Competence-for-Cities-Regions/Pictures-Repo/blob/975db2c1e0e6a42ac7b14f4bfa76ba571d8dc9a2/vertx_picture.png)




