## Jenkins URL:  
http://149.165.170.200:8080  

Credentials:
admin admin

## Jersey Service:  

http://149.165.170.232:8080/Netbux_Microservice/netbux/books/getBooks  

http://149.165.170.232:8080/Netbux_Microservice/netbux/books/getBookById/5bce2a0ceb701011b6151a7b  

http://149.165.170.232:8080/Netbux_Microservice/netbux/books/getAuthors  

http://149.165.170.232:8080/Netbux_Microservice/netbux/authors/getAuthorById/5bce308c26cda927f84754ea  

## NodeJS Service:  

http://149.165.170.82:4001/graphql  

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

Python service is currently not up because Kafka needs minimum 4gb ram and our instances have 2gb.
