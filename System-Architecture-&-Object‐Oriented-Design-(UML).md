Welcome to the core architectural blueprint of the Event Lottery System.

This page outlines the Object-Oriented Design (OOD) of our Android application. The UML Class Diagram below serves as the foundation for our development sprints, translating our initial CRC (Class-Responsibility-Collaborator) cards into a concrete, scalable Java architecture.

**Design Philosophy**
To ensure our codebase remains maintainable as the project scales, this architecture strictly adheres to SOLID principles, prioritizing high cohesion and low coupling. We have intentionally separated the application into two distinct layers:

Data Models (Entities): Lightweight, plain Java objects (e.g., Event, Entrant) that hold the state of our application. They contain minimal logic to prevent bloat.

Business Logic (Managers & Services): Dedicated controller classes (e.g., LotteryManager, FirebaseRepository, QRCodeManager) that handle the heavy lifting. By isolating responsibilities, we ensure that complex operations like lottery sampling algorithms and Firebase NoSQL database transactions do not clutter our core data models.

**How to Read This Diagram**
Entities: Represent the core data structures stored in our Firestore database. Note that relationships between Event and Entrant are managed via String IDs (deviceId, eventId) rather than direct object references, optimizing our NoSQL reads/writes.

Managers: Represent the active processes. Arrows indicate dependencies and data flow (e.g., the LotteryManager relies on the FirebaseRepository
<img width="8192" height="5041" alt="Event Management and-2026-03-02-151910" src="https://github.com/user-attachments/assets/a6d92c0e-ad97-4832-ab31-d64a3d274d81" />
 to fetch waitlists and the NotificationService to alert winners).