**1. Download Sonar cube**

_docker pull sonarcube_

**2. Run the Sonar cube**

_docker run -d --name sonarcontainer -p 9000:9000 -p 9092:9092 sonarqube_

**3. Login with the following credentials**

    User Name : admin

    Password  : admin

**4. Generate a secret token for Jenkins pipeline**

_Go to User > My Account > Security.__

_Name : jenkins_

_Click on Generate Token button_

**5. Logon to Jenkins and install Sonar cube Scanner**
 
_Go to Manage Jenkins -> click on Available tab -> Filter SonarQube-> Select and install without restart_

**6. Create credential for sonarcube setup**

_Go back to Jenkins home page -> Credentials -> Click global-> Add credentials -> Select the Kind "Secret text" -> copy and paste the token generated in sonar server (step 4)._

**7. Configure Sonar Qube Scanner in Jenkins**
_Go back to Jenkins home page -> Manage Jenkins -> Configure System -> Find Sonarqube servers -> SonarQue installations ->_

		Name : Sonar

		ServerURL: http://http://172.18.32.1:9000

		Server authentication token : Select the credential above


**8. Connect the sonar cube server in eclipse** 
_right click your maven project->  Maven Build -> sonar:sonar -Dsonar.host.url=http://172.18.32.1:9000 -Dsonar.login=<Token-Id>_