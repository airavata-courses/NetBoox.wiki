### Testing services:

Use the below links to test web services. You don't need to set up anything on your local machine, just follow the instructions below.

* Java Jersey:

   Open postman and send a get request to the following link:

   http://6191348b.ngrok.io/Netbux_Microservice/netbux/getbooks/

   You can directly open this in your browser as well.

* Node.js:

  Open the following link in your web browser.

  http://59b92a2a.ngrok.io/graphql
  
  Test the service by using queries written [here](https://github.com/airavata-courses/distributors/wiki/Node-JS-Microservice)

* Python Flask:  

  You can test the below mentioned three endpoints using either a browser or Postman  

   https://060acca7.ngrok.io/manage_subscription/addUser  
  (as this is a POST request, you will have to submit a body of data as well; the detailed description  of the endpoint is present [here](https://github.com/airavata-courses/distributors/wiki/Python-Flask-Microservice))  

   https://060acca7.ngrok.io/manage_subscription/findAllUsers  

   https://060acca7.ngrok.io/manage_subscription/findOneUser/knaredla@iu.edu  

   https://060acca7.ngrok.io/manage_subscription/deleteUser/knaredla@iu.edu  

* Jenkins:
   
    We have configured Jenkins to automatically pull changes from Github upon a push. It clones the latest changes from the repository, installs all dependencies, builds the application and then deploys it. 

### Screenshots of the build:
Note that builds are started by GitHub push.

* Jersey Build:

   ![Jersey build](https://github.com/airavata-courses/distributors/blob/master/jersey%20build%201.png)


   ![Jersey build](https://github.com/airavata-courses/distributors/blob/master/jersey%20build%202.png)


* Node.js Build:

    ![nodejs build](https://github.com/airavata-courses/distributors/blob/master/Nodejs%20build.png)

* Python Flask Build:
   
    ![Flask build](https://github.com/airavata-courses/distributors/blob/master/flask%20build%201.png)


    ![Flask build 2](https://github.com/airavata-courses/distributors/blob/master/flask%20build%202.png)