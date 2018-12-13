# Steps for testing the Micro Service

### How to Install & Start the service

1. Clone the branch [Node JS Micro Service](https://github.com/airavata-courses/distributors/tree/5-Microservice-in-Node-JS) onto your local.

2. Open up the windows terminal and navigate to the branch folder location and run below command to install the required dependencies of the code.  
    `npm install`

3. Once the dependencies are installed you can start the service using  
    `npm start` or `node server.js`

### Querying the Micro Service

* We query the Micro Service using a special type of application provided by GraphQL developers which is called as:  

  * __GraphiQL:__  
    * Fire up your browser and type in the URL as `http://149.165.170.107:30001/graphql` for IU and `http://129.114.104.108:30001/graphql` for TACC.    
    * This will open up a web page named as GraphiQL. (This is the github project link for [GraphiQL](https://github.com/graphql/graphiql), you can also use the live demo provided to get hands on with it)  
    * You can use any of the below mentioned queries **individually** to perform the testing of the application.  
    * Below mentioned are the queries to be used for testing using GraphiQL:  

## Note:  
    Please execute the below queries separately.

```
  mutation{
	addUserProfile (firstName: "Abc", lastName: "Xyz", email: "abc@example.com", password: "abc$#@123"
    phone: "+19999999999", subscriptionValid: true, subscriptionEnds: "September 13, 2018") {
    id
    firstName
    lastName
    phone
    email
    subscriptionValid
    subscriptionEnds
    readList
    errorMsg
  }
}
```

```
mutation{
	updateUserProfile (id:"5b9f2b8bea3ba19f64317a1b", firstName: "Pqr", email: "pqr@example.com") {
    id
    firstName
    lastName
    phone
    email
    subscriptionValid
    subscriptionEnds
    readList
    errorMsg
  }
}
```

```
{
  getAllUserProfiles{
    id
    firstName
    phone
    email
  }
}
```

```
{
  getUserProfile (subscriptionValid:true){
    id
    email
  }
}  
```  