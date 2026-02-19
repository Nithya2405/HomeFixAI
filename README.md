<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Syne&weight=700&size=40&pause=1000&color=F97316&center=true&vCenter=true&width=600&lines=🔧+HomeFix+AI;Smart+Home+Services;Powered+by+Spring+Boot+%2B+AI" alt="Typing SVG" />

<br/>

<p align="center">
  <strong>An AI-powered home services platform that matches you with the best verified technicians — instantly.</strong><br/>
  Real-time tracking · Smart pricing · AI worker assignment · Beautiful UI
</p>

<br/>

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.0-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Java](https://img.shields.io/badge/Java-21-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-JPA-59666C?style=for-the-badge&logo=hibernate&logoColor=white)
![Security](https://img.shields.io/badge/Spring%20Security-Enabled-6DB33F?style=for-the-badge&logo=springsecurity&logoColor=white)

<br/>

![License](https://img.shields.io/badge/License-MIT-F97316?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-22C55E?style=flat-square)
![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-38BDF8?style=flat-square)

</div>

---

## 📋 Table of Contents

- [✨ Features](#-features)
- [🏗️ Project Structure](#️-project-structure)
- [🔄 How It Works](#-how-it-works)
- [🔌 API Endpoints](#-api-endpoints)
- [🗃️ Database Schema](#️-database-schema)
- [🚀 Getting Started](#-getting-started)
- [🖥️ Frontend UI](#️-frontend-ui)
- [🤖 AI Services](#-ai-services)
- [📸 Screenshots](#-screenshots)
- [🛠️ Tech Stack](#️-tech-stack)
- [🤝 Contributing](#-contributing)

---

## ✨ Features

| Feature | Description |
|---|---|
| 🤖 **AI Worker Assignment** | Scores workers by rating (40%), experience (30%), and completed jobs (30%) to find the best match |
| 💰 **Smart Price Prediction** | Estimates cost dynamically based on service type, worker experience, day of week & job complexity |
| 📍 **Real-Time Tracking** | Live worker location updates with GPS coordinates and ETA |
| 🔐 **Secure Auth** | BCrypt-hashed passwords with Spring Security |
| 📋 **Booking Management** | Full booking lifecycle — create, assign, track, complete, rate |
| ⭐ **Worker Rating System** | Rolling average rating updates after each completed job |
| 🌐 **REST API** | Clean RESTful API with CORS support for any frontend |
| 💻 **Built-in Frontend** | Beautiful dark-themed UI served directly from Spring Boot |

---

## 🏗️ Project Structure

```
HomeFixAI/
├── 📁 src/main/java/com/homefix/
│   │
│   ├── 🚀 HomeFixAiApplication.java        # Entry point
│   │
│   ├── 📁 config/
│   │   └── WebConfig.java                  # Security & CORS config
│   │
│   ├── 📁 controller/                      # REST API layer
│   │   ├── BookingController.java          # POST /api/bookings, GET /api/bookings/{id}
│   │   ├── UserController.java             # POST /api/users/register, /login
│   │   ├── WorkerController.java           # GET /api/workers, POST /api/workers
│   │   └── TrackingController.java         # GET /api/tracking/{bookingId}
│   │
│   ├── 📁 model/                           # JPA Entities → Database Tables
│   │   ├── User.java                       # → users table
│   │   ├── Worker.java                     # → workers table
│   │   ├── Booking.java                    # → bookings table
│   │   ├── Tracking.java                   # → tracking table
│   │   └── ServiceType.java                # Enum: PLUMBER, ELECTRICIAN, etc.
│   │
│   ├── 📁 repository/                      # JPA Data Access Layer
│   │   ├── UserRepository.java
│   │   ├── WorkerRepository.java
│   │   ├── BookingRepository.java
│   │   └── TrackingRepository.java
│   │
│   ├── 📁 service/                         # Business Logic & AI
│   │   ├── BookingService.java             # Booking orchestration
│   │   ├── WorkerAssignmentService.java    # 🤖 AI worker scoring & assignment
│   │   ├── PricePredictionService.java     # 🤖 AI price estimation
│   │   └── TrackingService.java            # Real-time tracking logic
│   │
│   └── 📁 dto/
│       ├── BookingRequest.java             # Input validation
│       └── BookingResponse.java            # API response model
│
├── 📁 src/main/resources/
│   ├── application.properties              # DB & server config
│   └── static/
│       └── index.html                      # 💻 Full frontend UI
│
└── pom.xml                                 # Maven dependencies
```

---

## 🔄 How It Works

```
👤 User opens HomeFix AI
         │
         ▼
   🔐 Register / Login
         │
         ▼
   🔧 Select Service Type
   (Plumber, Electrician, Carpenter...)
         │
         ▼
   📅 Enter Date, Address & Description
         │
         ▼
   🤖 AI Assignment Engine
   ┌─────────────────────────────────┐
   │  Score = Rating×0.4             │
   │        + Experience×0.3         │
   │        + Jobs Completed×0.3     │
   │  → Picks BEST available worker  │
   └─────────────────────────────────┘
         │
         ▼
   💰 AI Price Prediction
   ┌─────────────────────────────────┐
   │  Base Price                     │
   │  × Experience multiplier        │
   │  × Rating multiplier            │
   │  × Weekend surcharge (1.2x)     │
   │  × Description complexity       │
   └─────────────────────────────────┘
         │
         ▼
   ✅ Booking Confirmed + Worker Assigned
         │
         ▼
   📍 Real-Time Tracking
   (ASSIGNED → EN_ROUTE → ARRIVED → IN_PROGRESS → COMPLETED)
         │
         ▼
   ⭐ Rate Worker → Updates Rolling Average
```

---

## 🔌 API Endpoints

### 👤 Users
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/users/register` | Register a new user |
| `POST` | `/api/users/login` | Login with email & password |
| `GET` | `/api/users/{id}` | Get user profile |

### 📋 Bookings
| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/bookings` | Create a new booking (triggers AI assignment) |
| `GET` | `/api/bookings/{id}` | Get booking details |
| `GET` | `/api/bookings/user/{userId}` | Get all bookings for a user |
| `PUT` | `/api/bookings/{id}/status` | Update booking status |
| `POST` | `/api/bookings/{id}/rate` | Rate a worker after completion |
| `GET` | `/api/bookings/estimate?serviceType=PLUMBER` | Get AI price estimate |

### 👷 Workers
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/workers` | List all workers |
| `GET` | `/api/workers/{id}` | Get worker profile |
| `GET` | `/api/workers/service/{serviceType}` | Get best available workers by service |
| `POST` | `/api/workers` | Register a new worker |
| `PUT` | `/api/workers/{id}/availability` | Toggle worker availability |

### 📍 Tracking
| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/tracking/{bookingId}` | Get tracking info & status |
| `PUT` | `/api/tracking/{bookingId}/status` | Update worker status & ETA |
| `PUT` | `/api/tracking/{bookingId}/location` | Update worker GPS location |

---

## 🗃️ Database Schema

```sql
-- Auto-created by Hibernate on first run

users          → id, full_name, email, password, phone_number, city, created_at
workers        → id, full_name, email, specialization, experience_years,
                 rating, total_jobs, is_available, location_area, hourly_rate
bookings       → id, user_id*, worker_id*, service_type, service_address,
                 scheduled_date, estimated_price, status, worker_rating, feedback
tracking       → id, booking_id*, worker_latitude, worker_longitude,
                 current_status, estimated_arrival_minutes, last_updated

(* = foreign key)
```

**Booking Status Flow:**
```
PENDING → ASSIGNED → IN_PROGRESS → COMPLETED
                  ↘               ↗
                   CANCELLED ────
```

**Supported Services:**

| Service | Base Price | Max Price |
|---------|-----------|-----------|
| 🔧 Plumber | ₹300 | ₹800 |
| ⚡ Electrician | ₹250 | ₹700 |
| 🪚 Carpenter | ₹200 | ₹600 |
| 🎨 Painter | ₹150 | ₹500 |
| 🧹 Cleaner | ₹100 | ₹400 |
| ❄️ AC Technician | ₹350 | ₹900 |

---

## 🚀 Getting Started

### Prerequisites

- Java 21+
- Maven 3.8+
- MySQL 8.0+
- IntelliJ IDEA (recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/HomefixAI.git
cd HomefixAI
```

### 2. Set Up MySQL Database

```sql
CREATE DATABASE homefix_db;
```

> Hibernate will auto-create all tables on first run — no SQL scripts needed!

### 3. Configure application.properties

```properties
# src/main/resources/application.properties

spring.datasource.url=jdbc:mysql://localhost:3306/homefix_db?createDatabaseIfNotExist=true
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD   # ← Change this
spring.jpa.hibernate.ddl-auto=update
```

### 4. Run the Application

```bash
# Using Maven
mvn spring-boot:run

# Or in IntelliJ: Run → HomeFixAiApplication.java
```

### 5. Open in Browser

```
http://localhost:8080
```

That's it! 🎉 The full UI + API are live.

---

### 🧪 Quick API Test (curl)

```bash
# Register a user
curl -X POST http://localhost:8080/api/users/register \
  -H "Content-Type: application/json" \
  -d '{"fullName":"Rahul Kumar","email":"rahul@example.com","password":"pass123","phoneNumber":"9876543210","city":"Delhi"}'

# Create a booking
curl -X POST http://localhost:8080/api/bookings \
  -H "Content-Type: application/json" \
  -d '{"userId":1,"serviceType":"PLUMBER","serviceAddress":"123 MG Road","scheduledDate":"2025-07-10","locationArea":"Connaught Place"}'

# Get price estimate
curl "http://localhost:8080/api/bookings/estimate?serviceType=ELECTRICIAN"
```

---

## 🖥️ Frontend UI

The frontend is a single-page HTML app served from `src/main/resources/static/index.html`.

**Pages included:**
- 🏠 **Home** — Hero section, How It Works, animated worker cards
- 🔧 **Services** — All service types with pricing
- 🔐 **Login / Register** — Auth forms with validation
- 📋 **Book a Service** — AI-powered booking with live price estimate
- 📍 **Real-Time Tracking** — Status steps + ETA display
- 📊 **Dashboard** — Booking history, stats, worker rating

> The UI works in **demo mode** even without a running backend — great for testing!

---

## 🤖 AI Services

### Worker Assignment (`WorkerAssignmentService.java`)

Selects the best available worker using a weighted AI score:

```java
AI Score = (Rating × 0.4) + (Experience × 0.3) + (Jobs Completed × 0.3)
```

Priority: Location-area match → highest AI score

### Price Prediction (`PricePredictionService.java`)

Dynamic pricing based on 4 factors:

```
Final Price = BasePrice
            × expMultiplier     (1.0 + years × 0.03)
            × ratingMultiplier  (1.0 + (rating - 3.0) × 0.05)
            × dayMultiplier     (1.2 on weekends)
            × complexityFactor  (keywords: "emergency" +30%, "minor" -10%)
```

Clamped between `basePrice` and `maxPrice`. Rounded to nearest ₹10.

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Backend** | Spring Boot 3.3, Java 21 |
| **Database** | MySQL 8 + Spring Data JPA + Hibernate |
| **Security** | Spring Security + BCrypt |
| **Validation** | Jakarta Bean Validation |
| **Frontend** | Vanilla HTML/CSS/JS (single file) |
| **Build** | Maven |
| **Dev Tools** | Lombok, Spring DevTools |

---

## 🤝 Contributing

Contributions are welcome! Here's how:

```bash
# 1. Fork the repo
# 2. Create your feature branch
git checkout -b feature/amazing-feature

# 3. Commit your changes
git commit -m "Add some amazing feature"

# 4. Push to your branch
git push origin feature/amazing-feature

# 5. Open a Pull Request
```

**Ideas for contribution:**
- [ ] JWT-based authentication
- [ ] Payment gateway integration (Razorpay/Stripe)
- [ ] Email/SMS notifications
- [ ] Worker mobile app
- [ ] Admin dashboard
- [ ] Map integration (Google Maps API)
- [ ] React/Angular frontend

---

## 📄 License

This project is licensed under the **MIT License** — feel free to use it for learning, portfolio, or personal projects.

---

<div align="center">

**Built with ❤️ using Spring Boot + AI**

⭐ If you found this helpful, give it a star!

</div>
