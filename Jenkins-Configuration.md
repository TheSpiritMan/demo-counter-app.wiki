# Jenkins Configuration
- Jenkins is used for CI/CD.

## Jenkins Requirements
- We will run jenkins in a docker container so docker must be installed and ready in your machine.
- We also require docker inside jenkins to build docker images. But the official jenkins docker image do not include docker inside it so we will be using our own custom jenkins image.
- The custom jenkins image can be found in DockerHub. [Visit this link to download the image](https://hub.docker.com/r/thespiritman/jenkins-with-docker).
- Read the description in the DockerHub to know more about the images.

## Jenkins Container
- Since docker is also require in jenkins container, we need to mount the docker socket from our machine to the jenkins container.
- The command to run the jenkins container:
    ```
    docker run -d --name jenkins -p 8080:8080 -p 50000:50000 -v /var/run/docker.sock:/var/run/docker.sock -v jenkins_home:/var/jenkins_home thespiritman/jenkins-with-docker:latest
    ```
- Output:
    <img src=Images/Jenkins/1.png>
- The flag `--name` will create conatiner named `jenkins`.
- The flag `-d` will run the container in a detached mode (simply background).
- The flag `-p` will forward the container port to the host port. The format is <host_port>:<container_port>. This means port 8080 and 50000 are forwarded to host machine.
- The flag `-v` is used to the mount the volume. Here, `/var/run/docker.sock` is mounted so docker can be accessed from teh container. Also a new volume named `jenkins_home` is mounted to the path `/var/jenkins_home`.  This volume included necessary backups.
- `thespiritman/jenkins-with-docker:latest` is a docker image name which can be found in [DockerHub](https://hub.docker.com/r/thespiritman/thespiritman/jenkins-with-docker`).

## Jenkins Webpage
- Visit [http://localhost:8080](http://localhost:8080) to access jenkins.
    <img src=Images/Jenkins/1.png>
- It asks for a admin password. Also it shows the path where you can we find the password i.e `/var/jenkins_home/secrets/initialAdminPassword`.
    <img src=Images/Jenkins/2.png>
- Command to get passwd: 
    ```
    docker exec -it jenkins cat /var/jenkins_home/secrets/initialAdminPassword
    ```
    <img src=Images/Jenkins/3.png>
- Copy the password and paste in the jenkins webpage.
- It then shows the plugin menu. Select to install the suggested plugin.
    <img src=Images/Jenkins/4.png>
- It will take time to install the plugin based on your internet speed. 
