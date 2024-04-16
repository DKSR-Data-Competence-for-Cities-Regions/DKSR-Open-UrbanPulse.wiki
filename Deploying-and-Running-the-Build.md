After installing the required Components as described in **"[1](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Open-UrbanPulse/wiki/Software-Components-Required)"**, the next step is to configure the Payara Application Server and deploying the build from **"[2](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Open-UrbanPulse/wiki/Building-the-Code)"** . 

1. In a shell, change to the Payara folder under **/bin** . That is where the start scripts of Payara (cmd and sh) are.
2. Run **asadmin start-domain** in the shell to start Payara. If everything is ok, the output will show information regarding paths Logs, Admin Port, etc. The management console should be accessible at **http://localhost:4848/**

![image](https://user-images.githubusercontent.com/102658834/170981057-6e8aed26-e297-4b66-8a94-75062e914688.png)

3. Then **asadmin create-jvm-options --target server-config "-Dfish.payara.classloading.delegate=false"**
To avoid conflicts between library versions (e.g. Hazelcast).

4. If Postgres is not running, start it now. Using either **PGAdmin** or **psql** connect to Postgres and create the **urbanpulse** database. A user is necessary for OUP to be able to talk to Postgres,  this user should have access rights on this database.

5. Start the Elasticsearch Database.
![image](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Open-UrbanPulse/assets/102675978/c7ec98a7-5c0f-4a19-a585-1e5a2de10056)

6. Start the Kibana to visualise see the data that is saved in ElasticSearch
![image](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Open-UrbanPulse/assets/102675978/9ddc42c6-6fb1-4a6e-822a-b2b76cb9d4d1)


7. The Postgres driver jar must be copied into the **/glassfish/lib** folder. After that, Payara must be restarted **asadmin restart-domain**.
![image](https://user-images.githubusercontent.com/102658834/170981340-66fa7c68-5013-42ce-a5d9-a0b3fcc15c93.png)

![image](https://user-images.githubusercontent.com/102675978/171004076-829b6591-49ae-4f63-8dfd-2e0775e61024.png)


8. In **UrbanPulse/UrbanPulseResources/** there is a file called **glassfish-resources.xml**. This contains information (in the form of Java Naming and Directory Interface short JNDI variables and connection pools) such as connection to the database, etc.

9. It is important to configure the connection to the PostgreSQL database in the **jdbc-connection-pool** section. I.e. enter user, password and if necessary database name (urbanpulse) and hostname/port of Postgres (if changed).

10. The command **asadmin add-resources {path to}/glassfish-resources.xml** will create the JNDI Variables.


11. To verify the result, you can open the management page of Payara http://localhost:4848/ and under **Resources -> JDBC -> JDBC Connection Pools** you can see the pool from the configuration file. You can also test the connection by selecting the pool and then clicking on Ping. In addition, you can view the configurations for the database under the tab Additional properties.

![image](https://user-images.githubusercontent.com/102658834/170981716-654c5eaf-b186-47fa-ba00-00244d06eae8.png)

12. The project can be built with **mvn clean install**. As a result, a *.war Datei  file is will be created at **UrbanPulse/UrbanPulseManagement/target** as described in [2](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Open-UrbanPulse/wiki/Building-the-Code)

13. The file can also be deployed to Payara in Payara‘s management page, under unter **Applications -> Deploy**.

![image](https://user-images.githubusercontent.com/102658834/170982081-fbee5a03-3185-4149-9db4-393f90baac64.png)

14. Use **Choose File** to navigate to the ***.war** file in **/UrbanPulseManagement/target** and select it.

15. Click **OK** and wait. (It would be good to change the **Context Root** to **UrbanPulseManagement**). The API will then be accesible at **http(s)://{hostname}:{port}/{ContextRoot}/** 


![image](https://user-images.githubusercontent.com/102658834/170985312-6405640f-a7f1-4ec7-bd22-b6b128b28a74.png)

16. After successful deployment the list of running applications is shown again. At https://localhost:8181/UrbanPulseManagement/status/ should now be able to see the status page of. You can find the Swagger description of the API at https://localhost:8181/UrbanPulseManagement/docs/

![image](https://user-images.githubusercontent.com/102675978/171005027-f5982a5a-6b30-44ac-b4bb-a10905b1588f.png)


17. The Inbound module is in the **/UrbanPulse/HttpInboundModule** folder. The inbound interfaces are the entry point for data from different data sources, which can be integrated with [ui!] connectors. To configure the module, it is best to insert the configurations in the database in the up_inbound_setup table a few times to be able to deploy the module multiple times - insert into **up_inbound_setup (setupjson) values  ('{"receiverCount":1,"sendDestinations":["theCEP","thePersistence"]}‘);** The sendDestinations are the **Vertx addresses** or **Topics** where the received messages are sent.

18. That folder also has a **config.json** file, which contains additional information like host and port (where the data is received default is 40777), keystore and keystorePassword to secure the server.

19. You need [Esper library (esper-5.2.0.jar)](https://jar-download.com/artifacts/com.espertech/esper/5.2.0/source-code) to start the **EventProcessor** locally. This must be stored here: **/UrbanPulse/EventProcessorModule/target/libs**

20. Open Command Terminal and run/execute the jar file individually from their build directories as below:

**java -Dvertx.hazelcast.config=..\default-cluster.xml -jar target\http-inbound-module-11.0.13-SNAPSHOT.jar -conf config.json --cluster -SMinClusterSize=3**
	
**java -Dvertx.hazelcast.config=..\default-cluster.xml -jar target\event-processor-module-11.0.13-SNAPSHOT.jar -conf config.json --cluster -SMinClusterSize=3**

**java -Dvertx.hazelcast.config=..\default-cluster.xml -jar target\outbound-module-11.0.13-SNAPSHOT.jar -conf config.json --cluster -SMinClusterSize=3**

**java -Dvertx.hazelcast.config=..\default-cluster.xml -jar target\persistence-module-v3-11.0.13-SNAPSHOT.jar -conf config.json --cluster -SMinClusterSize=3**

Example as screenshot : 

![image](https://user-images.githubusercontent.com/102675978/171004533-e28ff9ae-8f72-4c74-943e-bfad2bacea2c.png)


21. The module consists of a Complex Event Processing Engine and some configuration elements. The task of the CEP module is to receive and analyze events from the other platform modules to perform temporary analysis against the moving event stream.


![image](https://user-images.githubusercontent.com/102675978/171005478-719a834b-ea2c-4195-82cb-6c19a53c4e82.png)


22. The **Persistence Module** can use existing storage solutions or services and collects the heterogeneous events to store them in a distributed storage. The Persistence Modules abstract from the storage implementation and also have the possibility to configure a hierarchical storage implementation, which allows to combine the advantages of different storage systems.

23. To configure the Database sensor information storage please use either of the following.

To configure the module you have to enter the following in the database (don't forget user and password): 

**insert into up_persistencev3_setup (setupjson) values ('{ "firstLevelConfig": {  "implementation":"de.urbanpulse.persistence.v3.storage.cache.HyperSQLFirstLevelStorage",  "maxCachedEventsPerSid": 100 }, "secondLevelConfig": {  "implementation":"de.urbanpulse.persistence.v3.storage.JPASecondLevelStorage", "persistenceMap": {  "javax.persistence.jdbc.url": "jdbc:postgresql://localhost/urbanpulse", "javax.persistence.jdbc.user":„{DBUSER}",  "javax.persistence.jdbc.password":„{DBPW}", "javax.persistence.jdbc.driver":"org.postgresql.Driver",  "de.urbanpulse.eventTableName":"up_events" } } }');**


To configure the module with elastic search Below configuration need to be updated: 

**insert into up_persistencev3_setup (setupjson) values ('{"firstLevelConfig": {"implementation":"de.urbanpulse.persistence.v3.storage.cache.HyperSQLFirstLevelStorage", "maxCachedEventsPerSid": 100},"secondLevelConfig": {"implementation":"de.urbanpulse.persistence.v3.storage.ElasticSearchSecondLevelStorageVerticle", "elasticSearchHost": "localhost", "elasticSearchHttpScheme": "http", "elasticSearchPort":9200, "verifyHost":false, "trustAll":true}}');**

24. The modules of the outbound interface layer are responsible for data distribution and provisioning. They embody the interfaces between the platform backend services and the client applications. The **UrbanPulse Outbound Interfaces** can be seen as a facade for the urban data sources and analytics services.

25. Important for the outbound is the config.json file in the folder. Here you have to configure the database once (username and password in **MainVerticle.security.jdbc** and **MainVerticle.upServiceConfig.jdbc**). This is needed by the **Outbound** to authenticate and authorize users who want to connect to the Historical API or to the WebSockets. 

26. At **wsServerConfig** you can see which **ports** and which **host** are used for Websockets. At **historicalDataRestConfig** you can see the configuration for the **historical API** (port, rules etc.).

27. If everything is configured and started correctly, the **UrbanPulse Status Page** at https://localhost:8181/UrbanPulseManagement/status/ will look like this:

![image](https://user-images.githubusercontent.com/102658834/170987203-cd26bbd6-22e7-4a46-a4c1-5cab0b1c2963.png)


***




**Default Admin Password** – the default username is "admin" and "adminPw". Obviously the default password for a self-deployment is not secure. To solve this problem, one can define a new password for the admin user via the APIs.

**APIs** - https://localhost:8181/UrbanPulseManagement/docs/  is a good place to get info about the existing endpoints of [ui!] UrbanPulse. In addition, the schema of the response or body is also displayed.

**Payara CLI Commands** – List of the commands that can be used to operate Payara https://blog.payara.fish/administering-payara-server-5-with-the-cli

**Payara in Netbeans** – Guide  for how to use or debug Payara directly in Netbeans https://blog.payara.fish/debugging-diagnose-and-detect-the-cause-of-errors-in-your-application

**Payara debug with Intellij** – make sure that the debug port is open. **Run/Debug Configurations -> Add  new Configuration (+ above left)-> Remote**