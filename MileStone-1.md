**Artifacts for Milestone 1**

**Napkin Diagram**
![Napkin Diagram](https://github.com/airavata-courses/Swishh/blob/master/Images/Milestone1/Napkin%20Diagram.png)

**User journey diagram**
![User Journey - Share and Upload](https://github.com/airavata-courses/Swishh/blob/master/Images/Milestone1/User%20Journey%20-%20Share%20%26%20Upload.png) 
![User Journey - Search](https://github.com/airavata-courses/Swishh/blob/master/Images/Milestone1/User%20Journey%20-%20Search.png)

**Architecture Diagram**
![Swishh Architecture](https://github.com/airavata-courses/Swishh/blob/master/Images/Milestone1/SwishhArchitecture.jpg)
                
1.	User sends a request to the front end which is hosted in Jetstream in Kubernetes.
2.	Based on the user action appropriate request will be sent to the API Gateway.
3.	API Gateway after necessary filtering (Authentication, proxy checking, and Dynamic load balancing) will pass the request to the message broker.
4.	The Messages will be picked up by the microservices using an event-based pull mechanism.
5.	After processing the request, the necessary information is then written to or the requested information is the database and IU data storage archive.


**UI Mockups**
![Login](https://github.com/airavata-courses/Swishh/blob/master/Images/Milestone1/LoginSwishh.png)
![Upload](https://github.com/airavata-courses/Swishh/blob/master/Images/Milestone1/UploadImage.png)
![Galley view](https://github.com/airavata-courses/Swishh/blob/master/Images/Milestone1/GalleryView.png)
