# Group 8 Event Management System

### Software Requirements Specification (SRS)

**Debre Berhan University | College of Computing | Department of Software Engineering**

| Item | Details |
|---|---|
| Project Title | Group 8 Event Management System (Multi-Tenant SaaS Platform) |
| Document Type | Software Requirements Specification (IEEE-style, following the course outline) |
| Course | Fundamentals of Software Engineering |
| Academic Level | 2nd Year, 1st Semester |
| Instructor | Adane B |
| Document Version | 2.0 (revised from the Group 8 SRS of the previous course) |
| Submission Date | [To be confirmed by the group] |
| Submission Method | GitHub repository link |

### Group 8 Members

| No. | Name | Student ID |
|---|---|---|
| 1 | Altaseb Chernet | DBU1601522 |
| 2 | Muluken Kassaw | DBU1601540 |
| 3 | Yohannis Birhane | DBU1601767 |
| 4 | Yonas Getaw | DBU1601772 |

> **Note:** The student ID of Yonas Getaw appeared as "D U1601772" in the earlier document. It is written here as DBU1601772 and must be confirmed by the group.

---

## Declaration

We, the members of Group 8, declare that this Software Requirements Specification is our own work. It is based on the earlier Group 8 SRS for the Event Management System and has been revised according to the course outline provided by the instructor. All sources used are listed in the References section.

| Name | Student ID | Signature | Date |
|---|---|---|---|
| Altaseb Chernet | DBU1601522 | | |
| Muluken Kassaw | DBU1601540 | | |
| Yohannis Birhane | DBU1601767 | | |
| Yonas Getaw | DBU1601772 | | |

## Acknowledgment

We thank our instructor, Adane B, for the guidance and the course outline that shaped this document. We also thank Debre Berhan University, the College of Computing, and the Department of Software Engineering for the learning environment, and the instructor of the earlier Requirement Engineering course for feedback on the first version of this SRS.

> **To be confirmed:** The group should adjust this section to name the people who actually supported the work.

## Abstract

The Group 8 Event Management System (EMS) is a cloud-based, multi-tenant Software-as-a-Service (SaaS) platform for planning, managing, and analysing events such as conferences, weddings, concerts, and exhibitions. Current practice relies on spreadsheets, phone calls, and disconnected tools, which leads to duplicated effort, errors, and poor coordination between organizers, vendors, and attendees. The proposed system centralizes event creation, vendor management, attendee registration, QR-code ticketing, online payment, notifications, newsletters, dashboards, and AI-assisted planning in one platform, with strict data isolation between organizations (tenants).

This SRS specifies 53 functional requirements, a set of measurable non-functional requirements, 10 business rules, and 8 detailed use cases. It also contains system models (use case, sequence, activity, and class diagrams), requirement validation and verification activities, acceptance test scenarios, and a requirements traceability matrix.

**Keywords:** event management, SaaS, multi-tenant, ticketing, vendor management, requirements specification.

---

## Table of Contents

