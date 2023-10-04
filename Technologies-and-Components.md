The core components of OUP are developed in JAVA using the [JEE7](https://docs.oracle.com/javaee/7/index.html) and [Eclipse Vert.x V4](https://vertx.io/) frameworks. The management components are deployed on a [Payara 5](https://www.payara.fish/) application server, while the components involved in event processing are based on Eclipse Vert.x. The image below depicts the primary Components involved:

![VertX and OUP](https://github.com/DKSR-Data-Competence-for-Cities-Regions/Pictures-Repo/blob/b40514afd5b5128d1a5cbd8db4b0389ac67ccfb4/vertx_picture.png)

## UrbanPulse Management
The management modules are deployed on Payara application servers while the modules involved in the event processing are operating in a Vert.X cluster. Each of the UrbanPulse modules acts as a so-called micro service which offers its functionality to the other modules. The interaction between the modules is realized by the Vert.X message bus system that allows asynchronous communication. This approach enables to scale the platform over multiple instances depending on the required resources.

The management modules contain the configuration of the whole system and control the other modules. A set of [REST APls](https://restfulapi.net/) allows users and applications to manage sensors, connectors, users and subscriptions for events.

***
## Connectors

To enable often closed heterogeneous data sources to send data to OUP, connectors are required. Connectors implement interfaces to external systems, from legacy systems to IoT devices. Implementations can deal with a wide variety of interfaces, from modern connectors using [REST](https://www.redhat.com/en/topics/api/what-is-a-rest-api) and [JSON](https://www.json.org/json-en.html) to [CSV](https://datatracker.ietf.org/doc/html/rfc4180) file readers or access through legacy system APIs. Connectors are modular wrapper application that provides push abilities to the data sources. In this way, OUP has the capability to collect and analyse urban public and real time data from a huge number of information and sensor systems, like a traffic management system (TMS). Events that are pushed into the UrbanPulse interfaces are forwarded to the modules of the processing layer. This layer contains Persistence modules for long term storage, Event Processor modules, and the Analytics modules.

***
## Persistence and Event Processing

Events that are pushed into the UrbanPulse interfaces are forwarded to the modules of the processing layer. This layer contains Persistence modules for short term (system cache) and long term storage, and Event Processor modules. The Persistence Module uses [PostgreSQL](https://www.postgresql.org/) storage technology to store the received and processed metadata using [JDBC](https://docs.oracle.com/javase/8/docs/technotes/guides/jdbc/) Connections. The metadata for the entities involved in the OUP are stored in SQL format(rows and columns) for further retrieval. The long term storage for data or the datawarehousing component is enabled by ElasticSearch which is a NoSQL database technology [ElasticSearch](https://www.elastic.co/). 

Further, the [EsperTech](https://www.espertech.com/) Complex Event Processing technology is used for real-time analysis, monitoring and alert dispersion from the incoming events and data. EsperTech uses SQL queries for reading and processing the data streams from the Postgres database.
***

## Outbound Interface

The Outbound Interface connects the client side with the backend services. To ensure reusability, each analytics service and data source is designed as a service. Therefore, the UrbanPulse API can also be considered as a facade for the urban data sources and analytics services. The communication between the backend services and the client applications is realized by a combination of a Websocket [(WSS)](https://datatracker.ietf.org/doc/html/rfc6455) based pub/sub system for event data and [RESTful interfaces](https://restfulapi.net/) using [HTTPs](https://https.cio.gov/faq/) for persistent data.



