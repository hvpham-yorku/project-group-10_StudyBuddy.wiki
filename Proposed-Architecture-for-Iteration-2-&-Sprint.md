# Proposed Architecture for Iteration 2 & Sprint

## Purpose
1. Keep the architecture from Iteration 1, but define implementation-ready classes and methods.
2. Standardize frontend/backend data flow and API contracts so task delegation is clear.

## Architecture Overview
1. Frontend (React + Vite) sends JSON requests to backend controllers.
2. Controllers map JSON to DTOs and handle HTTP concerns (status codes, request validation, auth header parsing).
3. Services execute business logic (profile, events, chat, auth).
4. DAOs handle Firestore read/write operations only.
5. DTOs define request/response payloads between frontend and backend.

> **Note:** DAO is not "setters/getters." DAO is the data access layer (`save`, `findById`, `update`, `delete`).

## Service Components (Business Logic Layer)

### UserService

- `void initializeProfile(String firebaseUid, String email, String studentNumber)`
  - Creates a Student document in Firestore and validates YorkU email domain.
- `ProfileDTO getProfile(String targetId, String viewerId)`
  - Returns profile fields based on viewer relationship (friend/blocked/public).
- `void updateProfile(String studentId, ProfileDTO newData)`
  - Updates profile fields like study vibe and bio.
- `void addCourse(String studentId, String courseCode)`
  - Validates and appends course to student course list.
- `void blockStudent(String blockerId, String blockeeId)`
  - Adds `blockeeId` to blocked list and enforces visibility restrictions.

### AuthService

- `DecodedToken verifyIdToken(String bearerToken)`
  - Verifies Firebase ID token from `Authorization` header.
- `AuthContextDTO extractUserContext(DecodedToken token)`
  - Extracts `uid`, `email`, `emailVerified`, `authTime`, and claims.
- `void ensureAuthorized(String actorUid, String resourceOwnerUid, String action)`
  - Enforces resource-level authorization checks.
- `void sendYorkuOtp(String email)`
  - Sends one-time signup code to YorkU email.
- `boolean verifyYorkuOtp(String email, String code)`
  - Verifies OTP value, expiry, and retry constraints.
- `RegistrationResultDTO completeRegistration(RegistrationRequestDTO request)`
  - Finalizes registration only after OTP verification succeeds.

### EventService

- `void createEvent(String hostId, CreateEventDTO eventData)`
  - Creates event and validates start time and location constraints.
- `List<EventMapPinDTO> getEventsNearby(Location center, double radiusKm)`
  - Returns active nearby events for map view.
- `void rsvpToEvent(String studentId, String eventId, RsvpStatus status)`
  - Updates RSVP list and enforces capacity.
- `void cancelEvent(String hostId, String eventId)`
  - Cancels event and notifies RSVP participants.

### ChatService

- `String createDirectChat(String userA, String userB)`
  - Creates one-to-one chat document.
- `String createEventChat(String eventId)`
  - Creates event-tied group chat document.
- `void deleteChat(String chatId)`
  - Deletes chat (for example, when event is removed).
- `void sendMessage(String senderId, String chatId, String content)`
  - Writes message to `chats/{chatId}/messages`.
- `List<MessageResponseDTO> getChatMessages(String chatId, int limit)`
  - Returns latest messages with pagination limit.

## Data Transfer Objects (DTOs)

DTOs are simple data classes used for API input/output (no business logic).

### Student DTOs

| DTO Name | Direction | Purpose & Fields |
|---|---|---|
| `StudentRegistrationDTO` | Input (Frontend → Backend) | Sign-up input: `email`, `fullName`, `studentNumber`, optional `password` depending on flow |
| `StudentUpdateDTO` | Input (Frontend → Backend) | Profile edits: `bio`, `studyVibe`, `profilePicUrl` |
| `StudentProfileDTO` | Output (Backend → Frontend) | Profile card response: `fullName`, `program`, `courses`, `isFriend` |

### Auth DTOs

