This page guides you through the setup of the project and using it.

To run this project you need the folowing:
1. Java 8 or above
2. Python 3
3. Nodejs
4. Npm

To run the application. Clone this repository first

# git clone https://github.com/airavata-courses/Swishh.git -b rel/milestone2

Then to start each service follow the below steps
cd Swishh ->  to move in the project root directory
1. User Service
2. Image Metadata Service
3. ImageStorage Service
   To start the image storage service, go to the service's root directory using
   cd ImageStorage
   To run the service, execute the following command
    mvn spring-boot:run
The project will start running on port number 8081

4. Session Management
To start the Session Management service, go to the service's root directory using
   cd SessionManagement
   To run the service, execute the following command
    mvn spring-boot:run
The project will start running on port number 8082
5. Front-End

Instructions to login and use the application:

5. Clone the repository from here: 
Enter the following instructions and make sure all the microservices are running.
* npm install
* npm start


