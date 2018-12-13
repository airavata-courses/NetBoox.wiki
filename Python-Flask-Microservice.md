# Steps for testing the Micro Service

### How to Install & Start the service

1. Clone the branch [Python Flask Micro Service](https://github.com/airavata-courses/distributors/tree/8-microservice-flask) onto your local.

2. Open up the windows terminal and navigate to the branch folder location and go to manage_subscriptions folder run below command to install the required dependencies of the code.  
    
    `pip install -r requirements.txt`    
  (**Note:** If the above command gives a *Fatal Error in launcher: Unable to create process using "path of the file"* etc. Then you can execute the below mentioned command)  

    `python -m pip install -r requirements.txt`  

3. Once the dependencies are installed you can start the service using  

    `python server.py`

### Querying the Micro Service

There are two-ways to test this microservice. Below URL is for the IU cloud. If you want to hit the TACC cluster change the address to `http://129.114.104.113:30002/` 

* Using Postman: you can run the following POST/GET Requests

    ```
    Type:         POST
    Content-Type: JSON(application/json)
    URL:          http://149.165.170.107:30002/manage_subscription/addUser
    BODY:         {"firstname": "keerthi", "lastname": "naredla", 
               "email" : "knaredla@iu.edu","phone": 8123189999,"subscriptionValid":"True"}
    ```

    ```
    Type:         GET
    URL:          http://149.165.170.107:30002/manage_subscription/findOneUser/knaredla@iu.edu
    ```

    ```
    Type:         GET
    URL:          http://149.165.170.107:30002/manage_subscription/findAllUsers
    ```

    ```
    Type:         DELETE
    URL:          http://149.165.170.107:30002/manage_subscription/deleteUser/knaredla@iu.edu
    ```  

* Using test.py: Follow the above procedure in a new terminal and run test.py file for testing flask-microservice.
    
    `python test.py`
