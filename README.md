# 🖤 EVENTS.TECH

> A modern event management platform built with **Java Spring Boot**, **PostgreSQL**, and **AWS**.

---

## 🧠 Overview

**Events.Tech** is a complete backend application designed to manage, organize, and publish events efficiently.
It provides a modern API that allows you to create, list, filter, and manage events, with support for image uploads, date filtering, and search by city or state (UF).

The system follows RESTful principles, uses Spring Boot for backend business logic, and integrates with AWS S3 exclusively for image storage.

---

## 🛠️ Tech Stack

| Layer | Technology |
|:------|:------------|
| Language | **Java 17+** |
| Framework | **Spring Boot 3** |
| Database | **PostgreSQL** |
| Cloud | **AWS S3** (image upload & storage) |
| Build Tool | **Maven** |
| Security | **Spring Security** |
| ORM | **Spring Data JPA / Hibernate** |
---

## ⚙️ Installation

### 1️⃣ Clone the repository
```bash
git clone https://github.com/gersonlamela/Events-Tech-JAVA-SPRING-POSTGRES-AWS.git
cd Events-Tech-JAVA-SPRING-POSTGRES-AWS
```

### 2️⃣ Configure your database
Update the `application.properties` file:
```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/eventsdb
spring.datasource.username=postgres
spring.datasource.password=yourpassword
```

### 3️⃣ AWS Credentials (optional)
If you use AWS S3 for image uploads, configure your credentials in the environment variables or `application.properties`:
```properties
aws.accessKey=YOUR_ACCESS_KEY
aws.secretKey=YOUR_SECRET_KEY
aws.s3.bucket=your-bucket-name
```

### 4️⃣ Run the project
```bash
mvn spring-boot:run
```

Server will start at:
```
http://localhost:8080
```

---

## 📁 Folder Structure

```
Events-Tech-JAVA-SPRING-POSTGRES-AWS/
│
├── src/
│   ├── main/
│   │   ├── java/com/eventstech/api/
│   │   │   ├── controller/        # REST Controllers
│   │   │   ├── domain/            # Entities and DTOs
│   │   │   ├── repository/        # JPA Repositories
│   │   │   ├── service/           # Business logic
│   │   │   └── EventstechApi.java # Spring Boot main class
│   │   └── resources/
│   │       ├── application.properties
│   │       └── static/ (if any)
│   └── test/
│       └── ... (unit tests)
│
├── pom.xml                         # Maven configuration
└── README.md
```

---

## 🧩 Main Features

✅ Create and manage events  
✅ Upload and serve event images via AWS S3  
✅ Filter events by title, city, state (UF), and date range  
✅ Pagination and sorting support  
✅ RESTful API design  
✅ DTO-based request and response models  
✅ Flyway database migrations (optional)

---

## 🚀 API Endpoints (examples)

| Method | Endpoint | Description |
|:--------|:----------|:-------------|
| `POST` | `/events` | Create a new event |
| `GET` | `/events` | List all events |
| `GET` | `/events/filter` | Filter by title, city, or date |
| `GET` | `/events/{id}` | Get event by ID |

---

## 🧱 Example Request (Create Event)

```json
POST /events
{
  "title": "Tech Meetup 2025",
  "description": "A networking event for developers.",
  "city": "Porto",
  "uf": "PT",
  "date": "2025-12-05T18:00:00",
  "eventUrl": "https://techmeetup.com",
  "image": "base64EncodedImage"
}
```

---

## 💾 Example Response

```json
{
  "id": "f8c7d2f9-34b8-4d8a-8a89-3e0db91e9a9a",
  "title": "Tech Meetup 2025",
  "city": "Porto",
  "uf": "PT",
  "date": "2025-12-05T18:00:00",
  "description": "A networking event for developers.",
  "eventUrl": "https://techmeetup.com",
  "imgUrl": "https://s3.amazonaws.com/bucket/image.png"
}
```

---

## 🧑‍💻 Author

**Gerson Lamela**  
🎓 Multimedia Engineer  
💼 Software Developer passionate about modern backend systems.  
🌐 [GitHub Profile](https://github.com/gersonlamela)

---

## 🪪 License

This project is licensed under the **MIT License**.  
Feel free to use, modify, and distribute it as long as proper credit is given.

---

> Built with ❤️ by [Gerson Lamela](https://github.com/gersonlamela)
