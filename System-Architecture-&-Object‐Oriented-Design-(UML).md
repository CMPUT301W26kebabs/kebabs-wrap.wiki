# System Architecture & Object-Oriented Design (UML)

Welcome to the core architectural blueprint of the Event Lottery System. 

This page outlines the Object-Oriented Design (OOD) of our Android application. The UML Class Diagram below serves as the foundation for our development sprints, translating our initial CRC (Class-Responsibility-Collaborator) cards into a concrete, scalable Java architecture.

### 🏗️ Design Philosophy
To ensure our codebase remains maintainable as the project scales, this architecture strictly adheres to **SOLID principles**, prioritizing **high cohesion and low coupling**. We have intentionally separated the application into two distinct layers:

* **Data Models (Entities):** Lightweight, plain Java objects (e.g., `Event`, `Entrant`) that hold the state of our application. They contain minimal logic to prevent bloat.
* **Business Logic (Managers & Services):** Dedicated controller classes (e.g., `LotteryManager`, `FirebaseRepository`, `QRCodeManager`) that handle the heavy lifting. By isolating responsibilities, we ensure that complex operations like lottery sampling algorithms and Firebase NoSQL database transactions do not clutter our core data models.

### 📖 How to Read This Diagram
* **Entities:** Represent the core data structures stored in our Firestore database. Note that relationships between `Event` and `Entrant` are managed via String IDs (`deviceId`, `eventId`) rather than direct object references, optimizing our NoSQL reads/writes.
* **Managers:** Represent the active processes. Arrows indicate dependencies and data flow (e.g., the `LotteryManager` relies on the `FirebaseRepository` to fetch waitlists and the `NotificationService` to alert winners).

```mermaid
classDiagram
    %% Entities / Data Models
    class Entrant {
        -String deviceId
        -String name
        -String email
        -String phoneNumber
        -boolean isAdmin
        -boolean isOrganizer
        +getDeviceId() String
        +getName() String
        +setName(String name)
        +getEmail() String
        +setEmail(String email)
    }

    class Event {
        -String eventId
        -String name
        -String description
        -Date registrationStart
        -Date registrationEnd
        -int capacity
        -int maxWaitlistCapacity
        -String posterUrl
        -String organizerId
        -boolean isGeolocationRequired
        +getEventId() String
        +getName() String
        +getCapacity() int
        +getOrganizerId() String
    }

    %% Managers / Business Logic
    class LotteryManager {
        +drawWinners(String eventId, int count) void
        +drawReplacement(String eventId) void
    }

    class FirebaseRepository {
        +addEntrantToWaitlist(String eventId, String deviceId) void
        +fetchEvent(String eventId) Event
        +removeEvent(String eventId) void
        +saveEntrant(Entrant entrant) void
        +getEntrant(String deviceId) Entrant
    }

    class DeviceAuthManager {
        +getHardwareId() String
        +authenticateUser(String deviceId) boolean
    }

    class QRCodeManager {
        +generateQRCode(String eventId) Bitmap
        +parseQRCode(String rawData) String
    }

    class ImageManager {
        +uploadPoster(Uri imageUri) String
        +deletePoster(String url) void
    }

    class NotificationService {
        +sendWinnerAlert(String deviceId, String eventId) void
        +broadcastToWaitlist(String eventId, String message) void
    }

    %% Relationships and Dependencies
    FirebaseRepository --> Event : manages
    FirebaseRepository --> Entrant : manages
    
    LotteryManager ..> FirebaseRepository : uses
    LotteryManager ..> NotificationService : triggers
    LotteryManager ..> Event : processes
    
    DeviceAuthManager ..> FirebaseRepository : uses
    
    QRCodeManager ..> Event : references
    ImageManager ..> Event : modifies
    
    Event "*" -- "*" Entrant : interacts via IDs