After installing the required Components as described in [1](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Open-UrbanPulse/wiki/Software-Components-Required), the next step is to configure the Payara Application Server and deploying the build from [2]. 

1. In a shell, change to the Payara folder under **/bin** . That is where the start scripts of Payara (cmd and sh) are.
2. Run **asadmin start-domain** in the shell to start Payara. If everything is ok, the output will show information regarding paths Logs, Admin Port, etc. The management console should be accessible at **http://localhost:4848/**

![image](https://user-images.githubusercontent.com/102658834/170981057-6e8aed26-e297-4b66-8a94-75062e914688.png)

3. Then **asadmin create-jvm-options --target server-config "-Dfish.payara.classloading.delegate=false"**
To avoid conflicts between library versions (e.g. Hazelcast).

4. If Postgres is not running, start it now. Using either **PGAdmin** or **psql** connect to Postgres and create the **urbanpulse** database. A user is necessary for OUP to be able to talk to Postgres,  this user should have access rights on this database.

5. The Postgres driver jar must be copied into the **/glassfish/lib** folder. After that, Payara must be restarted **asadmin restart-domain**.
![image](https://user-images.githubusercontent.com/102658834/170981340-66fa7c68-5013-42ce-a5d9-a0b3fcc15c93.png)

![image](https://user-images.githubusercontent.com/102658834/170981363-dcb0041e-5311-467c-abbf-fe2ce1feb18d.png)

6. In **UrbanPulse/UrbanPulseResources/** there is a file called **glassfish-resources.xml**. This contains information (in the form of Java Naming and Directory Interface short JNDI variables and connection pools) such as connection to the database, connection to a keycloak server (comes later), etc.

7. It is important to configure the connection to the PostgreSQL database in the **jdbc-connection-pool** section. I.e. enter user, password and if necessary database name (urbanpulse) and hostname/port of Postgres (if changed).
8. The command **asadmin add-resources {path to}/glassfish-resources.xml** will create the JNDI Variables
/Connection Pools angelegt.
9. To verify the result, you can open the management page of Payara http://localhost:4848/ and under **Resources -> JDBC -> JDBC Connection Pools** you can see the pool from the configuration file. You can also test the connection by selecting the pool and then clicking on Ping. In addition, you can view the configurations for the database under the tab Additional properties.

![image](https://user-images.githubusercontent.com/102658834/170981716-654c5eaf-b186-47fa-ba00-00244d06eae8.png)

10. The JDNI Resource is at **Resources -> JNDI ->Custom** Resources and can also be edited in the portal.

Insert Image here

11. The project can be built with **mvn clean install** (located under  /UrbanPulse/ ausführen). As a result, a *.war Datei  file is will be created at **UrbanPulse/UrbanPulseManagement/target**.

12. The file can also be deployed to Payara in Payara‘s management page, under unter **Applications -> Deploy**.

![image](https://user-images.githubusercontent.com/102658834/170982081-fbee5a03-3185-4149-9db4-393f90baac64.png)

13. Use **Choose File** to navigate to the ***.war** file in **/UrbanPulseManagement/target** and select it.

14. Click **OK** and wait. (It would be good to change the **Context Root** to **UrbanPulseManagement**). The API will then be accesible at **http(s)://{hostname}:{port}/{ContextRoot}/** 


![image](https://user-images.githubusercontent.com/102658834/170985312-6405640f-a7f1-4ec7-bd22-b6b128b28a74.png)

15. After successful deployment the list of running applications is shown again. At https://localhost:8181/UrbanPulseManagement/status/ should now be able to see the status page of. You can find the Swagger description of the API at https://localhost:8181/UrbanPulseManagement/docs/

![image](https://user-images.githubusercontent.com/102658834/170985381-3c4cf4db-1d77-4997-bb3c-f5f01b38f9d9.png)

16. The Inbound module is in the **/UrbanPulse/HttpInboundModule** folder. The inbound interfaces are the entry point for data from different data sources, which can be integrated with [ui!] connectors. To configure the module, it is best to insert the configurations in the database in the up_inbound_setup table a few times to be able to deploy the module multiple times - insert into **up_inbound_setup (setupjson) values  ('{"receiverCount":1,"sendDestinations":["theCEP","thePersistence"]}‘);** The sendDestinations are the **Vertx addresses** or **Topics** where the received messages are sent.

17. That folder also has a **config.json** file, which contains additional information like host and port (where the data is received default is 40777), keystore and keystorePassword to secure the server.

18. To start the inbound you can use **run.bat** or **run.sh**. It is important that each module contains a valid **-Dvertx.hazelcast.config=..\default-cluster.xml** so that the Hazelcast service discovery can work. Example config under **/UrbanPulse/default-cluster.xml**.





