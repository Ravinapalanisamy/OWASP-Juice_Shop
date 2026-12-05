OWASP Juice Shop Setup Using Docker

Introduction

This project demonstrates how to install and run OWASP Juice Shop locally using Docker in Kali Linux.

Aim

To set up a deliberately vulnerable web application for learning and practicing basic cybersecurity concepts in a safe local environment.

Tools Used

- Oracle VirtualBox
- Kali Linux
- Docker
- OWASP Juice Shop
- Firefox Browser

Installation Steps

1. Updated Kali Linux packages.
2. Installed Docker.
3. Started the Docker service.
4. Downloaded the OWASP Juice Shop Docker image.
5. Created and started the Juice Shop container.
6. Opened the application using Firefox.

Docker Command

"sudo docker run -d --name juice-shop -p 3000:3000 bkimminich/juice-shop"

Access Application

Open the browser and enter:

"http://localhost:3000"

Verification

Use the following command to check whether the container is running:

"sudo docker ps"

Result

OWASP Juice Shop was successfully downloaded and launched locally using Docker in Kali Linux.

Learning Outcomes

- Learned Docker installation and configuration.
- Understood Docker image and container management.
- Learned to run a vulnerable web application locally.
- Understood the importance of safe cybersecurity practice environments.

Conclusion

This project provided practical experience in setting up OWASP Juice Shop using Docker and Kali Linux for cybersecurity learning.
