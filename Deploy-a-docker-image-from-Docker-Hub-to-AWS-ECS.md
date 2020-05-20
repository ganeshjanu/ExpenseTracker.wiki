--------------5-5-2020---------------------
1. Create springboot App with server port 80  
2. create docker image with EXPOSE value 80
    create docker file in the Project directory with below content -> change accordingly accordingly with your project .
            FROM openjdk:8-jdk-alpine
            ADD target/purchaseOrder-0.0.1-SNAPSHOT.jar purchase-order-api.jar 
            ENTRYPOINT ["java","-jar","purchase-order-api.jar"] 
            EXPOSE 80

        <In order to do below commands, you need to have docker desktop installed>
       
        create docker image  from the dir where the DockerFile exists -> 
        docker build -t myapp/pur-order:1.0 .   (remember there is a dot at the end)
        get list of docker images -> 
        docker images  (check for your newly created image)
        push the image to the docker hub -> 
        docker push ecs-app/purch-order-app:1.0  (This will make ur image available on the docker hub)

3. Create a cluster on ECS with minimal configuration
        login to aws -> choose fargate networking -> enter cluster name -> create
4. Create task definition 
        provide  cpu, memory, task definition name, and provide container details , and image as - eg.- ganeshjanu/pur-order:1.2 and port 80
5. Create a service - provide service name, task definition, vpc, subnet, security group
6. Start Service

Sequence ===>  Cluster (1)-> You define Task Definition -> Tasks definition will have container(s) info, cpu, memory --> container Info will have the image details,container port etc -> Create a service for a specific task -> Run multiple tasks from a same Task Definition using a service.

Cluster 
 ===> Task Definition
   ===> Container
 ===> Service ==> Tasks
 

------- limitation --- appl port, docker port , host ports are 80  ------------

Open Items -->
1. How to add multiple containers in one Task definition
2. Test HTTPS with a client
3. Try with different app port and container port