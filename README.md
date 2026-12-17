<div align="center">

# Meeting Planner

**Full-stack app to manage meeting rooms and reservations, with conflict detection, an interactive calendar and dark/light themes**

[![Live demo](https://img.shields.io/badge/demo-meeting--planner--ten.vercel.app-000?style=for-the-badge&logo=vercel&logoColor=white)](https://meeting-planner-ten.vercel.app/)

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-4-646CFF?logo=vite&logoColor=white)
![HeroUI](https://img.shields.io/badge/HeroUI-2.6-000000)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.1-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)

<br>

<img src="docs/screenshots/home-dark.jpg" alt="Meeting Planner home page in dark mode" width="100%">

</div>

---

## Contents

- [Overview](#overview)
- [Screenshots](#screenshots)
- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [API reference](#api-reference)
- [Project structure](#project-structure)
- [Security](#security)
- [Author](#author)

---

## Overview

Meeting Planner helps teams book shared meeting spaces. Users browse rooms, book a slot with a live double-booking check and see every upcoming meeting on a calendar. Administrators manage rooms, user accounts and all reservations.

---

## Screenshots

All screenshots were taken on a local instance with sample data.

| Rooms | Reservations |
| :---: | :---: |
| <img src="docs/screenshots/rooms-dark.jpg" alt="Room cards with type and capacity" width="100%"> | <img src="docs/screenshots/reservations-dark.jpg" alt="Reservation cards with past and upcoming status" width="100%"> |
| **Calendar** | **New booking** |
| <img src="docs/screenshots/calendar-dark.jpg" alt="Monthly calendar of reservations" width="100%"> | <img src="docs/screenshots/book-dark.jpg" alt="Booking form" width="100%"> |
| **Users (admin)** | **Sign in** |
| <img src="docs/screenshots/users-dark.jpg" alt="User management cards" width="100%"> | <img src="docs/screenshots/login-light.jpg" alt="Sign-in page in light mode" width="100%"> |

### Light mode

| Rooms | Calendar |
| :---: | :---: |
| <img src="docs/screenshots/rooms-light.jpg" alt="Rooms in light mode" width="100%"> | <img src="docs/screenshots/calendar-light.jpg" alt="Calendar in light mode" width="100%"> |

---

## Features

### All users

- **JWT sign-in** with role-based access (`ADMIN` / `USER`) and self-registration.
- **Room browser**: card grid with room type, capacity and search.
- **Booking**: title, date, start and end time, room and notes.
- **Conflict detection**: overlapping bookings for the same room are refused before submission.
- **Reservations list** with *Past* and *Upcoming* badges and search.
- **Calendar**: month, week, day and agenda views (react-big-calendar).
- **Dark / light mode** saved in `localStorage`.

### Administrators

- Create, edit and delete rooms (duplicate names are detected).
- Create users, assign roles, edit or remove accounts.
- Edit or delete any reservation.

### Interface

- Glassmorphism cards, animated page transitions (Framer Motion) and toast notifications.
- Responsive navbar with a mobile menu (HeroUI).

---

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React 18, Vite 4, HeroUI 2.6, Tailwind CSS 3, Framer Motion, React Router 6, Axios, react-big-calendar, date-fns, Lucide icons |
| Backend | Java 17, Spring Boot 3.1, Spring Security, Spring Data JPA, jjwt, Lombok, Maven |
| Database | MySQL 8 (MariaDB also works) |
| Hosting | Vercel for the frontend (`vercel.json`) |

---

## Getting started

### Prerequisites

- Node.js 18+
- Java 17+ and Maven 3.8+ (or the bundled `mvnw`)
- MySQL 8 running on `localhost:3306`

### 1. Database

```sql
CREATE DATABASE db_reservation;
```

The default credentials are `root` / `root`. Change them in `Backend/test/src/main/resources/application.properties` if needed.

### 2. Backend

```bash
cd Backend/test
./mvnw spring-boot:run      # on Windows: mvnw.cmd spring-boot:run
```

The API starts on **http://localhost:8080** and Hibernate creates the tables.

### 3. Roles and first admin

Registration gives every new account the `ROLE_USER` role, so the two roles must exist before the first sign-up:

```sql
USE db_reservation;
INSERT INTO roles (name) VALUES ('ROLE_ADMIN'), ('ROLE_USER');
```

Register an account from the app (or `POST /api/auth/register`), then promote it to administrator:

```sql
UPDATE users_roles
SET role_id = (SELECT id FROM roles WHERE name = 'ROLE_ADMIN')
WHERE user_id = (SELECT id FROM users WHERE username = 'your-username');
```

### 4. Frontend

```bash
cd Frontend
npm install
npm run dev
```

The app opens on **http://localhost:3000**. API URLs are set in `Frontend/src/services/*.js` (`http://localhost:8080/api/...`).

### Configuration

| Key (`application.properties`) | Purpose |
| --- | --- |
| `spring.datasource.url` | MySQL connection (`jdbc:mysql://localhost:3306/db_reservation`) |
| `spring.datasource.username` / `password` | Database credentials |
| `spring.jpa.hibernate.ddl-auto` | `update`: tables are created and updated automatically |
| `app.jwt-secret` | Secret used to sign tokens (replace it outside local use) |
| `app.jwt-expiration-milliseconds` | Token lifetime (7 days by default) |

---

## API reference

Every endpoint except `/api/auth/**` expects an `Authorization: Bearer <token>` header. Times use the `HH:mm` format and dates `yyyy-MM-dd`.

| Method | Endpoint | Role | Description |
| --- | --- | --- | --- |
| POST | `/api/auth/register` | Public | Create an account |
| POST | `/api/auth/login` | Public | Sign in and receive a JWT |
| GET | `/api/rooms` | User | List rooms |
| POST / PUT / DELETE | `/api/rooms`, `/api/rooms/{id}` | Admin | Manage rooms |
| GET | `/api/reservations` | User | List reservations |
| POST | `/api/reservations` | User | Create a reservation |
| PUT / DELETE | `/api/reservations/{id}` | Admin | Update or delete a reservation |
| GET | `/api/users` | User | List users |
| POST / PUT / DELETE | `/api/users`, `/api/users/{id}` | Admin | Manage users |

Example:

```bash
curl -X POST http://localhost:8080/api/reservations \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"title":"Sprint planning","dateMeeting":"2026-12-18","timeMeetingStart":"09:00","timeMeetingEnd":"10:30","room":"Atlas - Conference","createdBy":"admin","description":"Next sprint"}'
```

---

## Project structure

```text
Meeting-Planner/
├── Backend/test/                    # Spring Boot API
│   ├── pom.xml
│   └── src/main/java/com/test/
│       ├── controller/              # Auth, rooms, reservations, users
│       ├── service/                 # Business logic
│       ├── repository/              # Spring Data repositories
│       ├── entity/                  # User, Role, Room, Reservation
│       ├── dto/                     # Request and response objects
│       ├── security/                # JWT filter and provider
│       └── config/                  # Spring Security configuration
├── Frontend/                        # React app
│   └── src/
│       ├── App.jsx                  # Routes and theme context
│       ├── services/                # Axios calls to the API
│       └── components/
│           ├── Page/                # Header, footer, home, calendar
│           ├── room/                # Room list and form
│           ├── reservation/         # Reservation list and booking form
│           └── User/                # User list and form
├── docs/screenshots/                # Images used in this README
└── vercel.json                      # Frontend build for Vercel
```

---

## Security

- Passwords hashed with **BCrypt**.
- Stateless JWT authentication, no server session.
- Method-level role checks with `@PreAuthorize`.
- Protected frontend routes redirect to `/login` when signed out.

---

## Author

**Imad Jennah** · [GitHub](https://github.com/JENNAH-IMAD) · [LinkedIn](https://www.linkedin.com/in/imad-jennah/)
