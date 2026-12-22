# SDA Lab 01 — Student Course Registration System

**Course:** Software Design & Architecture (SEC-532)  
**Lab:** Week 1 — Foundations of Software Design & Architecture  
**Project:** Student Course Registration System

> **Note:** The supplied Lecture 1 PDF describes the expected lab outputs (actors/stakeholders, responsibilities, candidate classes, and an initial design model), but it does not provide a separate requirements scenario. This repository therefore uses a clearly stated example scenario based on the course-registration concepts shown in the lecture. Replace or adapt the assumptions if your instructor provides a different scenario.

## 1. Problem Statement

A university needs a simple system that allows students to view available courses and register for courses offered in a semester. The system should allow authorized staff to manage course information and review registrations. The design should keep responsibilities separate and make it possible to change internal storage or notification services without changing the main registration rules.

## 2. Objectives

- Identify the people and external systems that interact with the system.
- Assign clear responsibilities to the main parts of the system.
- Identify candidate classes and their relationships.
- Prepare an initial UML class model.
- Apply abstraction, modularity, information hiding, and separation of concerns.
- Recognize design trade-offs.

## 3. Scope and Assumptions

### In scope
- Student sign-in (authentication is represented at a high level).
- Viewing the course catalog.
- Registering for an available course.
- Viewing a student's registrations.
- Staff creating or updating course offerings.
- Sending a registration confirmation.

### Assumptions
- Each course offering belongs to one semester.
- A student may register for multiple course offerings.
- A course offering has a capacity.
- Registration is accepted only if seats are available and the student is not already registered.
- Payment, timetable-conflict checking, grading, and full university identity integration are outside this initial model.

## 4. Actors and Stakeholders

| Actor / Stakeholder | Role | Main interaction or interest |
|---|---|---|
| Student | Primary user | Views courses, registers, and checks registrations |
| Registrar / Admin | Staff user | Creates and updates course offerings; reviews registrations |
| Notification Service | External system | Delivers registration confirmations |
| University Management | Stakeholder | Wants reliable and understandable registration records |

## 5. Candidate Responsibilities

| Component / Class | Responsibility |
|---|---|
| `Student` | Holds student identity and profile information |
| `Course` | Holds general course details such as code, title, and credit hours |
| `CourseOffering` | Represents a course available in a particular semester and tracks capacity |
| `Registration` | Represents the relationship between a student and a course offering |
| `CourseCatalog` | Provides course-offering search and listing operations |
| `RegistrationService` | Coordinates registration and applies registration rules |
| `RegistrationRepository` | Defines how registrations are saved and retrieved |
| `NotificationService` | Defines the operation for sending a confirmation |
| `AdminService` | Coordinates staff operations for course offerings |

## 6. Candidate Classes

### Student
- **Attributes:** `studentId`, `name`, `email`
- **Operations:** `viewRegistrations()`

### Course
- **Attributes:** `courseCode`, `title`, `creditHours`
- **Operations:** `getCourseDetails()`

### CourseOffering
- **Attributes:** `offeringId`, `semester`, `capacity`, `enrolledCount`
- **Operations:** `hasAvailableSeat()`, `reserveSeat()`

### Registration
- **Attributes:** `registrationId`, `registrationDate`, `status`
- **Operations:** `confirm()`, `cancel()`

### CourseCatalog
- **Operations:** `listAvailableCourses()`, `findOffering()`

### RegistrationService
- **Operations:** `registerStudent()`, `getStudentRegistrations()`
- **Purpose:** Coordinates the use case; it does not directly manage database details.

### RegistrationRepository
- **Operations:** `save()`, `findByStudentId()`, `exists()`
- **Purpose:** Abstract storage behind an interface.

### NotificationService
- **Operations:** `sendRegistrationConfirmation()`
- **Purpose:** Hides the details of the external email/SMS provider.

### AdminService
- **Operations:** `createOffering()`, `updateOffering()`

## 7. Initial UML Class Diagram

The following Mermaid class diagram can be viewed in GitHub Markdown when Mermaid rendering is supported.

