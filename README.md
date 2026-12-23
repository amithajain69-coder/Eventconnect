# Eventconnect
Full-stack event organiser marketplace built with React, TypeScript, Python, FastAPI and PostgreSQL. Discover event organisers, explore packages and portfolios, manage events and handle bookings.
# 🎉 EventConnect – Event Organiser Marketplace

**EventConnect** is a full-stack event organiser marketplace designed to connect customers with professional event organisers. The platform allows customers to discover event organisers, explore service packages, view portfolios, create events, and manage bookings through a centralized application.

Organisers can create profiles, showcase their work, manage event packages, and handle customer booking requests. Administrators can manage platform activities and oversee organiser verification.

The project aims to simplify event planning by bringing customers and event service providers together on one platform.

---

## 🎯 Project Objectives

- Build a centralized marketplace for event organisers.
- Connect customers with professional event service providers.
- Allow organisers to showcase their services and portfolios.
- Provide package discovery and booking management.
- Implement secure user authentication and role-based access.
- Develop REST APIs for event and booking operations.
- Create a scalable foundation for future cloud deployment.

---

## ✨ Key Features

### 👤 User Authentication and Management

- User registration and login.
- JWT-based authentication.
- Password hashing for secure password storage.
- Role-based user management.
- Support for Customer, Organiser, and Admin roles.
- Authenticated user profile access.

### 🎊 Customer Features

- Discover event organisers.
- Browse organiser profiles.
- Explore available event packages.
- View organiser portfolios.
- Create and manage personal events.
- Submit booking requests to organisers.
- View booking information.
- Cancel bookings where permitted.
- Track booking status.

### 🏢 Organiser Features

- Create and manage organiser profiles.
- Submit profiles for administrator approval.
- Manage organiser verification status.
- Create and manage event packages.
- Add portfolio items, including images and videos.
- View received booking requests.
- Accept or reject customer bookings.
- Manage booking status.

### 🛡️ Admin Features

- Manage administrative access.
- Verify and approve organiser profiles.
- Control organiser verification status.
- Support marketplace administration.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| FastAPI | REST API development |
| React.js | Frontend development |
| TypeScript | Frontend programming |
| PostgreSQL | Relational database |
| SQLAlchemy | ORM and database operations |
| Pydantic | Data validation |
| JWT | Authentication |
| Argon2 | Password hashing |
| Vite | Frontend development and build tooling |
| Docker | PostgreSQL containerization |
| Git & GitHub | Version control |

---

## 🏗️ System Architecture

```text
                 EVENTCONNECT
                       |
             +---------+---------+
             |                   |
             v                   v
        REACT FRONTEND       FASTAPI BACKEND
         TYPESCRIPT           PYTHON
                                  |
                    +-------------+-------------+
                    |             |             |
                    v             v             v
                AUTHENTICATION  ORGANISERS    EVENTS
                    |             |             |
                    v             v             v
                  USERS        PACKAGES      BOOKINGS
                                  |
                                  v
                              PORTFOLIO
                                  |
                                  v
                             SQLALCHEMY
                                  |
                                  v
                              POSTGRESQL
```

---

## 📂 Project Structure

```text
EventConnect/
│
├── backend/
│   ├── routers/
│   │   ├── users.py
│   │   ├── organisers.py
│   │   ├── packages.py
│   │   ├── events.py
│   │   ├── portfolio.py
│   │   └── bookings.py
│   │
│   ├── scripts/
│   │   └── create_admin.py
│   │
│   ├── models/
│   ├── schemas/
│   ├── uploads/
│   ├── main.py
│   ├── database.py
│   ├── auth.py
│   ├── requirements.txt
│   └── .env
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── index.html
│
├── docs/
│
└── README.md
```

*The structure above provides a high-level overview; individual model and schema filenames may vary with the implementation.*

---

## 🚀 Getting Started

### Prerequisites

