# CRC Cards — CMPUT 301 Project
*Class–Responsibility–Collaborator Reference Document*

---

## 1. Models

---

### `Entrant`
| Responsibilities | Collaborators |
|---|---|
| Store personal info: name, email, phone (US 01.02.01) | `Event` |
| Store unique device ID for password-free identification (US 01.07.01) | `FirebaseRepository` |
| Track user status per event: waitlisted / chosen / enrolled / declined (US 01.05.02, 01.05.03) | `DeviceAuthManager` |
| Expose getters/setters for all profile fields | |
| Serialize/deserialize to/from Firestore document map | |

---

### `Event`
| Responsibilities | Collaborators |
|---|---|
| Store event details: name, description, dates, location, max waitlist capacity (US 02.01.01, 02.03.01) | `Entrant` |
| Maintain waiting list of entrant device IDs (US 01.01.01, 02.02.01) | `LotteryManager` |
| Maintain chosen list after lottery draw (US 02.06.01) | `EventRepository` |
| Maintain enrolled list after acceptances (US 02.06.03) | `QRCodeManager` |
| Maintain declined list after refusals (US 01.05.03) | `ImageManager` |
| Store organizer device ID as owner reference | |
| Store QR code payload / event URL | |
| Store poster image URL | |
| Serialize/deserialize to/from Firestore document map | |

---

### `Notification`
| Responsibilities | Collaborators |
|---|---|
| Store notification title and message body | `Entrant` |
| Store recipient device ID (target Entrant) | `Event` |
| Store associated event ID | `NotificationRepository` |
| Store timestamp of creation | |
| Track read/unread status | |
| Serialize/deserialize to/from Firestore document map | |

---

## 2. Managers

---

### `DeviceAuthManager`
| Responsibilities | Collaborators |
|---|---|
| Retrieve unique hardware device ID from Android `Settings.Secure` (US 01.07.01) | `FirebaseRepository` |
| Query Firestore to check if device ID already has a profile | `Entrant` |
| If new device: create a new Entrant document in Firestore | |
| If existing device: fetch and return the existing Entrant profile | |
| Provide the device ID as a static utility method for use across the app | |

---

### `LotteryManager`
| Responsibilities | Collaborators |
|---|---|
| Accept an Event and a target count N, then randomly sample N entrant IDs from the waiting list (US 02.05.02) | `Event` |
| Move sampled entrant IDs from waiting list to chosen list in the Event | `Entrant` |
| Detect when a chosen entrant declines, then randomly draw one replacement from remaining waitlist (US 02.05.03) | `OrganizerNotificationManager` |
| Update Event document in Firestore after draw or replacement | `EventRepository` |
| Invoke OrganizerNotificationManager to send 'Winner' alerts to chosen entrants | `LotteryCallback` |
| Fire `LotteryCallback` on success or failure | |

---

### `QRCodeManager`
| Responsibilities | Collaborators |
|---|---|
| Generate a QR code Bitmap encoding the event's unique ID / deep link URL (US 02.01.01) | `Event` |
| Return the Bitmap to the calling Activity for display or storage | `EventQRActivity` |
| Parse a scanned QR code string and extract the target Event ID (US 01.06.01) | `QrAccessActivity` |
| Provide the Event ID to the calling Activity so it can navigate to EventActivity | |

---

### `ImageManager`
| Responsibilities | Collaborators |
|---|---|
| Accept a Uri from the image picker and upload it to Firebase Storage (US 02.04.01) | `FirebaseRepository` |
| Return the download URL of the uploaded image to the caller | `Event` |
| Attach the returned URL to the Event's `posterUrl` field | `ManagePosterActivity` |
| Fetch a list of all image URLs in Firebase Storage for admin browsing (US 03.06.01) | `AdminEventDetailDialog` |
| Delete a specific image from Firebase Storage by URL (US 03.03.01) | |

---

### `OrganizerNotificationManager`
| Responsibilities | Collaborators |
|---|---|
| Build and dispatch "You have been selected!" notifications to each chosen entrant (US 02.05.01, 01.04.01) | `Notification` |
| Accept a list of device IDs (chosen entrants) and create one Notification object per recipient | `NotificationRepository` |
| Persist each Notification to Firestore via NotificationRepository | `LotteryManager` |

---

### `OrganizerNotifyWaitlist`
| Responsibilities | Collaborators |
|---|---|
| Accept an Event and a custom message string (US 02.07.01) | `Event` |
| Retrieve the full waiting list device IDs from the Event | `Notification` |
| Create a Notification object for each waitlisted entrant | `NotificationRepository` |
| Persist all notifications to Firestore via NotificationRepository | |

