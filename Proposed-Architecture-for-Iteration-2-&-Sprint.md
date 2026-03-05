# Proposed Architecture for Iteration 2 & Sprint

## Architecture Overview
1. Frontend (React + Vite) sends JSON requests to backend controllers.
2. Controllers map JSON to request models/DTOs and handle HTTP concerns (status codes, validation, auth header parsing).
3. Services execute business logic (auth, events, chat, uploads).
4. DAOs handle Firestore read/write operations only.
5. Models/DTOs define request/response payloads between frontend and backend.

> **Note:** DAO is not "setters/getters." DAO is the data access layer (`create`, `save`, `findById`, query helpers).

---

## Service Components (Business Logic Layer)

## Implemented Services (Current Code)

### AuthService

- `String registerUser(Student student, String password)`
  - Restricts registration to YorkU domains (`@yorku.ca`, `@my.yorku.ca`), creates Firebase Auth user, sends verification email, stores Student profile in Firestore.
- `String loginUser(String email)`
  - Loads Firebase Auth user and denies login if email is not verified.
- `String generateResetLink(String email)`
  - Verifies user existence and sends password reset link by email.

### EventService

- `Event createEvent(Event event)`
  - Creates an event document in Firestore and writes generated `eventId` back.
- `List<Event> getAllEvents()`
  - Returns all Firestore events.
- `boolean deleteEvent(String eventId, String userId)`
  - Deletes event only when request user is the event host.

### ChatService

- `String extractActorId(String authorizationHeader)`
  - Validates `Authorization: Bearer <actorId>` format and extracts actor identity.
- `Chat createDirectChat(String actorId, CreateDirectChatRequest request)`
  - Validates participants, enforces actor membership, de-duplicates existing direct chat.
- `Chat createEventChat(String actorId, String eventId, CreateEventChatRequest request)`
  - Validates event exists and actor is eligible (host/participant), creates or reuses event chat.
- `MessageResponseDTO sendMessage(String actorId, String chatId, SendMessageDTO request)`
  - Enforces chat participation and supports `TEXT`, `LINK`, and `FILE` (with validation).
- `PagedMessagesResponse getChatMessages(String actorId, String chatId, int limit, String before)`
  - Returns paginated message history with cursor support (`before`).
- `boolean hasCompletedSharedSession(String userA, String userB)`
  - Checks overlap in attended events for friend-request eligibility.
- `FriendRequest sendFriendRequest(String actorId, SendFriendRequestDTO request)`
  - Enforces completed shared-session rule and creates pending friend request.

### UploadService

- `FileAttachmentDTO uploadAttachment(MultipartFile file, String actorId)`
  - Validates and stores attachment in local filesystem upload directory; returns metadata + storage path.
- `DownloadedFile loadAttachment(String actorId, String storedFileName, String requestedDownloadName)`
  - Loads stored attachment for download endpoint response.

---

## Planned Services (Not Implemented Yet)

### UserService (Planned)
- `void initializeProfile(String firebaseUid, String email, String studentNumber)`
- `ProfileDTO getProfile(String targetId, String viewerId)`
- `void updateProfile(String studentId, ProfileDTO newData)`
- `void addCourse(String studentId, String courseCode)`
- `void blockStudent(String blockerId, String blockeeId)`

> Kept here intentionally so the original sprint intent is not lost, but these methods are not active in current backend code.

### Future Auth Extensions (Planned)
- Token verification/context extraction DTO flow.
- OTP-based YorkU registration workflow.

### Future Event Extensions (Planned)
- Nearby map query, RSVP workflow, event cancellation notifications.

### Future Chat Extensions (Planned)
- Typing indicators, chat deletion cascade.

---

## Data Transfer Objects (DTOs / Request-Response Models)

DTOs are simple data classes for API input/output (no business logic).

## Implemented DTOs / Request Models

### Chat DTOs (Implemented)

