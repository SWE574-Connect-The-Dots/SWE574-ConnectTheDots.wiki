1. System Overview

1.1 Purpose


2.2 System Architecture

2.1 High Level System Architecture

<img width="477" height="523" alt="Screenshot from 2025-12-20 12-48-10" src="https://github.com/user-attachments/assets/2174032e-112c-4a11-a15b-df1e147aa53f" />

2.2 Component Breakdown
2.2.1 Frontend Layer

* Web Application: React 19.0.0 with modern hooks
* Mobile Application: Kotlin with Jetpack Compose
* State Management: Context API (Web), StateFlow (Mobile)
* Routing: React Router v7 (Web), Jetpack Navigation (Mobile)

2.2.2 Backend Layer
* Framework: Django 5.1.7 with Django REST Framework 3.15.2
* WSGI Server: Gunicorn 23.0.0
* Authentication: JWT (djangorestframework_simplejwt 5.5.0)
* API Documentation: drf-spectacular 0.27.2

2.2.3 Data Layer
* Relational Database: PostgreSQL 16-alpine
* Graph Database: Neo4j 5.15.0
* Analytics: Grafana (latest)

3. Technology Stack
3.1 Web Frontend

| Component              | Technology          | Version |
|------------------------|---------------------|---------|
| Framework              | React               | 19.0.0  |
| Build Tool             | Vite                | 6.2.0   |
| HTTP Client            | Axios               | 1.8.2   |
| Routing                | React Router DOM    | 7.3.0   |
| Graph Visualization    | ReactFlow           | 11.11.4 |
| Map Integration        | React Leaflet       | 4.2.1   |
| Internationalization   | i18next             | 25.6.0  |
| Testing                | Vitest              | 3.0.9   |

3.2 Mobile Application

| Component              | Technology                     | Version |
|------------------------|--------------------------------|---------|
| Language               | Kotlin                         | 1.9.0+  |
| UI Framework           | Jetpack Compose                | Latest  |
| Dependency Injection   | Hilt                           | Latest  |
| Architecture           | Clean Architecture + MVVM      | -       |
| HTTP Client            | Retrofit                       | Latest  |
| Min SDK                | 26 (Android 8.0)               | -       |
| Target SDK             | 36                             | -       |

3.3 Backend

| Component           | Technology              | Version |
|---------------------|-------------------------|---------|
| Language            | Python                  | 3.13.3  |
| Framework           | Django                  | 5.1.7   |
| REST Framework      | Django REST Framework   | 3.15.2  |
| Database Driver     | psycopg2-binary         | 2.9.10  |
| Neo4j Driver        | neo4j                   | 5.15.0+ |
| AI Integration      | google-generativeai     | 0.8.3   |
| WSGI Server         | Gunicorn                | 23.0.0  |


3.4 Infrastructure
| Component          | Technology       | Version |
|--------------------|------------------|---------|
| Containerization   | Docker           | Latest  |
| Orchestration      | Docker Compose   | 3.3     |
| Reverse Proxy      | Nginx            | 1.28-alpine |
| Database           | PostgreSQL       | 16-alpine  |
| Graph Database     | Neo4j            | 5.15.0  |
| Analytics          | Grafana          | Latest  |
| Cloud Provider     | AWS EC2          | -       |





