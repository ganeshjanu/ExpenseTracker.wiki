Install Docker Desktop on your computer and your springboot application ready.

1) docker network create purorder-netwk

2) docker container run --name mysqldb --network purorder-netwk -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=purordb -d mysql  (This starts the mysql and creates the db 'purordb'

3) change your springboot application.properties , the db url as below -
    spring.datasource.url = jdbc:mysql://mysqldb:3306/purordb?   (notice the host name here, the name of the mysql container)
    spring.datasource.username = root
    spring.datasource.password = password 

4) Clean build your spring boot app wth the above properties, then create docker image in the next step.

5) docker build -t myapp/pur-order:1.0 .

6) docker container run --network purorder-netwk  -p 9010:8080  myapp/pur-order:1.0  --name=mypurorapp

7) Test - go to postman, and send request at the port 9010, you should be able to see the results.
e.g POST/http://localhost:9010/createOrder 

8) Test the records entered to the database by logging to mysql container instance 
    docker exec -ti mysqldb mysql -uroot -p
  password:
    
mysql> select * from purordb.orders;
+----------+--------+-----------+-------------+
| order_id | amount | item_name | purchase_id |
+----------+--------+-----------+-------------+
|       12 |    200 | laptop    |          11 |
+----------+--------+-----------+-------------+
1 row in set (0.00 sec)

mysql> select * from purordb.payments;
ERROR 1146 (42S02): Table 'purordb.payments' doesn't exist
mysql> select * from purordb.purchases;
+-------------+--------+
| purchase_id | amount |
+-------------+--------+
|          11 |    200 |
+-------------+--------+
1 row in set (0.00 sec)

mysql> exit