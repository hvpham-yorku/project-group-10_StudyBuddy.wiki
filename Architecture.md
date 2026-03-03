# Software Architecture

## Overview

StudyBuddy follows a **three-tier client-server architecture** with a React frontend, a Spring Boot backend, and Firebase Firestore as the cloud database. The frontend communicates with the backend through REST API calls, and the backend handles all database operations through the Firebase Admin SDK.

```
┌─────────────────────────────────────────────────────────────┐
│                        CLIENT (Browser)                     │
│                                                             │
│   React 19 + Vite + React Router                            │
│   ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐       │
│   │  SignIn   │ │  SignUp  │ │  Events  │ │ Profile  │      │
│   │  Page     │ │  Page    │ │  Page    │ │  Page    │      │
│   └──────────┘ └──────────┘ └──────────┘ └──────────┘       │
│         │            │            │            │            │
│         └────────────┴─────┬──────┴────────────┘            │
│                            │                                │
│                     fetch("/api/...")                       │
└────────────────────────────┼────────────────────────────────┘
                             │  HTTP (REST)
                             │  Port 5173 → proxied to 8080
┌────────────────────────────┼────────────────────────────────┐
│                    BACKEND (Spring Boot)                    │
│                            │                                │
│   ┌────────────────────────▼────────────────────────┐       │
│   │              REST Controllers                   │       │
│   │  ┌──────────────┐ ┌────────────┐ ┌────────────┐ │       │
│   │  │AuthController│ │EventControl│ │StudentContr│ │       │
│   │  │  /api/auth   │ │ /api/events│ │ /api/student││       │
│   │  └──────┬───────┘ └─────┬──────┘ └─────┬──────┘ │       │
│   └─────────┼───────────────┼───────────────┼───────┘       │
│             │               │               │               │
│   ┌─────────▼───────────────▼───────────────▼───────┐       │
│   │              Service Layer                       │      │
│   │  ┌───────────┐ ┌────────────┐ ┌──────────────┐   │      │
│   │  │AuthService│ │EventService│ │SessionLogSvc │   │      │
│   │  └───────────┘ └────────────┘ └──────────────┘   │      │
│   │  ┌────────────┐                                  │      │
│   │  │EmailService│                                  │      │
│   │  └────────────┘                                  │      │
│   └─────────┬───────────────┬───────────────────────┘       │
│             │               │                               │
│   ┌─────────▼───────────────▼───────────────────────┐       │
│   │          Firebase Admin SDK                     │       │
│   │   FirebaseConfig (initialized at startup)       │       │
│   └─────────────────────────┬───────────────────────┘       │
└─────────────────────────────┼───────────────────────────────┘
                              │  HTTPS (gRPC)
┌─────────────────────────────┼───────────────────────────────┐
│                    FIREBASE (Google Cloud)                  │
│                             │                               │
│   ┌─────────────────────────▼──────────────────────────┐    │
│   │              Firestore Database                    │    │ 
│   │   ┌──────────────┐  ┌──────────────┐               │    │
│   │   │  "events"    │  │  "users"     │               │    │
│   │   │  collection  │  │  collection  │               │    │
│   │   └──────────────┘  └──────────────┘               │    │
│   └────────────────────────────────────────────────────┘    │
│   ┌────────────────────────────────────────────────────┐    │
│   │              Firebase Authentication                │   │
│   │   (Email/Password with YorkU domain restriction)    │   │
│   └────────────────────────────────────────────────────┘    │
└──────────────────────────────────────────────────────────────┘
```

---

## Frontend Architecture

The frontend is a **single-page application (SPA)** built with React 19 and bundled using Vite. Client-side routing is handled by React Router.

### Page Components

| Page | Route | Description |
|------|-------|-------------|
| `SignUp.jsx` | `/` | Landing page for new user registration |
| `SignIn.jsx` | `/signin` | Login page with email/password authentication |
| `Home.jsx` | `/home` | Home dashboard after login |
| `Events.jsx` | `/events` | Event grid — create, view, and delete study events |
| `StudentProfile.jsx` | `/profile` | Student profile management with session log |
| `ProfileViewer.jsx`  | `/`        | View other student's profile |

### Reusable Components

| Component | Purpose |
|-----------|---------|
| `TopBar.jsx` | Navigation bar with links to Events and Profile |
| `EventCard.jsx` | Displays a single event with capacity progress bar and delete button |
| `EventWizard.jsx` | Form for creating a new study event |
| `ProgressBar.jsx` | Visual indicator of event capacity (current/max participants) |
| `SessionLog.jsx` | Displays a student's study history with filtering and total study time |

### Frontend–Backend Communication

During development, the Vite dev server (port 5173) proxies all `/api/*` requests to the Spring Boot backend (port 8080). This is configured in `vite.config.js`:

```javascript
server: {
  proxy: {
    '/api': {
      target: 'http://localhost:8080',
      changeOrigin: true,
      secure: false,
    },
  },
}
```

In production (Docker), Vite builds static files that are served directly by the Spring Boot application — no proxy needed.

### Data Flow Example: Creating an Event

