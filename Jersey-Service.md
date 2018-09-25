# Steps for testing the Micro Service
## How to Install & Start the service

1. Clone the branch [Jersey Service](https://github.com/airavata-courses/distributors/tree/jersey_service) onto your local.

2. Open up the windows terminal and navigate to the branch folder location and run below command to install the required dependencies of the code.  
    `mvn clean install`

3. Once the dependencies are installed you can start the service using  
    `mvn tomcat7:deploy`

### Querying the Micro Service

Using Postman: you can run the following POST/GET Requests

    ```
    Type:         GET
    Content-Type: JSON(application/json)
    URL:          http://localhost:8080/Netbux_Microservice/netbux/getbooks/
    ```