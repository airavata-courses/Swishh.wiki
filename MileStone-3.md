This page contains instructions on how to deploy the milestone 3 deliverables
## **Revised Architecture**

![Revised Architecture of swishh](https://github.com/airavata-courses/Swishh/blob/feature/jenkins/Images/Milestone3/revised_architecture.jpg)

# Tasks
1. Dockerized all Microservices for consistency, collaboration, modularity, and Scaling. These were pushed to the Docker hub, which is a cloud-based repository that helps users to create, share and distribute the container images.
2. Established CI/CD using Jenkins. We have achieved fault isolation, faster release rate, and more testing reliability using Jenkins.
3. We have written automated scripts for the management of VMs and the deployment of OpenStack.
4. Deployed the entire system on vanilla Jetstream VMs.

# Details
Our first step was to create dockerized versions of each micro-service and the front-end. After that, we integrated all microservices to be continuously deployed using Jenkins. Thus, Jenkins provided continuous deployment by pushing every new git commit into the docker hub (docker registry), after which Each new build inside the docker hub will be deployed into the Openshift cloud container & orchestration platform.

# Process
Flow description:

Push commit on Github repo the new code
1. This will trigger a new Jenkins build for building new docker images
2. Jenkins will also check on the test cases written for that image before pushing the image on Docker Hub (part of CI)
3. Once CI is done, Jenkins continuously deploys the new microservice images from docker Hub on the Openshift platform.
4. Then Jetstream VM instance is created to provide the resources for the deployed services.

# Jenkins setup for CI/CD
> 
# Steps:
> 
We have used Jenkins for our CI/CD that is deployed on a VM on the jetstream. We have also set up a GitHub webhook to automatically trigger builds when a push is made to specific branches. Each microservice has its own Jenkinsfile.

Download Plugins (only for local systems)

1. Go to Manage Jenkins
2. Click on Manage Plugins
3. Search and Install the following plugins from the 'Available' Tab Docker; Nodejs; SSH; Publish over SSH; Git
4. Restart Jenkins to apply the installed plugins

## Add global configurations

1. Go to Manage Jenkins -> Click on Global Configuration Tool -> Add Git installation

***
Name: Default, Path to Git executable: git 
*** 



The Jenkins setup is located at http://149.165.170.227:8080/
