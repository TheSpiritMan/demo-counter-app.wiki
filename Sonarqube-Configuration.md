# Sonarqube Configuration
- <b>Sonarqube</b> is an opensource tool used for Code Quality and Code Security.

## Sonarqube Requirements
- We will run sonarqube as a docker container. So docker must be installed in your system.

## Sonarqube Container
- Sonarqube requires a database connection. By default it uses a H2 database engine.
- In production level, we must use our own database but for now we will use the H2 database engine which is preconfigure in docker image.
- Even we use the H2 database, we can still create a docker volume and save the resource for future use. For that, we will create 3 volumes.
- By default, sonarqube runs in port 9000.
- The command to run the sonarqube container:
    ```
    docker run -d --name sonarqube -v sonarqube_data:/opt/sonarqube/data -v sonarqube_extensions:/opt/sonarqube/extensions -v sonarqube_logs:/opt/sonarqube/logs -p 9000:9000 sonarqube:lts
    ```
- Remember, if the docker volume with the same name is already present in the system, it will simply used that volume. But if the docker volume is not present then it will create the new volume and mount it to the containers.
- It takes 1-2 minutes for sonarqube to load up.
- Once started sonarqube, visit [localhost:9000](http://localhost:9000).
- We must enter the username and password to access the sonarqube dashboard.
- Enter the <b>admin</b> as username as well as password.

    <img src=Images/Sonarqube/1.png>

- Then we will be asked to reset the password. In my case, password will be `admin123`.
    
    <img src=Images/Sonarqube/2.png>

- We can see the dashboard of the Sonarqube.
    <img src=Images/Sonarqube/3.png>

### For now soanrqube's work is done. Now go to [Jenkins Configuration](https://github.com/TheSpiritMan/demo-counter-app/wiki/Jenkins-Configuration#manage-soanrqube).