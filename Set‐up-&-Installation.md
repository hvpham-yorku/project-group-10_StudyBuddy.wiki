# Setup & Installation - Guide

This page describes how to run StudyBuddy using Docker (recommended) or manual local setup.

---

## Option 1: Docker Deployment 

### Prerequisites

- Docker
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/hvpham-yorku/project-group-10_StudyBuddy.git
cd project-group-10_StudyBuddy
```

### Step 2: Configure Firebase Firestore (Required)

This project uses Firebase Firestore for event storage.

1. Go to Firebase Console
2. Create or select a Firebase project
3. Create a Firestore database
4. Navigate to **Project Settings → Service Accounts**
5. Click **Generate New Private Key**
6. Download the JSON file
7. Rename it to:

```
serviceAccountKey.json
```

8. Place it inside:

```
StudyBuddy/src/main/resources/
```

### Step 3: Build and Run

```bash
docker build -t studybuddy .
docker run -p 8080:8080 studybuddy
```

### Step 4: Access the Application

Open your browser and go to:

```
http://localhost:8080
```

> Note: Docker runs the backend service. If frontend assets are not bundled into the Docker image, start the frontend separately (see Manual Setup).

---

## Option 2: Manual Setup (Windows & Mac)

### Prerequisites

- Java 21 (JDK 21)
- Node.js (v22 or higher)
- Git
- Maven (or use included Maven wrapper)

---

### Step 1: Clone the Repository

```bash
git clone https://github.com/hvpham-yorku/project-group-10_StudyBuddy.git
cd project-group-10_StudyBuddy
```

---

### Step 2: Configure Firebase Firestore (Required)

1. Go to Firebase Console
2. Create a new Firebase project (if needed)
3. Create a Firestore database
4. Navigate to **Project Settings → Service Accounts**
5. Click **Generate New Private Key**
6. Download the JSON file
7. Save it as:

```
StudyBuddy/src/main/resources/serviceAccountKey.json
```

This file contains the Firestore credentials required for backend authentication.

---

### Step 3: Start the Backend (Terminal 1)

#### Windows

```bash
cd StudyBuddy
mvnw.cmd spring-boot:run
```

#### Mac / Linux

```bash
cd StudyBuddy
./mvnw spring-boot:run
```

Backend runs at:

```
http://localhost:8080
```

---

### Step 4: Start the Frontend (Terminal 2)

```bash
cd Frontend
npm install
npm run server
```

Frontend runs at:

```
http://localhost:5173
```

> Ensure the backend is running before using the frontend interface.

---

## Running Unit Tests

JUnit tests are included for domain and business logic classes.

To execute all backend tests:

```bash
cd StudyBuddy
./mvnw test
```

Test classes include:

- EventTests.java
- StudentTests.java

---

## ITR1 Notes

Iteration 1 includes:

- React frontend (Vite-based)
- Spring Boot backend (REST API)
- Firebase integration
- Stub / in-memory components
- Automated JUnit tests
- Dockerfile for containerization
- Proper Git versioning with ITR1 tag
