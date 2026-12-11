# 🎬 BookMyShow – End-to-End DevSecOps CI/CD Pipeline on AWS EKS

\<p align="center">

&#x20; \<img src="[https://img.shields.io/badge/Project-DevSecOps-blue?style=for-the-badge](https://img.shields.io/badge/Project-DevSecOps-blue?style=for-the-badge)" />   \<img src="[https://img.shields.io/badge/CI%2FCD-Jenkins-red?style=for-the-badge&logo=jenkins](https://img.shields.io/badge/CI%2FCD-Jenkins-red?style=for-the-badge\&logo=jenkins)" />   \<img src="[https://img.shields.io/badge/Cloud-AWS-orange?style=for-the-badge&logo=amazonaws](https://img.shields.io/badge/Cloud-AWS-orange?style=for-the-badge\&logo=amazonaws)" />   \<img src="[https://img.shields.io/badge/Container-Docker-blue?style=for-the-badge&logo=docker](https://img.shields.io/badge/Container-Docker-blue?style=for-the-badge\&logo=docker)" />   \<img src="[https://img.shields.io/badge/Orchestration-Kubernetes-326CE5?style=for-the-badge&logo=kubernetes](https://img.shields.io/badge/Orchestration-Kubernetes-326CE5?style=for-the-badge\&logo=kubernetes)" />

\</p>

## 📌 Project Overview

This project demonstrates the implementation of an end-to-end **DevSecOps CI/CD pipeline** for a BookMyShow-inspired web application using Jenkins, Docker, Kubernetes, and Amazon Web Services (AWS).

The primary objective is to automate the complete application delivery lifecycle, starting from source code management and continuous integration to security scanning, Docker image creation, and deployment on Amazon Elastic Kubernetes Service (EKS).

The project integrates automated code quality analysis, dependency vulnerability detection, filesystem security scanning, containerization, and Kubernetes orchestration to establish a reliable and repeatable deployment workflow.

It also incorporates infrastructure monitoring using Prometheus and Grafana to gain visibility into system and application infrastructure.

## 🎯 Project Objectives

- Implement an automated CI/CD pipeline using Jenkins.
- Integrate GitHub for source code management.
- Perform static code analysis using SonarQube.
- Identify vulnerable dependencies using OWASP Dependency-Check.
- Perform filesystem security scanning using Trivy.
- Containerize the application using Docker.
- Build and publish Docker images to Docker Hub.
- Deploy containerized applications on Amazon EKS.
- Manage application deployment using Kubernetes manifests.
- Expose the application through an AWS Load Balancer.
- Implement infrastructure monitoring using Prometheus and Grafana.

## 🛠️ Technology Stack

| Category                | Tools & Technologies    |
| ----------------------- | ----------------------- |
| Version Control         | Git, GitHub             |
| CI/CD Automation        | Jenkins                 |
| Runtime Environment     | Node.js                 |
| Code Quality            | SonarQube               |
| Dependency Scanning     | OWASP Dependency-Check  |
| Security Scanning       | Trivy                   |
| Containerization        | Docker                  |
| Container Registry      | Docker Hub              |
| Container Orchestration | Kubernetes              |
| Cloud Infrastructure    | AWS                     |
| Kubernetes Platform     | Amazon EKS              |
| Cluster Management      | kubectl, eksctl         |
| Monitoring              | Prometheus, Grafana     |
| Notifications           | Jenkins Email Extension |
| Operating System        | Ubuntu Linux            |

## 🏗️ Project Architecture

The project follows an automated DevSecOps workflow:

```text
                   Developer
                       |
                       v
                  GitHub Repo
                       |
                       v
                 Jenkins Server
                       |
                       v
              Clean Jenkins Workspace
                       |
                       v
                Checkout Source Code
                       |
                       v
               Install Dependencies
                       |
                       v
               SonarQube Analysis
                       |
                       v
                  Quality Gate
                       |
                       v
             OWASP Dependency Check
                       |
                       v
                  Trivy FS Scan
                       |
                       v
                 Docker Build
                       |
                       v
               Docker Hub Registry
                       |
                       v
                 AWS Credentials
                       |
                       v
                  Amazon EKS
                       |
                       v
             Kubernetes Deployment
                       |
                       v
              Kubernetes Service
                       |
                       v
                AWS Load Balancer
                       |
                       v
                   End Users


             Monitoring Infrastructure

                 Prometheus
                      |
                      v
                    Grafana
```

## ⚙️ CI/CD Pipeline Workflow

The Jenkins pipeline automates the following stages:

### 1. Clean Workspace

- Cleans the Jenkins workspace before starting a new build.
- Removes previous build artifacts and temporary files.
- Ensures a clean execution environment.

### 2. Source Code Checkout

- Retrieves the application source code from GitHub.
- Uses Git for version control and source code management.
- Checks out the latest code from the main branch.

### 3. SonarQube Code Analysis

- Integrates SonarQube with Jenkins.
- Performs static code analysis.
- Identifies code quality issues and potential vulnerabilities.
- Generates code analysis results.

### 4. Quality Gate

- Integrates SonarQube Quality Gate with Jenkins.
- Evaluates the code analysis results.
- Provides visibility into code quality before proceeding with subsequent stages.

### 5. Install Dependencies

- Uses Node.js and npm to manage application dependencies.
- Installs the required packages.
- Prepares the application for containerization.

### 6. OWASP Dependency-Check

- Integrates OWASP Dependency-Check into the Jenkins pipeline.
- Scans project dependencies for known vulnerabilities.
- Generates a dependency vulnerability report.
- Publishes the scan report in Jenkins.

