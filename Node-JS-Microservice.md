# Steps for testing the Micro Service

### How to Install & Start the service

1. Clone the branch [Node JS Micro Service](https://github.com/airavata-courses/distributors/tree/5-Microservice-in-Node-JS) onto your local.

2. Open up the windows terminal and navigate to the branch folder location and run below command to install the required dependencies of the code.  
    `npm install`

3. Once the dependencies are installed you can start the service using  
    `npm start` or `node server.js`

### Querying the Micro Service (2 ways to perform this)  

* We query the Micro Service using a special type of application provided by GraphQL developers which is called as:  

  * __GraphiQL:__  
  1.1 Fire up your browser and type in the URL as `localhost:4000/graphql`  
  1.2 This will open up a web page named as GraphiQL. (This is the github project link for [GraphiQL](https://github.com/graphql/graphiql), you can also use the live demo provided to get hands on with it)  
  1.3 You can use any of the aforementioned queries **individually** to perform the testing of the application.  
  1.4 Below mentioned are the queries to be used for testing using GraphiQL:  

```
  mutation{
	addUserProfile (firstName: "Abc", lastName: "Xyz", email: "abc@example.com", 
    phone: "+19999999999", subscriptionValid: true, subscriptionEnds: "September 13, 2018") {
    _id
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
	updateUserProfile (_id:"5b9f2b8bea3ba19f64317a1b", firstName: "Keerthi", email: "knaredla@iu.edu") {
    _id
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
    _id
    firstName
    phone
    email
  }
}
```

```
{
  getUserProfile (subscriptionValid:true){
    _id
    email
  }
}  
```  