
As a part of this milestone, we have also deployed the application on TACC cloud, to make it available always in scenarios where the jetstream fails to get up and running.

# Milestone-Goals:
1. Developing multi-component systems by multiple teams which is to be integrated, tested, deployed into production, and operated at scale.
2. Deploying our APIs across both TACC and IU instances of Jetstream.
3. The pipelines were restructured to keep them in synchrinization in both IU and TACC.
4. During the Blue-Green Deployments, in case of any failures interchange between TACC and IU.
5. Assessing all the failure test cases.

# Blue-Green Deployment: 
## What is it? 
A blue/green deployment is a change management strategy for releasing software code. Blue/green deployments, which may also be referred to as A/B deployments require two identical hardware environments that are configured exactly the same way. While one environment is active and serving end-users, the other environment remains idle.



# TACC Deployment:
For TACC deployment, we cloned the exact replica of our setup on IU with a CentOS distribution running OpenShift, keeping all the attributes of the VM same.
The IP for TACC VM is http://129.114.16.153:32092/.




# NGINX:
1. NGINX is the proxy server that we are making use of whenever the IU cloud or jetstream is down. IT helps route the requests to the TACC cloud.
2. NGINX ensures that the requests are directed to the cloud server that is live, either IU cloud or the TACC cloud. It also helps in performing health checks. In NGINX, an upstream server was created with both the IP addresses.  
3. Similar to the deployment setup that we have on jetstream, a build setup with CentOS has been deployed on the TACC cloud too. This way, we made sure there wont be any differences in the performance. 
4. An additional step to include to deploy the application on TACC was also included in the Jenkinsfile, therefore there was continuous deployment to both jetstream and the TACC.

# Testing
* We needed to make all the replicas of the gateway down to verify if NGINX would correctly redirect to the TACC cloud. ($kubectl scale --replicas=0 deployment/gateway-deploy)
* Then, the application was accessed to verify if the everything was running smoothly.