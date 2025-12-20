.# Status of Deployment

Local: `http://0.0.0.0:3000/`

Test Server: `16.171.44.79:3000`

Test Server Grafana: `16.171.44.79:3001`

Production Server: `13.60.88.202:3000`

Production Server Grafana: `13.60.88.202:3001`

Neo4j Server: `13.60.235.0:7474` -> Connected to the Production Server PostgreSQL

## Deployment Architecture

Connect the dots project designed as microservice architecture using Docker with the following components:

Core Services:

- Backend API: Django REST API with Gunicorn (Python 3.13.3)
- Frontend: React application served via Nginx (Node 22)
- Database: PostgreSQL 16 Alpine
- Graph Database: Neo4j 5.15.0 (for graph visualization)
- Analytics: Grafana (latest) for monitoring and analytics dashboards

## Deployment Environments

This project contains 3 different deployment configurations based on the deployment purpose

1. Development Environment (Local Usage)
- Local development setup
- Includes all services including Neo4j
- API accessible at localhost:8000
- Frontend at localhost:3000
- Grafana at localhost:3001
- Neo4j at localhost:7474

1. Staging/Development Server 
- Deployed to AWS EC2 (IP: 16.171.44.79:3000)
- Automated deployment triggered on push to develop branch
- Same port configuration as dev environment

1. Production Server
- Deployed to AWS EC2 (IP:13.60.88.202:3000)
- Automated deployment triggered on push to main branch
- Uses Neo4j from AWS EC2 (IP:13.60.235.0:7474)

## Automated Deployment

The project has an **automated deployment pipeline** using GitHub Actions:


<img width="935" height="771" alt="Screenshot from 2025-12-20 12-27-51" src="https://github.com/user-attachments/assets/b2396981-df41-4d9c-9a1e-4ca3f4050576" />

<img width="921" height="810" alt="Screenshot from 2025-12-20 12-29-05" src="https://github.com/user-attachments/assets/a689c2da-4747-45cf-b780-a021f4645220" />


### Web Application CI/CD

- Feature Branches:
    - Automated testing on pull requests
    - Test results published to GitHub PR comments
    - Automated unit testing
- Develop Branch:
    - Runs full test suite (backend unit tests, linting, health checks)
    - Auto-deploys to staging EC2 on successful push
    - Security group management with IP whitelisting
    - Test results published to GitHub PR comments
    - Automated unit testing
- Main Branch:
    - Runs full test suite
    - Auto-deploys to production EC2 on successful push
    - Separate production environment
    - Security group management with IP whitelisting
    - Test results published to GitHub PR comments
    - Automated unit testing

### Mobile Application CI/CD

- Android APK builds using Gradle
- Automated unit testing
- APK artifacts generated with naming convention: {issue-number}-{commit-SHA}-beta.apk
- Separate workflows for feature, develop, and main branches
- Test results published to GitHub PR comments

## Deployment Process

### **Automated Deployment Steps:**

- GitHub Actions whitelists runner IP in AWS security group
- SSH into EC2 instance
- Clone/pull latest code from respective branch
- Copy environment variables from secure location
- Execute docker compose up -d --build with appropriate compose file
- Remove runner IP from security group

### Manual Deployment:

Simple bash script `deploy.sh` available for manual deployments
Pulls latest code, rebuilds containers, and runs migrations

## Current Deployment Status:

### Fully Operational:

- Automated CI/CD pipeline for both web and mobile
- Multi-environment deployment (dev/staging/production)
- Containerized architecture with health checks
- Monitoring and analytics infrastructure
- Database migration automation
- Automated unit testing & result reporting & code coverage checks