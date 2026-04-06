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
%% UML-style class diagrams for the kebabs-wrap Android app (CMPUT 301).
%% Render with Mermaid (https://mermaid.js.org): VS Code extension, GitHub, or mermaid.live
%% Source: app/src/main/java — 68 application classes.
---
title: "kebabs-wrap — Domain, data layer, and services"
---
classDiagram
  direction TB
  class AppCompatActivity {
    <<Android>>
  }
  class BottomSheetDialogFragment {
    <<Android>>
  }
  class RecyclerView_Adapter {
    <<Android>>
  }
  namespace models {
    class Entrant {
      +Firestore users document
    }
    class Event {
      +Firestore events document
    }
    class EventComment
    class Notification
    class NotificationLog
    class RegistrationHistoryItem
    class RegistrationStatus {
      <<enumeration>>
      WAITING_LIST
      SELECTED
      INVITED
      ENROLLED
      CANCELLED
    }
  }
  namespace repository {
    class FirebaseRepository {
      -FirebaseFirestore db
      +getInstance() FirebaseRepository
      +RepoCallback~T~
    }
    class EventRepository
    class NotificationRepository
    class FollowRepository
  }
  namespace managers {
    class DeviceAuthManager
    class ImageManager
    class LotteryManager
    class OrganizerNotificationManager
    class QRCodeManager
  }
  namespace callbacks {
    interface EntrantListCallback
    interface LotteryCallback
    interface WaitlistCallback
  }
  class OrganizerPermissionHelper {
    <<utility>>
  }
  RegistrationHistoryItem *-- Event : event
  RegistrationHistoryItem --> RegistrationStatus : status
  FirebaseRepository ..> Entrant : reads writes
  FirebaseRepository ..> Event : reads writes
  FirebaseRepository ..> RegistrationHistoryItem : builds
  EventRepository ..> Entrant
  EventRepository ..> Event
  NotificationRepository ..> Notification
  FollowRepository ..> NotificationRepository : creates
  FollowRepository ..> Notification
  OrganizerNotificationManager --> EventRepository : uses
  OrganizerNotificationManager --> NotificationRepository : uses
  OrganizerNotificationManager ..> Notification
  OrganizerNotificationManager ..> Entrant
  OrganizerNotificationManager ..> Event
  LotteryManager ..> LotteryCallback
  LotteryManager ..> Event
  LotteryManager ..> Entrant
  FirebaseRepository ..> EntrantListCallback
  FirebaseRepository ..> WaitlistCallback
  AppCompatActivity <|-- SplashActivity
  AppCompatActivity <|-- HomeActivity
  AppCompatActivity <|-- EventDetailsActivity
---
title: "kebabs-wrap — UI (activities & dialogs)"
---
classDiagram
  direction TB
  class AppCompatActivity {
    <<Android>>
  }
  class BottomSheetDialogFragment {
    <<Android>>
  }
  AppCompatActivity <|-- MainActivity
  AppCompatActivity <|-- SplashActivity
  AppCompatActivity <|-- HomeActivity
  AppCompatActivity <|-- BrowseEventsActivity
  AppCompatActivity <|-- BookedEventsActivity
  AppCompatActivity <|-- QrAccessActivity
  AppCompatActivity <|-- EntrantSignUpActivity
  AppCompatActivity <|-- ProfileActivity
  AppCompatActivity <|-- EditProfileActivity
  AppCompatActivity <|-- EventDetailsActivity
  AppCompatActivity <|-- EventActivity
  AppCompatActivity <|-- NotificationsActivity
  AppCompatActivity <|-- AcceptDeclineActivity
  AppCompatActivity <|-- CreateEventActivity
  AppCompatActivity <|-- MyEventsActivity
  AppCompatActivity <|-- ManageEventActivity
  AppCompatActivity <|-- ManagePosterActivity
  AppCompatActivity <|-- RunLotteryActivity
  AppCompatActivity <|-- InviteGuestsActivity
  AppCompatActivity <|-- EnrolledListActivity
  AppCompatActivity <|-- ModerateCommentsActivity
  AppCompatActivity <|-- EventQRActivity
  AppCompatActivity <|-- QRScannerActivity
  AppCompatActivity <|-- FollowerBroadcastActivity
  AppCompatActivity <|-- OrganizerProfileActivity
  AppCompatActivity <|-- EntrantMapActivity
  AppCompatActivity <|-- AdminEventsActivity
  AppCompatActivity <|-- AdminProfilesActivity
  AppCompatActivity <|-- AdminImagesActivity
  AppCompatActivity <|-- AdminCommentsActivity
  AppCompatActivity <|-- AdminNotificationLogsActivity
  BottomSheetDialogFragment <|-- AdminEventDetailDialog
  BottomSheetDialogFragment <|-- AdminProfileDetailDialog
---
title: "kebabs-wrap — RecyclerView adapters"
---
classDiagram
  direction TB
  class RecyclerView_Adapter {
    <<Android>>
  }
  RecyclerView_Adapter <|-- HomeEventAdapter
  RecyclerView_Adapter <|-- EventAdapter
  RecyclerView_Adapter <|-- GuestInviteAdapter
  RecyclerView_Adapter <|-- NotificationAdapter
  RecyclerView_Adapter <|-- ProfileAdapter
  RecyclerView_Adapter <|-- ImageAdapter
  RecyclerView_Adapter <|-- RegistrationHistoryAdapter
  RecyclerView_Adapter <|-- EntrantAdapter
  RecyclerView_Adapter <|-- EnrolledEntrantAdapter
  RecyclerView_Adapter <|-- EventCommentAdapter
  RecyclerView_Adapter <|-- MyEventsAdapter
  RecyclerView_Adapter <|-- WinnerAdapter
  RecyclerView_Adapter <|-- AdminCommentsAdapter
  RecyclerView_Adapter <|-- AdminNotificationLogsAdapter