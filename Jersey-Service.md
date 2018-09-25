# Steps for testing the Micro Service

## Prerequisites:
1. Install Maven and set the classpath variable.

2. Install Apache Tomcat.

3. Run the below command to verify if classpath variable is setup correctly.
    `mvn --version` 

4. Setup an authentication profile in maven that can be used whenever maven must make a connection to a remote server.
    * open `%maven_home%/conf/setting.xml`
    * Under servers tag, add - 

## How to Install & Start the service

1. Clone the branch [Jersey Service](https://github.com/airavata-courses/distributors/tree/jersey_service) onto your local.

2. Open up the windows terminal and navigate to the branch folder location and run below command to install the required dependencies of the code.  
    `mvn clean install`

3. Once the dependencies are installed you can start the service using  
    `mvn tomcat7:deploy`

### Querying the Micro Service

Using Postman: you can run the following GET Request.

    ```
    Type:         GET
    Content-Type: JSON(application/json)
    URL:          http://localhost:8080/Netbux_Microservice/netbux/getbooks/
    ```