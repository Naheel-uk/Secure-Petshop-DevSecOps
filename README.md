# Secure-Petshop-DevSecOps

## 1. Project Overview

Secure-Petshop-DevSecOps is a DevSecOps project that demonstrates how to build, test, secure, containerize, deploy and monitor a Spring Boot application using modern DevOps tools and AWS cloud infrastructure.

The project uses the Spring PetClinic application, which provides a veterinary clinic management system for managing pet owners, pets, veterinarians and visits.

## 2. Project Objectives

- Manage source code using Git and GitHub.
- Automate application builds and tests using Jenkins.
- Perform code quality analysis using SonarQube.
- Scan Docker images for vulnerabilities using Trivy.
- Containerize the application using Docker.
- Deploy the application on AWS EC2.
- Store application data using the H2 database.
- Monitor infrastructure using Prometheus and Grafana.

## 3. Technologies Used

| Category | Tools |
|---|---|
| Programming Language | Java 17 |
| Framework | Spring Boot |
| Build Tool | Maven |
| Version Control | Git, GitHub |
| CI/CD | Jenkins |
| Code Quality | SonarQube |
| Vulnerability Scanning | Trivy |
| Containerization | Docker |
| Cloud Platform | AWS |
| Compute Service | Amazon EC2 |
| Database | H2 |
| Database Client | DBeaver |
| Monitoring | Prometheus, Grafana |
| Infrastructure Monitoring | Node Exporter |

## 4. Project Architecture

GitHub → Jenkins → Maven Build and Test → SonarQube → Trivy → Docker Image → Docker Hub → AWS EC2 → PetClinic Application → H2 Database

Prometheus and Grafana are used for infrastructure monitoring.

## 5. Project Implementation

### Step 1: Source Code Management
- Created a personal GitHub repository.
- Downloaded the Spring PetClinic application.
- Uploaded the application source code to GitHub.
- Managed source code using Git.

### Step 2: Build and Testing
- Installed Java and Maven.
- Built the application using Maven.
- Executed application tests.
- Generated the application JAR file.

### Step 3: Jenkins CI/CD
- Installed Jenkins using Docker.
- Created a Jenkins pipeline.
- Connected Jenkins with GitHub.
- Automated source code checkout and build processes.

### Step 4: Security Scanning
- Integrated SonarQube for code quality analysis.
- Integrated Trivy for Docker image vulnerability scanning.
- Reviewed scan results.

### Step 5: Docker
- Created a Dockerfile.
- Built the PetClinic Docker image.
- Tested the application inside a Docker container.
- Pushed the image to Docker Hub.

### Step 6: AWS Deployment
- Created an AWS EC2 instance.
- Installed Docker on the EC2 instance.
- Pulled the Docker image from Docker Hub.
- Deployed the PetClinic application using Docker.
- Accessed the application through the EC2 public IP.

### Step 7: Database Integration
- Configured the application to use H2.
- Enabled H2 TCP access.
- Connected DBeaver to the AWS database using an SSH tunnel.
- Explored database tables such as OWNERS, PETS, VETS and VISITS.

Note: The current H2 database uses in-memory storage.

### Step 8: Monitoring
- Configured Prometheus.
- Configured Grafana.
- Installed Node Exporter on EC2.
- Imported the Node Exporter Full dashboard.
- Configured an AWS CloudWatch CPU alarm.

## 6. Application Access

The application is deployed on AWS EC2.

Access format:

`http://<EC2-PUBLIC-IP>:8080`

The public IP may change when the EC2 instance is stopped and started.

## 7. Monitoring

Prometheus collects infrastructure metrics.

Grafana displays monitoring dashboards.

Node Exporter provides EC2 system metrics such as:
- CPU usage
- Memory usage
- Disk usage
- System performance

## 8. Future Improvements

- Configure persistent database storage.
- Implement automated deployment through Jenkins.
- Deploy the application using Kubernetes on AWS.
- Improve security scanning and vulnerability remediation.
- Configure a custom domain and HTTPS.
- Improve monitoring and alerting.

## 9. Learning Outcomes

Through this project, I gained practical experience with:

- DevOps and DevSecOps workflows.
- CI/CD pipeline automation.
- Docker containerization.
- AWS EC2 deployment.
- Database connectivity.
- Vulnerability scanning.
- Infrastructure monitoring.

## 10. Author

GitHub: https://github.com/Naheel-uk

Project: Secure-Petshop-DevSecOps
