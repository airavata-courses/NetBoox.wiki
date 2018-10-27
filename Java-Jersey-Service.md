# Steps for testing the Micro Service

## Prerequisites:
1. Install Maven and set the classpath variable.

2. Install Apache Tomcat.

3. Run the below command to verify if classpath variable is setup correctly.
    `mvn --version` 

4. Create a tomcat user with `manager-gui` and `manager-script` roles.
    * open `%tomcat_home%/conf/tomcat-users.xml`
    * under tomcat-users tag, add -

        `<role rolename="manager-gui"/>`

	    `<role rolename="manager-script"/>`

	    `<user username="admin" password="admin" roles="manager-gui,manager-script" />`


5. Setup an authentication profile in maven that can be used whenever maven must make a connection to a remote server.
    * open `%maven_home%/conf/setting.xml`
    * Under servers tag, add - 

        `<server>`

		`<id>TomcatServer</id>`

		`<username>admin</username>`

		`<password>admin</password>`

    	`</server>`

6. Install MongoDB and create a database.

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
    URL:          http://149.165.170.232:8080/Netbux_Microservice/netbux/books/getBooks  

                  http://149.165.170.232:8080/Netbux_Microservice/netbux/books/getBookById/5bce2a0ceb701011b6151a7b  

                  http://149.165.170.232:8080/Netbux_Microservice/netbux/authors/getAuthors  

                  http://149.165.170.232:8080/Netbux_Microservice/netbux/authors/getAuthorById/5bce308c26cda927f84754ea   
```

You can also test the service using Eclipse.

Import the project as an `existing maven project`. 

Set up `run configurations` as `maven build` -> `clean install`. Make sure add the project in tomcat.