- [List of Figures](#list-of-figures)
- [List of Tables](#list-of-tables)
- [List of Acronyms](#list-of-acronyms)
- [Chapter One: Introduction](#chapter-one-introduction)
  - [1.1 Introduction](#11-introduction)
  - [1.2 Background of the Proposed System](#12-background-of-the-proposed-system)
  - [1.3 Problem Statement](#13-problem-statement)
  - [1.4 Objectives of the Proposed System](#14-objectives-of-the-proposed-system)
  - [1.5 Scope of the Proposed System](#15-scope-of-the-proposed-system)
- [Chapter Two: Overall System Description](#chapter-two-overall-system-description)
  - [2.1 Product Perspective](#21-product-perspective)
  - [2.2 Product Functions](#22-product-functions)
  - [2.3 User Classes and Characteristics](#23-user-classes-and-characteristics)
  - [2.4 Operating Environment](#24-operating-environment)
  - [2.5 Design and Implementation Constraints](#25-design-and-implementation-constraints)
  - [2.6 Stakeholder Identification](#26-stakeholder-identification)
  - [2.7 Requirement Elicitation Methods](#27-requirement-elicitation-methods)
- [Chapter Three: System Requirements](#chapter-three-system-requirements)
  - [3.1 Introduction](#31-introduction)
  - [3.2 Functional Requirements](#32-functional-requirements)
  - [3.3 Non-Functional Requirements](#33-non-functional-requirements)
  - [3.4 Business Rules](#34-business-rules)
- [Chapter Four: System Modeling](#chapter-four-system-modeling)
  - [4.1 Use Case Diagram](#41-use-case-diagram)
  - [4.2 Actor Descriptions](#42-actor-descriptions)
  - [4.3 Detailed Use Case Descriptions](#43-detailed-use-case-descriptions)
  - [4.4 Sequence Diagrams](#44-sequence-diagrams)
  - [4.5 Activity Diagram](#45-activity-diagram)
  - [4.6 Class Diagram](#46-class-diagram)
- [Chapter Five: Requirement Validation and Verification](#chapter-five-requirement-validation-and-verification)
  - [5.1 Introduction](#51-introduction)
  - [5.2 Requirement Validation](#52-requirement-validation)
  - [5.3 Requirement Verification](#53-requirement-verification)
  - [5.4 Acceptance Test Scenarios](#54-acceptance-test-scenarios)
  - [5.5 Requirements Traceability Matrix (RTM)](#55-requirements-traceability-matrix-rtm)
  - [5.6 Requirement Consistency and Completeness](#56-requirement-consistency-and-completeness)
  - [5.7 Ethical, Security, and Privacy Considerations](#57-ethical-security-and-privacy-considerations)
  - [5.8 Conclusion](#58-conclusion)
- [Appendices](#appendices)
- [References](#references)

---

## List of Figures

| No. | Title | Section |
|---|---|---|
| Figure 4.1 | Use Case Diagram of the Group 8 EMS | 4.1 |
| Figure 4.2 | Sequence Diagram: Register for Event and Pay for Ticket | 4.4 |
| Figure 4.3 | Sequence Diagram: Assign Vendor to Event | 4.4 |
| Figure 4.4 | Sequence Diagram: Create Event | 4.4 |
| Figure 4.5 | Activity Diagram: Attendee Registration and Ticketing | 4.5 |
| Figure 4.6 | Class Diagram of the Group 8 EMS | 4.6 |

## List of Tables

| No. | Title | Section |
|---|---|---|
| Table 2.1 | User Classes and Characteristics | 2.3 |
| Table 2.2 | Stakeholders | 2.6 |
| Table 3.1 to 3.11 | Functional Requirements by module | 3.2 |
| Table 3.12 | Non-Functional Requirements | 3.3 |
| Table 3.13 | Business Rules | 3.4 |
| Table 4.1 | Actor Descriptions | 4.2 |
| Table 4.2 to 4.9 | Detailed Use Case Descriptions (UC-01 to UC-08) | 4.3 |
| Table 5.1 | Acceptance Test Scenarios | 5.4 |
| Table 5.2 | Requirements Traceability Matrix | 5.5 |

## List of Acronyms

| Acronym | Meaning |
|---|---|
| AI | Artificial Intelligence |
| API | Application Programming Interface |
| BR | Business Rule |
| CSV | Comma-Separated Values |
| EMS | Event Management System |
| ER | Entity Relationship |
| FR | Functional Requirement |
| GDPR | General Data Protection Regulation |
| HTTPS | Hypertext Transfer Protocol Secure |
| IEEE | Institute of Electrical and Electronics Engineers |
| NFR | Non-Functional Requirement |
| PDF | Portable Document Format |
| QR | Quick Response (code) |
| RBAC | Role-Based Access Control |
| RTM | Requirements Traceability Matrix |
| SaaS | Software as a Service |
| SMS | Short Message Service |
| SRS | Software Requirements Specification |
| UC | Use Case |
| UI | User Interface |

---

# Chapter One: Introduction

## 1.1 Introduction

This document is the Software Requirements Specification (SRS) of the **Group 8 Event Management System (EMS)**. It describes what the system shall do, who will use it, and the constraints under which it will be built. It is intended for the project team, the course instructor, and any reader who needs to understand the system's requirements before design and implementation.

The document follows the structure required in the course outline for Fundamentals of Software Engineering and applies IEEE 29148 principles where they fit: each requirement has a unique identifier, is stated in a verifiable way, and is traceable to a source and to a test.

## 1.2 Background of the Proposed System

Events such as conferences, weddings, concerts, and exhibitions involve many parties: the organizing company, its staff, service vendors (for example catering, sound, and decoration), and the attendees. Organizers usually coordinate these parties with spreadsheets, phone calls, and separate tools. Information is spread across many places, which makes planning, vendor coordination, ticket sales, and reporting slow and error-prone.

The Group 8 EMS replaces these manual and semi-automated methods with a single cloud-based platform. It is designed as a multi-tenant SaaS product, meaning several organizations can use the same platform while their data remains separate. The platform is expected to generate revenue through subscriptions.

## 1.3 Problem Statement

Based on the problems identified in the previous version of this SRS, the current approach to event management has these weaknesses:

1. Event information, vendor details, and attendee records are kept in disconnected tools, so data is duplicated or inconsistent.
2. Vendor selection, assignment, and confirmation are done by phone or message, with no central record of who agreed to do what.
3. Registration, ticket sales, and payment are handled manually, which causes errors and makes ticket validation at the entrance difficult.
4. Organizers cannot easily see real-time ticket sales, attendance, and budget information for decision-making.
5. Communication with attendees, vendors, and team members is not centralized.
6. Small and medium organizations have no affordable shared platform that keeps their data private from other organizations.

The EMS addresses these problems with one secure, centralized platform.

## 1.4 Objectives of the Proposed System

### 1.4.1 General Objective

To design and develop a secure, scalable, and intelligent SaaS platform that enables efficient planning, management, and analysis of events by automating core event processes and improving collaboration among organizers, vendors, and attendees.

### 1.4.2 Specific Objectives

- [ ] Provide a centralized platform for creating, managing, and monitoring different types of events.
- [ ] Support multiple organizations (tenants) that operate independently on the same system with isolated data.
- [ ] Automate attendee registration, ticketing, and online payment.
- [ ] Support vendor registration, assignment, and performance rating.
- [ ] Support communication by email, SMS, and in-application notifications.
- [ ] Provide AI-assisted features for event planning, demand forecasting, and budget forecasting.
- [ ] Provide dashboards and downloadable reports on ticket sales, attendance, and event performance.
- [ ] Ensure secure authentication and role-based access control.
- [ ] Support scalability and high availability for concurrent users and events.
- [ ] Maintain data integrity and privacy in line with applicable data protection regulations.

### 1.4.3 Business Goals

| ID | Business Goal |
|---|---|
| BG-01 | Establish a sustainable SaaS business model based on subscription revenue. |
| BG-02 | Reduce operational and administrative cost for event organizers through automation. |
| BG-03 | Improve productivity through centralized workflows for organizers, vendors, and administrators. |
| BG-04 | Improve customer satisfaction with a reliable and easy-to-use platform. |
| BG-05 | Enable data-driven decisions through real-time analytics and reporting. |
| BG-06 | Differentiate the platform through AI-powered planning and forecasting. |
| BG-07 | Support growth in the number of users, events, and tenants. |
| BG-08 | Build long-term customer relationships through newsletters and automated notifications. |
| BG-09 | Maintain platform credibility through availability, security, and compliance. |

## 1.5 Scope of the Proposed System

### 1.5.1 In Scope

The EMS covers the full event lifecycle, from planning to post-event reporting:

- User registration, authentication, and role-based authorization.
- Tenant (organization) management, including team members, subscriptions, and billing records.
- Event creation and management, including event types, templates, venues, and single-day, multi-day, and recurring events.
- Vendor registration, profile management, assignment, acceptance or rejection, and rating.
- Attendee browsing, registration, ticket types and pricing, QR-code ticket generation, and ticket validation at check-in.
- Online payment through third-party payment gateways, with auditable transaction records.
- Email, SMS, and in-application notifications.
- Dashboards, analytics, and downloadable reports.
- AI-powered planning assistance and forecasting.
- Newsletter subscription, creation, sending, and tracking.

### 1.5.2 Out of Scope

The following items were listed only as future enhancements in the previous SRS and are not part of this version:

- A dedicated mobile application (the web interface is responsive instead).
- Multi-language support and localization.
- An AI voice assistant for event planning.

> **To be confirmed:** The previous SRS does not state which payment gateways will actually be implemented. It lists Stripe, PayPal, Telebirr, and CBE as examples of dependencies. The group must decide which of these are in scope for the first release.

---

# Chapter Two: Overall System Description

## 2.1 Product Perspective

The EMS is an independent, cloud-based, multi-tenant SaaS application. It is not part of a larger existing system, but it integrates with external services: payment gateways, email and SMS providers, mapping APIs, weather services, and AI platforms. Users access it through a responsive web interface on desktop and mobile browsers.

The system uses a modular architecture. The main modules are event management, vendor management, ticketing, payments, communication, analytics, and AI services. They are logically separated to improve maintainability, scalability, and future extension.

```mermaid
flowchart LR
    U1["Users: Admin, Organizer, Team Member, Vendor, Attendee"] --> W["Web Interface (responsive)"]
    W --> C["Group 8 EMS Core Platform"]
    C --> M1["Event Module"]
    C --> M2["Vendor Module"]
    C --> M3["Ticketing Module"]
    C --> M4["Payment Module"]
    C --> M5["Communication Module"]
    C --> M6["Analytics Module"]
    C --> M7["AI Services Module"]
    C --> DB[("Relational Database")]
    M4 --> E1["Payment Gateways"]
    M5 --> E2["Email and SMS Services"]
    M1 --> E3["Mapping and Weather APIs"]
    M7 --> E4["AI and ML Platforms"]
```

*Figure 2.1: High-level system context and modules.*

## 2.2 Product Functions

The EMS provides the following major functions. Detailed requirements are in Chapter 3.

| No. | Function | Summary |
|---|---|---|
| PF-01 | User and Access Management | Registration, login, and role-based access control. |
| PF-02 | Tenant Management | Multi-tenant operation, data isolation, team members, subscriptions, and billing records. |
| PF-03 | Event Management | Create, update, view, and delete events; templates; venues; recurring events. |
| PF-04 | Vendor Management | Vendor profiles, assignment, acceptance or rejection, ratings and reviews. |
| PF-05 | Attendee Registration and Ticketing | Browse events, register, ticket types and pricing, QR-code tickets, check-in validation. |
| PF-06 | Payment Processing | Secure online payment, payment verification, and transaction records. |
| PF-07 | Communication and Notifications | Email invitations, SMS, reminders, and in-application notifications. |
| PF-08 | Dashboard, Analytics, and Reporting | Real-time dashboards, statistics, and downloadable reports. |
| PF-09 | AI-Powered Assistance | Planning assistance, natural-language event creation, demand and budget forecasting. |
| PF-10 | Newsletter Management | Subscription, creation, sending, delivery tracking, and engagement tracking. |
| PF-11 | System Administration | Tenant management, system configuration, and system monitoring. |

## 2.3 User Classes and Characteristics

**Table 2.1: User Classes and Characteristics**

| User Class | Description and Main Responsibilities | Expected Skills |
|---|---|---|
| System Administrator | Manages the whole platform and all tenants; configures settings, subscriptions, and integrations; monitors performance and security. Has full access. | Advanced technical and administrative knowledge. |
| Organizer (Tenant Owner) | Creates and manages events in their organization; manages team members, vendors, and schedules; uses analytics, reports, and AI planning tools. | Moderate computer literacy and event management knowledge. |
| Team Member | Assists the organizer with assigned tasks such as vendor coordination and guest management. Has limited, role-based permissions. | Basic computer skills. |
| Vendor | Registers and maintains service offerings (for example catering, sound, decoration); responds to assignment requests; views assigned events and schedules. | Basic system usage skills. |
| Attendee | Browses public events, registers, pays for tickets, and receives notifications and QR-code tickets. | Minimal technical skills. |

## 2.4 Operating Environment

| Aspect | Description |
|---|---|
| Client side | Modern web browsers: Google Chrome, Mozilla Firefox, Microsoft Edge, and Safari, on desktop and mobile devices. |
| Server side | Cloud-hosted servers running a Linux-based operating system. |
| Database | Relational database management system, for example PostgreSQL or MySQL. |
| Network | Internet access with secure HTTPS communication. |
| External services | Payment gateways, email and SMS providers, mapping, weather, and AI APIs. |

## 2.5 Design and Implementation Constraints

| ID | Constraint |
|---|---|
| CON-01 | The system must comply with applicable data protection and privacy regulations (for example GDPR). |
| CON-02 | Continuous internet connectivity is required to use the system. |
| CON-03 | The system depends on third-party services (payment, email, SMS, AI). Their availability and limits can affect system behaviour. |
| CON-04 | Budget and time limits may restrict advanced features in the first release. |
| CON-05 | A relational database must be used, with referential integrity enforced by primary and foreign keys. |
| CON-06 | All client-server communication must use HTTPS. |
| CON-07 | The architecture must be modular so that modules can be changed with minimal effect on others. |
| CON-08 | The system must be deployable across multiple cloud environments with minimal platform-specific dependencies. |

### 2.5.1 Assumptions and Dependencies

**Assumptions**

- Users have a stable internet connection and a compatible device.
- Users have basic computer and web navigation skills.
- Third-party services are reliable and correctly configured.
- Organizers enter accurate and complete event information.
- System usage grows gradually, so planned scalability measures can be applied.

**Dependencies**

- Payment gateway services for online transactions.
- Email and SMS services for invitations, notifications, newsletters, and alerts.
- AI and machine learning APIs for planning, natural-language processing, and forecasting.
- Cloud infrastructure providers for hosting, storage, and availability.
- A database management system for data storage.
- Web browser compatibility across user devices.

## 2.6 Stakeholder Identification

> **To be confirmed:** The previous SRS does not contain a stakeholder analysis. The table below is derived from its user classes and business goals. The group should review the interest and influence levels.

**Table 2.2: Stakeholders**

| Stakeholder | Type | Main Interest in the System | Influence |
|---|---|---|---|
| System Administrator | Primary (user) | Stable, secure platform; control over tenants and settings. | High |
| Organizer (Tenant Owner) | Primary (user, customer) | Efficient event planning, ticket sales, and insight into performance. | High |
| Team Member | Primary (user) | Clear tasks and simple tools for coordination. | Medium |
| Vendor | Primary (user) | Clear assignment requests, schedules, and fair ratings. | Medium |
| Attendee | Primary (user) | Easy registration, secure payment, and reliable tickets. | Medium |
| Project team (Group 8) | Development | Deliver a correct and complete system and SRS. | High |
| Course instructor | Academic | Document quality, correct structure, and understanding of the project. | High |
| Payment gateway, email, SMS, and AI providers | External | Correct and permitted use of their APIs. | Medium |
| Data protection authorities | Regulatory | Compliance with privacy and data protection rules. | Medium |

## 2.7 Requirement Elicitation Methods

> **To be confirmed:** The previous SRS does not state how its requirements were gathered. The methods below are the ones appropriate for this project. The group must tick only those it actually used and describe the real results.

| Method | Purpose in this Project | Used by Group 8 |
|---|---|---|
| Document analysis | Review the previous Group 8 SRS and existing event management practices. | [x] (previous SRS reviewed) |
| Interviews | Ask event organizers and vendors about current problems and needs. | [ ] To be confirmed |
| Questionnaires | Collect needs from a larger number of attendees. | [ ] To be confirmed |
| Observation | Observe how events are currently planned and how tickets are checked. | [ ] To be confirmed |
| Competitor and existing system analysis | Compare with spreadsheet-based and existing event platforms. | [ ] To be confirmed |
| Brainstorming and group discussion | Agree on features and priorities within the team. | [ ] To be confirmed |
| Prototyping | Validate screens and workflows with users. | [ ] To be confirmed |

---

# Chapter Three: System Requirements

## 3.1 Introduction

This chapter lists the functional requirements, non-functional requirements, and business rules of the EMS.

**Conventions**

- Functional requirements use the ID format **FR-nn**, non-functional requirements **NFR-nn**, and business rules **BR-nn**.
- The word **shall** marks a mandatory requirement.
- The column **Old Ref** shows the requirement number in the previous SRS. A dash means the requirement was added or made explicit in this revision, based on the business rules or user class descriptions of the previous SRS.

## 3.2 Functional Requirements

### 3.2.1 User Authentication and Authorization

**Table 3.1**

| ID | Requirement | Old Ref |
|---|---|---|
| FR-01 | The system shall allow a user to register an account by providing valid personal information. | FR-4.1.1 |
| FR-02 | The system shall allow a registered user to log in with a valid username and password. | FR-4.1.2, FR-4.1.3 |
| FR-03 | The system shall allow only authenticated users to access system functions, except browsing public events. | BR |
| FR-04 | The system shall enforce role-based access control (RBAC) so that each user can perform only the actions allowed for their role. | FR-4.1.4 |
| FR-05 | The system shall allow administrators to assign and modify user roles and permissions. | FR-4.1.5 |

### 3.2.2 Tenant Management

**Table 3.2**

| ID | Requirement | Old Ref |
|---|---|---|
| FR-06 | The system shall support multiple tenants (organizations) on a single platform. | FR-4.2.1 |
| FR-07 | The system shall ensure logical data isolation between tenants. | FR-4.2.2 |
| FR-08 | The system shall allow a tenant owner to add, update, and remove team members. | FR-4.2.3 |
| FR-09 | The system shall support tenant subscription management. | FR-4.2.4 |
| FR-10 | The system shall manage tenant billing and payment records. | FR-4.2.5 |

### 3.2.3 Event Management

**Table 3.3**

| ID | Requirement | Old Ref |
|---|---|---|
| FR-11 | The system shall allow authorized organizers to create events with details such as event type, date, venue, and capacity. | FR-4.3.1 |
| FR-12 | The system shall allow organizers to update event details. | FR-4.3.2 |
| FR-13 | The system shall allow organizers to view event information. | FR-4.3.3 |
| FR-14 | The system shall allow organizers to delete events. | FR-4.3.4 |
| FR-15 | The system shall support multiple event types and predefined event templates. | FR-4.3.5 |
| FR-16 | The system shall support single-day, multi-day, and recurring events. | FR-4.3.6 |
| FR-17 | The system shall allow organizers to manage event venues and locations. | FR-4.3.7 |
| FR-18 | The system shall publish an event only after all required event details are complete. | BR |

### 3.2.4 Vendor Management

**Table 3.4**

| ID | Requirement | Old Ref |
|---|---|---|
| FR-19 | The system shall allow vendors to register and maintain their profiles, including company name and service type. | FR-4.4.1 |
| FR-20 | The system shall allow organizers to select and assign approved vendors to events. | FR-4.4.2, BR |
| FR-21 | The system shall notify a vendor when the vendor is assigned to an event. | FR-4.4.3 |
| FR-22 | The system shall allow a vendor to accept or reject an assignment, and shall link the vendor to the event only after acceptance. | FR-4.4.4 |
| FR-23 | The system shall support vendor ratings and reviews by organizers. | FR-4.4.5 |

### 3.2.5 Attendee Registration and Ticketing

**Table 3.5**

| ID | Requirement | Old Ref |
|---|---|---|
| FR-24 | The system shall allow attendees to browse publicly available events. | FR-4.5.1 |
| FR-25 | The system shall allow attendees to register for events. | FR-4.5.2 |
| FR-26 | The system shall allow organizers to define ticket types (for example VIP, Regular, Free) and prices. | FR-4.5.3 |
| FR-27 | The system shall generate a unique QR-code ticket for each confirmed registration only. | FR-4.5.4, BR |
| FR-28 | The system shall validate QR-code tickets during event check-in. | FR-4.5.5 |

### 3.2.6 Payment Processing

**Table 3.6**

| ID | Requirement | Old Ref |
|---|---|---|
| FR-29 | The system shall integrate with third-party payment gateways. | FR-4.6.1 |
| FR-30 | The system shall process online payments securely. | FR-4.6.2 |
| FR-31 | The system shall verify that payment is complete before issuing a ticket. | FR-4.6.3 |
| FR-32 | The system shall store transaction records, including amount, status, and date, for auditing. | FR-4.6.4 |

### 3.2.7 Communication and Notifications

**Table 3.7**

| ID | Requirement | Old Ref |
|---|---|---|
| FR-33 | The system shall send event invitations by email. | FR-4.7.1 |
| FR-34 | The system shall send notifications by SMS when SMS is configured. | FR-4.7.2 |
| FR-35 | The system shall send reminders and updates to registered attendees. | FR-4.7.3 |
| FR-36 | The system shall provide in-application notifications. | FR-4.7.4 |
| FR-37 | The system shall allow organizers to communicate with vendors and team members. | FR-4.7.5 |

### 3.2.8 Dashboard, Analytics, and Reporting

**Table 3.8**

| ID | Requirement | Old Ref |
|---|---|---|
| FR-38 | The system shall provide real-time dashboards for event organizers. | FR-4.8.1 |
| FR-39 | The system shall display ticket sales statistics. | FR-4.8.2 |
| FR-40 | The system shall display attendance metrics. | FR-4.8.3 |
| FR-41 | The system shall generate reports (event performance, ticket sales and revenue, vendor performance, attendee, and newsletter reports) and allow export in PDF or CSV format. | FR-4.8.4, Section 9 |

### 3.2.9 AI-Powered Features

**Table 3.9**

| ID | Requirement | Old Ref |
|---|---|---|
| FR-42 | The system shall provide AI-based assistance for event planning. | FR-4.9.1 |
| FR-43 | The system shall support natural-language input for event creation. | FR-4.9.2 |
| FR-44 | The system shall generate demand forecasts using historical data. | FR-4.9.3 |
| FR-45 | The system shall provide budget forecasting recommendations. | FR-4.9.4 |

### 3.2.10 Newsletter Management

**Table 3.10**

| ID | Requirement | Old Ref |
|---|---|---|
| FR-46 | The system shall allow users to subscribe to newsletters and give explicit consent. | FR-4.10.1, BR |
| FR-47 | The system shall allow organizers to create newsletters. | FR-4.10.2 |
| FR-48 | The system shall allow organizers to send newsletters, immediately or scheduled, only to consenting subscribers. | FR-4.10.3, BR |
| FR-49 | The system shall track newsletter delivery status. | FR-4.10.4 |
| FR-50 | The system shall track newsletter engagement metrics. | FR-4.10.5 |

### 3.2.11 System Administration

**Table 3.11**

| ID | Requirement | Old Ref |
|---|---|---|
| FR-51 | The system shall allow system administrators to manage tenants and their subscriptions. | Section 2.2, Use Case 6 |
| FR-52 | The system shall allow system administrators to configure platform-wide settings and integrations. | Section 2.2, Use Case 6 |
| FR-53 | The system shall allow system administrators to monitor system performance and security. | Section 2.2, Use Case 6 |

## 3.3 Non-Functional Requirements

The previous SRS stated most quality requirements without measurable limits (for example "acceptable response time"). The targets below are **proposed values** so that each requirement can be tested. The group must confirm or change them.

**Table 3.12: Non-Functional Requirements**

| ID | Category | Requirement | Proposed Measure (to be confirmed) | Old Ref |
|---|---|---|---|---|
| NFR-01 | Performance | The system shall support many users at the same time without significant slowdown. | Defined number of concurrent users, for example 1,000. | NFR-5.1.1 |
| NFR-02 | Performance | The system shall handle a high volume of simultaneous event registrations. | Defined registrations per minute with no failed registrations. | NFR-5.1.2 |
| NFR-03 | Performance | The system shall process multiple payment transactions at the same time reliably. | No lost or duplicated transactions under load. | NFR-5.1.3 |
| NFR-04 | Performance | Login requests shall complete within an acceptable time. | 95% within 3 seconds. | NFR-5.1.4 |
| NFR-05 | Performance | Event creation shall complete within an acceptable time. | 95% within 3 seconds. | NFR-5.1.5 |
| NFR-06 | Performance | Ticket purchase shall complete within an acceptable time, excluding gateway time. | 95% within 5 seconds. | NFR-5.1.6 |
| NFR-07 | Reliability | The system shall be available with minimal downtime and use redundancy for high availability. | Monthly availability of at least 99.5%. | NFR-5.2.1, 5.2.4 |
| NFR-08 | Reliability | The system shall support fault tolerance and recovery procedures to restore service after failures. | Defined recovery time objective. | NFR-5.2.2, 5.2.3 |
| NFR-09 | Reliability | The system shall use automated monitoring to detect and report failures. | Alert generated on detected failure. | NFR-5.2.5 |
| NFR-10 | Security | The system shall protect confidentiality, integrity, and availability of data for authorized users. | Verified by security review. | NFR-5.3.1 to 5.3.3 |
| NFR-11 | Security | The system shall enforce secure authentication, with passwords stored in hashed form. | No plain-text passwords stored. | NFR-5.3.4 |
| NFR-12 | Security | The system shall control access through RBAC. | Unauthorized actions are rejected. | NFR-5.3.5 |
| NFR-13 | Security | The system shall encrypt sensitive data in transit and at rest. | HTTPS for all traffic; encrypted storage of sensitive fields. | NFR-5.3.6, 5.3.7 |
| NFR-14 | Security | The system shall keep tenant data inaccessible to other tenants. | Zero cross-tenant access in testing. | BR |
| NFR-15 | Scalability | The system shall scale horizontally by adding computing resources without major changes. | Added resources increase capacity without redesign. | NFR-5.4.1 to 5.4.3 |
| NFR-16 | Usability | The interface shall be simple, consistent across modules, and require minimal training. | New users complete registration and ticket purchase without help. | NFR-5.5.1, 5.5.2, 5.5.4 |
| NFR-17 | Usability | The system shall give clear feedback for user actions. | Every action shows success or error. | NFR-5.5.3 |
| NFR-18 | Usability | The interface shall be responsive on desktop and mobile and follow accessibility guidelines such as WCAG 2.1. | Works on common screen sizes. | Section 8.1 |
| NFR-19 | Maintainability | The system shall use a modular architecture and be documented so that changes do not affect unrelated components. | Module-level changes need no change in unrelated modules. | NFR-5.6.1 to 5.6.3 |
| NFR-20 | Portability | The system shall run on multiple cloud environments and modern browsers with minimal platform-specific dependencies. | Tested on Chrome, Firefox, Edge, and Safari. | NFR-5.7.1 to 5.7.3 |
| NFR-21 | Data | The system shall back up data regularly, keep audit trails for payments, ticket issuance, and event changes, archive old data, and delete obsolete data securely. | Backup restore tested. | Section 7.3 |
| NFR-22 | Compliance | The system shall comply with applicable data protection regulations. | Compliance checklist completed. | Section 2.4 |

## 3.4 Business Rules

**Table 3.13: Business Rules**

| ID | Business Rule | Related FR |
|---|---|---|
| BR-01 | Each tenant has logically isolated data, and tenant data shall not be accessible to other tenants. | FR-06, FR-07 |
| BR-02 | Only authenticated users can access system functions. | FR-02, FR-03 |
| BR-03 | User actions are restricted by role-based access control. | FR-04, FR-05 |
| BR-04 | An event is published only after all required details are complete. | FR-18 |
| BR-05 | A ticket is issued only after successful payment confirmation. | FR-27, FR-31 |
| BR-06 | A vendor is assigned to an event only after approval by the organizer. | FR-20, FR-22 |
| BR-07 | An attendee receives a valid QR code only for a confirmed registration. | FR-27 |
| BR-08 | Payments and financial transactions are securely logged and auditable. | FR-32 |
| BR-09 | Newsletters are sent only to users who gave explicit consent. | FR-46, FR-48 |
| BR-10 | System administrators have full access to manage tenants, subscriptions, and system configuration. | FR-51, FR-52 |

---

# Chapter Four: System Modeling

## 4.1 Use Case Diagram

> The previous diagram did not include the Team Member actor, although the user classes describe it. It is added here with limited permissions.

```mermaid
flowchart LR
    SA(["System Administrator"])
    OR(["Organizer"])
    TM(["Team Member"])
    VE(["Vendor"])
    AT(["Attendee"])
    PG(["Payment Gateway"])

    subgraph EMS["Group 8 Event Management System"]
        UC0(["Register and Log In"])
        UC1(["Manage Users and Roles"])
        UC2(["Manage Tenants"])
        UC3(["Monitor System"])
        UC4(["Create Event"])
        UC5(["Manage Event"])
        UC6(["Assign Vendor"])
        UC7(["Send Newsletter"])
        UC8(["View Reports"])
        UC9(["Manage Vendor Profile"])
        UC10(["Accept or Reject Assignment"])
        UC11(["Browse Events"])
        UC12(["Register for Event"])
        UC13(["Make Payment"])
        UC14(["Receive QR Ticket"])
    end

    SA --- UC1
    SA --- UC2
    SA --- UC3
    OR --- UC4
    OR --- UC5
    OR --- UC6
    OR --- UC7
    OR --- UC8
    TM --- UC5
    TM --- UC6
    VE --- UC9
    VE --- UC10
    AT --- UC11
    AT --- UC12
    AT --- UC13
    AT --- UC14
    PG --- UC13
    SA --- UC0
    OR --- UC0
    VE --- UC0
    AT --- UC0
```

*Figure 4.1: Use case diagram. Lines connect an actor to a use case.*

## 4.2 Actor Descriptions

**Table 4.1: Actor Descriptions**

| Actor | Type | Description | Main Use Cases |
|---|---|---|---|
| System Administrator | Primary | Manages the platform, tenants, users, and system settings. | Manage Users and Roles, Manage Tenants, Monitor System |
| Organizer (Tenant Owner) | Primary | Plans and manages events for their organization. | Create Event, Manage Event, Assign Vendor, Send Newsletter, View Reports |
| Team Member | Primary | Supports the organizer with delegated tasks. Permissions are limited by role. | Manage Event (limited), Assign Vendor (limited) |
| Vendor | Primary | Service provider who responds to event assignments. | Manage Vendor Profile, Accept or Reject Assignment |
| Attendee | Primary | Person who registers for and attends events. | Browse Events, Register for Event, Make Payment, Receive QR Ticket |
| Payment Gateway | External, secondary | Third-party service that processes payments. | Make Payment |
| Email and SMS Service | External, secondary | Third-party service that delivers messages. | Send Newsletter, notifications |

> **To be confirmed:** The exact permissions of the Team Member are not defined in the previous SRS ("limited permissions based on assigned roles"). The group should define them.

## 4.3 Detailed Use Case Descriptions

### UC-01: Create Event

**Table 4.2**

| Field | Description |
|---|---|
| Actor | Organizer (Team Member if permitted) |
| Related FR | FR-11, FR-15, FR-16, FR-17, FR-18 |
| Description | The organizer creates a new event in their tenant. |
| Preconditions | The organizer is logged in and belongs to an active tenant. |
| Main Flow | 1. The organizer selects "Create Event". 2. The system shows the event form, optionally with a template. 3. The organizer enters event type, date, venue, and capacity. 4. The system validates the data. 5. The system saves the event and makes it available for further configuration. |
| Alternative Flow | A1. The organizer uses natural-language input (FR-43); the system fills the form and the organizer reviews it. |
| Exception Flow | E1. Required data is missing or invalid; the system shows an error and does not save. |
| Postconditions | The event exists in the tenant and is not yet published. |

### UC-02: Register for Event

**Table 4.3**

| Field | Description |
|---|---|
| Actor | Attendee |
| Related FR | FR-24, FR-25, FR-27 |
| Description | The attendee registers for a public event and receives a ticket. |
| Preconditions | The event is published. The attendee has an account (FR-03). |
| Main Flow | 1. The attendee browses public events. 2. The attendee selects an event and a ticket type. 3. The system collects registration details. 4. If the ticket has a price, the system starts UC-04 (Process Payment). 5. After confirmation, the system generates a QR-code ticket. 6. The system sends the ticket to the attendee. |
| Alternative Flow | A1. For a free ticket, the system confirms registration without payment. |
| Exception Flow | E1. Payment fails; no ticket is issued. E2. The event capacity is reached; the system rejects the registration. |
| Postconditions | A confirmed registration and a unique QR-code ticket exist. |

### UC-03: Assign Vendor to Event

**Table 4.4**

| Field | Description |
|---|---|
| Actor | Organizer (Team Member if permitted), Vendor |
| Related FR | FR-19 to FR-23 |
| Description | The organizer assigns a registered vendor to an event. |
| Preconditions | The event exists. The vendor has a registered profile. |
| Main Flow | 1. The organizer selects a vendor and approves the assignment. 2. The system notifies the vendor. 3. The vendor accepts the assignment. 4. The system links the vendor to the event. |
| Alternative Flow | A1. After the event, the organizer rates and reviews the vendor. |
| Exception Flow | E1. The vendor rejects the assignment; the system informs the organizer and does not link the vendor. |
| Postconditions | The vendor is linked to the event, or the assignment is closed as rejected. |

### UC-04: Process Payment

**Table 4.5**

| Field | Description |
|---|---|
| Actor | Attendee, Payment Gateway |
| Related FR | FR-29 to FR-32 |
| Description | The attendee pays for a ticket through a secure payment gateway. |
| Preconditions | The attendee has selected a paid ticket during registration. |
| Main Flow | 1. The attendee starts payment. 2. The system redirects the attendee to the payment gateway. 3. The attendee completes payment. 4. The gateway returns the result. 5. The system records the transaction and proceeds to ticket issuance. |
| Exception Flow | E1. Payment is cancelled or fails; the system records the status as Failed and issues no ticket. E2. The gateway is unavailable; the system informs the attendee. |
| Postconditions | A transaction record exists with status Completed or Failed. |

### UC-05: Send Newsletter

**Table 4.6**

| Field | Description |
|---|---|
| Actor | Organizer |
| Related FR | FR-46 to FR-50 |
| Description | The organizer creates and sends a newsletter to subscribers. |
| Preconditions | The organizer is logged in. Subscribers have given consent. |
| Main Flow | 1. The organizer creates a newsletter with a subject and content. 2. The organizer selects the target subscriber group. 3. The organizer sends or schedules the newsletter. 4. The system sends it to consenting subscribers. 5. The system tracks delivery and engagement. |
| Exception Flow | E1. Delivery to a subscriber fails; the system records the failed status. |
| Postconditions | The newsletter and its delivery statistics are stored. |

### UC-06: Manage System

**Table 4.7**

| Field | Description |
|---|---|
| Actor | System Administrator |
| Related FR | FR-04, FR-05, FR-51 to FR-53 |
| Description | The administrator manages tenants, users and roles, system settings, and monitors the platform. |
| Preconditions | The administrator is logged in. |
| Main Flow | 1. The administrator opens the administration area. 2. The administrator manages tenants, subscriptions, users, or roles. 3. The administrator configures platform settings or integrations. 4. The administrator reviews performance and security monitoring. |
| Postconditions | Changes are saved and logged. |

### UC-07: View Reports

**Table 4.8**

| Field | Description |
|---|---|
| Actor | Organizer |
| Related FR | FR-38 to FR-41 |
| Description | The organizer views dashboards and exports reports. |
| Preconditions | The organizer is logged in and has permission to view reports. |
| Main Flow | 1. The organizer opens the dashboard. 2. The system shows ticket sales and attendance data. 3. The organizer selects a report type. 4. The system generates the report. 5. The organizer exports it as PDF or CSV. |
| Postconditions | A report is generated. Only data of the organizer's tenant is shown. |

### UC-08: Manage Vendor Profile

**Table 4.9**

| Field | Description |
|---|---|
| Actor | Vendor |
| Related FR | FR-19, FR-22 |
| Description | The vendor creates and updates the company profile and service offerings. |
| Preconditions | The vendor has an account. |
| Main Flow | 1. The vendor opens the profile page. 2. The vendor enters or updates company name and service type. 3. The system validates and saves the profile. |
| Postconditions | The vendor profile is available for organizers to select. |

## 4.4 Sequence Diagrams

### 4.4.1 Register for Event and Pay for Ticket

```mermaid
sequenceDiagram
    actor A as Attendee
    participant S as EMS
    participant PG as Payment Gateway
    participant N as Notification Service

    A->>S: Browse published events
    S-->>A: List of events
    A->>S: Select event and ticket type
    S-->>A: Registration form
    A->>S: Submit registration details
    S->>PG: Create payment request
    S-->>A: Redirect to payment gateway
    A->>PG: Complete payment
    PG-->>S: Payment result
    alt Payment completed
        S->>S: Record transaction as Completed
        S->>S: Generate unique QR-code ticket
        S->>N: Send ticket and confirmation
        N-->>A: Email or SMS with QR ticket
        S-->>A: Registration confirmed
    else Payment failed
        S->>S: Record transaction as Failed
        S-->>A: Payment failed, no ticket issued
    end
```

*Figure 4.2: Register for event and pay for ticket.*

### 4.4.2 Assign Vendor to Event

```mermaid
sequenceDiagram
    actor O as Organizer
    participant S as EMS
    actor V as Vendor

    O->>S: Select vendor for event
    S->>S: Verify organizer permission
    S->>V: Notify vendor of assignment request
    V->>S: Respond to request
    alt Vendor accepts
        S->>S: Link vendor to event
        S-->>O: Assignment accepted
    else Vendor rejects
        S-->>O: Assignment rejected
    end
```

*Figure 4.3: Assign vendor to event.*

### 4.4.3 Create Event

```mermaid
sequenceDiagram
    actor O as Organizer
    participant S as EMS
    participant DB as Database

    O->>S: Open Create Event
    S-->>O: Event form
    O->>S: Submit event details
    S->>S: Validate details and permission
    alt Details valid
        S->>DB: Save event under tenant
        DB-->>S: Saved
        S-->>O: Event created
    else Details invalid
        S-->>O: Validation errors
    end
```

*Figure 4.4: Create event.*

## 4.5 Activity Diagram

```mermaid
flowchart TD
    Start([Start]) --> B1[Attendee browses published events]
    B1 --> B2[Select event and ticket type]
    B2 --> B3[Submit registration details]
    B3 --> D1{Capacity available?}
    D1 -- No --> X1[Show event full message]
    X1 --> End([End])
    D1 -- Yes --> D2{Ticket is paid?}
    D2 -- No --> C1[Confirm registration]
    D2 -- Yes --> P1[Redirect to payment gateway]
    P1 --> P2[Attendee completes payment]
    P2 --> D3{Payment completed?}
    D3 -- No --> X2[Record Failed status and notify attendee]
    X2 --> End
    D3 -- Yes --> P3[Record Completed transaction]
    P3 --> C1
    C1 --> T1[Generate unique QR-code ticket]
    T1 --> T2[Send ticket by email or SMS]
    T2 --> T3[Show ticket in application]
    T3 --> End
```

*Figure 4.5: Attendee registration and ticketing workflow.*

## 4.6 Class Diagram

The classes are based on the entities and data dictionary of the previous SRS.

```mermaid
classDiagram
    class Tenant {
        +int tenant_id
        +String name
        +String subscription_type
    }
    class User {
        +int user_id
        +String name
        +String email
        +String role
        +int tenant_id
    }
    class Event {
        +int event_id
        +String title
        +String event_type
        +DateTime event_date
        +String venue
        +int tenant_id
    }
    class Vendor {
        +int vendor_id
        +String company_name
        +String service_type
        +float rating
    }
    class EventVendor {
        +int event_vendor_id
        +int event_id
        +int vendor_id
    }
    class Ticket {
        +int ticket_id
        +String ticket_type
        +decimal price
        +String qr_code
        +int event_id
        +int user_id
    }
    class Payment {
        +int payment_id
        +decimal amount
        +String payment_status
        +DateTime payment_date
        +int ticket_id
    }
    class Newsletter {
        +int newsletter_id
        +String subject
        +DateTime sent_date
        +int tenant_id
    }

    Tenant "1" --> "0..*" User : has
    Tenant "1" --> "0..*" Event : manages
    Tenant "1" --> "0..*" Newsletter : sends
    Event "1" --> "0..*" Ticket : generates
    User "1" --> "0..*" Ticket : purchases
    Ticket "1" --> "1" Payment : paid by
    Event "1" --> "0..*" EventVendor : has
    Vendor "1" --> "0..*" EventVendor : participates in
```

*Figure 4.6: Class diagram.*

> **Design points to confirm** (see Section 5.6): the Payment class needs a ticket reference, but a ticket is issued only after payment; the EventVendor class has no assignment status; the Vendor class has no tenant reference.

---

# Chapter Five: Requirement Validation and Verification

## 5.1 Introduction

Validation checks that the requirements describe what stakeholders actually need. Verification checks that the requirements are correct, complete, consistent, and testable. This chapter describes how both apply to the EMS SRS, and provides acceptance test scenarios and a traceability matrix.

## 5.2 Requirement Validation

| Activity | Description | Status |
|---|---|---|
| Review with stakeholders | Walk through requirements with organizers, vendors, and attendees or their representatives. | [ ] To be confirmed |
| Instructor review | Review the SRS with the course instructor against the course outline. | [ ] Planned |
| Group review | All four members read the SRS and check each requirement for need and clarity. | [ ] Planned |
| Prototype review | Show interface prototypes to users to confirm workflows. | [ ] Optional |
| Goal alignment check | Check that each requirement supports an objective in Section 1.4 or a business goal in Section 1.4.3. | [x] Done in RTM |

## 5.3 Requirement Verification

Each requirement is checked against these criteria.

| Criterion | Check |
|---|---|
| Unambiguous | Only one interpretation is possible. |
| Testable | A test, inspection, or demonstration can confirm it. |
| Consistent | It does not conflict with another requirement or business rule. |
| Complete | Required information (actor, condition, result) is present. |
| Unique ID | It has an ID (FR, NFR, or BR) used in all references. |
| Traceable | It links to a source, a use case, and a test. |

**Verification methods:** inspection of the document and design, demonstration of features, functional testing, and non-functional testing (performance, security) for the NFRs.

## 5.4 Acceptance Test Scenarios

**Table 5.1: Acceptance Test Scenarios**

| ID | Scenario | Steps (summary) | Expected Result | Related Requirements |
|---|---|---|---|---|
| AT-01 | User registration and login | Register with valid data, then log in. | Account is created and login succeeds. Invalid credentials are rejected. | FR-01, FR-02 |
| AT-02 | Role-based access | Log in as Attendee and open an organizer function. | Access is denied. | FR-04, BR-03 |
| AT-03 | Tenant data isolation | Organizer of Tenant A tries to view an event of Tenant B. | Data of Tenant B is not accessible. | FR-07, NFR-14, BR-01 |
| AT-04 | Create event | Organizer enters valid event details. | Event is saved. Missing data shows an error. | FR-11, UC-01 |
| AT-05 | Publish incomplete event | Organizer publishes an event with missing required details. | Publishing is rejected. | FR-18, BR-04 |
| AT-06 | Vendor assignment accepted | Organizer assigns a vendor and vendor accepts. | Vendor is notified and linked to the event. | FR-20 to FR-22, UC-03 |
| AT-07 | Vendor assignment rejected | Vendor rejects the assignment. | Vendor is not linked and the organizer is informed. | FR-22 |
| AT-08 | Free ticket registration | Attendee registers for a free ticket. | Registration is confirmed and a QR ticket is issued. | FR-25, FR-27 |
| AT-09 | Paid ticket, successful payment | Attendee pays through the gateway. | Transaction is recorded as Completed and a QR ticket is issued. | FR-29 to FR-32, BR-05 |
| AT-10 | Paid ticket, failed payment | Payment fails or is cancelled. | Transaction is Failed and no ticket is issued. | FR-31, BR-05 |
| AT-11 | QR ticket check-in | Scan a valid and an invalid QR code at check-in. | Valid code is accepted. Invalid code is rejected. | FR-28 |
| AT-12 | Notifications | Trigger an invitation, SMS, and in-app notification. | Messages are delivered through the configured channels. | FR-33 to FR-36 |
| AT-13 | Newsletter consent | Send a newsletter to a mix of consenting and non-consenting users. | Only consenting users receive it. Delivery status is tracked. | FR-46 to FR-50, BR-09 |
| AT-14 | Reports and export | Generate a ticket sales report and export it. | Report matches data. PDF or CSV export works. | FR-39, FR-41 |
| AT-15 | Administrator functions | Administrator manages a tenant and views monitoring. | Changes are saved and monitoring data is shown. | FR-51 to FR-53 |
| AT-16 | Transport security | Access the system over a non-secure connection. | Communication uses HTTPS only. | NFR-13, CON-06 |

## 5.5 Requirements Traceability Matrix (RTM)

**Table 5.2: Requirements Traceability Matrix**

| Requirement(s) | Source (old SRS) | Objective or Goal | Use Case | Business Rule | Acceptance Test |
|---|---|---|---|---|---|
| FR-01 to FR-05 | Section 4.1, Business Rules | Secure authentication and RBAC; BG-09 | UC-06 | BR-02, BR-03 | AT-01, AT-02 |
| FR-06 to FR-10 | Section 4.2 | Multi-tenant support; BG-01, BG-07 | UC-06 | BR-01 | AT-03 |
| FR-11 to FR-18 | Section 4.3 | Centralized event management; BG-02, BG-03 | UC-01 | BR-04 | AT-04, AT-05 |
| FR-19 to FR-23 | Section 4.4 | Vendor management; BG-03 | UC-03, UC-08 | BR-06 | AT-06, AT-07 |
| FR-24 to FR-28 | Section 4.5 | Automated registration and ticketing | UC-02 | BR-05, BR-07 | AT-08, AT-11 |
| FR-29 to FR-32 | Section 4.6 | Automated payment; BG-01 | UC-04 | BR-05, BR-08 | AT-09, AT-10 |
| FR-33 to FR-37 | Section 4.7 | Real-time communication; BG-08 | UC-02, UC-03, UC-05 | BR-09 | AT-12 |
| FR-38 to FR-41 | Section 4.8, Section 9 | Dashboards and analytics; BG-05 | UC-07 | BR-03 | AT-14 |
| FR-42 to FR-45 | Section 4.9 | AI-assisted planning; BG-06 | UC-01 | None | To be defined |
| FR-46 to FR-50 | Section 4.10 | Marketing and engagement; BG-08 | UC-05 | BR-09 | AT-13 |
| FR-51 to FR-53 | Section 2.2, Use Case 6 | Platform administration; BG-09 | UC-06 | BR-10 | AT-15 |
| NFR-01 to NFR-09 | Sections 5.1, 5.2 | Performance and reliability; BG-04, BG-09 | All | None | Performance test plan (to be written) |
| NFR-10 to NFR-14 | Section 5.3 | Security and privacy; BG-09 | All | BR-01, BR-03 | AT-02, AT-03, AT-16 |
| NFR-15 to NFR-22 | Sections 5.4 to 5.7, 7.3, 8.1 | Scalability, usability, maintainability, portability; BG-07 | All | None | Inspection and non-functional tests |

> **Open item:** No acceptance test is written yet for the AI features (FR-42 to FR-45), because the previous SRS does not state expected accuracy or behaviour. The group must define these before testing.

## 5.6 Requirement Consistency and Completeness

The following issues were found in the previous SRS. This table shows how each is handled here.

| No. | Issue in Previous SRS | Handling in this Revision | Status |
|---|---|---|---|
| 1 | Section numbering errors (two sections numbered "3", data dictionary sections numbered "6.2.1"). | Document renumbered to follow the new outline. | Resolved |
| 2 | Requirement IDs such as FR-4.1.1 mixed with section numbers. | Unique IDs FR-01 to FR-53, NFR-01 to NFR-22, BR-01 to BR-10. | Resolved |
| 3 | NFRs were not measurable ("acceptable response time"). | Proposed measures added. | Needs confirmation |
| 4 | Team Member appears in the user classes but not in the use case diagram or in the USER role list. | Team Member added as an actor. The role list in the data dictionary should include it. | Needs confirmation |
| 5 | Vendor assignment: the business rule requires organizer approval, and the use case requires vendor acceptance. | Both are kept: organizer approves, vendor accepts (FR-20, FR-22). | Resolved |
| 6 | Payment is linked to a ticket (ticket_id), but a ticket is issued only after payment confirmation. | Flagged for design decision, for example create the payment first and link the ticket after issuance, or add a registration entity. | Needs confirmation |
| 7 | EVENT_VENDOR has no assignment status, but vendors can accept or reject. | A status attribute is suggested. Not added to the model until confirmed. | Needs confirmation |
| 8 | VENDOR has no tenant reference, so it is unclear if vendors are shared across tenants. | Treated as an open design question. | Needs confirmation |
| 9 | No elicitation methods, stakeholder analysis, problem statement, or product functions sections. | Added in Chapters 1 and 2. Some content is marked for confirmation. | Partly resolved |
| 10 | No sequence, activity, or class diagrams; no validation, verification, or traceability. | Added in Chapters 4 and 5. | Resolved |
| 11 | The Team Member permissions are not defined. | Marked in Section 4.2. | Needs confirmation |
| 12 | The attendee is stored in the USER table with the role Attendee, but whether attendees belong to a tenant is not stated (tenant_id). | Open design question. | Needs confirmation |

## 5.7 Ethical, Security, and Privacy Considerations

**Privacy and data protection**

- Personal data (name, email, payment records) is collected only for system functions and protected from unauthorized access (NFR-10, NFR-12).
- The system must comply with applicable data protection regulations (CON-01, NFR-22). The previous SRS names GDPR as an example. The group should confirm which regulations apply in the deployment country.
- Newsletters are sent only with explicit consent (BR-09, FR-46).
- Inactive or obsolete personal data is deleted securely according to retention policy (NFR-21).

**Security**

- Strict logical data isolation between tenants (BR-01, NFR-14).
- HTTPS for all communication and encryption of sensitive data in transit and at rest (NFR-13).
- Role-based access control for all functions and reports (BR-03, NFR-12).
- Payments are processed by third-party gateways, and all transactions are logged for audit (BR-08, FR-32).
- Authentication and authorization are enforced for all external API calls.

**Ethical considerations**

- AI features support decisions and shall not replace organizer judgement. Recommendations should be understandable to the user and the organizer remains responsible for final decisions.
- Vendor ratings and reviews shall be fair, tied to real assignments, and managed so that they are not abused.
- Accessibility is required so that users with disabilities can use the system (NFR-18).
- The group must not claim features that are not implemented.

## 5.8 Conclusion

This SRS defines the requirements of the Group 8 Event Management System in the structure required by the course outline. It describes the problem, objectives, and scope, the users and stakeholders, 53 functional requirements, 22 non-functional requirements, and 10 business rules. It models the system with use case, sequence, activity, and class diagrams, and provides acceptance tests and a traceability matrix.

Several items remain open and are marked "To be confirmed" in this document: elicitation methods, measurable performance targets, Team Member permissions, payment gateways in scope, the AI feature acceptance criteria, and the data model issues listed in Section 5.6. The group should resolve these before the final submission.

---

## Appendices

### Appendix A: Glossary

| Term | Definition |
|---|---|
| Tenant | An organization using the system, with its own isolated data. |
| Organizer | A user who plans and manages events. |
| Vendor | A service provider assigned to support events. |
| Attendee | A user who registers for and attends events. |
| RBAC | Role-Based Access Control: restricting system access by user role. |
| QR Code | A machine-readable code used to validate tickets. |
| SaaS | Software delivered as a cloud service, usually by subscription. |

### Appendix B: Data Dictionary

**TENANT**

| Attribute | Type | Description |
|---|---|---|
| tenant_id (PK) | INT | Unique identifier of the tenant. |
| name | VARCHAR | Name of the tenant organization. |
| subscription_type | VARCHAR | Subscription plan selected by the tenant. |

**USER**

| Attribute | Type | Description |
|---|---|---|
| user_id (PK) | INT | Unique identifier of the user. |
| name | VARCHAR | Full name. |
| email | VARCHAR | Email used for login and communication. |
| role | VARCHAR | Role of the user (Admin, Organizer, Vendor, Attendee). |
| tenant_id (FK) | INT | Tenant the user belongs to. |

**EVENT**

| Attribute | Type | Description |
|---|---|---|
| event_id (PK) | INT | Unique identifier of the event. |
| title | VARCHAR | Event title. |
| event_type | VARCHAR | Type (conference, wedding, concert, and so on). |
| event_date | DATETIME | Date and time of the event. |
| venue | VARCHAR | Location of the event. |
| tenant_id (FK) | INT | Tenant that owns the event. |

**VENDOR**

| Attribute | Type | Description |
|---|---|---|
| vendor_id (PK) | INT | Unique identifier of the vendor. |
| company_name | VARCHAR | Vendor company name. |
| service_type | VARCHAR | Service provided (catering, sound, and so on). |
| rating | FLOAT | Performance rating given by organizers. |

**EVENT_VENDOR**

| Attribute | Type | Description |
|---|---|---|
| event_vendor_id (PK) | INT | Unique identifier of the assignment. |
| event_id (FK) | INT | Related event. |
| vendor_id (FK) | INT | Related vendor. |

**TICKET**

| Attribute | Type | Description |
|---|---|---|
| ticket_id (PK) | INT | Unique identifier of the ticket. |
| ticket_type | VARCHAR | Ticket type (VIP, Regular, Free, and so on). |
| price | DECIMAL | Ticket price. |
| qr_code | VARCHAR | QR code for validation. |
| event_id (FK) | INT | Associated event. |
| user_id (FK) | INT | Ticket owner. |

**PAYMENT**

| Attribute | Type | Description |
|---|---|---|
| payment_id (PK) | INT | Unique identifier of the payment. |
| amount | DECIMAL | Amount paid. |
| payment_status | VARCHAR | Pending, Completed, or Failed. |
| payment_date | DATETIME | Date and time of payment. |
| ticket_id (FK) | INT | Associated ticket. |

**NEWSLETTER**

| Attribute | Type | Description |
|---|---|---|
| newsletter_id (PK) | INT | Unique identifier of the newsletter. |
| subject | VARCHAR | Subject line. |
| sent_date | DATETIME | Date the newsletter was sent. |
| tenant_id (FK) | INT | Tenant that sent it. |

### Appendix C: Data Maintenance Requirements

- Regular secure backups that can be restored within an acceptable time.
- Data validation and referential integrity using primary and foreign keys.
- Audit trails for payments, ticket issuance, and event changes.
- Archiving of completed or expired events.
- Secure deletion of obsolete data according to retention policy.
- Role-restricted access to sensitive data.

### Appendix D: External Interfaces

| Interface | Requirement |
|---|---|
| User interface | Responsive web interface for desktop and mobile; light and dark display modes; accessibility compliance. |
| Software interfaces | Secure, well-defined APIs to payment gateways, email and SMS services, mapping services, weather services, and AI platforms, with authentication on all calls. |
| Communication interfaces | HTTPS for all client-server traffic; real-time features through WebSockets or similar; email and SMS through third-party services with delivery logging and error handling. |

### Appendix E: Future Enhancements (Out of Scope)

- Mobile application support.
- Multi-language and localization features.
- AI voice assistant for event planning.

### Appendix F: Repository Structure

```text
group8-event-management-system/
├── README.md                  <- this SRS
├── docs/
│   ├── srs/
│   │   ├── SRS_Group8_EMS.pdf     (optional PDF export)
│   │   └── CHANGELOG.md           (differences from old SRS)
│   ├── diagrams/
│   │   ├── use-case.md
│   │   ├── sequence/
│   │   ├── activity/
│   │   ├── class-diagram.md
│   │   └── er-diagram.png
│   ├── analysis/
│   │   ├── stakeholders.md
│   │   ├── elicitation-notes.md
│   │   └── traceability-matrix.md
│   └── previous-version/
│       └── Event_Management_System_SRS_Group_8.pdf
├── presentation/
│   └── Group8_EMS_Presentation.pptx
├── LICENSE
└── .gitignore
```

---

## References

1. IEEE Computer Society, *IEEE 29148-2018: Systems and Software Engineering, Life Cycle Processes, Requirements Engineering*, IEEE Standards Association, 2018.
2. Sommerville, I., *Software Engineering*, 10th Edition, Pearson Education, 2016.
3. Pressman, R. S., and Maxim, B. R., *Software Engineering: A Practitioner's Approach*, 8th Edition, McGraw-Hill, 2015.
4. Elmasri, R., and Navathe, S. B., *Fundamentals of Database Systems*, 7th Edition, Pearson, 2016.
5. Object Management Group, *Unified Modeling Language (UML) Specification*, Version 2.5, 2015.
6. PostgreSQL Global Development Group, *PostgreSQL Documentation*.
7. World Wide Web Consortium (W3C), *Web Content Accessibility Guidelines (WCAG) 2.1*.
8. Stripe and PayPal Developer Documentation, Online Payment Integration Guidelines.
9. PlantUML Community, *PlantUML Language Reference Guide*.
10. Group 8, *Event Management System SRS*, Debre Berhan University, previous version, 2025.