---

## 3. Repositories

---

### `FirebaseRepository`
| Responsibilities | Collaborators |
|---|---|
| Provide base Firestore and Firebase Storage references to the rest of the app | `Entrant` |
| Save and retrieve Entrant documents from the `users` collection | `EventRepository` |
| Delete an Entrant document by device ID (US 03.02.01) | `NotificationRepository` |
| Fetch all Entrant documents for admin profile browsing (US 03.05.01) | `DeviceAuthManager` |
| Provide authenticated FirebaseAuth / device-ID-based access context | |

---

### `EventRepository`
| Responsibilities | Collaborators |
|---|---|
| Save a new Event document to the `events` Firestore collection | `Event` |
| Fetch a single Event by event ID | `FirebaseRepository` |
| Fetch all Events created by a specific organizer device ID (for MyEventsActivity) | `WaitlistCallback` |
| Fetch all Events for general browsing (US 03.04.01) | `EntrantListCallback` |
| Update an Event document (waiting list, chosen list, enrolled list, poster URL) | |
| Delete an Event document by event ID (US 03.01.01) | |
| Expose async callbacks (`WaitlistCallback`, `EntrantListCallback`) for results | |

---

### `NotificationRepository`
| Responsibilities | Collaborators |
|---|---|
| Save a new Notification document to the `notifications` Firestore collection | `Notification` |
| Fetch all Notification documents for a given recipient device ID | `FirebaseRepository` |
| Mark a Notification as read by updating its `read` field | |
| Delete a Notification document by notification ID | |

---

## 4. Callbacks & Interfaces

---

### `EntrantListCallback` *(interface)*
| Responsibilities | Collaborators |
|---|---|
| Define `onEntrantListLoaded(List<Entrant>)` for async entrant list fetch results | `EventRepository` |
| Define `onError(Exception)` for failure handling | `FirebaseRepository` |
| Implemented by Activities that need to display lists of Entrants | `EventActivity` |

---

### `LotteryCallback` *(interface)*
| Responsibilities | Collaborators |
|---|---|
| Define `onLotteryComplete(List<String> chosenIds)` callback for a successful draw | `LotteryManager` |
| Define `onLotteryError(Exception)` for failure handling | `RunLotteryActivity` |
| Implemented by RunLotteryActivity to receive results and update the UI | |

---

### `WaitlistCallback` *(interface)*
| Responsibilities | Collaborators |
|---|---|
| Define `onSuccess()` for successful waitlist join or leave operations | `EventRepository` |
| Define `onFailure(Exception)` for error handling | `EntrantSignUpActivity` |
| Implemented by Activities that modify the waiting list | `AcceptDeclineActivity` |

---

## 5. Adapters (RecyclerView)

---

### `EventAdapter`
| Responsibilities | Collaborators |
|---|---|
| Bind a `List<Event>` to a RecyclerView for display | `Event` |
| Inflate event list item XML layout | `EventListsViewActivity` |
| Handle item click: invoke listener to navigate to EventActivity | `MyEventsActivity` |
| Display event name, date, and poster thumbnail per item | |

---

### `EntrantAdapter`
| Responsibilities | Collaborators |
|---|---|
| Bind a `List<Entrant>` to a RecyclerView for the waiting list display | `Entrant` |
| Inflate entrant list item XML layout | `EventActivity` |
| Display entrant name and email per row | |
| Handle item click for organizer to view entrant details | |

---

### `EnrolledEntrantAdapter`
| Responsibilities | Collaborators |
|---|---|
| Bind a `List<Entrant>` representing enrolled attendees to a RecyclerView | `Entrant` |
| Inflate enrolled list item XML layout | `EnrolledListActivity` |
| Display enrolled entrant name and confirmation status | |

---

### `WinnerAdapter`
| Responsibilities | Collaborators |
|---|---|
| Bind a list of chosen entrant IDs or Entrant objects to a RecyclerView | `Entrant` |
| Display each winner's name after the lottery draw | `RunLotteryActivity` |
| Used on the RunLotteryActivity results screen | |

---

### `ProfileAdapter`
| Responsibilities | Collaborators |
|---|---|
| Bind a `List<Entrant>` to a RecyclerView for admin profile browsing | `Entrant` |
| Display entrant name, email, and device ID per row | `AdminProfilesActivity` |
| Handle item click to open AdminProfileDetailDialog | |

