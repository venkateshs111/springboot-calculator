# Spring Boot Calculator with Azure DevOps + Docker

## Run in VS Code

### Build Project

mvn clean package

### Run Application

mvn spring-boot:run

Application URL:
http://localhost:8080

## Calculator APIs

Add:
http://localhost:8080/add?a=10&b=5

Subtract:
http://localhost:8080/subtract?a=10&b=5

Multiply:
http://localhost:8080/multiply?a=10&b=5

Divide:
http://localhost:8080/divide?a=10&b=5

## Docker Build

docker build -t calculator-dev .

docker run -p 8080:8080 calculator-dev

## Development Deployment

docker-compose -f docker-compose-dev.yml up --build

## Production Deployment

1. Pull image from DockerHub

docker pull YOUR_DOCKERHUB_USERNAME/calculator-app:latest

2. Run container

docker-compose -f docker-compose-prod.yml up -d

## Azure DevOps

Pipeline file:
azure-pipelines.yml

Pipeline automatically:
- Builds Maven project
- Creates Docker image
- Pushes image to DockerHub
