# Setup & Installation

This page explains how to run StudyBuddy locally (recommended) and using Docker.

---

## Prerequisites

- Java (JDK 17+ recommended)
- Node.js (18+ recommended)
- npm
- (Optional) Docker

---

## Option A: Run Locally (Recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/hvpham-yorku/project-group-10_StudyBuddy
cd project-group-10_StudyBuddy
```

---

### 2. Run Backend (Spring Boot)

Navigate to the backend folder:

```bash
cd StudyBuddy
./mvnw spring-boot:run
```

Backend will run on:

```
http://localhost:8080
```

### Firebase Setup (Required for Event Functionality)

This project uses Firebase (Firestore).

1. Go to Firebase Console
2. Create or select a project
3. Generate a Service Account private key
4. Download the JSON file
5. Rename it to:

```
serviceAccountKey.json
```

6. Place it inside:

```
StudyBuddy/src/main/resources/
```

Firebase is initialized in:

```
FirebaseConfig.java
```

---

### 3. Run Frontend (React + Vite)

Open a new terminal in the project root:

```bash
cd Frontend
npm install
npm run server
```

Vite will start the development server.

Typical local address:

```
http://localhost:5173
```

---

## Option B: Run with Docker

From the project root:

```bash
docker build -t studybuddy-app .
docker run -p 8080:8080 studybuddy-app
```

Then open:

```
http://localhost:8080
```

---

## Running Tests

Backend unit tests are implemented using JUnit.

To run all tests:

```bash
cd StudyBuddy
./mvnw test
```

Test classes include:

- EventTests
- StudentTests

---

## Common Issues

### Maven Wrapper Permission (Mac/Linux)

If permission is denied:

```bash
chmod +x mvnw
```

### Email Configuration

If email functionality is enabled, configure:

- `spring.mail.username`
- `spring.mail.password`

in `application.properties` or as environment variables.

---

## ITR1 Contents

Iteration 1 includes:

- React frontend (Vite-based)
- Spring Boot backend (REST API)
- Stub / in-memory database components
- Firebase integration
- Basic working GUI
- Automated unit tests
- Dockerfile for containerization
- Proper Git versioning and ITR1 tag
