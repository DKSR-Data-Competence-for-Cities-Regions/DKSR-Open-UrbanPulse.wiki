After installing the required Components as described in [1](https://github.com/DKSR-Data-Competence-for-Cities-Regions/DKSR-Open-UrbanPulse/wiki/Software-Components-Required), the next step is to configure the Payara Application Server and deploying the build from [2]. 

1. In a shell, change to the Payara folder under **/bin**. That is where the start scripts of Payara (cmd and sh) are.
2. Run **asadmin start-domain** in the shell to start Payara. If everything is ok, the output will show information regarding paths Logs, Admin Port, etc. The management console should be accessible at **http://localhost:4848/**

![image](https://user-images.githubusercontent.com/102658834/170981057-6e8aed26-e297-4b66-8a94-75062e914688.png)

3. Then **asadmin create-jvm-options --target server-config "-Dfish.payara.classloading.delegate=false"**
To avoid conflicts between library versions (e.g. Hazelcast).

4. If Postgres is not running, start it now. Using either **PGAdmin ** or **psql **connect to Postgres and create the **urbanpulse **database. A user is necessary for OUP to be able to talk to Postgres,  this user should have access rights on this database.

5. The Postgres driver jar must be copied into the **/glassfish/lib **folder. After that, Payara must be restarted **asadmin restart-domain**.
![image](https://user-images.githubusercontent.com/102658834/170981340-66fa7c68-5013-42ce-a5d9-a0b3fcc15c93.png)

![image](https://user-images.githubusercontent.com/102658834/170981363-dcb0041e-5311-467c-abbf-fe2ce1feb18d.png)