---

### `NotificationAdapter`
| Responsibilities | Collaborators |
|---|---|
| Bind a `List<Notification>` to a RecyclerView | `Notification` |
| Display notification title, message preview, and timestamp per row | `NotificationsActivity` |
| Visually differentiate read vs unread notifications | |
| Handle item click to mark notification as read | |

---

## 6. Admin UI

---

### `AdminEventsActivity`
| Responsibilities | Collaborators |
|---|---|
| Display a RecyclerView of all events in the system (US 03.04.01) | `EventRepository` |
| Fetch all events via EventRepository on load | `EventAdapter` |
| Handle item click: open AdminEventDetailDialog for selected event | `AdminEventDetailDialog` |
| Refresh the list after an event is deleted | |

---

### `AdminEventDetailDialog`
| Responsibilities | Collaborators |
|---|---|
| Display full event details: name, date, description, poster image | `Event` |
| Provide a 'Delete Event' button that calls `EventRepository.deleteEvent()` (US 03.01.01) | `EventRepository` |
| Optionally trigger ImageManager to also delete the event's poster image (US 03.03.01) | `ImageManager` |
| Dismiss and signal AdminEventsActivity to refresh list on deletion | `AdminEventsActivity` |

---

### `AdminProfilesActivity`
| Responsibilities | Collaborators |
|---|---|
| Display a RecyclerView of all user profiles (US 03.05.01) | `FirebaseRepository` |
| Fetch all Entrant documents via FirebaseRepository on load | `ProfileAdapter` |
| Handle item click: open AdminProfileDetailDialog for selected profile | `AdminProfileDetailDialog` |
| Refresh the list after a profile is deleted | |

---

### `AdminProfileDetailDialog`
| Responsibilities | Collaborators |
|---|---|
| Display full profile details: name, email, phone, device ID | `Entrant` |
| Provide a 'Delete Profile' button that calls `FirebaseRepository.deleteEntrant()` (US 03.02.01) | `FirebaseRepository` |
| Dismiss and signal AdminProfilesActivity to refresh after deletion | `AdminProfilesActivity` |

---

## 7. UI Activities

---

### `MainActivity`
| Responsibilities | Collaborators |
|---|---|
| Entry point of the application | `DeviceAuthManager` |
| Invoke DeviceAuthManager to retrieve or create an Entrant profile on first launch (US 01.07.01) | `Entrant` |
| Route user to EntrantSignUpActivity if profile is incomplete | `EntrantSignUpActivity` |
| Display main navigation: browse events, my events, notifications, booked events | `EventListsViewActivity` |
| Detect admin device ID and show admin navigation options | |

---

### `EntrantSignUpActivity`
| Responsibilities | Collaborators |
|---|---|
| Display form fields: name, email, phone, optional profile picture (US 01.02.01) | `Entrant` |
| Validate input and show inline error messages | `FirebaseRepository` |
| Save completed profile to Firestore via FirebaseRepository | `DeviceAuthManager` |
| Navigate to MainActivity on successful save | `MainActivity` |

---

### `CreateEventActivity`
| Responsibilities | Collaborators |
|---|---|
| Display event creation form: name, description, date/time, max waitlist size (US 02.01.01, 02.03.01) | `Event` |
| Allow organizer to upload an event poster via ImageManager (US 02.04.01) | `EventRepository` |
| On save: create Event object and persist via EventRepository | `ImageManager` |
| After save: invoke QRCodeManager to generate QR code and navigate to EventQRActivity | `QRCodeManager` |
| | `EventQRActivity` |

---

### `EventListsViewActivity`
| Responsibilities | Collaborators |
|---|---|
| Fetch and display all events via EventRepository for public browsing | `EventRepository` |
| Render events in a RecyclerView using EventAdapter | `EventAdapter` |
| Handle item click: navigate to EventActivity for the selected event | `EventActivity` |

---

### `MyEventsActivity`
| Responsibilities | Collaborators |
|---|---|
| Fetch and display only events created by the current organizer's device ID | `EventRepository` |
| Render events in a RecyclerView using EventAdapter | `EventAdapter` |
| Handle item click: navigate to EventActivity for management | `EventActivity` |
| Provide a button to navigate to CreateEventActivity | `CreateEventActivity` |

---

