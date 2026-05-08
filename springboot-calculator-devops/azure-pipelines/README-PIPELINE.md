# Azure DevOps Pipeline Setup

## Steps

1. Push project to Azure Repos or GitHub
2. Create Azure DevOps Pipeline
3. Select existing azure-pipelines.yml
4. Create DockerHub Service Connection

Service Connection Name:
dockerhub-service-connection

## Pipeline Actions

- Build Spring Boot project
- Create Docker image
- Push image to DockerHub

DockerHub Image:
YOUR_DOCKERHUB_USERNAME/calculator-app:latest
