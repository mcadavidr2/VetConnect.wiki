
# 1. Introduction
## 1.1 Product perspective

VetConnect is an independent cloud-based web application that connects pet owners with certified veterinarians. It integrates:

* System Interfaces: Google Maps API (vet geolocation), payment gateways, AI diagnostic modules.

* User Interfaces: Responsive web interface accessible from PC, tablet, and smartphone.

* Hardware Interfaces: Runs on any device with modern web browsers and stable internet connection.

* Software Interfaces: Django backend, React frontend, Tailwind CSS styling.

* Communication Interfaces: Secure HTTPS protocols for login, chat, and transactions.

* Memory / Operations / Site Adaptation: Lightweight; <200MB RAM required in server deployments.

### 1.2 Product functions

* User registration and authentication

* Choose treatment location (home or clinic)

* Select preferred veterinarian

* Request veterinary services

* Real-time chat with veterinarian

* Medicine delivery service

* AI-powered pre-diagnosis

* Browse services without registration

* Display nearby veterinarians

* Maintain historical consultation records

#### 1.3 User characteristics

* Customers (pet owners): Ordinary people with pets, basic technical knowledge (apps, forms, notifications).

* Users (veterinarians): Certified professionals seeking visibility and reliable service management.

##### 1.4 Limitations

* Requires internet connectivity

* Real-time features (chat, AI) depend on stable, low-latency connections

* Must comply with telemedicine and data protection regulations

* Hosting costs may limit advanced features in early phases

# 2. References
|    #   |   Source  |    Short note    |
|-----------|-----------|-----------|
|1   |   Django Documentation |  Backend framework  |
| 2  |  React Documentation  |  Frontend framework  |
|  3 |  Tailwind CSS Docs  |  Styling  |
| 4  |   Google Maps API | Vet geolocation   |
|  5 | ISO/IEC/IEEE 29148:2011   |  Requirements engineering guidance  |
| 6  | OpenAI Docs   |  Planned AI pre-diagnosis integration  |
| 7  |  WCAG 2.1  |  Accessibility target  |
| 8  | GitHub Markdown Docs   |  Documentation format  |

# 3. Specific Requirements

## 3.1 Functional Requirements (MoSCoW)

| ID   | Requirement (formal wording)                                                                 | Priority |
|------|----------------------------------------------------------------------------------------------|----------|
| FR01 | THE SYSTEM SHALL PROVIDE the user WITH THE ABILITY TO request a veterinary service.          | Must     |
| FR02 | THE SYSTEM SHALL PROVIDE the user WITH THE ABILITY TO chat with a veterinarian in real time. | Must     |
| FR03 | THE SYSTEM SHALL DISPLAY veterinarians available in the user's area.                         | Must     |
| FR04 | THE SYSTEM SHALL maintain a database of veterinarians and past consultations.                | Must     |
| FR05 | THE SYSTEM SHALL remain functional even under high user demand.                              | Must     |
| FR06 | THE SYSTEM SHOULD PROVIDE secure login for users.                                            | Should   |
| FR07 | THE SYSTEM SHOULD PROVIDE the user WITH THE ABILITY TO choose treatment location (home/clinic). | Should   |
| FR08 | THE SYSTEM SHOULD PROVIDE the user WITH THE ABILITY TO select a preferred veterinarian.      | Should   |
| FR09 | THE SYSTEM COULD PROVIDE the user WITH THE ABILITY TO browse services without registration.  | Could    |
| FR10 | THE SYSTEM COULD PROVIDE home delivery of prescribed medicine.                               | Could    |
| FR11 | THE SYSTEM COULD INTEGRATE AI to suggest pre-diagnosis.                                      | Could    |
| FR12 | THE SYSTEM SHOULD PROVIDE profile management (edit user data).                               | Should   |
| FR13 | THE SYSTEM SHALL STORE and DISPLAY a user’s appointment and consultation history.            | Must     |
| FR14 | THE SYSTEM SHOULD SEND notifications and reminders for upcoming consultations.               | Should   |
| FR15 | THE SYSTEM COULD SUPPORT online payment gateways.                                            | Could    |
| FR16 | THE SYSTEM COULD SUPPORT multilingual compatibility.                                         | Won’t    |

### 3.2 Usability Requirements

| ID    | Requirement                                                                                       |
|-------|---------------------------------------------------------------------------------------------------|
| UR01  | THE SYSTEM SHALL maintain a consistent visual design (colors, fonts, layout) across all interfaces.|
| UR02  | THE SYSTEM SHALL RESPOND to user actions in less than 2 seconds under normal load conditions.     |
| UR03  | THE SYSTEM SHALL PROVIDE clear and useful error messages when an operation fails.                 |
| UR04  | THE SYSTEM SHOULD BE intuitive and easy to use, even for users with limited technical knowledge.  |
| UR05  | THE SYSTEM SHOULD BE accessible from any location with a stable internet connection.              |


#### 3.3 Performance Requirements

| ID    | Requirement                                                                                         |
|-------|-----------------------------------------------------------------------------------------------------|
| PR01  | THE SYSTEM SHALL LOAD the homepage in less than 3 seconds after login.                              |
| PR02  | THE SYSTEM SHALL RETRIEVE database queries within 1 second under normal conditions.                  |
| PR03  | THE SYSTEM SHALL SUPPORT at least 50 concurrent service requests without performance degradation.   |
| PR04  | THE SYSTEM SHALL ENSURE that 90% of server responses occur within 1 second.                         |
| PR05  | THE SYSTEM SHALL MAINTAIN real-time chat latency below 300 ms under normal network conditions.       |

# 3.4 Constraints

* Must comply with telemedicine and data protection laws.

* Must be scalable for increasing numbers of users and vets.

* Security is mandatory for user data and transactions.

* System depends on availability of external APIs (Google Maps, payment gateways, AI).


# 4. Top 12 Functional Requirements (Rapid-Fire Format)

### Top 12 Functional Requirements (Rapid-Fire Format)

**Must haves (M):**
1. Secure login and authentication  
2. Request veterinary services on demand  
3. Display available veterinarians in the user’s area  
4. Real-time chat with veterinarians  
5. Maintain a database of users, vets, and past consultations  
6. Keep system functional under high demand  

**Should (S):**

7. Choose treatment location (home or clinic)  
8. Select preferred veterinarian  
9. User profile management  
10. Notifications and reminders for appointments  

**Could (C):**

11. AI-powered pre-diagnosis suggestions  
12. Home delivery of prescribed medicine  


# 5. Project Management

* Repository: [GitHub Repo Link](https://github.com/mcadavidr2/VetConnect)

* Retrospective: [Retrospective](https://github.com/mcadavidr2/VetConnect/wiki/Retrospectives)

