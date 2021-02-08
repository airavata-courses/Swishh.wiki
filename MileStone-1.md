#**Artifacts for Milestone 1**

## **Napkin Diagram**
![Napkin Diagram](https://github.com/airavata-courses/Swishh/blob/master/Images/Milestone1/Napkin%20Diagram.png)

## **User Journey - Share and Upload**
![User Journey - Share and Upload](https://github.com/airavata-courses/Swishh/blob/master/Images/Milestone1/User%20Journey%20-%20Share%20%26%20Upload.png)
This diagram represents a journey through the application. The users sign-in/ sign-up to the application. If users want to upload photos, they upload. Once users have images in their account, they can securely share them with groups or individuals.

## **User Journey - Search**
![User Journey - Search](https://github.com/airavata-courses/Swishh/blob/master/Images/Milestone1/User%20Journey%20-%20Search.png)
This flow runs you through the user journey while searching for the images. User can search for images using image search or by feature.

## **Architecture Diagram**
![Swishh Architecture](https://github.com/airavata-courses/Swishh/blob/master/Images/Milestone1/SwishhArchitecture.jpg)
                
1.	User sends a request to the front end which is hosted in Jetstream in Kubernetes.
2.	Based on the user action appropriate request will be sent to the API Gateway.
3.	API Gateway after necessary filtering (Authentication, proxy checking, and Dynamic load balancing) will pass the request to the message broker.
4.	The Messages will be picked up by the microservices using an event-based pull mechanism.
5.	After processing the request, the necessary information is then written to or the requested information is the database and IU data storage archive.


## **UI Mockups**

Registered users are required to login to Swishh to upload or access already uploaded images.
 
![Login](https://github.com/airavata-courses/Swishh/blob/master/Images/Milestone1/LoginSwishh.png)

Once they are authenticated with a secure login, they are now redirected to the Dashboard which has a gallery view of all their previously uploaded media.

![Galley view](https://github.com/airavata-courses/Swishh/blob/master/Images/Milestone1/GalleryView.png)

These can be sorted based on filters, searched through using keywords, and also can be shared with other authentic users. Apart from that users can also upload new images from their local machines.

![Upload](https://github.com/airavata-courses/Swishh/blob/master/Images/Milestone1/UploadImage.png)
