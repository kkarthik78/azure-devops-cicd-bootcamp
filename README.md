# Azure DevOps CI/CD Pipeline with Docker, ACR and AKS

## Project Overview

This project demonstrates an end-to-end CI/CD pipeline for an ASP.NET Core web application using Azure DevOps, Docker, Azure Container Registry and Azure Kubernetes Service.

The pipeline automatically builds the application, creates a Docker image, pushes the image to Azure Container Registry and deploys the application to Azure Kubernetes Service whenever changes are pushed to the main branch in GitHub.

## Architecture

```text
Developer
    |
    | git push
    v
GitHub Repository
    |
    | Webhook trigger
    v
Azure DevOps Pipeline
    |
    | Build Docker image
    v
Azure Container Registry
    |
    | Pull image
    v
Azure Kubernetes Service
    |
    v
Kubernetes Deployment
    |
    v
LoadBalancer Service
    |
    v
ASP.NET Core Application