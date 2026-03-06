Course: EECS 2311 Winter 2026  
Team: Group 10  
Repo: [project-group-10-studybuddy](https://github.com/hvpham-yorku/project-group-10_StudyBuddy) |
Link to Website: 

## Overview and Changes 
StudyBuddy is a full-stack web application designed to help York University students find and organize study sessions based on shared courses and academic interests. The platform enables users to create and manage profiles, browse and host study events, communicate with fellow students, and track their academic activity in a secure, campus-focused environment.

Iteration 2 transforms the application from a foundational scaffold into a fully functional product. Where ITR1 delivered core infrastructure — user profiles, basic event hosting, stub data, and sign-up/sign-in UI — ITR2 completes the end-to-end experience by replacing all stub data with live Firestore, finishing the authentication flow, and shipping the platform's major collaborative features for the first time.

The team also shifted its workflow this iteration, replacing long weekly meetings with 15-minute check-ins every two days to stay unblocked faster and maintain momentum toward the demo deadline.

### What's New in ITR2

- **Live Firestore database** — replaces all in-memory/stub storage, with real-time read/write across all DAOs
- **Complete authentication** — YorkU domain restriction (`@yorku.ca` / `@my.yorku.ca`), email verification, and password reset, completing the carried-over user story 4.3 from ITR1
- **Chat system** — direct messaging, event-linked group chats, paginated message history, TEXT / LINK / FILE message support, and a typing indicator
- **Friend requests** — gated by completed shared study session attendance
- **File uploads and downloads** — attachment support in chat via `UploadService`
- **Campus map** — displays nearby study sessions with pin drops, session details on click, user's current location, and directional navigation to a chosen study spot
- **Extended profile** — study vibe preferences, privacy/visibility settings, notification controls, online/idle/offline status indicators, and a dedicated connections page
- **Formal REST API error contract** — consistent 401 / 403 / 404 / 413 / 422 / 500 responses across all endpoints
- **Stub fallback database** — local stub database implemented as a Spring application-property-controlled fallback in case Firestore is unavailable

### Carried Over from ITR1 and Completed in ITR2

- Auth Infrastructure (user story 4.3) — fully wired with YorkU domain filtering and email verification
- Additional unit and integration test coverage for all new features

## Tech Stack
| Layer | Technology |
|---|---|
| Frontend | React (JavaScript), Vite (build tool & dev server), CSS |
| Backend | Spring Boot (Java), Maven, RESTful API design |
| Database | **Firestore (Firebase)** — live, persistent (replaced ITR1 stub/in-memory) |
| Authentication | Firebase Auth — `@yorku.ca` / `@my.yorku.ca` domain-restricted, email verification, JWT token validation, password reset |
| File Storage | Local filesystem via `UploadService` (Firebase Storage planned for future iterations) |
| Map Integration | Google Maps API — campus map, pin drops, current location, directional navigation |
| Testing | JUnit unit tests + integration tests (required for all ITR2 features) |
| Version Control & PM | Git (six owner-named feature branches → setup branch → main), Jira |
| Containerization | Dockerfile included in repository |
| Hosting | DigitalOcean (Droplet — Spring Boot backend) |

## Documentation

[Home](https://github.com/hvpham-yorku/project-group-10_StudyBuddy/wiki) - Introduction to Study Buddy

[Architecture](https://github.com/hvpham-yorku/project-group-10_StudyBuddy/wiki/2.0.-Architecture) - System design and data flow

[Setup & Installation](https://github.com/hvpham-yorku/project-group-10_StudyBuddy/wiki/2.0.-Setup-&-Installation) - Complete deployment guide

[Structure](https://github.com/hvpham-yorku/project-group-10_StudyBuddy/wiki/2.0.-Structure) - Codebase Structure Organization

[Testing](https://github.com/hvpham-yorku/project-group-10_StudyBuddy/wiki/2.0.-Testing) - Running and writing tests