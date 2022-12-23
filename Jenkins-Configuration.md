# Jenkins Configuration
- Jenkins is used for CI/CD.

## Jenkins Container
- We will run jenkins in a docker container so docker must be installed and ready in your machine.
- We also require docker inside jenkins to build docker images. But the official jenkins docker image do not include docker inside it so we will be using our own custom jenkins image.
- The custom jenkins image can be found in DockerHub. [Visit this link to download the image](https://hub.docker.com/r/thespiritman/jenkins-with-docker).
- Read the description in the DockerHub to know more about the images.