Make sure the following tools are installed:

- Python 3.12 or later.
- Node.js and npm.
- PostgreSQL 16.
- Docker Desktop.
- Git.
- Visual Studio Code (recommended).

### 1. Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd eventconnect
```

Replace `YOUR_REPOSITORY_URL` with your actual GitHub repository URL.

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python3 -m venv .venv
```

Activate the virtual environment:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure your environment variables in the `.env` file, including your PostgreSQL connection URL and JWT secret key.

### 3. Database Setup

Start the PostgreSQL database using Docker Compose from the project root, if the Compose configuration is included:

```bash
docker compose up -d
```

Ensure that the database credentials and connection URL match your local configuration.

### 4. Start the Backend Server

From the backend directory:

```bash
uvicorn main:app --reload
```

Backend API:

```text
http://localhost:8000
```

Interactive API documentation:

```text
http://localhost:8000/docs
```

### 5. Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

Frontend application:

```text
http://localhost:5173
```

---

## 🔗 Backend API Modules

The backend uses FastAPI to provide RESTful API endpoints.

| Module | Functionality |
|---|---|
| Users | Registration, login, authentication and user management |
| Organisers | Organiser profiles and verification |
| Packages | Event service package management |
| Portfolio | Organiser images and video portfolio |
| Events | Event creation and management |
| Bookings | Booking requests and status management |

Interactive API documentation is available through FastAPI Swagger UI at `/docs`.

---

## 🔐 Security Features

- JWT-based authentication.
- Password hashing using Argon2.
- Role-based access control.
- Protected API endpoints.
- Input validation using Pydantic.
- Database-backed user management.

---

## 📊 Development Status

### ✅ Implemented Backend Features

- User registration and login.
- JWT authentication.
- Customer, organiser, and admin roles.
- Organiser profile management.
- Organiser approval and verification.
- Event package management.
- Portfolio management.
- Event creation, retrieval, updating, and deletion.
- Booking creation and retrieval.
- Booking cancellation.
- Booking acceptance and rejection.
- PostgreSQL database integration.
- FastAPI interactive API documentation.

### 🚧 Further Development

- Complete frontend integration with all backend APIs.
- Advanced search and filtering.
- Payment gateway integration.
- Email and booking notifications.
- Customer reviews and ratings.
- Advanced admin dashboard.
- Automated backend and frontend testing.
- Docker-based application deployment.
- GitHub Actions CI/CD pipeline.
- AWS cloud deployment.
- Infrastructure automation using Terraform.

---

## ☁️ Future Cloud & DevOps Enhancements

The project can be extended with the following technologies:

| Technology | Planned Implementation |
|---|---|
| Docker | Containerize frontend and backend |
| GitHub Actions | Automated CI/CD pipeline |
| AWS EC2 | Application hosting |
| AWS S3 | Portfolio media storage |
| AWS RDS | Managed PostgreSQL database |
| Terraform | Infrastructure as Code |
| Nginx | Reverse proxy and web serving |
| Prometheus | Application monitoring |
| Grafana | Monitoring dashboards |

---

## 🎯 Expected Outcome

EventConnect aims to provide a convenient and reliable platform for customers to discover event organisers, compare packages, explore portfolios, and manage event bookings.

It also provides organisers with tools to showcase their services, manage customer requests, and grow their businesses through an online marketplace.

---

## 👩‍💻 Developer

**Amitha**

Master of Computer Applications (MCA)  
Specialization: Cloud Computing and DevOps

**Technical Interests:**

- Python Development
- Full-Stack Development
- REST API Development
- Database Management
- Cloud Computing
- DevOps Engineering

---

## 📌 Project Status

**Backend Development: Core Features Implemented**

Frontend integration and advanced features are ongoing development activities. The project will continue to evolve with additional functionality, testing, cloud infrastructure, and DevOps automation.

---

⭐ If you find this project interesting, consider giving the repository a star!