| DTO Name | Direction | Purpose & Fields |
|---|---|---|
| `SignupStartDTO` | Input | Starts YorkU verification: `email` |
| `VerifyOtpDTO` | Input | OTP verification: `email`, `code` |
| `RegistrationRequestDTO` | Input | Final registration payload after OTP |
| `AuthContextDTO` | Output/Internal | `uid`, `email`, `emailVerified`, `claims` |
| `RegistrationResultDTO` | Output | Registration result: `userId`, `status`, `message` |

### Event DTOs

| DTO Name | Direction | Purpose & Fields |
|---|---|---|
| `CreateEventDTO` | Input | Create event form: `title`, `courseCode`, `startTime`, `location`, `maxCapacity` |
| `EventMapPinDTO` | Output | Lightweight map pin: `eventId`, `lat`, `lng`, `type` |
| `EventDetailsDTO` | Output | Full event detail: `fullDescription`, `hostName`, `attendeeCount`, `amIGoing` |

### Chat DTOs

| DTO Name | Direction | Purpose & Fields |
|---|---|---|
| `SendMessageDTO` | Input | Message payload: `chatId`, `content`, `type` |
| `MessageResponseDTO` | Output | Rendered message: `messageId`, `senderName`, `timestamp`, `isMine` |
| `ChatInboxDTO` | Output | Inbox row: `chatId`, `chatName`, `lastMessagePreview`, `unreadCount` |

## Models / DAO Definitions

### Event Model (managed by `EventDAO`)

| Field | Type | Description |
|---|---|---|
| `eventId` | `String` | Firestore document ID |
| `hostId` | `String` | Creator user ID |
| `title` | `String` | Event name |
| `course` | `String` | Course code |
| `location` | `String` | Study location |
| `description` | `String` | Event details |
| `startTime` | `Timestamp` or `Instant` | Internal time type |
| `endTime` | `Timestamp` or `Instant` | Internal time type |
| `maxCapacity` | `int` | Max participants |
| `participantIds` | `List<String>` | Participant user IDs |

### Student Model (managed by `StudentDAO`)

| Field | Type | Description |
|---|---|---|
| `userId` | `String` | Unique identifier |
| `email` | `String` | YorkU email |
| `fullName` | `String` | Display name |
| `firstName` | `String` | First name |
| `lastName` | `String` | Last name |
| `program` | `String` | Academic program |
| `bio` | `String` | Short biography |
| `profilePic` | `String` | Profile image URL |
| `courses` | `List<String>` | Enrolled courses |
| `attendedEventIds` | `List<String>` | Attended events |

### Chat Model (managed by `ChatDAO`)

| Field | Type | Description |
|---|---|---|
| `chatId` | `String` | Unique ID (`userA_userB` or event-based ID) |
| `type` | `String` | `DIRECT` or `EVENT` |
| `relatedId` | `String` | Linked event ID if type is `EVENT` |
| `chatName` | `String` | Display title |
| `chatImage` | `String` | Chat icon URL |
| `participantIds` | `List<String>` | Participant UIDs |
| `lastMessage` | `Map<String, Object>` | Latest message preview |

### Message Model (sub-collection: `chats/{chatId}/messages`)

| Field | Type | Description |
|---|---|---|
| `messageId` | `String` | Firestore document ID |
| `senderId` | `String` | Sender UID |
| `senderName` | `String` | Cached display name |
| `content` | `String` | Text content |
| `timestamp` | `Timestamp` or `Instant` | Internal time type |
| `type` | `String` | `TEXT`, `IMAGE`, `LOCATION` |

## API Error Contract

| Status | Meaning | Typical Cases |
|---|---|---|
| `401 Unauthorized` | Not authenticated | Missing, invalid, or expired token |
| `403 Forbidden` | Authenticated but not allowed | Resource ownership or policy denied |
| `404 Not Found` | Resource missing | User, event, or chat does not exist |
| `409 Conflict` | State conflict | Duplicate registration, already RSVP'd |
| `422 Unprocessable Entity` | Validation failed | Invalid course code, bad OTP format |
