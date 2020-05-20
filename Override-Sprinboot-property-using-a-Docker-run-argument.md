Steps:-

1. Docker desktop installed on your PC.
2. pull mysql image from docker hub 
    docker pull mysql:latest
3. Create a docker network 
         docker network create purorder-netwk   
4. Start the mysql container from the pulled image
         docker container run --network puror-mysql --name=mysqlcontainer --env="MYSQL_ROOT_PASSWORD=mypassword" -e MYSQL_DATABASE=purordb mysql:latest    
    (Here you are creating a mysql container, with container name as mysqlcontainer, mysql root password as mypassword and to create a database as purordb, and image name is mysql:latest)

    (Try to maintain the order of the arguments in the same order for it to work)

5. Start your spring boot jpa mysql application. with the below properties - 
    #spring.datasource.url = jdbc:mysql://mysqldb:3306/purordb?
    spring.datasource.url = jdbc:mysql://localhost:3306/purordb?
    spring.datasource.username = root
    spring.datasource.password = mypassword

    spring.jpa.properties.hibernate.dialect =                         org.hibernate.dialect.MySQL5InnoDBDialect
    spring.jpa.database-platform=org.hibernate.dialect.H2Dialect

    spring.jpa.hibernate.ddl-auto = update
    spring.jpa.show-sql=true
    spring.jpa.properties.hibernate.format_sql=true   

   source code for the springboot app here --> https://github.com/satbbus/Java-Learnings/tree/master/ordering-app

5. We are going to overwrite the above highlighted property by passing an additional parameter in the docker run command as below -  

[docker build -t purch-order:2011 .    -created image with this command]

docker container run --network puror-mysql  -p 2011:8080  --name purch -e SPRING_DATASOURCE_URL=jdbc:mysql://mysqlcontainer/purordb?createDatabaseIfNotExist=true purch-order:2011

FYI - Docker File contents - 
FROM openjdk:8-jdk-alpine
ADD target/purchaseOrder-0.0.1-SNAPSHOT.jar purchase-order-api.jar 
ENTRYPOINT ["java","-jar","purchase-order-api.jar"]
EXPOSE 8080

6. Send request in postman app -
POST - http://localhost:2011/createOrder
headers - Content-Type = application/json
body 

{
    "customerName": "Sateesh",
    "itemName": "TV",
    "amount": 400
}

7. Verify if it took the commandline DB URL:-
-------------------------------------------
login to mysql container instance - 

docker exec -ti 99 mysql -u root -p
Enter password:

mysql>mysql> select * from purordb.orders;
+----------+--------+-----------+-------------+
| order_id | amount | item_name | purchase_id |
+----------+--------+-----------+-------------+
|        2 |    400 | TV        |           1 |
|        4 |    400 | TV        |           3 |
+----------+--------+-----------+-------------+
2 rows in set (0.00 sec)

mysql>
mysql> select * from purordb.purchases;
+-------------+--------+
| purchase_id | amount |
+-------------+--------+
|           1 |    400 |
|           3 |    400 |
+-------------+--------+
2 rows in set (0.00 sec)

mysql>
