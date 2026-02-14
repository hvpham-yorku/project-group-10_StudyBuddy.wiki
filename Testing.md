# 🧪 Testing Overview

StudyBuddy includes comprehensive unit testing focused on validating backend logic and data integrity. All core backend components are tested using JUnit 5 and Maven.

# Test Coverage
> ✅ Student Model

> ✅ Event Model

> ✅ StubDatabase

> ✅ Authentication Logic

> ✅ Session Log Handling

> ✅ Edge Case Handling

***

The tests ensure constructors, getters, setters, database interactions, and failure scenarios behave as expected.

# 📂 Test Structure
```
src/test/java/ca/yorku/my/StudyBuddy/
├── EventTests.java
└── StudentTests.java
```

# 🛠 Test Environment

Framework: JUnit 5

Build Tool: Maven

Backend: Spring Boot

Database: In-memory StubDatabase (no external DB required)

Isolated execution: Tests run independently of production code