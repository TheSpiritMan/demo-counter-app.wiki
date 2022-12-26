# <b>Jenkins Configuration</b>
- Jenkins is an opensource tools based on java application used for CI/CD.

## <b>Jenkins Requirements</b>
- We will run jenkins in a docker container so docker must be installed and ready in your machine.
- We also require docker inside jenkins to build docker images. But the official jenkins docker image do not include docker inside it so we will be using our own custom jenkins image.
- The custom jenkins image can be found in DockerHub. [Visit this link to download the image](https://hub.docker.com/r/thespiritman/jenkins-with-docker).
- Read the description in the DockerHub to know more about the images.

## <b>Jenkins Container</b>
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

## <b>Jenkins Webpage</b>
- Visit [http://<your_ip>:8080]() to access jenkins. Do not use localhost, problem will occur while configuring with <b>Sonarqube</b>.
- Since my private ip address is 192.168.18.8. So I can visit http://192.168.18.8:8080.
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
- Once it finishes installing all the plugin, it asks to create admin user.You can also skip and uses admin user with the initial password.
- I will create a new admin user with username <b>admin</b> and password <b>admin</b>.
    
    <img src=Images/Jenkins/5.png>
- Save the crendential and move forward.
- Live default for Instance Configuration and Click in `Save and Finish`.
- Start using jenkins.
- Default jenkins homepage will looks like below:
    <img src=Images/Jenkins/6.png>

## <b>Manage Jenkins</b>
- Since we are building the maven project. So we must install maven for that.
- GoTo <b>Manage Jenkins</b>, then <b>Global Tool Configuration</b>. Scroll down to <b>Maven Installations</b>, then add the maven installation, set the maven name as `MAVEN_HOME` as this name is referred in Jenkinsfile and save the changes.
    
    <img src=Images/Jenkins/7.png>
- So this maven tool will be installed only once when our jenkins pipeline will be triggerred for the first time.

### <b>Test Case 1</b>
- Jenkins is now ready to serve the first 3 stages of the Jenkinsfile.
- You can use below code to test the working till now.
    ```
    pipeline {
        agent any
        tools {
            maven 'MAVEN_HOME'
        }
        stages {
            //stage 0
            stage('Git pull'){
                steps{
                    git branch: 'main', url: 'https://github.com/TheSpiritMan/demo-counter-app'
                }
            }
            //stage 1
            stage('Unit Testing') {
                steps{
                    sh 'mvn test'
                }
            }
            //stage 2
            stage('Integration Testing'){
                steps{
                    sh 'mvn verify -DskipUnitTests'
                }
            }
            //stage 3
            stage('Maven Building'){
                steps{
                    sh 'mvn clean install'
                }
            }
        } 
    }       
    ```

### For now jenkin's work is done. Now go to [Sonarqube configuration Page](https://github.com/TheSpiritMan/demo-counter-app/wiki/Sonarqube-Configuration). Remember we still have so many to configure in jenkins.

## <b>Manage Sonarqube</b>
- To work with sonarqube, we have to install some Sonarqube plugins.
- GoTo <b>Manage Jenkins</b>, then <b>Manage Plugin</b> and select the <b>Available Plugins</b>. Now search for `sonar quality`.
    <img src=Images/Jenkins/8.png>

- Now click on  <b>Install without Restart</b>. It will take some times to install the selected plugin. 
    
    <img src=Images/Jenkins/9.png>

- Once all the required plugins are installed, we can move forward.
- GoTo <b>Manage Jenkins</b>, then <b>Manage Credentials</b>. Select <b>System</b>, and click on <b>Add Credentials</b>.
- From <b>Drop-Down</b> Menu, select <b>Secret text</b> Kind. Paste the token generated in Sonarqube to <b>Secret</b> and enter `sonarqube-key` in <b>ID</b> and <b>Description</b>. Then click on <b>Create</b>.
    <img src=Images/Jenkins/10.png>

- We can see that our credential is listed in the <b>Global credentials</b> table.
- GoTo <b>Manage Jenkins</b>, then <b>Configure System</b>. Scroll down to <b>SonarQube Servers</b>. We can see something like below:
    <img src=Images/Jenkins/11.png>

- Now, check the tick mark for the <b>Environment Variables</b>. Click on <b>Add SonarQube</b>. Fill the details for the sonarqube as below and save the changes.
    <img src=Images/Jenkins/12.png>

- GoTo <b>Manage Jenkins</b>, then <b>Global Tool Configuration</b>. Scroll down to <b>SonarQube Scanner</b>. Click on <b>Add SonarQube Scanner</b>. Name it as <b>sonar</b>. This is used in the Jenkinsfile.

    <img src=Images/Jenkins/13.png>

### <b>Test Case 2</b>
- Jenkins is now ready to serve the first 4 stages of the Jenkinsfile.
- You can use below code to test the working till now:
    ```
    pipeline {
        agent any
        tools {
            maven 'MAVEN_HOME'
        }
        stages {
            //stage 0
            stage('Git pull'){
                steps{
                    git branch: 'main', url: 'https://github.com/TheSpiritMan/demo-counter-app'
                }
            }
            //stage 1
            stage('Unit Testing') {
                steps{
                    sh 'mvn test'
                }
            }
            //stage 2
            stage('Integration Testing'){
                steps{
                    sh 'mvn verify -DskipUnitTests'
                }
            }
            //stage 3
            stage('Maven Building'){
                steps{
                    sh 'mvn clean install'
                }
            }
            //stage 4
            stage('SonarQube Analysis'){
                steps{
                    withSonarQubeEnv(credentialsId: 'sonarqube-key', installationName: 'sonarqube-server') {
                        sh 'mvn clean package sonar:sonar'
                    }
                }
		    }
        } 
    }       
    ```

## <b>Receive Report From Sonarqube</b>
- To receive report back from <b>Sonarqube</b>, we must create a webhook in a <b>Sonarqube</b>.
- Go to [Jenkins Webhook Configuration](https://github.com/TheSpiritMan/demo-counter-app/wiki/Sonarqube-Configuration#jenkins-webhook-configuration) in Sonarqube Configuration Page.
- Once webhook is created, then the jenkins job is ready to be serve upto Stage 5.
- The Stage 5 requires sonarqube credential which is already stored in jenkins Credentails.


### <b>Test Case 3</b>
- Jenkins is ready to serve the first 5 stages of the Jenkinsfile.
- You can use below code to test the working till now:
    ```
    pipeline {
        agent any
        tools {
            maven 'MAVEN_HOME'
        }
        stages {
            //stage 0
            stage('Git pull'){
                steps{
                    git branch: 'main', url: 'https://github.com/TheSpiritMan/demo-counter-app'
                }
            }
            //stage 1
            stage('Unit Testing') {
                steps{
                    sh 'mvn test'
                }
            }
            //stage 2
            stage('Integration Testing'){
                steps{
                    sh 'mvn verify -DskipUnitTests'
                }
            }
            //stage 3
            stage('Maven Building'){
                steps{
                    sh 'mvn clean install'
                }
            }
            //stage 4
            stage('SonarQube Analysis'){
                steps{
                    withSonarQubeEnv(credentialsId: 'sonarqube-key', installationName: 'sonarqube-server') {
                        sh 'mvn clean package sonar:sonar'
                    }
                }
		    }
            //stage 5
            stage('Quality Gate Status'){
                steps{
                    waitForQualityGate abortPipeline: false, credentialsId: 'sonarqube-key'
                }
		    }
        } 
    }  
    ```

- If everything goes well, then Sonarqube Quality gate must be displayed as below:

    <img src=Images/Jenkins/14.png>

- Also Sonarqube Webhook triggerred must return success. This can be found in [Sonarqube Configuration](https://github.com/TheSpiritMan/demo-counter-app/wiki/Sonarqube-Configuration#webhook-triggerred).


### For now jenkin's work is done. Now go to [Nexus Configuration Page](https://github.com/TheSpiritMan/demo-counter-app/wiki/Nexus3-Configuration).

## <b>Manage Nexus</b>
- To work with nexus, we have to set credential in Jenkins.
- GoTo <b>Manage Jenkins</b>, then <b>Manage Credentials</b>. Select <b>System</b>, and click on <b>Add Credentials</b>.
- From <b>Drop-Down</b> Menu, select <b>Username with password</b>. Enter <b>username</b> and <b>password</b> of <b>Nexus Repository</b> and enter `nexus-creds` in <b>ID</b> and <b>Description</b> also tick to <b>Treat username as secret</b>. Then click on <b>Create</b>.
   
    <img src=Images/Jenkins/15.png>

### <b> Nexus Artifact Uploader</b>
- To upload artifacts in <b>Nexus</b>, we need to install the plugin.
- GoTo <b>Manage Jenkins</b>,  <b>Manage Plugins</b> and click on <b>Available Plugins</b>. Search for <b>Nexus Artifact Uploader</b> and click on <b>Install without restart</b>.
    <img src=Images/Jenkins/16.png>

- Now, jenkins is ready to upload artifact into your nexus repository.
- Code snippet to upload artifact into <b>Nexus Repository</b> can be seen below:
    ```
    //stage 6
    stage('Upload jar file to Nexus'){
			steps{
				script{
					nexusArtifactUploader artifacts: 
					[
						[
							artifactId: 'springboot', 
							classifier: '', 
							file: 'target/counterApp.jar', 
							type: 'jar'
						]
					], 
					credentialsId: 'nexus-creds', 
					groupId: 'com.example', 
					nexusUrl: '192.168.18.8:8081', 
					nexusVersion: 'nexus3', 
					protocol: 'http', 
					repository: 'demo-counter-app-release', 
					version: '1.0.0'
				}
			}
		}
    ```
- If you add above code as stage 6 then, the artifact can be uploaded successfully in <b>demo-counter-app-release</b>.
- Above script can be created using Jenkins Pipeline Syntax. Break down of above stage 6 code:
    - `nexusArtifactUploader artifacts`: it uploads artifact to the nexus repo
    - `artifactId`: it is taken from <b>pom.xml</b> of the application
    - `classfier`: it is left empty
    - `file`: it is the actual file/artifact to upload
    - `type`: it denotes file type like jar/war
    - `credentialsId`: it is credential for nexus which bis stored in Jenkins
    - `groupId`: it is taken from <b>pom.xml</b> of an application
    - `nexusUrl`: it is URL of the Nexus Repository
    - `nexusVersion`: it indicate the nexus version being used
    - `protocol`: it defines protocol being used like http/https
    - `repository`: name of the repository to store artifacts
    - `version`: version of an application,it is from `pom.xml` 


### <b>Test Case 4</b>
- Jenkins is ready to serve upto stage 6 but in a condition:
- Used below pipeline code to test Nexus Artifact Uploader:
    ```
    pipeline {
        agent any
        tools {
            maven 'MAVEN_HOME'
        }
        stages {
            //stage 0
            stage('Git pull'){
                steps{
                    git branch: 'main', url: 'https://github.com/TheSpiritMan/demo-counter-app'
                }
            }
            // stage 1
            stage('Unit Testing') {
                steps{
                    sh 'mvn test'
                }
            }
            // stage 2
            stage('Integration Testing'){
                steps{
                    sh 'mvn verify -DskipUnitTests'
                }
            }
            // stage 3
            stage('Maven Building'){
                steps{
                    sh 'mvn clean install'
                }
            }
            // stage 4
            stage('SonarQube Analysis'){
                steps{
                    withSonarQubeEnv(credentialsId: 'sonarqube-key', installationName: 'sonarqube-server') {
                        sh 'mvn clean package sonar:sonar'
                    }
                }
            }
            // stage 5
            stage('Quality Gate Status'){
                steps{
                    waitForQualityGate abortPipeline: false, credentialsId: 'sonarqube-key'
                }
            }
		    // stage 6
            stage('Upload jar file to Nexus'){
                steps{
                    script{
                        nexusArtifactUploader artifacts: 
                        [
                            [
                                artifactId: 'springboot', 
                                classifier: '', 
                                file: 'target/counterApp.jar', 
                                type: 'jar'
                            ]
                        ], 
                        credentialsId: 'nexus-creds', 
                        groupId: 'com.example', 
                        nexusUrl: '192.168.18.8:8081', 
                        nexusVersion: 'nexus3', 
                        protocol: 'http', 
                        repository: 'demo-counter-app-release', 
                        version: '1.0.0'
                    }
                }
            }
        } 
    }
    ```

- If everything goes well, we can see that the  <b>Soanrqube Quality Gate</b> result had came back.
    
    <img src=Images/Jenkins/14.png>

- Also our artifact must be uploaded to <b>Nexus Repository</b>. For that:
    - GoTo <b>Nexus</b> Dashboard, select <b>demo-counter-app-release</b> repository. We can <b>artifact</b> as below:

        <img src=Images/Jenkins/17.png>


### Pipeline Utility Steps
- In above stage 6 of a pipeline, we have to manually set version which does not match with the concept of <b>Continuous Integration/Continuous Deployment</b>.
- We use plugin which will take values from a file and used the value in Jenkins Pipeline.
- GoTo <b>Manage Jenkins</b>, then <b>Manage Plugin</b> and select the <b>Available Plugins</b>.Now search for `Pipeline utility steps`.
    <img src=Images/Jenkins/18.png>
- Now click on  <b>Install without Restart</b>. It will take some times to install the selected plugin. 
- Code snippet to upload artifact into <b>Nexus Repository</b> can be seen below:
    ```
    //stage 6
    stage('Upload jar file to Nexus'){
			steps{
				script{
                    def readPom = readMavenPom file: 'pom.xml'
					nexusArtifactUploader artifacts: 
					[
						[
							artifactId: 'springboot', 
							classifier: '', 
							file: 'target/counterApp.jar', 
							type: 'jar'
						]
					], 
					credentialsId: 'nexus-creds', 
					groupId: 'com.example', 
					nexusUrl: '192.168.18.8:8081', 
					nexusVersion: 'nexus3', 
					protocol: 'http', 
					repository: 'demo-counter-app-release', 
					version: "${readPom.version}"
				}
			}
		}
    ```

- Since we have 2 repositories to store artifact. One for <b>Release</b> and another for <b>Snapshot</b>, so let's define a condition to check for a <b>Shapshot</b>.
- Code snippet:
    ```
    def readPom = readMavenPom file: 'pom.xml'
    def nexusRepo = readPom.version.endsWith("SNAPSHOT") ? "demo-counter-app-snapshot" : "demo-counter-app-release"
    ```
- The above code will read version from `pom.xml`, if it ends with `SNAPSHOT`, it will assign `demo-counter-app-snapshot` value to variable nexusRepo or else `demo-counter-app-release` to nexusRepo.
- The actual stage 6 will look like below:
    ```
    // stage 6
		stage('Upload jar file to Nexus'){
			steps{
				script{
					def readPom =  readMavenPom file: 'pom.xml'
					def nexusRepo = readPom.version.endsWith("SNAPSHOT") ? "demo-counter-app-snapshot" : "demo-counter-app-release"
					nexusArtifactUploader artifacts: 
					[
						[
							artifactId: 'springboot', 
							classifier: '', 
							file: 'target/counterApp.jar', 
							type: 'jar' 
						]
					],
					credentialsId: 'nexus-creds', 
					groupId: 'com.example', 
					nexusUrl: '192.168.18.8:8081', 
					nexusVersion: 'nexus3', 
					protocol: 'http', 
					repository: nexusRepo, 
					version: "${readPom.version}"
				}
			}
		}
    ```
 ### <b>Test Case 5</b>
- Jenkins is ready to serve upto stage 6.
- Full code snippet upto stage 6:
    ```
    pipeline {
        agent any
        tools {
            maven 'MAVEN_HOME'
        }
        stages {
            //stage 0
            stage('Git pull'){
                steps{
                    git branch: 'main', url: 'https://github.com/TheSpiritMan/demo-counter-app'
                }
            }
            // stage 1
            stage('Unit Testing') {
                steps{
                    sh 'mvn test'
                }
            }
            // stage 2
            stage('Integration Testing'){
                steps{
                    sh 'mvn verify -DskipUnitTests'
                }
            }
            // stage 3
            stage('Maven Building'){
                steps{
                    sh 'mvn clean install'
                }
            }
            // stage 4
            stage('SonarQube Analysis'){
                steps{
                    withSonarQubeEnv(credentialsId: 'sonarqube-key', installationName: 'sonarqube-server') {
                        sh 'mvn clean package sonar:sonar'
                    }
                }
            }
            // stage 5
            stage('Quality Gate Status'){
                steps{
                    waitForQualityGate abortPipeline: false, credentialsId: 'sonarqube-key'
                }
            }
            // stage 6
            stage('Upload jar file to Nexus'){
                steps{
                    script{
                        def readPom =  readMavenPom file: 'pom.xml'
                        def nexusRepo = readPom.version.endsWith("SNAPSHOT") ? "demo-counter-app-snapshot" : "demo-counter-app-release"
                        nexusArtifactUploader artifacts: 
                        [
                            [
                                artifactId: 'springboot', 
                                classifier: '', 
                                file: 'target/counterApp.jar', 
                                type: 'jar' 
                            ]
                        ],
                        credentialsId: 'nexus-creds', 
                        groupId: 'com.example', 
                        nexusUrl: '192.168.18.8:8081', 
                        nexusVersion: 'nexus3', 
                        protocol: 'http', 
                        repository: nexusRepo, 
                        version: "${readPom.version}"
                    }
                }
		    }
        }
    }
    ```
### <b>Condition 1</b>
- Upgrade version `1.0.0` to `2.0.0`. Push the change to the github. Build the job in <b>Jenkins</b>.
- We have not given any permission to `Pipeline Utility Steps` plugin to read file, so it may ask for permission in the first build of using that plugin. Build will fail saying following errors in `build console`.

    <img src=Images/Jenkins/19.png>

- Click on that hyper link, you will be asked to approve or deny permission.
    <img src=Images/Jenkins/20.png>

- Click on `Approve` button.

    <img src=Images/Jenkins/21.png>
- Now build the jenkins job, now it will get `Success`.
- <b>Output: </b>
    - The build will be success and we can see that our artifact of verion `2.0.0` is uploaded in <b>Nexus Release Repository</b>.
        
        <img src=Images/Jenkins/22.png>

### <b>Condition 2</b>
- Upgrade version `2.0.0` to `2.0.0-SNAPSHOT`. Push the change to the github. Build the job in <b>Jenkins</b>.
- Now build the jenkins job, now it will get `Success`.
- <b>Output: </b>
    - The build will be success and we can see that our artifact of verion `2.0.0-SNAPSHOT` is uploaded in <b>Nexus Snapshot Repository</b>.
        
        <img src=Images/Jenkins/23.png>


### GoTo [Nexus Configuration To Create Docker Private Repository]()

## <b>Docker Image Build</b>
- To build docker image inside jenkins server, docker must be installed in jenkins system. So to accomplish this feature, we have our own custom jenkins image which can be found in [DockerHub in this link](https://hub.docker.com/r/thespiritman/jenkins-with-docker).
- Dockerfile is available in root directory of the github project.
- So docker image will be build using that Dockerfile.
- <b>Stage 7</b> will build the docker image from Dockerfile.
- Code Snippet:
    ```
    // stage 7
		stage('Docker Image Build'){
			steps{
					sh 'docker build -t $JOB_NAME:v1.$BUILD_ID .'
			}
		}
    ```

## <b>Image tagged with prefix of Private Registry Link</b>
- We are hosting our private docker registry in nexus, so we have prefix the image with our <b>Registry URL</b>. i.e <b>192.168.18.8:8082</b> for my case.
- <b>stage 8</b> will tag image with prefix of Registry and also with <b>BUILD_ID</b> and <b>latest</b>.
- Remember, <b>BUILD_ID</b> is variable from Jenkins itself which defines the curreent build number of the jenkins job.
- Code Snippet:
    ```
    // stage 8
		stage('Tag Image with Nexus Repository'){
			steps{
				script{
					sh 'docker image tag $JOB_NAME:v1.$BUILD_ID  192.168.18.8:8082/$JOB_NAME:v1.$BUILD_ID'
					sh 'docker image tag $JOB_NAME:v1.$BUILD_ID  192.168.18.8:8082/$JOB_NAME:latest'
				}
			}
		}
    ```

### <b>Test Case 6</b>
- Jenkins is ready to serve upto <b>stage 8</b>.
- Upgrade vesion from `2.0.0-SNAPSHOT` to `3.0.0` in `pom.xml` of the project and push to the github repo.  
- Below is complete pipeline code upto <b>stage 8</b>:
    ```
    pipeline {
        agent any
        tools {
            maven 'MAVEN_HOME'
        }
        stages {
            //stage 0
            stage('Git pull'){
                steps{
                    git branch: 'main', url: 'https://github.com/TheSpiritMan/demo-counter-app'
                }
            }
            // stage 1
            stage('Unit Testing') {
                steps{
                    sh 'mvn test'
                }
            }
            // stage 2
            stage('Integration Testing'){
                steps{
                    sh 'mvn verify -DskipUnitTests'
                }
            }
            // stage 3
            stage('Maven Building'){
                steps{
                    sh 'mvn clean install'
                }
            }
            // stage 4
            stage('SonarQube Analysis'){
                steps{
                    withSonarQubeEnv(credentialsId: 'sonarqube-key', installationName: 'sonarqube-server') {
                        sh 'mvn clean package sonar:sonar'
                    }
                }
            }
            // stage 5
            stage('Quality Gate Status'){
                steps{
                    waitForQualityGate abortPipeline: false, credentialsId: 'sonarqube-key'
                }
            }
            // stage 6
            stage('Upload jar file to Nexus'){
                steps{
                    script{
                        def readPom =  readMavenPom file: 'pom.xml'
                        def nexusRepo = readPom.version.endsWith("SNAPSHOT") ? "demo-counter-app-snapshot" : "demo-counter-app-release"
                        nexusArtifactUploader artifacts: 
                        [
                            [
                                artifactId: 'springboot', 
                                classifier: '', 
                                file: 'target/counterApp.jar', 
                                type: 'jar' 
                            ]
                        ],
                        credentialsId: 'nexus-creds', 
                        groupId: 'com.example', 
                        nexusUrl: '192.168.18.8:8081', 
                        nexusVersion: 'nexus3', 
                        protocol: 'http', 
                        repository: nexusRepo, 
                        version: "${readPom.version}"
                    }
                }
            }
            // stage 7
            stage('Docker Image Build'){
                steps{
                        sh 'docker build -t $JOB_NAME:v1.$BUILD_ID .'
                }
            }
            // stage 8
            stage('Tag Image with Nexus Repository'){
                steps{
                    script{
                        sh 'docker image tag $JOB_NAME:v1.$BUILD_ID  192.168.18.8:8082/$JOB_NAME:v1.$BUILD_ID'
                        sh 'docker image tag $JOB_NAME:v1.$BUILD_ID  192.168.18.8:8082/$JOB_NAME:latest'
                    }
                }
            }
        }
    }
    ```

- If the build is success, then we should docker images inside our jenkins container.
- Command:
    ```
    docker exec -it jenkins docker bash
    docker images | grep demo-counter-app
    ```
 <img src=Images/Jenkins/24.png>


## <b>Setup Insecure Registry</b>
- To upload our image in in-secure registry, we have to allow it.
- Enter below command inside jenkins container:
    ```
    docker info | tail
    ```
     <img src=Images/Jenkins/25.png>

- We can see that we nothing in our insecure registry. Now let's add our nexus private docker repository.
- Goto your host machine and enter following command:
- Command:
    ```
    cat << EOF > /tmp/daemon.json
    {
            "insecure-registries": [
                    "192.168.18.8:8082"
            ]
    }
    EOF
    sudo mv /tmp/daemon.json /etc/docker/
    ```
- Now restart docker service in your host machine.
- Command:
    ```
    sudo service docker restart
    ```

- We have to start all the containers manually. Command:
    ```
    docker start jenkins sonarqube nexus
    ```

- Now, goto inside jenkins container and enter check for insecure registry.
- Command:
    ```
    docker info | tail
    ```
   <img src=Images/Jenkins/27.png>

- In above figure, we can see our nexus repository in the insecure registry.

## <b>Push Image into Nexus Registry</b>
- We have to login to Nexus Repository to push image.
- We need username and password to login.
- We have already setup nexus credential in our Jenkins.
- Use password as a environment variable.
- Command:
    ```
    environment {
		// DPR = Docker Private Repo
		DPR_CRED = credentials('nexus-creds')
	}
    ```
- Code Snippet:
    ```
    pipeline{
        agent any
        tools {
            .......
        }
        environment {
		    // DPR = Docker Private Repo
		    DPR_CRED = credentials('nexus-creds')
	    }
        stages {
            //stage 1
            ....................
            ................
            .....................

            //stage 9
            stage('Push Docker Image To Private Nexus Repository'){
                steps{
                    script{
                        sh 'docker login -u ${DPR_CRED_USR} -p ${DPR_CRED_PSW} 192.168.18.8:8082'
                        sh 'docker image push thespiritman/$JOB_NAME:v1.$BUILD_ID'
                        sh 'docker image push thespiritman/$JOB_NAME:latest'
                    }
                }
		    }
        }
    }
    ```

### <b>Test Case 7</b>
- Jenkins is noew ready to server upto <b>stage 9</b>.
- Complete code:
    ```
    pipeline {
        agent any
        tools {
            maven 'MAVEN_HOME'
        }
        environment {
            // DPR = Docker Private Repo
            DPR_CRED = credentials('nexus-creds')
        }
        stages {
            //stage 0
            stage('Git pull'){
                steps{
                    git branch: 'main', url: 'https://github.com/TheSpiritMan/demo-counter-app'
                }
            }
            // stage 1
            stage('Unit Testing') {
                steps{
                    sh 'mvn test'
                }
            }
            // stage 2
            stage('Integration Testing'){
                steps{
                    sh 'mvn verify -DskipUnitTests'
                }
            }
            // stage 3
            stage('Maven Building'){
                steps{
                    sh 'mvn clean install'
                }
            }
            // stage 4
            stage('SonarQube Analysis'){
                steps{
                    withSonarQubeEnv(credentialsId: 'sonarqube-key', installationName: 'sonarqube-server') {
                        sh 'mvn clean package sonar:sonar'
                    }
                }
            }
            // stage 5
            stage('Quality Gate Status'){
                steps{
                    waitForQualityGate abortPipeline: false, credentialsId: 'sonarqube-key'
                }
            }
            // stage 6
            stage('Upload jar file to Nexus'){
                steps{
                    script{
                        def readPom =  readMavenPom file: 'pom.xml'
                        def nexusRepo = readPom.version.endsWith("SNAPSHOT") ? "demo-counter-app-snapshot" : "demo-counter-app-release"
                        nexusArtifactUploader artifacts: 
                        [
                            [
                                artifactId: 'springboot', 
                                classifier: '', 
                                file: 'target/counterApp.jar', 
                                type: 'jar' 
                            ]
                        ],
                        credentialsId: 'nexus-creds', 
                        groupId: 'com.example', 
                        nexusUrl: '192.168.18.8:8081', 
                        nexusVersion: 'nexus3', 
                        protocol: 'http', 
                        repository: nexusRepo, 
                        version: "${readPom.version}"
                    }
                }
            }
            // stage 7
            stage('Docker Image Build'){
                steps{
                        sh 'docker build -t $JOB_NAME:v1.$BUILD_ID .'
                }
            }
            // stage 8
            stage('Tag Image with Nexus Repository'){
                steps{
                    script{
                        sh 'docker image tag $JOB_NAME:v1.$BUILD_ID  192.168.18.8:8082/$JOB_NAME:v1.$BUILD_ID'
                        sh 'docker image tag $JOB_NAME:v1.$BUILD_ID  192.168.18.8:8082/$JOB_NAME:latest'
                    }
                }
            }
            //stage 9
            stage('Push Docker Image To Private Nexus Repository'){
                steps{
                    script{
                        sh 'docker login -u ${DPR_CRED_USR} -p ${DPR_CRED_PSW} 192.168.18.8:8082'
                        sh 'docker image push 192.168.18.8:8082/$JOB_NAME:v1.$BUILD_ID'
                        sh 'docker image push 192.168.18.8:8082/$JOB_NAME:latest'
                    }
                }
            }
        }
    }
    ```
- Upgrade version from `3.0.0` to `4.0.0` in `pom.xml` and push to github.
- Then, build the jenkins' job.
- Once the build is successfully completely, we can see that our image of tag `latest` and `BUILD_ID` ARE pushed into <b>Nexus Docker Repository</b>.

   <img src=Images/Jenkins/28.png>


## <b>Remove Docker Image to free Space</b>
- <b>Stage 10</b> will delete all the image that matched with the name `demo-counter-app`.

## <b>Deploy Image as a Container</b>
- <b>Stage 11</b> will run our application as a docker counter and port 8888 will be forwarded to our host system, then we can access our application in our browser.

## <b>Create new Jenkins Pipeline Job</b>
- If you want, you can delete all the artifact including docker images from <b>Nexus Repository</b> and also a project from <b>Sonarqube</b>.
- I have deleted all the previous build and all the artifact to visualize complete Pipeline in 1 go.
- <b>Create a new job:</b> 
    - Click on highlighed:
        <img src=Images/Jenkins/Job/1.png>

    - Get project name `demo-couner-app` and select `Pipeline` and click `Ok` button.
        <img src=Images/Jenkins/Job/2.png>
    
    - Goto <b>Pipeline</b> section and select <b>Pipeline script from SCM</b>. Select <b>Git</b> from <b>SCM</b>. Enter the link of Project from Github. Change branch name from <b>master</b> to <b>main</b> and <b>save</b> the changes.
        <img src=Images/Jenkins/Job/3.png>

    - Now change version to <b>`1.0.0`</b> in `pom.xml` and push to github.

    - Now, click on <b>Build Now</b> to start.

        <img src=Images/Jenkins/Job/4.png>

    - Once build is successfull, we can see the project is created in <b>Sonarqube</b> dashboard also result has been taken from <b>Soanrqube</b> to Jenkins job dashboard. 
        <img src=Images/Jenkins/Job/5.png>
        <img src=Images/Jenkins/Job/6.png>
        
    - Project artifact is also stored in <b>Nexus Repository</b>.

        <img src=Images/Jenkins/Job/7.png>

    - <b>Docker Image</b> is also build and pushed to <b>Nexus Docker Registry</b>.

        <img src=Images/Jenkins/Job/8.png>

    - All the docker image of the `demo-counter-app` are removed to clean up spaces.
    - The application is started as a docker container, which image is pulled from the <b>Nexus Private Registry</b>.
    - Visit http:<your_ip>:8888, in my case,it is http://192.168.18.8:8888:

        <img src=Images/Jenkins/Job/9.png>
    - If we refreshed page, we can see that the value is increased per refreshed.

        <img src=Images/Jenkins/Job/10.png>

## <b>Github Webhook</b>
- We are doing everything on local machine with private IP. To connect <b>Github</b> with Jenkins Job, we need jenkins accessible from Github using <b>Pubilc IP</b>. We will use <b>ngrok</b> to forward oue Jenkins port to public address. 

    ### <b>Ngrok Setup</b>
    - GoTo [Ngrok](https://ngrok.com/) website, create account for free and login  to the system.
    - Download Ngrok for your Operating System.
        <img src=Images/Jenkins/Job/12.png>
    - Unzip <b>ngrok</b> and add auth token into your system.
    - Once completed, forward <b>Port 8080</b> with ngrok.
    - Input your <b>Jenkins IP</b> in following command:
        ```
        ./ngrok http http://192.168.18.8:8080
        ```
    - Output will be similar as below:

        <img src=Images/Jenkins/Job/13.png>

    - The red mark in above figure is the public IP we will use in <b>Github Webhook Setting</b>. 

- Fork This Repository into your github account.
- GoTo <b>Setting</b>of the forked Repository.
- Select <b>Webhooks</b> and click on <b>Add Webhooks</b>. Fill form as below:

    <img src=Images/Jenkins/Job/14.png>
- Copy and paste the <b>Public URL</b> from <b>ngrok</b> in above field. Also append `/github-webhook/` in that link as above figure.
- Select `application/json` as <b>Content Type</b> and click on <b>Add webhook</b>.
- Refresh that page and ping will be success if everything goes right.

    <img src=Images/Jenkins/Job/15.png>

- Now go back to Jenkins webpage, select previous job named as `demo-counter-app`.
- Click on <b>Configure</b> button. 

    <img src=Images/Jenkins/Job/16.png>

- Goto <b>Build Triggers</b> section, check mark on <b>GitHub hook trigger for GITScm polling</b>.

    <img src=Images/Jenkins/Job/17.png>
- Save the changes.

- Upgrade version from `1.0.0` to `1.5.0-SNAPSHOT` in `pom.xml`.
- Remove <b>counterApp</b> container, so the build doesnot give error saying `container with named <b>counterApp</b is already present`. Commad:
    ```
    docker rm counterApp --force
    ```
- Push the changes to github and our jenkins build must be triggered automatically from <b>Github Webhook</b>.
- Then our jenkins job will build automatically as below:

    <img src=Images/Jenkins/Job/18.png>
    

- Once build is success, we can see that our SNAPSHOT artifact is uploaded to `demo-counter-app-snapshot` repository.

    <img src=Images/Jenkins/Job/19.png>


- Also our new docker image is pushed to Nexus Docker Reposiytory.

    <img src=Images/Jenkins/Job/20.png>

### <b>Our project is complete where we have done CI/CD(Continuous Integration/Continuous Delivery)</b>

## <b>Useful:</b>
- If you want, you can delete all the container with one below command:
    ```
    docker rm jenkins nexus sonarqube counterApp --force
    ```

- You do not need to worry about data, all the data are backed up in docker volume. 
- You can see all the docker volumes using below command:
    ```
    docker volume ls
    ``` 
    <img src=Images/Jenkins/Job/21.png>
    
- If you want delete those volume, enter following command:
    ```
    docker volume rm jenkins_home nexus-data sonarqube_data sonarqube_extensions sonarqube_logs
    ```