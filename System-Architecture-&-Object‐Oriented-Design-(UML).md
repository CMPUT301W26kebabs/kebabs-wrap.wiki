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

    %% ══════════════════════════════════════════
    %% INTERFACES / CALLBACKS
    %% ══════════════════════════════════════════

    class EntrantListCallback {
        <<interface>>
        +onEntrantListLoaded(List~Entrant~) void
        +onError(Exception) void
    }

    class LotteryCallback {
        <<interface>>
        +onLotteryComplete(List~String~) void
        +onLotteryError(Exception) void
    }

    class WaitlistCallback {
        <<interface>>
        +onSuccess() void
        +onFailure(Exception) void
    }

    %% ══════════════════════════════════════════
    %% MODELS
    %% ══════════════════════════════════════════

    class Entrant {
        -String deviceId
        -String name
        -String email
        -String phone
        -String profileImageUrl
        +getDeviceId() String
        +getName() String
        +getEmail() String
        +setName(String) void
        +setEmail(String) void
        +toMap() Map
    }

    class Event {
        -String eventId
        -String name
        -String description
        -String organizerDeviceId
        -int maxWaitlistSize
        -List~String~ waitingList
        -List~String~ chosenList
        -List~String~ enrolledList
        -List~String~ declinedList
        -String posterUrl
        -String qrPayload
        +addToWaitingList(String) void
        +removeFromWaitingList(String) void
        +moveToChosen(String) void
        +moveToEnrolled(String) void
        +moveToDeclined(String) void
        +isFull() boolean
        +toMap() Map
    }

    class Notification {
        -String notificationId
        -String recipientDeviceId
        -String eventId
        -String title
        -String message
        -boolean isRead
        -Timestamp createdAt
        +markAsRead() void
        +toMap() Map
    }

    %% ══════════════════════════════════════════
    %% MANAGERS
    %% ══════════════════════════════════════════

    class DeviceAuthManager {
        -Context context
        -FirebaseRepository repository
        +getDeviceId() String
        +authenticateOrRegister(Callback) void
        +isNewUser(String) boolean
    }

    class LotteryManager {
        -EventRepository eventRepository
        -OrganizerNotificationManager notifManager
        +runLottery(Event, int, LotteryCallback) void
        +drawReplacement(Event, LotteryCallback) void
        -sampleRandom(List~String~, int) List~String~
    }

    class QRCodeManager {
        +generateQRCode(String eventId) Bitmap
        +parseQRCode(String raw) String
    }

    class ImageManager {
        -FirebaseStorage storage
        +uploadPoster(Uri, Callback) void
        +getAllImageUrls(Callback) void
        +deleteImage(String url, Callback) void
    }

    class OrganizerNotificationManager {
        -NotificationRepository notifRepo
        +notifyChosenEntrants(List~String~ deviceIds, String eventId) void
    }

    class OrganizerNotifyWaitlist {
        -NotificationRepository notifRepo
        +notifyWaitlist(Event, String message) void
    }

    %% ══════════════════════════════════════════
    %% REPOSITORIES
    %% ══════════════════════════════════════════

    class FirebaseRepository {
        -FirebaseFirestore db
        +saveEntrant(Entrant) void
        +getEntrant(String deviceId, Callback) void
        +getAllEntrants(Callback) void
        +deleteEntrant(String deviceId) void
    }

    class EventRepository {
        -FirebaseFirestore db
        +saveEvent(Event) void
        +getEvent(String eventId, Callback) void
        +getAllEvents(Callback) void
        +getEventsByOrganizer(String deviceId, Callback) void
        +updateEvent(Event) void
        +deleteEvent(String eventId) void
    }

    class NotificationRepository {
        -FirebaseFirestore db
        +saveNotification(Notification) void
        +getNotificationsForUser(String deviceId, Callback) void
        +markAsRead(String notifId) void
        +deleteNotification(String notifId) void
    }

    %% ══════════════════════════════════════════
    %% ADAPTERS
    %% ══════════════════════════════════════════

    class EventAdapter {
        -List~Event~ events
        -OnItemClickListener listener
        +setEvents(List~Event~) void
        +onBindViewHolder(ViewHolder, int) void
        +getItemCount() int
    }

    class EntrantAdapter {
        -List~Entrant~ entrants
        +setEntrants(List~Entrant~) void
        +onBindViewHolder(ViewHolder, int) void
        +getItemCount() int
    }

    class EnrolledEntrantAdapter {
        -List~Entrant~ enrolledList
        +setEnrolled(List~Entrant~) void
        +onBindViewHolder(ViewHolder, int) void
        +getItemCount() int
    }

    class WinnerAdapter {
        -List~String~ winnerIds
        +setWinners(List~String~) void
        +onBindViewHolder(ViewHolder, int) void
        +getItemCount() int
    }

    class ProfileAdapter {
        -List~Entrant~ profiles
        -OnItemClickListener listener
        +setProfiles(List~Entrant~) void
        +onBindViewHolder(ViewHolder, int) void
        +getItemCount() int
    }

    class NotificationAdapter {
        -List~Notification~ notifications
        +setNotifications(List~Notification~) void
        +onBindViewHolder(ViewHolder, int) void
        +getItemCount() int
    }

    %% ══════════════════════════════════════════
    %% ADMIN UI
    %% ══════════════════════════════════════════

    class AdminEventsActivity {
        -EventRepository eventRepo
        -EventAdapter adapter
        +onCreate() void
        +loadAllEvents() void
        +onEventDeleted() void
    }

    class AdminEventDetailDialog {
        -Event event
        -EventRepository eventRepo
        -ImageManager imageManager
        +show() void
        +onDeleteClicked() void
    }

    class AdminProfilesActivity {
        -FirebaseRepository firebaseRepo
        -ProfileAdapter adapter
        +onCreate() void
        +loadAllProfiles() void
        +onProfileDeleted() void
    }

    class AdminProfileDetailDialog {
        -Entrant entrant
        -FirebaseRepository firebaseRepo
        +show() void
        +onDeleteClicked() void
    }

    %% ══════════════════════════════════════════
    %% UI ACTIVITIES
    %% ══════════════════════════════════════════

    class MainActivity {
        -DeviceAuthManager authManager
        +onCreate() void
        +routeUser(Entrant) void
        +setupNavigation() void
    }

    class EntrantSignUpActivity {
        -Entrant entrant
        -FirebaseRepository firebaseRepo
        -DeviceAuthManager authManager
        +onCreate() void
        +validateForm() boolean
        +onSaveClicked() void
    }

    class CreateEventActivity {
        -Event event
        -EventRepository eventRepo
        -ImageManager imageManager
        -QRCodeManager qrManager
        +onCreate() void
        +onSaveClicked() void
        +onUploadPosterClicked() void
    }

    class EventListsViewActivity {
        -EventRepository eventRepo
        -EventAdapter adapter
        +onCreate() void
        +loadEvents() void
    }

    class MyEventsActivity {
        -EventRepository eventRepo
        -EventAdapter adapter
        -DeviceAuthManager authManager
        +onCreate() void
        +loadMyEvents() void
    }

    class EventActivity {
        -Event event
        -EventRepository eventRepo
        -EntrantAdapter entrantAdapter
        +onCreate() void
        +onJoinWaitlistClicked() void
        +loadWaitingList() void
    }

    class BookedEventsActivity {
        -EventRepository eventRepo
        -EventAdapter adapter
        -DeviceAuthManager authManager
        +onCreate() void
        +loadBookedEvents() void
    }

    class QrAccessActivity {
        -QRCodeManager qrManager
        +onCreate() void
        +startScanner() void
        +onScanResult(String raw) void
    }

    class EventQRActivity {
        -QRCodeManager qrManager
        +onCreate() void
        +displayQRCode(String eventId) void
        +onShareClicked() void
    }

    class InvitationActivity {
        -Event event
        -Entrant entrant
        -NotificationRepository notifRepo
        +onCreate() void
        +onAcceptClicked() void
        +onDeclineClicked() void
    }

    class AcceptDeclineActivity {
        -Event event
        -EventRepository eventRepo
        -LotteryManager lotteryManager
        -NotificationRepository notifRepo
        +onCreate() void
        +processAccept() void
        +processDecline() void
    }

    class EnrolledListActivity {
        -Event event
        -EventRepository eventRepo
        -EnrolledEntrantAdapter adapter
        +onCreate() void
        +loadEnrolledEntrants() void
    }

    class RunLotteryActivity {
        -LotteryManager lotteryManager
        -WinnerAdapter winnerAdapter
        -Event event
        +onCreate() void
        +onRunLotteryClicked() void
        +onLotteryComplete(List~String~) void
    }

    class ManagePosterActivity {
        -Event event
        -EventRepository eventRepo
        -ImageManager imageManager
        +onCreate() void
        +onUploadClicked() void
        +onDeletePosterClicked() void
    }

    class NotificationsActivity {
        -NotificationRepository notifRepo
        -NotificationAdapter adapter
        -DeviceAuthManager authManager
        +onCreate() void
        +loadNotifications() void
    }

    %% ══════════════════════════════════════════
    %% RELATIONSHIPS
    %% ══════════════════════════════════════════

    %% ── Interface implementations ──
    EventActivity ..|> EntrantListCallback
    RunLotteryActivity ..|> LotteryCallback
    EntrantSignUpActivity ..|> WaitlistCallback
    AcceptDeclineActivity ..|> WaitlistCallback

    %% ── Model associations ──
    Event "1" o-- "*" Entrant : holds deviceId lists
    Notification --> Entrant : recipient
    Notification --> Event : references

    %% ── Manager → Repository / Model dependencies ──
    DeviceAuthManager --> FirebaseRepository : uses
    DeviceAuthManager --> Entrant : creates / fetches

    LotteryManager --> Event : reads and updates
    LotteryManager --> EventRepository : persists draw results
    LotteryManager --> OrganizerNotificationManager : triggers winner alerts
    LotteryManager ..> LotteryCallback : fires result

    QRCodeManager --> Event : encodes eventId

    ImageManager --> FirebaseRepository : stores URLs

    OrganizerNotificationManager --> Notification : creates
    OrganizerNotificationManager --> NotificationRepository : persists

    OrganizerNotifyWaitlist --> Event : reads waitingList
    OrganizerNotifyWaitlist --> Notification : creates
    OrganizerNotifyWaitlist --> NotificationRepository : persists

    %% ── Repository dependencies ──
    EventRepository --> FirebaseRepository : extends / wraps
    EventRepository ..> WaitlistCallback : fires result
    EventRepository ..> EntrantListCallback : fires result
    NotificationRepository --> FirebaseRepository : extends / wraps

    %% ── Adapter → Model bindings ──
    EventAdapter --> Event : binds
    EntrantAdapter --> Entrant : binds
    EnrolledEntrantAdapter --> Entrant : binds
    WinnerAdapter --> Entrant : binds
    ProfileAdapter --> Entrant : binds
    NotificationAdapter --> Notification : binds

    %% ── Admin UI dependencies ──
    AdminEventsActivity --> EventRepository : fetches all events
    AdminEventsActivity --> EventAdapter : drives RecyclerView
    AdminEventsActivity --> AdminEventDetailDialog : launches on click
    AdminEventDetailDialog --> Event : displays
    AdminEventDetailDialog --> EventRepository : deletes event
    AdminEventDetailDialog --> ImageManager : deletes poster
    AdminProfilesActivity --> FirebaseRepository : fetches all profiles
    AdminProfilesActivity --> ProfileAdapter : drives RecyclerView
    AdminProfilesActivity --> AdminProfileDetailDialog : launches on click
    AdminProfileDetailDialog --> Entrant : displays
    AdminProfileDetailDialog --> FirebaseRepository : deletes entrant

    %% ── UI Activity dependencies ──
    MainActivity --> DeviceAuthManager : authenticates on launch
    MainActivity --> Entrant : receives profile

    EntrantSignUpActivity --> Entrant : builds profile
    EntrantSignUpActivity --> FirebaseRepository : saves profile
    EntrantSignUpActivity --> DeviceAuthManager : gets deviceId

    CreateEventActivity --> Event : creates
    CreateEventActivity --> EventRepository : saves event
    CreateEventActivity --> ImageManager : uploads poster
    CreateEventActivity --> QRCodeManager : generates QR

    EventListsViewActivity --> EventRepository : fetches all events
    EventListsViewActivity --> EventAdapter : drives RecyclerView

    MyEventsActivity --> EventRepository : fetches by organizer
    MyEventsActivity --> EventAdapter : drives RecyclerView

    EventActivity --> Event : displays
    EventActivity --> EventRepository : joins waitlist / fetches lists
    EventActivity --> EntrantAdapter : drives waitlist RecyclerView

    BookedEventsActivity --> EventRepository : fetches by deviceId
    BookedEventsActivity --> EventAdapter : drives RecyclerView
    BookedEventsActivity --> DeviceAuthManager : gets deviceId

    QrAccessActivity --> QRCodeManager : parses scan result

    EventQRActivity --> QRCodeManager : generates QR bitmap

    InvitationActivity --> Event : displays details
    InvitationActivity --> Entrant : current user
    InvitationActivity --> NotificationRepository : marks notification read

    AcceptDeclineActivity --> Event : updates lists
    AcceptDeclineActivity --> EventRepository : persists changes
    AcceptDeclineActivity --> LotteryManager : draws replacement on decline
    AcceptDeclineActivity --> NotificationRepository : acknowledges notification

    EnrolledListActivity --> Event : reads enrolledList
    EnrolledListActivity --> EventRepository : fetches entrant details
    EnrolledListActivity --> EnrolledEntrantAdapter : drives RecyclerView

    RunLotteryActivity --> LotteryManager : runs draw
    RunLotteryActivity --> WinnerAdapter : displays chosen list

    ManagePosterActivity --> ImageManager : upload / delete poster
    ManagePosterActivity --> Event : updates posterUrl
    ManagePosterActivity --> EventRepository : persists updated event

    NotificationsActivity --> NotificationRepository : fetches notifications
    NotificationsActivity --> NotificationAdapter : drives RecyclerView