```
User fills EventWizard form
        │
        ▼
EventWizard.jsx → onAddEvent(newEvent)
        │
        ▼
Events.jsx → fetch("/api/events", { method: "POST", body: JSON.stringify(payload) })
        │
        ▼
Vite proxy forwards to localhost:8080
        │
        ▼
EventController.createEvent() → EventService.createEvent()
        │
        ▼
Firestore: db.collection("events").add(event)
        │
        ▼
Response flows back → Events.jsx updates state → EventCard renders new card
```

---

## Backend Architecture

The backend is a **Spring Boot 3.4** application running on **Java 21**. It follows the **Controller–Service** pattern.

### Package Structure

All classes reside in `ca.yorku.my.StudyBuddy`:

```
StudyBuddy/src/main/java/ca/yorku/my/StudyBuddy/
├── StudyBuddyApplication.java        # Entry point

├── FirebaseConfig.java               # Firebase initialization (Firestore, Auth)

├── AuthController.java               # Auth REST endpoints (login, register)
├── AuthService.java                  # Auth business logic (tokens, hashing)

├── EmailService.java                 # SMTP / email verification / notifications

├── EventController.java              # Event REST endpoints
├── EventService.java                 # Event CRUD operations
├── Event.java                        # Event model

├── StudentController.java            # Student REST endpoints (profile, privacy, avatar)
├── StudentService.java               # Student business logic (recommended addition)
├── Student.java                      # Student model

├── ProfileController.java            # NEW: dedicated profile endpoints (optional)
├── ProfileService.java               # NEW: profile update logic (optional split)
├── UpdateProfileRequest.java         # NEW: DTO for profile updates
├── PrivacySettings.java              # NEW: model for privacy settings (optional)
├── NotificationSettings.java         # NEW: model for notification settings (optional)

├── SessionLogService.java            # Session log operations (login/logout tracking)

├── StudentRepository.java            # Interface for student persistence
├── EventRepository.java              # Interface for event persistence

├── FirestoreStudentRepository.java   # Firestore implementation (prod)
├── FirestoreEventRepository.java     # Firestore implementation (prod)

├── StubStudentRepository.java        # In-memory student repo (stub)
├── StubEventRepository.java          # In-memory event repo (stub)
└── StubDatabase.java                 # In-memory store for stub profile
```

### Controllers (REST API Layer)

Controllers handle HTTP requests and delegate to services.

#### AuthController (`/api/auth`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/auth/register` | Register a new student (YorkU emails only) |
| `POST` | `/api/auth/login` | Log in (requires email verification) |
| `POST` | `/api/auth/reset-password` | Send password reset email |

#### EventController (`/api/events`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/events` | Create a new study event |
| `GET` | `/api/events` | Retrieve all events |
| `DELETE` | `/api/events/{eventId}?userId={userId}` | Delete event (host only) |

#### StudentController (`/api/studentcontroller`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/studentcontroller/getstudents` | Get all students |
| `GET` | `/api/studentcontroller/getstudent/{id}/sessionlog` | Get student's session log |
| `GET` | `/api/studentcontroller/getstudent/{id}/totalstudytime` | Get total study minutes |
| `GET` | `/api/studentcontroller/getstudent/{id}/sessionlog/course/{code}` | Filter session log by course |
| `POST` | `/api/studentcontroller/getstudent/{id}/addeventtosessionlog/{eventId}` | Mark event as attended |

### Services (Business Logic Layer)

| Service | Responsibility |
|---------|---------------|
| `AuthService` | Registers users in Firebase Auth, enforces YorkU email restriction, sends verification emails, handles login and password resets |
| `EventService` | CRUD operations for events in Firestore (`events` collection) |
| `SessionLogService` | Retrieves attended events, calculates total study time, filters by course |
| `EmailService` | Sends emails via Gmail SMTP (verification, password resets) |

### Models (Data Layer)

#### Event

| Field | Type | Description |
|-------|------|-------------|
| `eventId` | `String` | Auto-generated Firestore document ID |
| `hostId` | `String` | Creator's user ID |
| `title` | `String` | Event name |
| `course` | `String` | Course code (e.g., "EECS 2311") |
| `location` | `String` | Study location |
| `description` | `String` | Event details |
| `startTime` | `String` | Start time (ISO 8601) |
| `endTime` | `String` | End time (ISO 8601) |
| `maxCapacity` | `int` | Maximum participants |
| `participantIds` | `List<String>` | User IDs of participants |

#### Student

| Field | Type | Description |
|-------|------|-------------|
| `userId` | `String` | Unique identifier |
| `email` | `String` | YorkU email address |
| `fullName` | `String` | Display name |
| `firstName` | `String` | First name |
| `lastName` | `String` | Last name |
| `program` | `String` | Academic program |
| `bio` | `String` | Short biography |
| `courses` | `String[]` | Enrolled courses |
| `attendedEventIds` | `List<String>` | IDs of attended events |
| `avatar` | `String` |  | Profile picture URL |
| `year` | `String` |  | Academic year |
| `totalStudyHours` | `int` |  | Total number of hours studying |
| `totalEventsAttended` | `int` |  | Total number of events attended |
| `isOnline` | `Boolean` |  | Online status |
| `joinedDate` | `String` |  | Day that user profile was created |
| `location` | `String` |  | Current location of user |
| `twoFAEnabled` | `boolean` |  | 2FA status |
| `autoTimeout` | `int` |  | Time until auto timeout |






