# Welcome to the mysidewalk-project wiki!

Please go through the provided solution here [Dockerfile](https://github.com/ChanikyaMerugu/mysidewalk-project/blob/main/Dockerfile)

### 1. Run the container and verify that the app works. Briefly describe the process and the output.

### Answer for the above question:
Yes, I have created the Dockerfile and ran the container.
Initially, the container runs only on the default port 5000. 
The output of the container is a "SMILEY".

### Process: 
             1. Identifying the requirements for the project like a development environment, dependencies
             2. Creating a Dockerfile and writing the file as per the requirements and steps to run in a container
                  # Pulling the alpine image
                  # Creating  application  directory
                  # Installing  application  dependencies
                  # Installing requirements for the application
                  # Copying  app bundle source
                  # app will be working on 7894 port
                  # putting WSGi server to make it more scalable and secure

![](https://github.com/ChanikyaMerugu/mysidewalk-project/blob/main/output.png)

### 2. Is your solution ready for use in a production environment? Why?

### Answer:
 Yes, the solution that I have provided should be ready for use in production (assuming it is placed before ssl certificates communicating over 443).

### Things fixed:
    
        1. Although Flask has a built-in web server, it's not suitable for production and needs to be put behind 
           a real webserver able to communicate with Flask through WSGi protocol.
        2. For this I used, gunicorn and created the Dockerfile accordingly.
        3. Also enabled the configuration to view logs at debug level and capture the output.
        4. Adding a docker ignore file is considered industry best practices to remove the unnecessary files
        5. I used the python-alpine image while building the image which reduces the image size by 10X times



       



