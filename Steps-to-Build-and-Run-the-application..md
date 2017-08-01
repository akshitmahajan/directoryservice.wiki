## Following are the steps to build and run the application.

### Prerequisites:
1.  Since, this is a Maven project, you will need apache-maven-3.5.0 or later to build the project. So you should first setup maven and added MAVEN_HOME in your System varibles.
2. You will need configure Tomcat 8 or later & MySQL 5+.
3. Checkout the code from the git repo to a location on your system.
4. Next, you need to execute **create-objects.sql** & **insert-seed-data.sql** scripts on MySQL db. You can find the scripts under directoryservice\src\main\resource\scripts\mysql\ folder
5. Edit **application.properties** file under directoryservice\src\main\resources folder and 

### Build Steps:
1. Navigate to that location (inside directoryservice) using command line/terminal and execute this command - **mvn clean install -DskipTests**. This command will download all the required dependencies & build the project.
2. If you want to execute test cases while building the project, run this command - **mvn clean install**.
3. Once the build is SUCCESS, it will create a target folder with generated web archive named - **directoryservice.war**