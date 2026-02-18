# Proposed Architecture for Iteration 2 & Sprint

## Purpose

1. Strictly speaking, the architecture of the previous sprint is fine, but the specific methods required to make this project work needs to be well defined (i.e what classes need to be made? what methods?)
2. Frontend does not have an actual overall layout.


## The differences

Our architecture will now be the following:
1. Frontend (via React) served by vite
2. --> This sends JSON data to the backend, which is translated from JSON to a DTO (basically, a dumb object that only stores variables)
3. --> DTO is then sent to a service, for which then processes it in the middle layer (the business logic)
4. --> The middle layer will require classes called DAOs, which are in essence setters and getters. 

## The Components

For what exact variables are required in the DTO and DAOs, please see schemas below.

### UserService.java

* `void initializeProfile(String firebaseUid, String email, String studentNumber)`
  * After user signs up, create a Student document in Firestore using `firebaseUid` as the document ID. This function
    will also validate if the email is a `@yorku.ca` or `@my.yorku.ca` emailed before creating the entry.

* `ProfileDTO getProfile(String targetId, String viewerId)`
  * Fetches information about the user depending on the viewer's ID (i.e only expose certain information if they are a friend or hide completely if viewer is blocked)

* `void updateProfile(String studentId, ProfileDTO newData)`
  * Updates certain profile information such as "Study Vibe" and "Bio"

* `void addCourse(String studentId, String courseCode)`
  * Validates course code and appends to the Student's courseList

* `void blockStudent(String blockerId, String blockeeId)`
  * Add blockeeId to "blocked" array, which hides information 

### EventService

* `void createEvent(String hostId, EventDTO eventData)`
  * Create new event + validate eventTime is in the future and location is within campus boundaries

* `EventDTO getEventsNearby(Location center, double radiusKm)`
  * Find active events within a specific radius

* `void rsvpToEvent(String studentId, String eventId, Status status)`
  * Update attendee's list. This can be used to stop users from "Going" if the event has reached max capacity.

* `void cancelEvent(String hostId, String eventId)`
  * Mark the event as cancelled and trigger a notification to all RSVP'd students.

### ChatService

* `initiateChat(String userA, String userB)`
  * Create a private chat via Firestore collections. Firestore Chat documents will house the actual information. Firestore Messages are a sub-collection that houses the actual messages. Unique ID can be created from amalgamating user information (i.e student id). Need to set flag that this is a one-on-one chat.

* `initiateChat(EventDTO event)
  * Create a group chat via Firestore collections. Same idea as one-on-one, except with multiple people who are joined to an event. Need to set flag that this is a group chat that's tied to an event.

* `deleteChat(

* `sendMessage(String senderId, String conversationId, String content)`
  * Add to chats/{chatId}/messages sub-collection.  

* `getChatMessages(chatId, int limit)
  * Get chats/{chat_Id}/messages. Specify how many messages to show (latest to oldest). This way, not every messages is being loaded when user initiates a chat.  

## Schemas

* UserRegistrationDTO
* ChatSession
```json

```

* ChatMessage
```java
```

# Disclaimers 