| Name | Direction | Fields |
|---|---|---|
| `CreateDirectChatRequest` | Input | `userA`, `userB` |
| `CreateEventChatRequest` | Input | `chatName`, `participantIds` |
| `SendMessageDTO` | Input | `chatId`, `content`, `type`, `file` |
| `MessageResponseDTO` | Output | `messageId`, `chatId`, `senderId`, `senderName`, `content`, `timestamp`, `type`, `file`, `isMine` |
| `SendFriendRequestDTO` | Input | `targetUserId` |
| `FileAttachmentDTO` | Input/Output | `fileName`, `fileSizeBytes`, `mimeType`, `storagePath` |
| `ChatInboxDTO` | Output | `chatId`, `chatName`, `lastMessagePreview`, `unreadCount` |
| `PagedMessagesResponse` | Output | `messages`, `nextCursor`, `hasMore` |

## Planned DTOs (Not Implemented Yet)

### Student DTOs (Planned)
- `StudentRegistrationDTO`
- `StudentUpdateDTO`
- `StudentProfileDTO`

### Auth DTOs (Planned)
- `SignupStartDTO`
- `VerifyOtpDTO`
- `RegistrationRequestDTO`
- `AuthContextDTO`
- `RegistrationResultDTO`

### Event DTOs (Planned)
- `CreateEventDTO`
- `EventMapPinDTO`
- `EventDetailsDTO`

---

## Models / DAO Definitions

### Event Model (Current Firestore-backed fields)

| Field | Type | Description |
|---|---|---|
| `eventId` | `String` | Firestore document ID |
| `hostId` | `String` | Creator user ID |
| `title` | `String` | Event name |
| `course` | `String` | Course code |
| `location` | `String` | Study location |
| `description` | `String` | Event details |
| `startTime` | `String` | Stored as string in current model |
| `endTime` | `String` | Stored as string in current model |
| `maxCapacity` | `int` | Max participants |
| `participantIds` | `List<String>` | Participant user IDs |

### Student Model (Current fields)

| Field | Type | Description |
|---|---|---|
| `userId` | `String` | Unique identifier |
| `email` | `String` | YorkU email |
| `fullName` | `String` | Display name |
| `firstName` | `String` | First name |
| `lastName` | `String` | Last name |
| `program` | `String` | Academic program |
| `bio` | `String` | Short biography |
| `avatar` | `String` | Profile image URL |
| `courses` | `List<String>` | Enrolled courses |
| `attendedEventIds` | `List<String>` | Attended events |
| `year` | `String` | Academic year |
| `isOnline` | `Boolean` | Online status |
| `joinedDate` | `String` | Date profile was created |
| `location` | `String` | Location of user |
| `twoFAEnabled` | `boolean` | Two-factor authentication |
| `autoTimeout` | `int` | Time until auto-timeout |
| `studyVibes` | `List<String>` | Chosen study preferences |
| `privacySettings` | `Map<String, Boolean>` | Fields chosen to be visible or not |
| `notifications` | `Map<String, Boolean>` | Notification choices |




### Chat Model (managed by `ChatDAO`)

| Field | Type | Description |
|---|---|---|
| `chatId` | `String` | Unique ID (`userA_userB` for direct, `event_<eventId>` for event chat) |
| `type` | `ChatType` | `DIRECT` or `EVENT` |
| `relatedId` | `String` | Linked event ID when type is `EVENT` |
| `chatName` | `String` | Display title |
| `chatImage` | `String` | Chat icon URL (optional) |
| `participantIds` | `List<String>` | Participant UIDs |
| `lastMessage` | `LastMessagePreview` | Latest message preview object |

### LastMessagePreview Model

| Field | Type | Description |
|---|---|---|
| `senderId` | `String` | Last sender ID |
| `content` | `String` | Last message text |
| `type` | `MessageType` | Message type |
| `timestamp` | `String` | Last message timestamp |

