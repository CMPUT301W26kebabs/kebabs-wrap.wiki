# System Architecture – CRC Cards

## Overview

This document defines the responsibilities and collaborators of the core classes in the Event Management system. The system follows separation of concerns by dividing responsibilities between entity classes, business logic managers, and service layers.

---

# Entity Classes

## Event

| Responsibilities | Collaborators |
|------------------|---------------|
| Maintain core event attributes (name, dates, capacity limits). | — |
| Manage the waiting list (add, remove, and organize entrants). | Entrant |
| Maintain entrant state lists (selected, enrolled, declined). | Entrant |
| Provide event data to persistence layer. | FirebaseRepository |

---

## Entrant

| Responsibilities | Collaborators |
|------------------|---------------|
| Maintain user profile information. | — |
| Store and expose unique device identifier. | DeviceAuthManager |
| Maintain participation status for events. | Event |
| Provide entrant data to persistence layer. | FirebaseRepository |

---

# Business Logic Managers

## LotteryManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Execute randomized selection from an event’s waiting list. | Event |
| Handle declined invitations and select replacements. | Event |
| Update entrant status based on lottery outcome. | Entrant |
| Trigger notification dispatch upon selection. | NotificationService |

---

## DeviceAuthManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Retrieve device hardware identifier. | — |
| Authenticate users via device-based identification. | FirebaseRepository |
| Manage login state lifecycle. | Entrant |

---

# Service Layer

## FirebaseRepository

| Responsibilities | Collaborators |
|------------------|---------------|
| Persist and retrieve Event and Entrant entities. | Event, Entrant |
| Provide browsing and query access methods. | — |
| Handle deletion of stored entities. | Event, Entrant |
| Abstract backend communication from business logic. | All Managers |

---

## QRCodeManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Generate QR codes associated with event identifiers. | Event |
| Decode scanned QR data and resolve event entities. | Event |
| Route users to appropriate event views. | — |

---

## ImageManager

| Responsibilities | Collaborators |
|------------------|---------------|
| Handle upload and storage of event media assets. | Event |
| Associate image URLs with event records. | FirebaseRepository |
| Manage retrieval and deletion of media files. | — |

---

## NotificationService

| Responsibilities | Collaborators |
|------------------|---------------|
| Dispatch targeted notifications to selected entrants. | Entrant |
| Send broadcast notifications to waiting lists. | Event |
| Interface with platform notification APIs. | — |

---

# Design Principles

The system follows:

- Separation of concerns  
- Single Responsibility Principle  
- Clear layering between entity, business logic, and service components  
- Minimal coupling through defined collaborators  
