To set up Docker as Java development environment in IntelliJ, follow these steps below to set up:
### Install Docker plugin in IntelliJ
* Open the Settings / Preferences dialog (e.g. Ctrl+Alt+S) and go to Plugins tab , select `Install JetBrains plugin ... ` button
* Search `Docker integration` plugin and install
* IntelliJ will restart to update plugin

![Docker plugin](https://github.com/pham-brian/images/blob/master/Install%20docker%20plugin.png)

### Set up with local docker
In case you have Docker in your local, follow these step to set up in IntelliJ IDEA
* Open the Settings / Preferences dialog (e.g. Ctrl+Alt+S) and go to `Build, Execution, Deployment` tab
* Create new Docker connection with TCP socket point to your docker local "tcp://localhost:2375"

![Docker connection](https://github.com/pham-brian/images/blob/master/set%20up%20docker%20connection.png)

### Set up with remote docker 
In case you have Docker in remote machine, follow these step to set up in IntelliJ IDEA
* Open the Settings / Preferences dialog (e.g. Ctrl+Alt+S) and go to `Build, Execution, Deployment` tab
* Create new Docker connection with TCP socket point to your docker local "tcp://localhost:2375"

### Run/Deploy Spring boot application in docker
* Create new Dockerfile:

***

`FROM java:8-jre`

`MAINTAINER java_docker`

`ADD ./target/your_app.jar /app/`

`EXPOSE 8080`

`ENTRYPOINT ["java","-agentlib:jdwp=transport=dt_socket,address=8000,suspend=n,server=y", "-Xmx200m", "-jar", "/app/your_app.jar"]`

***

Config "-agentlib:jdwp=transport=dt_socket,address=8000,suspend=n,server=y" using for debugging mode, enable port 8000 as remote port.

* Create docker-compose.yml:

***

`version: '3.1'`

`services:`

  `java:`

    build: .

    ports:

      - "8081:8081"

      - "8000:8000"

***

* Right click on Docker select Deploy, have 3 ways to deploy with docker : Dockerfile, Docker Image, Docker-compose. In this guide I will use docker-compose to deploy spring boot application into docker.
![deploy with docker](https://github.com/pham-brian/images/blob/master/run%20docker%20compose.png)
* In `Create Deployment Configuration` dialog, select your docker server & docker-compose file and `Run`
![](https://github.com/pham-brian/images/blob/master/run%20docker%20compose2.png)
* Spring Boot Application will be started on port 8081, verify in http://localhost:8081

### Debug app with Remote mode
With configuration in dockerfile, docker remote is enabled in port 8000. Now we just have to run remote debug in IntelliJ with port 8000
* Open Run/Debug Configurations and add new `Remote` configurations
* Change host and port for remote ex: host: localhost - port: 8000
* Run debug
![debug with docker](https://github.com/pham-brian/images/blob/master/run%20debug.png)
