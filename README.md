# Secure Petshop – End-to-End DevSecOps Implementation on AWS

**Building, Securing, Deploying and Monitoring a Cloud-Native Application Using DevSecOps Practices**

![Java](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-Application-brightgreen)
![Docker](https://img.shields.io/badge/Docker-Containerization-blue)
![Jenkins](https://img.shields.io/badge/Jenkins-CI%2FCD-red)
![AWS](https://img.shields.io/badge/AWS-EC2-orange)
![SonarQube](https://img.shields.io/badge/SonarQube-Code%20Quality-blue)
![Trivy](https://img.shields.io/badge/Trivy-Security%20Scanning-blueviolet)

---

## 1. Project Overview

Secure Petshop is an end-to-end DevSecOps implementation designed to demonstrate the integration of continuous integration, automated testing, application security, containerization, cloud deployment and infrastructure monitoring.

The project uses the Spring PetClinic application as its foundation and implements a DevSecOps workflow to improve software delivery efficiency, application quality and security visibility.

The application is containerized using Docker and deployed on an Amazon EC2 instance. Jenkins orchestrates the CI pipeline, SonarQube performs static code analysis, and Trivy scans container images for known vulnerabilities.

Prometheus and Grafana provide infrastructure monitoring and visualization, while the H2 database manages application data.

The primary objective is to demonstrate how DevSecOps practices can be integrated throughout the software delivery lifecycle.

## 2. Project Objectives

- Establish a version-controlled application development workflow using Git and GitHub.
- Automate application compilation and testing through Jenkins.
- Integrate static application security testing and code quality analysis.
- Identify known vulnerabilities in container images before deployment.
- Package applications into portable and reproducible Docker containers.
- Deploy containerized applications on AWS EC2 infrastructure.
- Integrate database connectivity and application data inspection.
- Implement infrastructure monitoring and performance visualization.
- Develop practical experience with cloud-based DevSecOps workflows.

## 3. Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Java 17 |
| Application Framework | Spring Boot |
| Build Automation | Apache Maven |
| Version Control | Git |
| Source Code Management | GitHub |
| CI/CD Orchestration | Jenkins |
| Static Code Analysis | SonarQube |
| Container Security | Trivy |
| Containerization | Docker |
| Container Registry | Docker Hub |
| Cloud Infrastructure | Amazon Web Services |
| Compute Service | Amazon EC2 |
| Operating System | Ubuntu Linux |
| Database | H2 |
| Database Management Client | DBeaver |
| Monitoring and Metrics | Prometheus |
| Visualization | Grafana |
| Infrastructure Metrics Exporter | Node Exporter |
| Cloud Monitoring | Amazon CloudWatch |

## 4. System Architecture

The project implements an integrated workflow connecting source code management, automated build processes, security analysis, container image creation, cloud deployment and infrastructure monitoring.

### Application Delivery Workflow

```text
             Developer
                 |
                 v
              GitHub
          Source Repository
                 |
                 v
              Jenkins
          CI Pipeline
                 |
        +--------+--------+
        |        |        |
        v        v        v
      Maven  SonarQube  Trivy
      Build   Analysis   Image
      & Test             Scan
        |        |        |
        +--------+--------+
                 |
                 v
            Docker Build
                 |
                 v
             Docker Hub
           Image Registry
                 |
                 v
              AWS EC2
                 |
                 v
          Docker Container
                 |
                 v
          Spring PetClinic
                 |
                 v
             H2 Database
```

### Monitoring Architecture

```text
             AWS EC2
                 |
                 v
           Node Exporter
                 |
                 v
             Prometheus
                 |
                 v
              Grafana
                 |
                 v
        Monitoring Dashboards
```

## 5. Implementation Details

### Phase 1 – Source Code Management

Git and GitHub are used to establish a centralized source code management workflow.

Implementation:
- Created a dedicated GitHub repository.
- Integrated the Spring PetClinic application source code into the project repository.
- Managed source code changes using Git.
- Maintained the project using the GitHub main branch.
- Used Git commits and pushes to maintain version history.

Repository:
https://github.com/Naheel-uk/Secure-Petshop-DevSecOps

### Phase 2 – Application Build and Testing

Apache Maven is used to automate application compilation, dependency management and testing.

Implementation:
- Configured the Java development environment.
- Configured Maven as the application build tool.
- Executed Maven build and test operations.
- Generated the executable Spring Boot JAR artifact.
- Validated application functionality through automated tests.

Build command:

```bash
mvn clean package -Duser.timezone=Asia/Kolkata
```

### Phase 3 – CI Pipeline Automation Using Jenkins

Jenkins serves as the central automation server for the continuous integration workflow.

Implementation:
- Deployed Jenkins using Docker.
- Created a dedicated Jenkins pipeline.
- Configured GitHub source code checkout.
- Automated Maven build and testing.
- Integrated SonarQube analysis.
- Integrated Trivy container image scanning.
- Configured Docker image creation and publishing.

The pipeline reduces repetitive manual operations and provides a structured application validation process.

### Phase 4 – Static Code Analysis Using SonarQube

SonarQube is integrated to evaluate application source code quality and identify potential security and maintainability concerns.

Analysis areas:
- Security-related code patterns.
- Maintainability issues.
- Reliability concerns.
- Code quality indicators.

The configured pipeline successfully executed SonarQube analysis and passed the Quality Gate at the time of testing.

### Phase 5 – Container Security Scanning Using Trivy

Trivy is used to identify known vulnerabilities in the Docker container image.

Implementation:
- Integrated Trivy into the Jenkins pipeline.
- Scanned the generated application image.
- Reviewed vulnerability severity classifications.
- Examined available remediation information.

During the recorded scan, one Medium-severity vulnerability was identified, with zero High or Critical vulnerabilities reported.

### Phase 6 – Docker Containerization

Docker is used to package the Spring Boot application and its runtime environment into a portable container image.

Implementation:
- Developed a multi-stage Dockerfile.
- Used Maven and Java 17 for application packaging.
- Used a lightweight Java runtime image for execution.
- Built the application image.
- Tested container execution locally.
- Published the image to Docker Hub.

Docker Hub repository:

https://hub.docker.com/r/naheeluk/secure-petshop

### Phase 7 – AWS EC2 Deployment

Amazon EC2 provides the cloud-based compute infrastructure used to host the application.

Implementation:
- Provisioned an Ubuntu EC2 instance.
- Installed and configured Docker.
- Pulled the application image from Docker Hub.
- Created and launched the application container.
- Configured application access through port 8080.
- Verified application startup and availability.

Application access:

```text
http://<EC2-PUBLIC-IP>:8080
```

The application can be accessed through the EC2 public IP address when the instance is running and the appropriate security group rules are configured.

### Phase 8 – Database Integration

The Spring PetClinic application uses the H2 relational database for application data management.

Database integration includes:
- H2 database configuration.
- H2 TCP server configuration.
- Database connectivity through the application.
- Remote database inspection using DBeaver.
- Secure database access through an SSH tunnel.

Database tables include:

| Table | Description |
|---|---|
| OWNERS | Pet owner information |
| PETS | Pet information |
| VETS | Veterinarian information |
| VISITS | Veterinary visit records |
| TYPES | Pet categories |
| SPECIALTIES | Veterinary specialties |

**Database Note:** The current deployment uses an in-memory H2 database. Data is not persistent across database shutdowns or application restarts.

### Phase 9 – Infrastructure Monitoring

Prometheus, Grafana and Node Exporter are used to implement infrastructure monitoring.

**Prometheus**
- Collects infrastructure metrics.
- Scrapes Node Exporter metrics.
- Maintains time-series monitoring data.

**Node Exporter**
- Exposes Linux system metrics.
- Provides CPU, memory, disk and system information.

**Grafana**
- Connects to Prometheus as a data source.
- Visualizes infrastructure metrics.
- Provides monitoring dashboards.

A Node Exporter Full dashboard was imported into Grafana for infrastructure monitoring.

### Phase 10 – AWS Cloud Monitoring

Amazon CloudWatch is used to monitor EC2 resource utilization.

Implementation:
- Configured an EC2 CPU utilization alarm.
- Set an Average CPU threshold of 80%.
- Configured a five-minute evaluation period.
- Created an SNS notification topic.

This provides an additional cloud-native monitoring and alerting capability.

---

## 6. Security Considerations

Security is incorporated into multiple stages of the application delivery workflow.

Implemented security practices include:

- Static code analysis through SonarQube.
- Container image vulnerability scanning through Trivy.
- Restricted database access through an SSH tunnel.
- Docker-based application isolation.
- AWS security group configuration.
- CloudWatch resource monitoring.

The H2 database TCP port is bound to the EC2 loopback interface rather than exposed publicly.

## 7. Key Project Outcomes

The implementation demonstrates the following capabilities:

| Area | Outcome |
|---|---|
| Source Control | Application maintained in GitHub |
| Build Automation | Maven build and test execution |
| CI Automation | Jenkins pipeline configured |
| Code Quality | SonarQube integrated |
| Container Security | Trivy vulnerability scanning integrated |
| Containerization | Docker image created and published |
| Cloud Deployment | Application deployed on AWS EC2 |
| Database Integration | H2 connected to Spring Boot |
| Database Inspection | DBeaver connected through SSH |
| Monitoring | Prometheus and Grafana configured |
| Cloud Alerts | CloudWatch CPU alarm created |

## 8. Future Enhancements

The following improvements are identified as future development opportunities:

- Implement persistent database storage using PostgreSQL or another production-ready database.
- Automate EC2 deployment through the Jenkins pipeline.
- Introduce Kubernetes-based application orchestration.
- Implement HTTPS using a reverse proxy and SSL/TLS certificates.
- Configure automated vulnerability remediation workflows.
- Introduce infrastructure provisioning through Terraform.
- Improve centralized logging and application observability.
- Implement automated backup and recovery procedures.

## 9. Skills Demonstrated

This project demonstrates practical exposure to:

- DevOps and DevSecOps methodologies.
- Continuous Integration workflows.
- Automated application build and testing.
- Static application security analysis.
- Container vulnerability assessment.
- Docker image management.
- AWS cloud infrastructure.
- Linux administration.
- Database connectivity and SQL.
- Infrastructure monitoring and alerting.
- CI/CD pipeline design.

## 10. Conclusion

Secure Petshop demonstrates the practical implementation of DevSecOps principles across the application delivery lifecycle.

By integrating Jenkins, Maven, SonarQube, Trivy, Docker and AWS EC2, the project establishes a structured workflow for application build, testing, security validation and cloud deployment.

The integration of Prometheus, Grafana and CloudWatch further extends the implementation into infrastructure observability and monitoring.

This project represents a practical foundation for understanding secure software delivery, cloud infrastructure management and modern DevOps engineering practices.

---

**Project Repository:**  
https://github.com/Naheel-uk/Secure-Petshop-DevSecOps

**Docker Hub:**  
https://hub.docker.com/r/naheeluk/secure-petshop
