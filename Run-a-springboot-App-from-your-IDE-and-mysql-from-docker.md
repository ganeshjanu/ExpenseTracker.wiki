Install Docker Desktop on your computer and make your springboot application ready.

Docker commands:-

1. docker pull mysql:latest
2. docker run -p 9010:3306 --env="MYSQL_ROOT_PASSWORD=mypassword" mysql
3. docker exec -it <container_name> mysql -uroot -p
4. Enter password and create database purorderdb
5. In your spring boot application.properties
spring.datasource.url = jdbc:mysql://localhost:9010/purorderdb?
spring.datasource.username = root
spring.datasource.password = mypassword


if you have this below command at step 2, you can skip steps 3 and 4
docker run -e MYSQL_ROOT_PASSWORD=mypassword -e MYSQL_DATABASE=purordb -d mysql 

Test - go to postman, and send request at the port 9010, you should be able to see the results.
e.g GET/http://localhost:9010 