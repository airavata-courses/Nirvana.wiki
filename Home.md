Welcome to the Nirvana wiki!

Team Members: 
1. Raj Deepak Nandu
2. Nahush Raichura
3. Juhi Deshkar

Technologies:
1. Frontend: ReactJS
2. Backend: Python,C# and Java
3. Database: MySQL, PostGRESQL

This document provides the instructions to run this application on your machine.

1. Clone the repository **https://github.com/airavata-courses/Nirvana.git** and switch to Alpha_Testing branch.

2. Download and install docker on your machine. 
   [Docker installation](https://docs.docker.com/install/)

3. For the creation of the Zookeeper and Kafka containers, go to the "docker files" folder and run the following 
   command.
   **docker-compose up**
   One can check the containers statuses using the command:
   **docker ps -a**
  
4. Now, you can find the packages to be installed in file hosting_details.txt. Please install the python packages 
   and run the database queries for creating the tables which store the UserManagement and SessionManagement data. 
   
5. Running the different Microservices: Switch to the different folders for each Microservice.
   * Session Management: 
     run Program.cs

   * User Management: 
     run Main.java

   * Data Retrieval: 
     run app.py

   * Model Execution:
     run app.py

   * Data Analysis and Visualisation:
     run app.py

   * API- Gateway: 
     run app.py
    
   * User Interface:
     npm start

Note: All our databases are hosted on Heroku. All the microservices should be running on different terminals. 
