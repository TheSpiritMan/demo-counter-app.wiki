# <b>Nexus3 Configuration</b>
- <b>Nexus3</b> is a private Repository Manager.
- Different artifact including docker images can be hosted in the <b>Nexus</b> Repository.

## <b>Nexus3 Requirement</b>
- <b>Nexus</b> will running in docker container, so docker must be installed in your system.
- By default, <b>nexus</b> runs in port 8081, so port 8081 must be free to use for use in your system. IF not, we can forward the port different free port.

## <b>Nexus3 Container</b>
- The command to run the nexus3 container:
    ```
    docker run -d -p 8081:8081 -p 8082:8082 -v nexus-data:/nexus-data --name nexus --memory="3g" --cpus="1" sonatype/nexus3
    ```
- Output:

    <img src=Images/Nexus/1.png>

- We created a new docker volume named as <b>nexus-data</b> to save all the data for future use.
- We have forwarded <b>Port 8081</b> and <b>Port 8082</b> into host machine. <b>Port 8081</b> is for Nexus Webpage and <b>Port 8082</b> is for Docker Private Registry which we will use later on the project.
## <b>Nexus Webpage</b>
- Visit [http://<your_ip>:8081]() to access the nexus. Do not use localhost, problem may arise.
- Since my private ip address is 192.168.18.8. So I can visit http://192.168.18.8:8081.
- The default webpage is somehow same as below:
    <img src=Images/Nexus/2.png>

- Click in the <b>Sign In</b> button. We can see that it promts a form for credential. We can that, username is <b>admin</b> and the password can be found in <b>/nexus-data/admin.password</b>.

    <img src=Images/Nexus/3.png>

- Command to get password:
    ```
    docker exec -it nexus cat /nexus-data/admin.password
    ```
- Output:

    <img src=Images/Nexus/4.png>

- Remember, the `$` sign from the output is from my shell. So the password is only `5306178f-e5cc-48d3-9117-bb463e27de14`.
- Login into the nexus webpage using the credential.
- Once logged in, you will be asked to setup wizard for the <b>Nexus Repository</b>. It includes the <b>new password</b> and <b>control access</b> form. For my case, I have set new pasword as a <b>admin</b> and disable anonymous access.
    
    <img src=Images/Nexus/5.png>
    <img src=Images/Nexus/6.png>
    <img src=Images/Nexus/7.png>
    <img src=Images/Nexus/8.png>

- Once everything is configured, we can see Welcome page:
    <img src=Images/Nexus/9.png>

## <b>Artifact Repository</b>
- Let's create a artifact repository.
- Click on the <b>Setting</b> button. We can see multiple option:

    <img src=Images/Nexus/10.png>

- Select <b>Repositories</b> from them. We can see that there are already some repository created. If we want, we can use <b>maven-releases</b> and <b>maven-snapshots</b> repository from them but we will practice creating our own repository. It will be best if we delete default repository in Enterprise Level and create custom Repository.
    <img src=Images/Nexus/11.png>

- We will create 2 repositories to store artifacts. One for <b>Release</b> version and another for <b>Snapshot</b> version.

### <b>Release Repository</b>
- To create new <b>Release</b> repository, click on <b>Create Repository</b> button. We can lots of option. From there, select <b>maven2 hosted</b>. Fill the form as follows and select <b>Release</b> from <b>Drop-Down-Menu</b> of <b>Version Policy</b>. Click on <b>Create Repository</b> button to create a repository.

    <img src=Images/Nexus/12.png>

- We can see, our newly created repository in Repositories list.
    <img src=Images/Nexus/13.png>

- Click on that repository and we gets all the details about the Repository including the <b>URL</b> to upload the artifacts from third-party app like <b>Jenkins</b>.
    <img src=Images/Nexus/14.png>

### <b>Snapshot Repository</b>
- To create new <b>Snapshot</b> repository, click on <b>Create Repository</b> button. We can lots of option. From there, select <b>maven2 hosted</b>. Fill the form as follows and select <b>Snapshot</b> from <b>Drop-Down-Menu</b> of <b>Version Policy</b>. Click on <b>Create Repository</b> button to create a repository.
    <img src=Images/Nexus/15.png>

- We can see, our newly created repository in Repositories list.
    <img src=Images/Nexus/16.png>
    
- Click on that repository and we gets all the details about the Repository including the <b>URL</b> to upload the artifacts from third-party app like <b>Jenkins</b>.
    <img src=Images/Nexus/17.png>

### Now <b>Nexus Repository</b> is ready to accept artifact from Third-Party Tools like <b>Jenkins</b> using admin credentials. So goto [Jenkins Configuration Page in Manage Nexus](https://github.com/TheSpiritMan/demo-counter-app/wiki/Jenkins-Configuration#manage-nexus) section and continue with the project.

## <b>Docker Private Registry</b>
- Click on the <b>Setting</b> button. We can see multiple option:

    <img src=Images/Nexus/10.png>

- Select <b>Repositories</b> from them. We can see that there are already some repository created. 
    <img src=Images/Nexus/18.png>

- To create new <b>Docker</b> repository, click on <b>Create Repository</b> button. We can lots of option. From there, select <b>docker hosted</b>.
    <img src=Images/Nexus/19.png>

- Fill the form as follows and tick mark on <b>Enable Docker V1 API</b>. Click on <b>Create Repository</b> button to create a repository.
    <img src=Images/Nexus/20.png>

- We can see our <b>docker-private-repo</b> in list of Repositories:

    <img src=Images/Nexus/21.png>

- Click on that to get more info:

    <img src=Images/Nexus/22.png>

### Now <b>Nexus Repository</b> is ready to accept docker images using admin credentials. So goto [Jenkins Configuration Page in Docker Image Build](https://github.com/TheSpiritMan/demo-counter-app/wiki/Jenkins-Configuration#docker-image-build) section and continue with the project.
