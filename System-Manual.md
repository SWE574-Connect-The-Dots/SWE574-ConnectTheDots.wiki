# 1. System Overview

## 1.1 Purpose


# 2 System Architecture

## 2.1 High Level System Architecture

<img width="477" height="523" alt="Screenshot from 2025-12-20 12-48-10" src="https://github.com/user-attachments/assets/2174032e-112c-4a11-a15b-df1e147aa53f" />

## 2.2 Component Breakdown
### 2.2.1 Frontend Layer

* Web Application: React 19.0.0 with modern hooks
* Mobile Application: Kotlin with Jetpack Compose
* State Management: Context API (Web), StateFlow (Mobile)
* Routing: React Router v7 (Web), Jetpack Navigation (Mobile)

### 2.2.2 Backend Layer
* Framework: Django 5.1.7 with Django REST Framework 3.15.2
* WSGI Server: Gunicorn 23.0.0
* Authentication: JWT (djangorestframework_simplejwt 5.5.0)
* API Documentation: drf-spectacular 0.27.2

### 2.2.3 Data Layer
* Relational Database: PostgreSQL 16-alpine
* Graph Database: Neo4j 5.15.0
* Analytics: Grafana (latest)

# 3. Technology Stack
## 3.1 Web Frontend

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

## 3.2 Mobile Application

| Component              | Technology                     | Version |
|------------------------|--------------------------------|---------|
| Language               | Kotlin                         | 1.9.0+  |
| UI Framework           | Jetpack Compose                | Latest  |
| Dependency Injection   | Hilt                           | Latest  |
| Architecture           | Clean Architecture + MVVM      | -       |
| HTTP Client            | Retrofit                       | Latest  |
| Min SDK                | 26 (Android 8.0)               | -       |
| Target SDK             | 36                             | -       |

## 3.3 Backend

| Component           | Technology              | Version |
|---------------------|-------------------------|---------|
| Language            | Python                  | 3.13.3  |
| Framework           | Django                  | 5.1.7   |
| REST Framework      | Django REST Framework   | 3.15.2  |
| Database Driver     | psycopg2-binary         | 2.9.10  |
| Neo4j Driver        | neo4j                   | 5.15.0+ |
| AI Integration      | google-generativeai     | 0.8.3   |
| WSGI Server         | Gunicorn                | 23.0.0  |


## 3.4 Infrastructure
| Component          | Technology       | Version |
|--------------------|------------------|---------|
| Containerization   | Docker           | Latest  |
| Orchestration      | Docker Compose   | 3.3     |
| Reverse Proxy      | Nginx            | 1.28-alpine |
| Database           | PostgreSQL       | 16-alpine  |
| Graph Database     | Neo4j            | 5.15.0  |
| Analytics          | Grafana          | Latest  |
| Cloud Provider     | AWS EC2          | -       |


# 4. System Requirements

## 4.1 Development Environment

Minimum Requirements:

* CPU: 4 cores
* RAM: 8 GB
* Storage: 20 GB free space
* OS: Linux, macOS, or Windows 10+

Software Prerequisites:

* Docker 20.10+
* Docker Compose 1.29+
* Git 2.30+
* Node.js 22+ (for frontend development)
* Python 3.13+ (for backend development)
* Android Studio (for mobile development)

## 4.2 Production Environment

Server Specifications:

* CPU: 2+ cores
* RAM: 4 GB minimum, 8 GB recommended
* Storage: 50 GB+ with SSD
* Network: Stable internet connection

Software Requirements:

* Docker Engine 20.10+
* Docker Compose 1.29+
* Ubuntu 20.04+ or compatible Linux distribution

## 4.3 Client Requirements

Web Browser:

* Chrome 90+
* Firefox 88+
* Safari 14+
* Edge 90+
* Mobile:

Mobile: 

* Android 8.0 (API 26) or higher
* 100 MB free storage
* Internet connection

# 5. Installation & Setup
## 5.1 Local Development Setup (Web)

Step 1: Clone Repository
```
git clone https://github.com/SWE574-Connect-The-Dots/SWE574-ConnectTheDots.git
cd SWE574-ConnectTheDots
```

Step 2:  Backend Configuration
```
cd backend
cp .env.docker.template .env

# Edit .env.docker with your credentials
nano .env
# or
vim .env
```
Copy and paste the following configurations to .env file
```
DJANGO_SECRET_KEY=your-secret-key-here
DJANGO_DEBUG=True
POSTGRES_USER=myuser
POSTGRES_PASSWORD=securepassword
POSTGRES_DB=mydb
POSTGRES_HOST=db
POSTGRES_PORT=5432
NEO4J_URI=bolt://neo4j:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=your-neo4j-password
GEMINI_API_KEY=your-gemini-api-key
```

Step 3: Start all services

```
cd ../infra
docker compose -f docker-compose.yaml up -d --build
docker compose -f docker-compose-neo4j.yaml up -d --build
```
Step 4: Verify all services

```
# Check running containers
docker ps

# Expected services:
# - api (port 8000)
# - db (port 5433)
# - frontend (port 3000)
# - neo4j (ports 7474, 7687)
# - grafana (port 3001)
```

Step 5: Access Applications

```
Web Frontend: http://localhost:3000
API Documentation: http://localhost:8000/api/schema/swagger-ui/
Neo4j Browser: http://localhost:7474 (neo4j/password)
Grafana: http://localhost:3001 (admin/admin)
```
## 5.2 Local Development Setup (Mobile)

Step 1: Open in Android Studio

```
cd mobile
# Open this directory in Android Studio
```

Step 2: Configure Build Variants

```
Development: Uses staging API (16.171.44.79) (development server api on AWS EC2)
Production: Uses production API (13.60.88.202) (production server api on AWS EC2)
```

Step 3: Build and Run

```
# Debug build
./gradlew :app:assembleProductionDebug

# Run tests
./gradlew :app:testProductionDebugUnitTest
```
# 6. System Configuration
## 6.1 Database Configuration

Postgresql Settings
```
# backend/backend/settings.py
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': os.getenv('POSTGRES_DB'),
        'USER': os.getenv('POSTGRES_USER'),
        'PASSWORD': os.getenv('POSTGRES_PASSWORD'),
        'HOST': os.getenv('POSTGRES_HOST'),
        'PORT': os.getenv('POSTGRES_PORT', 5432),
    }
}
```
Neo4j Configuration

```
NEO4J_URI = os.getenv('NEO4J_URI', 'bolt://neo4j:7687')
NEO4J_USER = os.getenv('NEO4J_USER', 'neo4j')
NEO4J_PASSWORD = os.getenv('NEO4J_PASSWORD')
```

CORS Configuration

```
CORS_ALLOW_ALL_ORIGINS = True  # Development only

CORS_ALLOWED_ORIGINS = [
    "http://localhost:3000",
    "http://54.163.77.79:3000",
    "http://16.171.44.79:3000",
]
```
Grafana Setup

```
# Run setup scripts
cd infra
python3 setup_grafana_dashboard_user.py
python3 setup_grafana_dashboard_space.py
python3 setup_grafana_dashboard_node.py
python3 setup_grafana_cards_analytics.py
```