---

## Database Architecture (Firebase Firestore)

Firestore is a NoSQL document database. The app uses two collections:

### `events` Collection

```
events/
├── {auto-generated-id}/
│   ├── eventId: "abc123"
│   ├── hostId: "john-doe"
│   ├── title: "EECS 2311 Study Session"
│   ├── course: "EECS 2311"
│   ├── location: "Scott Library Room 101"
│   ├── description: "Working on Sprint 1"
│   ├── startTime: "2025-02-15 14:00"
│   ├── endTime: "2025-02-15 16:00"
│   ├── maxCapacity: 6
│   └── participantIds: ["user_456", "user_789"]
```

### `users` Collection

```
users/
├── {email-prefix}/
│   ├── userId: "johndoe"
│   ├── email: "johndoe@my.yorku.ca"
│   ├── fullName: "John Doe"
│   ├── program: "Software Engineering"
│   ├── bio: "..."
│   ├── courses: ["EECS 2311", "MATH 1013"]
│   └── attendedEventIds: ["event1", "event2"]
```

---

## Authentication Flow

```
┌──────────┐        ┌──────────────┐       ┌─────────────────┐
│  SignUp   │──POST──▶ AuthController │──────▶ AuthService   │
│  Page     │        │ /api/auth/    │     │                  │
└──────────┘        │ register      │      │ 1. Validate      │
                    └──────────────┘       │    @yorku.ca     │
                                           │ 2. Create user   │
                                           │    in Firebase   │
                                           │    Auth          │
                                           │ 3. Send verify   │
                                           │    email         │
                                           │ 4. Save profile  │
                                           │    to Firestore  │
                                           └─────────────────┘

┌──────────┐        ┌──────────────┐       ┌─────────────────┐
│  SignIn   │──POST──▶ AuthController │──────▶ AuthService  │
│  Page     │       │ /api/auth/    │      │                 │
└──────────┘        │ login         │      │ 1. Fetch user   │
                    └──────────────┘       │ 2. Check email  │
                                           │    verified     │
                                           │ 3. Return       │
                                           │    session token│
                                           └─────────────────┘
```

**Key Security Features:**
- Only `@yorku.ca` and `@my.yorku.ca` email addresses are accepted
- Users must verify their email before logging in
- Session tokens are generated via Firebase Custom Tokens

---

## Firebase Initialization

`FirebaseConfig.java` initializes the Firebase Admin SDK at application startup using `@PostConstruct`. It supports two methods:

1. **Environment Variable** (`FIREBASE_CREDENTIALS`) — used in production/Docker deployments
2. **Local File** (`serviceAccountKey.json`) — used for local development

```
Application Startup
        │
        ▼
FirebaseConfig.initialize()
        │
        ├── Check FIREBASE_CREDENTIALS env var
        │   ├── Found → Initialize from env var
        │   └── Not found ↓
        │
        └── Load serviceAccountKey.json from resources
            ├── Found → Initialize from file
            └── Not found → Throw IOException
```

---

## Deployment Architecture

### Docker (Single Container)

The Dockerfile uses a **multi-stage build**:

```
Stage 1: Frontend Build (node:22-alpine)
├── npm install
├── npm run build
└── Output: /app/dist/ (static files)

Stage 2: Backend Build (maven:3.9.6-eclipse-temurin-21)
├── Copy pom.xml and source code
├── Copy frontend dist → src/main/resources/static/
├── mvn clean package -DskipTests
└── Output: app.jar

Stage 3: Runtime (eclipse-temurin:21-jre)
├── Copy app.jar
├── EXPOSE 8080
└── java -jar app.jar
```

In production, **Spring Boot serves both the API and the React frontend** from a single JAR on port 8080. The Vite-built static files are embedded in `src/main/resources/static/`.

### Development Mode (Two Processes)

```
Terminal 1:                    Terminal 2:
Spring Boot (port 8080)        Vite Dev Server (port 5173)
├── REST API                   ├── React app with HMR
├── Firebase SDK               ├── Proxies /api/* → :8080
└── Email service              └── localhost:5173
```

---

## Technology Stack Summary

| Component | Technology | Version |
|-----------|-----------|---------|
| Frontend Framework | React | 19 |
| Frontend Bundler | Vite | 7 |
| Frontend Routing | React Router | 7 |
| Backend Framework | Spring Boot | 3.4.2 |
| Language | Java | 21 |
| Build Tool | Maven | 3.9.6 |
| Database | Firebase Firestore | Admin SDK 9.2.0 |
| Authentication | Firebase Auth | Admin SDK 9.2.0 |
| Email | Spring Boot Mail (Gmail SMTP) | — |
| Containerization | Docker | Multi-stage build |


