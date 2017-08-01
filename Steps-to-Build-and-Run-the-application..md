## Following are the steps to build and run the application.

### Prerequisites:
1.  Since, this is a Maven project, you will need apache-maven-3.5.0 or later to build the project. So you should first setup maven and added MAVEN_HOME in your System varibles.
2. You will need configure Tomcat 8 or later & MySQL 5+.
3. Checkout the code from the git repo to a location on your system.
4. Next, you need to execute **create-objects.sql** & **insert-seed-data.sql** scripts on MySQL db. You can find the scripts under directoryservice-master\src\main\resource\scripts\mysql\ folder.
5. After this, a new database named **directory** and new table named **bird** should be created with seeded data.
6. Edit **application.properties** file under directoryservice-master\src\main\resources folder and replace the property values as per your configuration.

### Build Steps:
1. Navigate to that location (inside directoryservice-master) using command line/terminal and execute this command - **mvn clean install -DskipTests**. This command will download all the required dependencies & build the project.
2. If you want to execute test cases while building the project, run this command - **mvn clean install**.
3. Once the build is SUCCESS, it will create a target folder with generated web archive named - **directoryservice.war**

### Deployment:
1. Next, you need to deploy the war file in tomcat server. You can either copy the war file and paste it under <TOMCAT_HOME>\webapps folder or deploy the service from tomcat UI manager.
2. Once deployed, start the service if not started already.

### Execution:
1. Once the deployment is complete, you can hit this url in browser - **http://localhost:8080/directoryservice/rest/birds**
2. Replace the host & port in the url with your tomcat server's host/port.
3. The url should result with the seeded birds (visible) birds registered in the directory.
4. For all the supported CRUD operations, please refer to **API Specification** - https://github.com/ak1801/directoryservice/wiki/API-specification 
5. You can perform these CRUD operations using any REST Client e.g. Postman.

### Executing Test Suite:
1. If you execute, **mvn clean install**, by default all the test cases will be executed.
2. For running all the unit test cases, you can execute this command - **mvn test**
3. For running a single test class, you can execute this command - **mvn -Dtest=ClassName test**
4. For all more info on test check this link - http://maven.apache.org/surefire/maven-surefire-plugin/examples/single-test.html
