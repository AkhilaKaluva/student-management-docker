**Student Management System (Dockerized Spring Boot + PostgreSQL)**
📌 **Overview**

This is a containerized Student Management System built using Spring Boot, PostgreSQL, Docker, and Docker Compose.
It demonstrates a real-world backend deployment with multi-container architecture.

🚀 **Features**
Add, update, delete, and view students (CRUD operations)
RESTful APIs using Spring Boot
PostgreSQL database integration
Dockerized application
Multi-container setup using Docker Compose
Service communication via Docker network

🛠️ **Tech Stack**
Java 17
Spring Boot
Spring Data JPA
PostgreSQL
Docker
Docker Compose

📂**Project Structure**
student-management-docker/
│
├── src/
│   └── main/
├── Dockerfile
├── docker-compose.yml
├── pom.xml
└── README.md

⚙️**How to Run the Project**
1️⃣ Clone the repository
git clone https://github.com/AkhilaKaluva/student-management-docker.git
cd student-management-docker
2️⃣ Build the project
mvn clean package
3️⃣ Build Docker image
docker build -t student-management-task4 .
4️⃣ Run using Docker Compose
docker-compose up

**API Endpoints**
Method	Endpoint	Description
GET	/api/students	Get all students
GET	/api/students/{id}	Get student by ID
POST	/api/students	Add new student
PUT	/api/students/{id}	Update student
DELETE	/api/students/{id}	Delete student

**Docker Architecture**
Spring Boot runs in a container on port 8080
PostgreSQL runs in a container on port 5432
Both containers communicate using Docker Compose network

**Learning Outcomes**
Learned Docker containerization
Understood microservice-style architecture
Integrated Spring Boot with PostgreSQL
Learned multi-container orchestration using Docker Compose
Practiced real-world deployment workflow

👨‍💻** Author**

Akhila Kaluva
