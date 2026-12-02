# Docker and GitHub Notes

## 1. Biggest Docker Challenges

During the Docker setup, I faced two main challenges:

### Challenge 1: Internet Connection Issues

One of the biggest challenges was downloading the required files and Docker base image because of internet connection interruptions.

**Solution:**

I solved this problem by:
- Building the Spring Boot application locally using Gradle.
- Generating the executable JAR file before building the Docker image.
- Downloading the required Docker base image separately.
- Building the Docker image using the locally generated JAR file.

After these steps, the Docker image was built successfully, and the Customer Service container started running.

### Challenge 2: Port Conflict

Another challenge was that port 7777 was not available on the host machine.

**Solution:**

I solved this issue by mapping host port 7778 to container port 7777 using Docker:

`-p 7778:7777`

This allowed the application to run successfully inside the container while accessing it through port 7778 on the host machine.

I verified the application using Postman by sending a GET request to:

`http://localhost:7778/customers`

The API returned a successful HTTP 200 OK response.

## 2. Key GitHub Lesson

The most important lesson I learned about GitHub was how to manage a project using Git and a remote repository.

I learned how to:
- Initialize a Git repository.
- Create a `.gitignore` file to exclude unnecessary files and folders.
- Stage only the required project files.
- Write meaningful commit messages.
- Push commits to a GitHub repository.
- Keep the repository organized and avoid uploading unrelated files.

For example, I used the following commit message when adding the README file:

`docs: add project README`

This message clearly describes the purpose of the commit.

This experience helped me understand the importance of version control and maintaining a clean, professional project repository.
## Assignment 3 – VPS Deployment Challenges and Solutions

During the deployment of the Customer Microservice on iximiuz Labs VPS, we faced several challenges:

### 1. Java Installation
**Challenge:** Java was not installed on the VPS.

**Solution:** Installed OpenJDK 17 to support the Spring Boot application.

### 2. Gradle Download Failure
**Challenge:** Gradle Wrapper could not download the required Gradle distribution because the connection to the Gradle server was repeatedly reset.

**Solution:** Used the previously built Customer JAR file from the GitHub Release instead of building the application on the VPS.

### 3. Transferring the JAR File
**Challenge:** The application JAR file was not available on the VPS.

**Solution:** Uploaded the JAR file to GitHub Releases and downloaded it to the VPS using `wget`.

### 4. Database Configuration
**Challenge:** The Customer Microservice required a MySQL database connection.

**Solution:** Created a MySQL Docker container and a dedicated Docker network to connect the database with the Customer container.

### 5. External Access
**Challenge:** Accessing the application from outside the VPS required exposing its port.

**Solution:** Used iximiuz port forwarding to access the Customer API through a public URL.

### Deployment Environment
- VPS Provider: iximiuz Labs
- Operating System: Ubuntu 24.04 LTS
- Java Version: OpenJDK 17
- Docker: Docker Engine
- Application: Customer Microservice
- Database: MySQL 8.0
- Application Port: 7777

**Note:** iximiuz Labs Playground is a temporary environment. The public deployment URL may become unavailable after the session ends.

**Deployment Note:** Java 17 was installed during the initial deployment attempt. In the successful deployment session, the pre-built JAR file from GitHub Releases was used, so Java did not need to be installed separately on the VPS.





