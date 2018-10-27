## Jenkins URL:  
http://149.165.170.200:8080  

Credentials:
admin admin

## Jersey Service:  

http://149.165.170.232:8080/Netbux_Microservice/netbux/books/getBooks  

http://149.165.170.232:8080/Netbux_Microservice/netbux/books/getBookById/5bce2a0ceb701011b6151a7b  

http://149.165.170.232:8080/Netbux_Microservice/netbux/authors/getAuthors  

http://149.165.170.232:8080/Netbux_Microservice/netbux/authors/getAuthorById/5bce308c26cda927f84754ea  

## NodeJS Service:  

http://149.165.170.82:4001/graphql  

## Note: Kindly update the values in the below mentioned query with your values. Below values are just for illustration.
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

Python service is currently not up because Kafka needs minimum 4gb ram and our instances have 2gb.