### 7. Trivy Filesystem Scan

- Uses Trivy to scan the application filesystem.
- Identifies known vulnerabilities and exposed secrets.
- Generates security scanning results.

### 8. Docker Build & Push

- Builds a Docker image using the application's Dockerfile.
- Tags the image for Docker Hub.
- Authenticates with Docker Hub using Jenkins credentials.
- Pushes the generated image to the Docker Hub repository.

Docker Image:

```text
supreme91/bms:latest
```

### 9. Deploy to Amazon EKS

- Configures AWS authentication.
- Updates the Kubernetes configuration using AWS CLI.
- Connects Jenkins to the Amazon EKS cluster.
- Applies Kubernetes deployment and service manifests.
- Verifies the deployment using kubectl commands.

### 10. Email Notifications

- Integrates Jenkins Email Extension.
- Sends pipeline execution details through email.
- Provides build status, build number, and Jenkins build URL.
- Attaches relevant security scan reports.

## ☸️ Kubernetes Deployment

The application is deployed on Amazon Elastic Kubernetes Service (EKS).

The project uses Kubernetes YAML manifests to manage application deployment and external access.

**Deployment Configuration:**

- Kubernetes Deployment: `deployment.yml`
- Kubernetes Service: `service.yml`
- Deployment replicas: 2
- Container port: 3000
- Service type: LoadBalancer
- Service port: 80

The Kubernetes Deployment manages application pods, while the LoadBalancer service provides external access to the application.

**AWS EKS Configuration:**

| Configuration       | Value                             |
| ------------------- | --------------------------------- |
| Cluster Name        | sagar-eks                         |
| AWS Region          | us-east-1                         |
| Kubernetes Platform | Amazon EKS                        |
| Container Runtime   | Docker-compatible container image |
| Deployment Tool     | kubectl                           |
| Cluster Management  | eksctl                            |

## 📊 Monitoring and Observability

Monitoring is an important component of this project.

Prometheus and Grafana are used as the monitoring and visualization technologies.

**Prometheus**

- Collects infrastructure and system metrics.
- Provides a metrics collection and monitoring platform.
- Supports monitoring through configured scrape targets.

**Grafana**

- Provides dashboards for monitoring metrics.
- Visualizes data collected from configured data sources.
- Helps analyze infrastructure performance and resource utilization.

## 🔐 Security Implementation

Security is integrated into multiple stages of the CI/CD pipeline.

| Security Tool          | Purpose                                          |
| ---------------------- | ------------------------------------------------ |
| SonarQube              | Static code quality and security analysis        |
| OWASP Dependency-Check | Dependency vulnerability detection               |
| Trivy                  | Filesystem vulnerability and secret scanning     |
| Jenkins Credentials    | Secure management of pipeline credentials        |
| AWS IAM                | Identity and access management for AWS resources |

The objective is to identify potential security issues early in the application delivery lifecycle.

## 📂 Repository Structure

```text
BookMyShow-Devops-Project/
│
├── bookmyshow-app/
│   ├── Dockerfile
│   ├── package.json
│   └── Application Source Code
│
├── Jenkinsfile1
│
├── Jenkinsfile2
│
├── deployment.yml
│
├── service.yml
│
├── README.md
│
└── BMS-Document.txt
```

**Important files:**

| File             | Description                                     |
| ---------------- | ----------------------------------------------- |
| `Jenkinsfile1`   | Jenkins pipeline without Kubernetes deployment  |
| `Jenkinsfile2`   | Jenkins pipeline with Amazon EKS deployment     |
| `deployment.yml` | Kubernetes application deployment configuration |
| `service.yml`    | Kubernetes LoadBalancer service configuration   |
| `Dockerfile`     | Application containerization instructions       |
| `README.md`      | Project documentation                           |

## 🚀 Key Features

- End-to-end CI/CD automation using Jenkins.
- Automated source code checkout from GitHub.
- Static code analysis using SonarQube.
- Automated dependency vulnerability scanning.
- Filesystem security scanning using Trivy.
- Docker image creation and publishing.
- Kubernetes-based application deployment.
- AWS EKS cluster integration.
- External application access through AWS Load Balancer.
- Jenkins email notifications.
- Infrastructure monitoring using Prometheus and Grafana.

## 💡 Skills Demonstrated

Through this project, I gained practical experience in:

- CI/CD pipeline development and automation.
- Jenkins pipeline configuration and troubleshooting.
- Git and GitHub integration.
- Docker image creation and management.
- SonarQube integration with Jenkins.
- Vulnerability assessment using OWASP and Trivy.
- AWS infrastructure and IAM integration.
- Amazon EKS cluster management.
- Kubernetes Deployments and Services.
- Monitoring concepts using Prometheus and Grafana.
- Linux administration and troubleshooting.
- DevSecOps practices and automated deployment workflows.

## 🔮 Future Enhancements

- Implement Helm charts for Kubernetes deployments.
- Introduce Kubernetes Horizontal Pod Autoscaling.
- Implement centralized logging.
- Integrate additional container image security policies.
- Implement GitOps-based deployment using Argo CD.
- Improve Kubernetes resource monitoring and alerting.

## 👨‍💻 Author

**Sagar Babu**

DevOps Engineer | AWS | Jenkins | Docker | Kubernetes | CI/CD | DevSecOps

GitHub: [sagarbabu-m](https://github.com/sagarbabu-m)

Project Repository: [BookMyShow-Devops-Project](https://github.com/sagarbabu-m/BookMyShow-Devops-Project)

---

⭐ If you find this project interesting, consider giving the repository a star!

**Thank you for visiting my project!**