```mermaid
classDiagram
    class Student {
      +String studentId
      +String name
      +String email
      +viewRegistrations()
    }

    class Course {
      +String courseCode
      +String title
      +int creditHours
      +getCourseDetails()
    }

    class CourseOffering {
      +String offeringId
      +String semester
      +int capacity
      +int enrolledCount
      +hasAvailableSeat()
      +reserveSeat()
    }

    class Registration {
      +String registrationId
      +Date registrationDate
      +String status
      +confirm()
      +cancel()
    }

    class CourseCatalog {
      +listAvailableCourses()
      +findOffering()
    }

    class RegistrationService {
      +registerStudent()
      +getStudentRegistrations()
    }

    class RegistrationRepository {
      <<interface>>
      +save()
      +findByStudentId()
      +exists()
    }

    class NotificationService {
      <<interface>>
      +sendRegistrationConfirmation()
    }

    class AdminService {
      +createOffering()
      +updateOffering()
    }

    Course "1" --> "0..*" CourseOffering : has
    Student "1" --> "0..*" Registration : makes
    CourseOffering "1" --> "0..*" Registration : receives
    CourseCatalog ..> CourseOffering : searches
    RegistrationService ..> CourseCatalog : uses
    RegistrationService ..> RegistrationRepository : uses
    RegistrationService ..> NotificationService : uses
    AdminService ..> CourseOffering : manages
```

## 8. Applying the Four Design Principles

### 8.1 Abstraction
The `RegistrationRepository` exposes operations such as `save()` and `findByStudentId()`. The registration service does not need to know the database queries or storage technology.

### 8.2 Modularity
Responsibilities are divided into focused parts: catalog, registration, administration, repository, and notification. A change to notification delivery should not require rewriting course-search logic.

### 8.3 Information Hiding
The repository interface hides database implementation details. The notification interface hides provider-specific email or SMS details. Other parts use the public operations rather than depending on those internal details.

### 8.4 Separation of Concerns
`RegistrationService` coordinates the registration use case, `CourseOffering` handles seat availability, the repository handles persistence, and the notification service handles confirmation delivery. These concerns are not mixed into one large class.

## 9. Example Registration Flow

1. The student asks to register for a course offering.
2. `RegistrationService` asks `CourseCatalog` to find the offering.
3. The service checks whether the student is already registered using `RegistrationRepository`.
4. The service checks seat availability through `CourseOffering`.
5. If the rules pass, the service creates a `Registration` and saves it through the repository.
6. The service requests a confirmation through `NotificationService`.
7. The system returns the registration result to the student.

## 10. Design Trade-offs

| Decision | Benefit | Cost / trade-off |
|---|---|---|
| Separate repository interface | Storage can be changed with less impact on business logic | Adds an interface and an extra abstraction |
| Separate notification service | Email/SMS provider can be replaced independently | Requires coordination between services |
| Keep the first version as a modular application | Simpler to build, test, and deploy for a small initial system | May need restructuring if scale or availability requirements grow |
| Track capacity on `CourseOffering` | Makes seat availability explicit | Concurrent registrations will eventually need transaction/locking rules |

## 11. Quality Considerations

- **Understandability:** Each class has a focused responsibility.
- **Testability:** Registration rules can be tested separately from storage and notifications.
- **Change-friendliness:** Interfaces reduce dependency on external implementations.
- **Modularity:** Related changes should remain within the responsible component.
- **Fit for constraints:** The initial design avoids unnecessary distributed-system complexity.

## 12. Conclusion

The Student Course Registration System demonstrates how requirements can be translated into actors, responsibilities, candidate classes, and an initial design model. The design applies abstraction, modularity, information hiding, and separation of concerns. It is an initial model, not a final implementation; further requirements such as prerequisites, timetable conflicts, authentication details, and concurrent seat allocation would need to be clarified before implementation.

## 13. Reference

- **SDA Lecture 1.pdf**, Week 1: Foundations of Software Design & Architecture.
- Relevant lecture topics: architecture vs. detailed design; abstraction; modularity; information hiding; separation of concerns; design trade-offs; next lab connection.
