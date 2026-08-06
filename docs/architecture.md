# Azure DevOps CI/CD Architecture

## Project Objective

The objective of this project was to design and implement a complete Continuous Integration and Continuous Deployment (CI/CD) pipeline for an ASP.NET Core web application using Microsoft Azure services.

The project demonstrates the complete deployment lifecycle from source code commit through to deployment on Azure Kubernetes Service.

---

# Solution Components

## GitHub

Hosts the application source code.

Whenever code is pushed to the **main** branch, Azure DevOps automatically starts the pipeline.

---

## Azure DevOps

Azure DevOps orchestrates the CI/CD pipeline.

Responsibilities include:

- Restoring dependencies
- Building the application
- Building the Docker image
- Pushing the image to Azure Container Registry
- Deploying the application to Azure Kubernetes Service

---

## Azure Container Registry (ACR)

Azure Container Registry stores Docker images securely.

Each build produces:

- Version-specific image
- latest image

AKS retrieves the required image during deployment.

---

## Azure Kubernetes Service (AKS)

AKS hosts the Employee Portal application.

The deployment is managed using Kubernetes Deployment and Service resources.

---

## Kubernetes Deployment

The Deployment ensures the desired application state.

It provides:

- Pod management
- Rolling updates
- Automatic pod replacement

---

## Kubernetes LoadBalancer Service

The LoadBalancer Service exposes the application externally and routes incoming requests to the running Pods.

---

# Deployment Flow

1. Developer commits code to GitHub.
2. Azure DevOps pipeline is triggered.
3. ASP.NET Core application is built.
4. Docker image is created.
5. Image is pushed to Azure Container Registry.
6. Azure DevOps authenticates with Azure.
7. Kubernetes Deployment is updated.
8. AKS pulls the latest image.
9. LoadBalancer exposes the application.

---

# Lessons Learned

This project provided practical experience with:

- Azure DevOps YAML Pipelines
- Docker containerisation
- Azure Container Registry
- Azure Kubernetes Service
- Kubernetes Deployments
- Kubernetes Services
- Git and GitHub
- Azure Resource Manager Service Connections
- CI/CD implementation
- Troubleshooting deployment issues

---

# Future Enhancements

Future improvements include:

- Helm Charts
- Azure Key Vault
- Azure Monitor
- Log Analytics
- Kubernetes Ingress
- HTTPS with TLS
- Horizontal Pod Autoscaler
- Infrastructure as Code using Terraform