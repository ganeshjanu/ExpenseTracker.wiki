================================== docker build locally =====================

docker ps -a  	! to check status of all container

docker build -t shailesh/employee-docker:0.2 .  !build docker image

docker images    !list docker images

docker run shailesh/employee-docker:0.1  !to start container

docker run -p 8090:8080 shailesh/employee-docker:0.2   ! HostPort1: Container Port2

docker inspect f0807c29173b  !to get ip address of container

docker stop f0807c29173b   !<change container id>

docker exec --privileged 22c7a864db06  ls -l log   !list files in directory <change container id>

docker exec --privileged befc5f39b363   tail log/Employee.log  !see contents of file from container <change container id>

docker cp befc5f39b363:log/Employee.log local.Employee.log1  !copy files to local host


==============================docker image install from Docker hub to ec2 =====


sudo yum update -y

sudo yum install docker -y

sudo service docker start

sudo docker pull ganeshjanu/employee-docker:0.1

sudo docker run -p 8090:8080 ganeshjanu/employee-docker:0.1

====Docker mysql===

1. docker pull mysql:latest

2. docker run -p 9010:3306 --env="MYSQL_ROOT_PASSWORD=mypassword" mysql

3. docker exec -it <container_name> mysql -uroot -p

4. Enter password and create database purorderdb

5. application.properties

spring.datasource.url = jdbc:mysql://localhost:9010/purorderdb?

spring.datasource.username = root

spring.datasource.password = mypassword


docker run --env="MYSQL_ROOT_PASSWORD=mypassword" mysql

docker exec -it e274bee137a1 mysql -uroot -p


docker build -t shailesh/employee-docker:0.1 .


docker build -t shailesh/purchaseorder-docker-0.1 .

2. docker run -p 9010:8080  shailesh/purchaseorder-docker-0.1


docker run  --network purorder-netwk --name=mydbcontainer2 --env="MYSQL_ROOT_PASSWORD=mypassword" mysql


=== Run mysql and spring application as docker container locally=============================

1) docker network create purorder-netwk

2) docker container run  --network purorder-netwk --name=mydbcontainer2 --env="MYSQL_ROOT_PASSWORD=mypassword" mysql

3) docker exec -it mydbcontainer2 mysql -uroot -p 

4) docker build -t shailesh/purchaseorder-docker-0.3 .

5) docker container run --network purorder-netwk  -p 9010:8080  shailesh/purchaseorder-docker-0.3  --name=purorderCon

=================

====Run spring service to connect it to public end point===


1) docker build -t shailesh/purchaseorder-docker-0.2 .

2) docker build -t shailesh/random-quotes-docker-0.2 .

docker container run  --network purorder-netwk --name=mydbcontainer2 --env="MYSQL_ROOT_PASSWORD=mypassword"  -e MYSQL_DATABASE=purordb mysql

3) docker container run --network purorder-netwk --name=quoteCont -p 8080:8080 shailesh/random-quotes-docker-0.2 

4) docker container run --network purorder-netwk --name=purorderCon -p 9010:8080  shailesh/purchaseorder-docker-0.2
  

5) Override application properties

docker container run --network purorder-netwk --name=purorderCon -p 9010:8080 --env="DOCK_ENV_DB_NAME=shaileshdb" -e SPRING_DATASOURCE_URL=jdbc:mysql://mydbcontainer2:3306/envdb?createDatabaseIfNotExist=true   shailesh/purchaseorder-docker-0.2 


docker container run --name mysqldb --network  purorder-netwk -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=purordb -d mysql







