# Azure DevOps CI/CD Pipeline with Docker, Azure Container Registry (ACR) and Azure Kubernetes Service (AKS)

## Project Overview

This project demonstrates an end-to-end Continuous Integration and Continuous Deployment (CI/CD) pipeline for an ASP.NET Core web application using **Azure DevOps**, **Docker**, **Azure Container Registry (ACR)** and **Azure Kubernetes Service (AKS)**.

The solution automatically builds the application, creates a Docker image, pushes the image to Azure Container Registry, and deploys the latest version to Azure Kubernetes Service whenever changes are pushed to the **main** branch.

This project was built to gain practical, hands-on experience with modern cloud-native application deployment and DevOps practices.

---
# Solution Architecture

![Azure DevOps CI/CD Architecture](docs/architecture.png)

---

# Deployment Flow

1. Developer pushes code to GitHub.
2. Azure DevOps Pipeline is triggered.
3. ASP.NET Core application is built.
4. Docker image is created.
5. Docker image is pushed to Azure Container Registry.
6. Azure DevOps authenticates to Azure.
7. Kubernetes Deployment is updated.
8. AKS pulls the latest container image.
9. Application becomes available through the LoadBalancer.

---

# Solution Architecture

```text
                Developer
                    │
              Git Push to GitHub
                    │
                    ▼
          GitHub Repository
                    │
                    ▼
          Azure DevOps Pipeline
     ┌──────────────────────────┐
     │        Build Stage       │
     │                          │
     │ • Restore Packages       │
     │ • Build Application      │
     │ • Build Docker Image     │
     │ • Push Image to ACR      │
     └─────────────┬────────────┘
                   │
                   ▼
      Azure Container Registry
                   │
           Pull Container Image
                   ▼
      Azure Kubernetes Service
     ┌──────────────────────────┐
     │ Kubernetes Deployment    │
     │ ReplicaSet               │
     │ Pods                     │
     └─────────────┬────────────┘
                   │
                   ▼
        Kubernetes LoadBalancer
                   │
                   ▼
      Employee Portal Web App
```

---

# Objectives

The goal of this project was to:

- Learn Azure DevOps YAML Pipelines
- Containerise an ASP.NET Core application
- Publish Docker images to Azure Container Registry
- Deploy workloads to Azure Kubernetes Service
- Understand Kubernetes Deployments and Services
- Gain practical CI/CD experience

---
# Skills Demonstrated

- Azure DevOps
- Docker
- Azure Kubernetes Service
- Azure Container Registry
- Kubernetes
- Git
- GitHub
- YAML Pipelines
- CI/CD
- Production-style deployments

---
# Technologies Used

- Microsoft Azure
- Azure DevOps
- Azure Kubernetes Service (AKS)
- Azure Container Registry (ACR)
- Docker
- Kubernetes
- Git
- GitHub
- YAML Pipelines
- ASP.NET Core
- PowerShell

---

# Repository Structure

```text
azure-devops-cicd-bootcamp
│
├── EmployeePortal
│   ├── Dockerfile
│   ├── EmployeePortal.csproj
│   ├── Program.cs
│   ├── Pages
│   ├── Properties
│   └── wwwroot
│
├── k8s
│   ├── deployment.yaml
│   └── service.yaml
│
├── azure-pipelines.yml
├── README.md
└── .gitignore
```

---

# CI/CD Pipeline Workflow

The Azure DevOps pipeline contains two stages.

## Stage 1 – Build

The Build stage performs the following tasks:

- Downloads the source code from GitHub
- Creates a Microsoft-hosted Ubuntu build agent
- Restores application dependencies
- Builds the ASP.NET Core application
- Creates a Docker image
- Tags the Docker image using the Azure DevOps Build ID
- Pushes the image to Azure Container Registry

Example image tags:

```text
employeeportal:15
employeeportal:latest
```

---

## Stage 2 – Deploy

The Deploy stage performs the following tasks:

- Connects to Azure using an Azure Resource Manager Service Connection
- Authenticates with Azure Kubernetes Service
- Deploys Kubernetes Deployment and Service manifests
- Pulls the latest image from Azure Container Registry
- Updates the running Kubernetes Pods
- Verifies a successful deployment

---

# Azure Resources Used

| Azure Resource | Purpose |
|----------------|---------|
| Azure DevOps | CI/CD Pipeline |
| Azure Container Registry | Stores Docker Images |
| Azure Kubernetes Service | Hosts the Application |
| Azure Resource Manager Service Connection | Authentication between Azure DevOps and Azure |
| Kubernetes LoadBalancer | Exposes the Application |

---

# Docker

The application is packaged using a multi-stage Docker build.

### Build Stage

- Restores NuGet packages
- Compiles the application
- Publishes the application

### Runtime Stage

- Uses the lightweight ASP.NET runtime image
- Copies published files
- Starts the Employee Portal application

---

# Kubernetes Deployment

The application is deployed to Azure Kubernetes Service using:

- Kubernetes Deployment
- Kubernetes Service
- LoadBalancer

The Deployment manages the Pods while the Service exposes the application externally.

---

# Features Demonstrated

- Azure DevOps YAML Pipelines
- Docker Containerisation
- Azure Container Registry
- Azure Kubernetes Service
- Kubernetes Deployments
- Kubernetes Services
- GitHub Integration
- Continuous Integration
- Continuous Deployment
- Cloud-native Application Deployment

---

# Troubleshooting Performed

During implementation, several real-world issues were encountered and resolved.

Examples include:

- Git merge conflicts during pipeline updates
- Docker image tagging issues
- Azure DevOps pipeline failures
- Azure authentication and service connection configuration
- Azure Container Registry image push validation
- Kubernetes deployment troubleshooting
- Kubernetes LoadBalancer configuration
- Azure CLI configuration
- YAML syntax validation
- Deployment verification

---

# Key Learning Outcomes

This project provided hands-on experience with:

- Building Azure DevOps YAML Pipelines
- Containerising ASP.NET Core applications using Docker
- Managing container images using Azure Container Registry
- Deploying applications to Azure Kubernetes Service
- Creating Kubernetes Deployments
- Creating Kubernetes Services
- Working with GitHub repositories
- Understanding Continuous Integration
- Understanding Continuous Deployment
- Troubleshooting deployment failures
- Managing cloud-native application deployments

---

# Future Improvements

Future enhancements planned for this project include:

- Helm Charts
- Azure Key Vault Integration
- Kubernetes Ingress Controller
- HTTPS / TLS
- Azure Monitor
- Log Analytics
- Horizontal Pod Autoscaler
- Multi-environment deployments (Dev / Test / Production)
- Deployment Approvals
- Infrastructure as Code (Terraform)

---

# Screenshots

The following screenshots will be added to demonstrate the deployment process.

- Azure DevOps Pipeline
- Azure Container Registry
- Azure Kubernetes Service
- Kubernetes Pods
- Kubernetes Services
- Employee Portal Application

---

# About This Project

This project was completed as part of my cloud engineering learning journey to strengthen my Azure DevOps, Kubernetes and cloud deployment skills.

The focus was on understanding the complete deployment lifecycle rather than simply following tutorials, including troubleshooting real deployment issues and successfully deploying an application into Azure Kubernetes Service.

---

# Author

**Karthikeyan Kirubanandam**

Senior Application Support Engineer | Azure | AWS | CI/CD

Melbourne, Australia

GitHub:
https://github.com/kkarthik78

LinkedIn:
www.linkedin.com/in/karthikeyankiruba