### `EventActivity`
| Responsibilities | Collaborators |
|---|---|
| Display all event details for a selected event | `Event` |
| Display the waiting list using EntrantAdapter (US 02.02.01) | `EventRepository` |
| Allow entrant to join waiting list if not already on it (US 01.06.02) | `EntrantAdapter` |
| Allow organizer to navigate to RunLotteryActivity, EnrolledListActivity, ManagePosterActivity | `EntrantListCallback` |
| Fetch entrant list asynchronously via EventRepository using EntrantListCallback | `RunLotteryActivity` |
| | `ManagePosterActivity` |

---

### `BookedEventsActivity`
| Responsibilities | Collaborators |
|---|---|
| Display all events the current entrant has joined (waiting / chosen / enrolled) | `EventRepository` |
| Fetch events by matching device ID against event lists via EventRepository | `EventAdapter` |
| Render in a RecyclerView using EventAdapter | `DeviceAuthManager` |
| Handle item click: navigate to EventActivity or InvitationActivity | `InvitationActivity` |

---

### `QrAccessActivity`
| Responsibilities | Collaborators |
|---|---|
| Launch device camera for QR code scanning (US 01.06.01) | `QRCodeManager` |
| Pass the raw scanned string to `QRCodeManager.parseQRCode()` | `EventActivity` |
| Receive the extracted Event ID from QRCodeManager | |
| Navigate to EventActivity with the resolved Event ID | |

---

### `EventQRActivity`
| Responsibilities | Collaborators |
|---|---|
| Receive a target Event ID (passed from CreateEventActivity) | `QRCodeManager` |
| Invoke `QRCodeManager.generateQRCode(eventId)` to produce a Bitmap | `Event` |
| Display the QR code Bitmap on screen for the organizer to share (US 02.01.01) | `CreateEventActivity` |
| Provide option to save or share the QR code image | |

---

### `InvitationActivity`
| Responsibilities | Collaborators |
|---|---|
| Display the lottery win notification to the chosen entrant (US 01.04.01) | `Event` |
| Show event details so the entrant can make an informed decision | `Entrant` |
| Provide 'Accept' and 'Decline' buttons (US 01.05.02, 01.05.03) | `AcceptDeclineActivity` |
| Navigate to AcceptDeclineActivity with the user's choice | `NotificationRepository` |

---

### `AcceptDeclineActivity`
| Responsibilities | Collaborators |
|---|---|
| Process the entrant's accept or decline response | `Event` |
| On accept: move entrant ID from chosen list to enrolled list (US 01.05.02) | `EventRepository` |
| On decline: move entrant to declined list, invoke `LotteryManager.drawReplacement()` (US 01.05.03, 02.05.03) | `LotteryManager` |
| Update Notification as acknowledged in NotificationRepository | `NotificationRepository` |
| Navigate back to BookedEventsActivity or MainActivity on completion | `WaitlistCallback` |

---

### `EnrolledListActivity`
| Responsibilities | Collaborators |
|---|---|
| Display the final list of enrolled (confirmed) attendees for an event (US 02.06.03) | `Event` |
| Fetch enrolled entrant details from EventRepository and FirebaseRepository | `EventRepository` |
| Render using EnrolledEntrantAdapter in a RecyclerView | `EnrolledEntrantAdapter` |

---

### `RunLotteryActivity`
| Responsibilities | Collaborators |
|---|---|
| Allow organizer to specify the number of winners to draw (US 02.05.02) | `LotteryManager` |
| Invoke `LotteryManager.runLottery(event, count)` on button press | `WinnerAdapter` |
| Display the list of chosen entrants using WinnerAdapter after draw (US 02.06.01) | `LotteryCallback` |
| Receive results via LotteryCallback | `OrganizerNotifyWaitlist` |
| Navigate to OrganizerNotifyWaitlist for post-lottery notifications | `Event` |

---

### `ManagePosterActivity`
| Responsibilities | Collaborators |
|---|---|
| Display the current event poster if one exists (US 02.04.01) | `ImageManager` |
| Launch image picker for organizer to select a new poster | `Event` |
| Upload selected image via ImageManager and update Event's posterUrl | `EventRepository` |
| Allow deletion of the current poster image via ImageManager (US 03.03.01) | |
| Persist updated Event poster URL via EventRepository | |

---

### `NotificationsActivity`
| Responsibilities | Collaborators |
|---|---|
| Fetch all notifications for the current device ID via NotificationRepository | `NotificationRepository` |
| Render notifications in a RecyclerView using NotificationAdapter | `NotificationAdapter` |
| Mark a notification as read when tapped | `Notification` |
| Display empty state if no notifications exist | |