### Message Model (sub-collection: `chats/{chatId}/messages`)

| Field | Type | Description |
|---|---|---|
| `messageId` | `String` | Firestore document ID |
| `chatId` | `String` | Parent chat ID |
| `senderId` | `String` | Sender UID |
| `senderName` | `String` | Cached display name (currently actor ID) |
| `content` | `String` | Text content |
| `timestamp` | `String` | Stored timestamp string |
| `timestampEpochMillis` | `long` | Numeric sort key for pagination |
| `type` | `MessageType` | Enum values: `TEXT`, `LINK`, `FILE` |
| `file` | `FileAttachmentDTO` | File metadata for `FILE` messages |

### Enum Definitions

- `ChatType`: `DIRECT`, `EVENT`
- `MessageType`: `TEXT`, `LINK`, `FILE`

> **behavior note:** Message sending now validates by type: `TEXT` content required, `LINK` must be valid `http(s)` URL, and `FILE` requires file metadata.

---

## DAO Interfaces (Current)

### `ChatDAO`
- `Chat create(Chat chat)`
- `Chat save(Chat chat)`
- `Optional<Chat> findById(String chatId)`
- `Optional<Chat> findDirectByParticipants(String userA, String userB)`
- `Optional<Chat> findByRelatedIdAndType(String relatedId, ChatType type)`

### `MessageDAO`
- `Message create(String chatId, Message message)`
- `Message save(String chatId, Message message)`
- `Optional<Message> findById(String chatId, String messageId)`
- `List<Message> listMessages(String chatId, int limit, String beforeCursor)`

### `FriendRequestDAO`
- `FriendRequest create(FriendRequest request)`
- `Optional<FriendRequest> findPendingBetween(String userA, String userB)`

---

## API Surface (Current Chat/Profile + Existing Auth/Event)

### Chat Endpoints
- `POST /api/chats/direct`
- `POST /api/chats/event/{eventId}`
- `POST /api/chats/{chatId}/messages`
- `GET /api/chats/{chatId}/messages?limit={n}&before={messageId?}`
- `POST /api/chats/friend-requests`

### Upload Endpoints
- `POST /api/uploads`
- `GET /api/uploads/files/{actorId}/{fileName}?downloadName={optional}`

### Event Endpoints
- `POST /api/events`
- `GET /api/events`
- `DELETE /api/events/{eventId}?userId={uid}`

### Auth Endpoints
- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/reset-password`

### Profile Endpoints
- `POST /api/studentcontroller/profile/update`
- `GET /api/studentcontroller/profile`
- `PUT /api/studentcontroller/profile/avatar`
- `GET /api/studentcontroller/getstudents`
- `GET /api/studentcontroller/{studentID}`
- `POST /api/studentcontroller/save`
- `PUT /api/studentcontroller/{studentID}/courses`
- `PUT /api/studentcontroller/{studentID}/study-vibes`
- `PUT /api/studentcontroller/{studentID}/privacy-settings`

---

## API Error Contract

| Status | Meaning | Typical Cases |
|---|---|---|
| `401 Unauthorized` | Not authenticated | Missing/invalid Authorization header, malformed bearer token |
| `403 Forbidden` | Authenticated but not allowed | Non-participant sending to chat, non-host deleting event, ineligible friend request |
| `404 Not Found` | Resource missing | Event/chat/message/file does not exist |
| `413 Payload Too Large` | Upload too large | Multipart file exceeds configured upload limits |
| `422 Unprocessable Entity` | Validation failed | Missing required fields, invalid limit, invalid LINK URL, invalid FILE metadata |
| `500 Internal Server Error` | Unexpected backend failure | Firestore/Firebase failure, local I/O failure, uncaught server exception |

> `409 Conflict` remains a valid future status for workflows like duplicate registration or RSVP conflicts, but it is not currently a primary return path in the implemented chat flow.

---