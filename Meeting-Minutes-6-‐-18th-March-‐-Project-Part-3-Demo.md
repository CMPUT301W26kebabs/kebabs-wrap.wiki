#Project Part 3 Lab Demo

**Date:** 18th March 2026
**Attendees:** All team members

---

## Key Decisions & Updates

### Authentication
- Removed password-based login  
- Users will register/login using **device ID only**

### Roles
- All users are **entrants by default**
- Users who create events become **organizers**

### Lottery System
- Enable **automatic replacement system**
  - If a selected entrant declines, another entrant is automatically selected from the waiting list

### Admin
- Admins will be **hardcoded** (no dynamic role assignment)

---

## Pending Features / Tasks

### Admin Features
- Remove/delete events  
- Upload event images  
- Browse/view uploaded images  

---

## Action Items
- Send email regarding clarification of the **Follow feature**

---

## Notes
- Notification system assumes existence of a **winners table**
- Current focus: sending notifications to selected users