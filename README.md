# FitTrack: Fitness Appointment Platform (Spring Boot)

FitTrack is a web application that connects people who want to train with personal trainers. Users can find a trainer, book a training session, set fitness goals and log their progress. Trainers manage their schedule on a calendar, confirm or complete sessions and keep private notes for each of their clients.

The project was developed for the **Distributed Systems** course at **Harokopio University of Athens (HUA)**, academic year **2025-2026**. It is written in **Java 21** with **Spring Boot 3**, uses **Thymeleaf** for the web pages, **Spring Security** with **JWT** for the REST API, and an **H2** file database. Weather forecasts for outdoor sessions come from a separate microservice, the [FitTrack Integration Service](https://github.com/aferrou/distributed_systems_assignment_integration_service).

> This repository is a fork of the original group repository [aferrou/distributed_systems_assignment_2025_26](https://github.com/aferrou/distributed_systems_assignment_2025_26).

---

## Table of contents

- [Features](#features)
- [User roles](#user-roles)
- [Pages](#pages)
- [Appointment lifecycle and business rules](#appointment-lifecycle-and-business-rules)
- [REST API](#rest-api)
- [Security](#security)
- [Integration Service (weather and geocoding)](#integration-service-weather-and-geocoding)
- [Architecture and project structure](#architecture-and-project-structure)
- [Database and entities](#database-and-entities)
- [Tech stack](#tech-stack)
- [Requirements](#requirements)
- [Running the application](#running-the-application)
- [Test accounts](#test-accounts)
- [Configuration](#configuration)
- [Team](#team)
- [License](#license)

---

## Features

- **Registration and login** for two kinds of accounts: users (clients) and trainers.
- **Guest page** that lists every trainer with their specialisation and training area, without logging in.
- **Book appointments** with a trainer: choose the trainer, the training type, the date and time, and add optional notes.
- **Working days check**: the booking form only allows the days on which the selected trainer works.
- **Appointment lifecycle**: requested → confirmed → completed, or cancelled.
- **Business rules** on booking: no dates in the past, no overlapping sessions for the user or the trainer, and at most 5 active appointments per user.
- **Outdoor training with weather forecast**: for outdoor sessions the user enters a city or area, the app finds its coordinates, and a weather forecast for the day of the session is shown.
- **Fitness goals**: users add personal goals on their dashboard.
- **Progress log**: users record date, weight, workout duration, training type and notes, and see their progress history.
- **Trainer dashboard** with a **calendar** (FullCalendar) of all appointments, plus buttons to confirm, complete or cancel them.
- **Trainer notes**: trainers write private notes about each of their clients and see the notes history per client.
- **Daily reminder job**: every morning at 09:00 the app finds appointments that have waited more than one day for confirmation and logs a reminder for the trainer.
- **REST API** documented with **Swagger UI / OpenAPI**, secured with **JWT** tokens.
- **Test data** (6 trainers and 3 users) created automatically on every start.

---

## User roles

| Role | How to get it | What they can do |
|---|---|---|
| **Guest** | Not logged in | See the home page and the list of trainers, register, log in. |
| **User** | Register as "Χρήστης" (User) | Book, view and cancel appointments, see the weather for outdoor sessions, add goals, log progress. |
| **Trainer** | Register as "Προπονητής" (Trainer) with an `@fittrack.gr` email | See appointments on a calendar, confirm, complete or cancel them, keep notes for their clients. |
| **API client** | Built-in client credentials | Get a JWT for machine-to-machine access to the REST API (for example to read all appointments). |

After login, users are redirected to `/profile` (user dashboard) and trainers to `/trainer` (trainer dashboard).

---

## Pages

The user interface is in Greek and is built with Thymeleaf and Bootstrap 5.

| URL | Page | Access |
|---|---|---|
| `/` | Home page: welcome text and links to find trainers, book appointments and track progress. | Everyone |
| `/guest` | List of available trainers (name, specialisation, area). | Everyone |
| `/register` | Registration form (type, username, first and last name, email, password). | Everyone |
| `/login` | Login form (email and password). | Everyone |
| `/profile` | **User dashboard**: book an appointment, "My appointments" with status and weather button, profile details, goals, progress form and progress history. | User |
| `/appointments` | List of the logged-in person's appointments. | User / Trainer |
| `/appointments/{id}` | Details of one appointment, with confirm / complete / cancel actions depending on the role and status. | User / Trainer of that appointment |
| `/appointments/new` | Form to request a new appointment. | User |
| `/trainer` | **Trainer dashboard**: calendar of appointments, appointment list with actions, and the notes section for each client. | Trainer |
| `/logout` | Logs out and returns to the login page. | Logged in |

---

## Appointment lifecycle and business rules

Every appointment has one of four statuses:

| Status | Meaning | Who changes it |
|---|---|---|
| `REQUESTED` | The user has asked for a session. | Set when the user books. |
| `CONFIRMED` | The trainer accepted the session. | Trainer (only from `REQUESTED`). |
| `COMPLETED` | The session took place. The trainer can add notes. | Trainer (only from `CONFIRMED`). |
| `CANCELLED` | The session was cancelled. | User or trainer (not if already completed). |

Rules checked when a user books an appointment (`AppointmentBusinessLogicServiceImpl`):

1. Only a **user** can book, and only for themselves.
2. A user can have at most **5 active** (requested or confirmed) appointments.
3. The date and time **cannot be in the past**.
4. Each session lasts **1 hour**. The new session cannot **overlap** with another active session of the **same user**.
5. It also cannot overlap with another active session of the **same trainer**.
6. For `OUTDOOR_TRAINING` with a location, the weather forecast is checked and a warning is logged if the weather is not suitable.

Available training types: `AEROBIC`, `CARDIO`, `STRENGTH_TRAINING`, `FLEXIBILITY_AND_STRETCHING`, `BALANCE_TRAINING`, `CORE_TRAINING`, `MUSCLE_BUILDING`, `WEIGHT_LOSS`, `OUTDOOR_TRAINING`, `GENERAL_FITNESS`.

Registration rules (`PersonBusinessLogicServiceImpl`):

- The email must be valid and not already registered.
- **Trainer emails must end with `@fittrack.gr`.**
- The password must be at least 6 characters and contain a lowercase letter, an uppercase letter, a digit and a special character (for example `user123U!`).

---

## REST API

Interactive documentation is available at **http://localhost:8080/swagger-ui.html** (OpenAPI JSON at `/v3/api-docs`).

All endpoints under `/api/v1/**` are stateless and need a header `Authorization: Bearer <token>`, except the two login endpoints.

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/v1/auth/login` | Log in a user or trainer with `{ "email": "...", "password": "..." }`. Returns a JWT (valid 1 hour) and the person's details. |
| `POST` | `/api/v1/auth/client-tokens` | Log in an API client with `{ "clientId": "...", "clientSecret": "..." }`. Returns a JWT with the client's roles. |

### Appointments

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/v1/appointments` | Appointments of the logged-in user or trainer. |
| `GET` | `/api/v1/appointments/{id}` | One appointment (only for its user or trainer). |
| `POST` | `/api/v1/appointments` | Request a new appointment (user). |
| `PUT` | `/api/v1/appointments/{id}/confirm` | Confirm an appointment (trainer). |
| `PUT` | `/api/v1/appointments/{id}/complete` | Complete an appointment with trainer notes (trainer). |
| `GET` | `/api/v1/admin/appointments` | All appointments in the system (roles `ADMIN` or `INTEGRATION_READ`). |
| `POST` | `/api/v1/admin/trainers` | Create a trainer account (role `ADMIN`). |
| `GET` | `/api/v1/person` | List of persons (role `INTEGRATION_READ`). |

### Other endpoints used by the pages

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/trainers/{trainerId}/working-days` | Working days of a trainer as numbers (1 = Monday ... 7 = Sunday). |
| `GET` | `/api/weather/appointment/{appointmentId}` | Weather forecast for the date and place of an appointment (user of that appointment). |
| `GET/POST/PUT/DELETE` | `/availability`, `/availability/{id}` | Read and manage a trainer's availability slots. |

### Example

```bash
# 1. Get a token
curl -X POST http://localhost:8080/api/v1/auth/login \
     -H "Content-Type: application/json" \
     -d '{"email":"giorgos.karagiannis@email.gr","password":"user123U!"}'

# 2. Use it
curl http://localhost:8080/api/v1/appointments \
     -H "Authorization: Bearer <token>"
```

---

## Security

Security is configured in `config/SecurityConfig.java` with **two filter chains**:

1. **API chain** (`/api/v1/**`): stateless, CSRF disabled, authentication with **JWT** (`JwtAuthenticationFilter`, `JwtService`, library **jjwt**). Errors are returned as JSON (`RestApiAuthenticationEntryPoint`, `RestApiAccessDeniedHandler`).
2. **UI chain** (everything else): session-based form login at `/login`, logout at `/logout`. `CustomAuthenticationSuccessHandler` sends trainers to `/trainer` and users to `/profile`.

Passwords are hashed with **BCrypt**. Method-level checks use `@PreAuthorize`, and every business method also checks that the logged-in person is the owner of the appointment.

---

## Integration Service (weather and geocoding)

The weather features use a second Spring Boot application, the [FitTrack Integration Service](https://github.com/aferrou/distributed_systems_assignment_integration_service), which must run on **port 8081**.

- **Geocoding**: when booking an outdoor session, the page calls `http://localhost:8081/api/integration/geocoding?postalCode=...&country=GR` to turn a city or area into latitude and longitude.
- **Weather**: the main app calls `GET {weather-service-url}/api/v1/weather/forecast?latitude=..&longitude=..&date=..` through `WeatherPort` / `WeatherPortImpl` (Spring `RestClient`). Results are **cached** per place and date.

If the integration service is not running, the app still works: `WeatherPortImpl` returns a default forecast ("Weather data unavailable") and only the weather features are affected.

---

## Architecture and project structure

The code follows a layered design: **web** (UI controllers and REST resources) → **core services** (business logic) → **repositories** (Spring Data JPA) → **H2**. External systems are reached through a **port** interface (`WeatherPort`), so the business logic does not depend on HTTP details.

```
src/main/java/gr/hua/dit/fittrack/
├── FitTrackApplication.java          # Spring Boot entry point
├── config/                           # Security, JWT, OpenAPI, CORS, cache, scheduling, RestClient
├── core/
│   ├── model/                        # JPA entities and enums
│   ├── repository/                   # Spring Data JPA repositories
│   ├── service/                      # Service interfaces, InitializationService, AppointmentReminderService
│   │   ├── impl/                     # Business logic implementations
│   │   ├── mapper/                   # Entity → view (DTO) mappers
│   │   └── model/                    # Request / view records
│   ├── port/                         # WeatherPort and its HTTP implementation + DTOs
│   ├── security/                     # JWT service and filter, user details, current user provider
│   └── controller/                   # AvailabilityController
└── web/
    ├── ui/                           # Thymeleaf controllers (home, guest, auth, profile, trainer, appointments, notes)
    │   └── model/                    # Form objects
    └── rest/                         # REST resources (auth, appointments, admin, weather, working days)
        ├── model/                    # API request / response records
        └── error/                    # JSON error handling

src/main/resources/
├── application.yml                   # Configuration
├── templates/                        # Thymeleaf pages (homepage, guest, login, register, user_dashboard, trainer, appointments ...)
└── static/css/style.css
```

---

## Database and entities

The app uses an **H2 file database** stored in `LOCAL_DATA/h2/`. The schema is created by Hibernate (`ddl-auto: create-drop`), so **the database is reset on every start** and the test accounts are created again.

| Entity | Table | Main fields |
|---|---|---|
| `Person` | `person` | username, first name, last name, email, type (`USER` / `TRAINER`), password hash, specialisation, training area, working days, created at |
| `Appointment` | `appointment` | user, trainer, status, training type, scheduled at, user notes, trainer notes, created / confirmed / completed at, latitude, longitude |
| `Availability` | `availability` | trainer, start time, end time |
| `TrainerNote` | `trainer_note` | trainer, user, content, created at |
| `Goal` | `goals` | user id, goal name |
| `Progress` | `progress` | user id, date, weight, workout duration, training type, notes |
| `Client` | `client` | name, secret, roles (for API clients) |

Enums: `PersonType` (`USER`, `TRAINER`), `AppointmentStatus` (`REQUESTED`, `CONFIRMED`, `CANCELLED`, `COMPLETED`), `TrainingType`.

---

## Tech stack

| Area | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3.5 (Web, Data JPA, Validation, Security) |
| Views | Thymeleaf, Thymeleaf Layout Dialect, Thymeleaf Spring Security extras |
| Front end | Bootstrap 5, FullCalendar 5, plain JavaScript (fetch) |
| Database | H2 (file mode) with Hibernate |
| Security | Spring Security, BCrypt, JWT (jjwt 0.13) |
| API docs | springdoc-openapi (Swagger UI) |
| Other | Spring Cache, Spring Scheduling, Spring RestClient |
| Build | Maven (with Maven Wrapper) |

---

## Requirements

- **JDK 21** or newer (`java -version` to check).
- **Maven 3.8+** is optional, because the project includes the Maven Wrapper (`mvnw` / `mvnw.cmd`).
- Optional: the [Integration Service](https://github.com/aferrou/distributed_systems_assignment_integration_service) for weather and location lookup.
- Port **8080** free (and **8081** for the integration service).

---

## Running the application

1. Clone the repository:
   ```bash
   git clone https://github.com/CynKapa/distributed_systems_assignment_2025_26.git
   cd distributed_systems_assignment_2025_26
   ```
2. (Optional) In another terminal, start the integration service on port 8081:
   ```bash
   git clone https://github.com/aferrou/distributed_systems_assignment_integration_service.git
   cd distributed_systems_assignment_integration_service
   mvn spring-boot:run
   ```
3. Start FitTrack.

   Windows:
   ```bash
   mvnw.cmd spring-boot:run
   ```
   macOS / Linux:
   ```bash
   ./mvnw spring-boot:run
   ```
4. Open the app in a browser:

   | What | URL |
   |---|---|
   | Web app | http://localhost:8080 |
   | Trainers (guest) | http://localhost:8080/guest |
   | Login | http://localhost:8080/login |
   | Swagger UI | http://localhost:8080/swagger-ui.html |

### Build a JAR

```bash
./mvnw clean package
java -jar target/fittrack-0.0.1-SNAPSHOT.jar
```

### Run the tests

```bash
./mvnw test
```

### From an IDE

Open the folder in **IntelliJ IDEA** (or Eclipse / VS Code), let it import the Maven project, and run `FitTrackApplication`.

---

## Test accounts

These accounts are created automatically by `InitializationService` every time the app starts. Log in with the **email** and password.

**Trainers** (password `trainer123T!`):

| Email | Name | Specialisation | Area | Working days |
|---|---|---|---|---|
| giannis.papadopoulos@fittrack.gr | Γιάννης Παπαδόπουλος | Προπόνηση Δύναμης | Αθήνα | Mon, Tue, Thu, Fri |
| maria.konstantinou@fittrack.gr | Μαρία Κωνσταντίνου | Yoga & Pilates | Θεσσαλονίκη | Mon, Wed, Thu, Sat |
| nikos.athanassiou@fittrack.gr | Νίκος Αθανασίου | Crossfit & Outdoor Training | Πάτρα | Tue, Wed, Fri, Sat |
| eleni.dimitriou@fittrack.gr | Ελένη Δημητρίου | Functional & Outdoor Training | Αθήνα | Mon, Tue, Thu, Sat |
| kostas.georgiou@fittrack.gr | Κώστας Γεωργίου | Bodybuilding | Ηράκλειο | Wed, Thu, Fri, Sat |
| sofia.panagioutou@fittrack.gr | Σοφία Παναγιώτου | Cardio & Outdoor Training | Θεσσαλονίκη | Mon, Tue, Wed, Thu |

**Users** (password `user123U!`):

| Email | Name |
|---|---|
| giorgos.karagiannis@email.gr | Γιώργος Καραγιάννης |
| katerina.papadopoulou@email.gr | Κατερίνα Παπαδοπούλου |
| dimitris.nikolaou@email.gr | Δημήτρης Νικολάου |

**API clients** (for `/api/v1/auth/client-tokens`):

| Client id | Secret | Roles |
|---|---|---|
| client01 | s3cr3t | INTEGRATION_READ, INTEGRATION_WRITE |
| client02 | s3cr3t | INTEGRATION_READ |

> These credentials are for local development and demonstration only.

---

## Configuration

Settings are in `src/main/resources/application.yml`. The most useful ones can be overridden with environment variables:

| Setting | Default | Environment variable |
|---|---|---|
| Database URL | `jdbc:h2:file:./LOCAL_DATA/h2/app` | — |
| JWT secret | development key in the file | `JWT_SECRET` |
| JWT lifetime | 60 minutes | — |
| Weather service URL | `http://localhost:8081` | `WEATHER_SERVICE_URL` |
| Weather service enabled | `true` | `WEATHER_SERVICE_ENABLED` |

Example (macOS / Linux):
```bash
WEATHER_SERVICE_ENABLED=false ./mvnw spring-boot:run
```

---

## Team

This was a group project for the Distributed Systems course (HUA, 2025-2026).

| Name | GitHub |
|---|---|
| Alexandra Ferrou | [@aferrou](https://github.com/aferrou) |
| Cynthia Kapatsori | _@username_ |
| Jhon Nanouris | _@username_ |

---

## License

This project is licensed under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for details.
