# 📦 Frontend Structure
```
Frontend/
├── index.html                # Root HTML entry (Vite mount point)
├── index.jsx                 # React entry point
├── style.css                 # Global styling
├── package.json              # Dependencies & scripts
├── vite.config.js            # Vite configuration
│
├── components/               # Reusable UI components
│   ├── EventCard.jsx         # Displays event preview
│   ├── EventWizard.jsx       # Multi-step event creation
│   ├── ProgressBar.jsx       # Wizard progress indicator
│   ├── SessionLog.jsx        # Study session logs display
│   └── TopBar.jsx            # Navigation header
│
├── pages/                    # Main route-level pages
│   ├── Home.jsx              # Landing page
│   ├── Events.jsx            # Browse events
│   ├── SignIn.jsx            # Login page
│   ├── SignUp.jsx            # Registration page
│   ├── StudentProfile.jsx    # Student dashboard/profile
│   ├── SignIn.css            # Sign-in specific styles
│   └── style.css             # Page-specific styles
│
└── public/                   # Static assets
    ├── logo_transparent_web_ver.svg
    └── shrunken_logo.webp
```

# 🖥 Backend Structure
**Framework: Spring Boot (Java + Maven)**

```
StudyBuddy/
├── pom.xml                           # Maven dependencies
├── mvnw / mvnw.cmd                   # Maven wrapper
├── BACKEND_SETUP.md
├── EVENT_SCHEMA.md
│
├── src/
│   ├── main/java/ca/yorku/my/StudyBuddy/
│   │   ├── StudyBuddyApplication.java
│   │   │
│   │   ├── Controllers/
│   │   │   ├── AuthController.java
│   │   │   ├── EventController.java
│   │   │   └── StudentController.java
│   │   │
│   │   ├── Services/
│   │   │   ├── AuthService.java
│   │   │   ├── EventService.java
│   │   │   ├── SessionLogService.java
│   │   │   └── EmailService.java
│   │   │
│   │   ├── Models/
│   │   │   ├── Student.java
│   │   │   └── Event.java
│   │   │
│   │   ├── Database/
│   │   │   └── StubDatabase.java
│   │   │
│   │   └── Config/
│   │       └── FirebaseConfig.java
│   │
│   ├── main/resources/
│   │   └── application.properties
│   │
│   └── test/java/ca/yorku/my/StudyBuddy/
│       ├── EventTests.java
│       └── StudentTests.java
│
└── target/                           # Compiled output
```

# 🧪 Testing Structure
```
src/test/java/ca/yorku/my/StudyBuddy/
├── EventTests.java
└── StudentTests.java
```

# 🔄 Full System Flow
1. User signs up via SignUp.jsx
2. Auth request → AuthController
3. Student stored in StubDatabase
4. Events created via EventWizard
5. Event data stored through EventService
6. Session logs tracked via SessionLogService
7. Frontend displays events & logs via EventCard + SessionLog

# 🐳 Dev & Deployment Files

Root: `Dockerfile`, `.dockerignore`, `.gitignore`

Backend: `pom.xml (Maven dependencies)`

Frontend: `package.json`, `vite.config.js`
