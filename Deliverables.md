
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

|    ID   | Requirements |    Priority|
|-----------|-----------|-----------|
| FR1   | THE THE SYSTEM SHALL PROVIDE the client WITH THE ABILITY TO log in USING valid credentials WITHIN 5 seconds.   | Must   |
| FR2    | IF the client enters incorrect credentials during login THEN THE SYSTEM SHALL DISPLAY an authentication error message WITHIN 2 seconds.   |   Must  |
| FR3    | THE SYSTEM SHALL PROVIDE the client WITH THE ABILITY TO log out of their session AT ANY TIME.   |   Must  |
| FR4    |THE SYSTEM SHALL DISPLAY a basic sign-up page TO a new user.|   Must  |
| FR5    |AFTER a new user submits a valid sign-up form THEN THE SYSTEM SHALL CREATE a new user account.|  Must   |
| FR6    |THE SYSTEM SHALL PROVIDE an authenticated user WITH THE ABILITY TO edit their user profile.|   Must  |
| FR7    |THE SYSTEM SHALL PROVIDE the veterinarian WITH THE ABILITY TO edit their professional profile AT ANY TIME.|   Must  |
| FR8    | THE SYSTEM SHOULD PROVIDE the client WITH THE ABILITY TO mark a veterinarian as a favourite for quick access.|   Should  |
| FR9    |THE SYSTEM COULD DISPLAY information about the app developers.|   Could  |
| FR10    |THE SYSTEM SHALL PROVIDE the client WITH THE ABILITY TO search for a veterinarian by name.|   Must  |
| FR11    |THE SYSTEM SHALL PROVIDE the client WITH THE ABILITY TO search for a veterinarian by specialization.|   Must  |
| FR12    |THE SYSTEM SHALL PROVIDE the client WITH THE ABILITY TO search for a veterinarian by years of experience.|   Should  |
| FR13    |THE SYSTEM SHALL PROVIDE the client WITH THE ABILITY TO search for a veterinarian by location.|   Must  |
| FR14    |WHILE a client views the map THE SYSTEM SHALL DISPLAY veterinarians near the client's current location.|  Must  |
| FR15    |WHILE a client views a veterinarian's profile THE SYSTEM SHALL DISPLAY the professional information of the veterinarian.|   Must  |
| FR16    |THE SYSTEM SHALL PROVIDE a client WITH THE ABILITY TO request a veterinarian service.|  Must   |
| FR17    |THE SYSTEM SHALL PROVIDE a client and a veterinarian WITH THE ABILITY TO communicate VIA an integrated chat AFTER a service has been requested and accepted.|   Must  |
| FR18    |AFTER a completed service THEN THE SYSTEM SHALL PROVIDE the client WITH THE ABILITY TO rate the veterinarian.|   Should  |
|FR19| IN CASE the “Favorite” feature IS INCLUDED THE SYSTEM SHOULD DISPLAY the client’s favorite veterinarian ON the main page WITHIN 2 seconds. | Should |
|FR20| THE SYSTEM SHALL PROVIDE the veterinarian WITH THE ABILITY TO enable or disable the emergency service FROM their profile settings AT ANY TIME, IF AND ONLY IF they are authenticated. | Must |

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

##### 3.4 Constraints

* Must comply with telemedicine and data protection laws.

* Must be scalable for increasing numbers of users and vets.

* Security is mandatory for user data and transactions.

* System depends on availability of external APIs (Google Maps, payment gateways, AI).


# 4. Top 12 Functional Requirements (Rapid-Fire Format)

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

# Deliverable 2: Solution Design + Functionality Preview

# 1.1 Deployment Diagram
<img width="802" height="376" alt="image" src="https://github.com/user-attachments/assets/47d6c384-9f07-4d43-9603-5385c6902879" />

Brief description.

* Users on PC access the app via HTTP.
* The Django project runs on a Linux VM (GCP).
* OS tools: Python, pip3, git.
* Project deps from requirements.txt: Django, Pillow, matplotlib, Math, Request, Tzdata, Sqlparse, Asgiref.
* Apps: vet, vetconnect.
* DB: SQLite3.(chat,appointments y mapa).
* External over HTTP: Bootstrap (UI).

## 1.2 Component Diagram
<img width="662" height="507" alt="image" src="https://github.com/user-attachments/assets/c9e3c320-b889-4262-8ef7-b61c460991cb" />



# Brief Description – VetConnect

Brief description

* vet: signup, login, logout, home, about, edit_profile, chat_view, request_veterinary_service, service_success, calcular_distancia, veterinarios_cercanos, veterinarios_por_especializacion, veterinarios_list.
* In vet, users can sign up and log in to the system, as well as log out at any time. Authenticated users can edit their profiles according to their account type — clients can manage their personal information and veterinarians can update their professional details. Clients can search for veterinarians by name, specialization, and location, and view a list of nearby professionals based on distance. The system also allows requesting veterinary services, confirming service requests, and enabling chat communication between clients and veterinarians once a service is accepted. Additional functionalities include viewing the “About” section and calculating distances between the user’s location and veterinarians.
All pages related to user authentication, veterinarian search, service requests, and client–veterinarian interaction are handled within this module.

##  Sprint Functional Requirements

* **Sprint 1**

  * FR16: Request a service
  * FR14: Map with nearby veterinarians
  * FR17: Integrated chat

* **Sprint 2**

  * FR1: Log in
  * FR3: Logout
  * FR4: Basic sign-up page
  * FR6: Edit user profile
  * FR7: Edit veterinarian profile
  * FR13: Search by location
  * FR18: Rate a veterinarian

--

### 1.3 Data Model
<img width="869" height="586" alt="image" src="https://github.com/user-attachments/assets/b48d507f-401e-4754-913e-e2624b1083c6" />


Brief description.

* User: id, username, email, password.
* Perfil: id, user_id (FK User), tipo_cuenta (usuario, veterinario), cédula, certificado (nullable), ubicación_trabajo (nullable).
* Veterinario: id, nombre, dirección, teléfono, email, latitud, longitud, especialidad, distancia.
* VeterinaryServiceRequest: id, cliente_id (FK Perfil), veterinario_id (FK Veterinario), servicio, fecha_cita, hora_cita, ubicación, notas, especialización, service_type.
* Message: id, sender_id (FK Perfil), receiver_id (FK Perfil), text, timestamp.
* Favorite: id, client_id (FK Perfil), veterinario_id (FK Veterinario).


---

Relations:

* A User has exactly one Perfil that defines whether they are a client or a veterinarian.

* A Perfil may be associated with multiple VeterinaryServiceRequests (as a client or veterinarian).

* A Message connects two Perfiles, allowing bidirectional communication between clients and veterinarians.

* A Veterinario may appear in many VeterinaryServiceRequests and can have multiple Messages and Favorites.

* A Perfil of type usuario can save multiple Veterinarios as favorites for quick access.

# 2. Mockups

# Main Page
<img width="806" height="456" alt="image" src="https://github.com/user-attachments/assets/ffc6fa2d-5f48-4d73-bade-3c9354cc85e0" />

<img width="804" height="363" alt="image" src="https://github.com/user-attachments/assets/fb02afa5-e4b8-406d-b200-4d62f4332a8c" />

<img width="805" height="498" alt="image" src="https://github.com/user-attachments/assets/53f6b619-cf37-4e73-ba02-215c8cc31c63" />

<img width="804" height="447" alt="image" src="https://github.com/user-attachments/assets/1f4c2d89-94e1-40b4-a4c0-8437e4959174" />

<img width="801" height="394" alt="image" src="https://github.com/user-attachments/assets/23763d26-8709-4bcb-971d-2429ba1c6daa" />

<img width="803" height="541" alt="image" src="https://github.com/user-attachments/assets/e6fd831e-c6bd-4776-a0b5-e4f894c655ea" />

<img width="802" height="351" alt="image" src="https://github.com/user-attachments/assets/c4187bf5-e536-46f9-836e-43bb41141587" />

<img width="801" height="496" alt="image" src="https://github.com/user-attachments/assets/bb0e5354-e4a4-44af-a043-76f3e90d4a5c" />

# Login

<img width="717" height="245" alt="image" src="https://github.com/user-attachments/assets/f46731f2-d9bb-4ab4-9afd-bca37726e265" />

<img width="717" height="444" alt="image" src="https://github.com/user-attachments/assets/f5ef96c6-c7ef-4b4f-bbe0-46a1f0cf648a" />

# Sign Up Page

<img width="717" height="244" alt="image" src="https://github.com/user-attachments/assets/714654ab-8c6f-4d5d-a2c0-84e8b5fc6a08" />

<img width="716" height="546" alt="image" src="https://github.com/user-attachments/assets/5d1e72e3-0128-4b32-9f85-ab3ad603d3bc" />

# Video Sprint 3

https://youtu.be/HVlCvSXLG7w

# 3. Deliverable 3

## Corporate Image

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/c7542f8e-e281-4d89-b74b-e98568bc21cf" />

<img width="1024" height="329" alt="image" src="https://github.com/user-attachments/assets/6a94a45e-45da-4109-ac65-9f5322b93da2" />

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/e08275f9-e75c-433c-b555-2f6d27f53dac" />

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/2b332894-44aa-414a-9258-bf9133615ddc" />

# Video Sprint 3

https://youtu.be/X5DorK8Px58

# 3.1 Deployment Diagram
<img width="802" height="376" alt="image" src="https://github.com/user-attachments/assets/47d6c384-9f07-4d43-9603-5385c6902879" />

Brief description.

* Users on PC access the app via HTTP.
* The Django project runs on a Linux VM (GCP).
* OS tools: Python, pip3, git.
* Project deps from requirements.txt: Django, Pillow, matplotlib, Math, Request, Tzdata, Sqlparse, Asgiref.
* Apps: vet, vetconnect.
* DB: SQLite3.(chat,appointments y mapa).
* External over HTTP: Bootstrap (UI).

## 3.2 Component Diagram
<img width="662" height="507" alt="image" src="https://github.com/user-attachments/assets/c9e3c320-b889-4262-8ef7-b61c460991cb" />



# Brief Description – VetConnect

Brief description

* vet: signup, login, logout, home, about, edit_profile, chat_view, request_veterinary_service, service_success, calcular_distancia, veterinarios_cercanos, veterinarios_por_especializacion, veterinarios_list.
* In vet, users can sign up and log in to the system, as well as log out at any time. Authenticated users can edit their profiles according to their account type — clients can manage their personal information and veterinarians can update their professional details. Clients can search for veterinarians by name, specialization, and location, and view a list of nearby professionals based on distance. The system also allows requesting veterinary services, confirming service requests, and enabling chat communication between clients and veterinarians once a service is accepted. Additional functionalities include viewing the “About” section and calculating distances between the user’s location and veterinarians.
All pages related to user authentication, veterinarian search, service requests, and client–veterinarian interaction are handled within this module.

##  Sprint Functional Requirements

* **Sprint 1**

  * FR16: Request a service
  * FR14: Map with nearby veterinarians
  * FR17: Integrated chat

* **Sprint 2**

  * FR1: Log in
  * FR3: Logout
  * FR4: Basic sign-up page
  * FR6: Edit user profile
  * FR7: Edit veterinarian profile
  * FR13: Search by location
  * FR18: Rate a veterinarian

--

### 3.3 Data Model
<img width="869" height="586" alt="image" src="https://github.com/user-attachments/assets/b48d507f-401e-4754-913e-e2624b1083c6" />


Brief description.

* User: id, username, email, password.
* Perfil: id, user_id (FK User), tipo_cuenta (usuario, veterinario), cédula, certificado (nullable), ubicación_trabajo (nullable).
* Veterinario: id, nombre, dirección, teléfono, email, latitud, longitud, especialidad, distancia.
* VeterinaryServiceRequest: id, cliente_id (FK Perfil), veterinario_id (FK Veterinario), servicio, fecha_cita, hora_cita, ubicación, notas, especialización, service_type.
* Message: id, sender_id (FK Perfil), receiver_id (FK Perfil), text, timestamp.
* Favorite: id, client_id (FK Perfil), veterinario_id (FK Veterinario).


---

Relations:

* A User has exactly one Perfil that defines whether they are a client or a veterinarian.

* A Perfil may be associated with multiple VeterinaryServiceRequests (as a client or veterinarian).

* A Message connects two Perfiles, allowing bidirectional communication between clients and veterinarians.

* A Veterinario may appear in many VeterinaryServiceRequests and can have multiple Messages and Favorites.

* A Perfil of type usuario can save multiple Veterinarios as favorites for quick access.

# 4. Deliverable 4: PMV + Documentation

## 1. Project requirements

|Requirement identifier | Requirement Description | Developed (Yes / No) | Sprint |
|-----------------------|-------------------------|----------------------|--------|
|   FR1  |          THE THE SYSTEM SHALL PROVIDE the client WITH THE ABILITY TO log in USING valid credentials WITHIN 5 seconds.|        Yes              |    Sprint 2    |
|   FR2  |IF the client enters incorrect credentials during login THEN THE SYSTEM SHALL DISPLAY an authentication error message WITHIN 2 seconds.                         |          Yes               |    Sprint 3    |
|   FR3  |   THE SYSTEM SHALL PROVIDE the client WITH THE ABILITY TO log out of their session AT ANY TIME.                      |       Yes                  |   Sprint 3     |
|   FR4  |       THE SYSTEM SHALL PROVIDE a basic sign-up page TO a new user.                  |          Yes               |  Sprint 2      |
|   FR5  |    THE SYSTEM COULD PROVIDE the client WITH THE ABILITY TO change the langauge of the system                     |        Yes                 |    Sprint 4    |
|   FR6  |  THE SYSTEM SHALL PROVIDE an authenticated user WITH THE ABILITY TO edit their user profile.                       |         Yes                |   Sprint 3     |
|   FR7  |    THE SYSTEM SHALL PROVIDE the veterinarian WITH THE ABILITY TO edit their professional profile AT ANY TIME.                     |      Yes                   |     Sprint 3   |
|   FR8  |     THE SYSTEM SHOULD PROVIDE the client WITH THE ABILITY TO mark a veterinarian as a favourite for quick access.                    |       Yes                  |   Sprint 3     |
|   FR9  |       THE SYSTEM COULD DISPLAY information about the app developers.                  |         Yes                |   Sprint 2     |
|   FR10  |      THE SYSTEM SHALL PROVIDE the client WITH THE ABILITY TO search for a veterinarian by name.                   |      Yes                   |   Sprint 2     |
|   FR11  |      THE SYSTEM SHALL PROVIDE the client WITH THE ABILITY TO search for a veterinarian by specialization.                   |      Yes                   |   Sprint 3     |
|   FR12  |     THE SYSTEM SHOULD PROVIDE the client WITH THE ABILITY TO search for a veterinarian by years of experience.                    |      Yes                   |   Sprint 4     |
|   FR13  |     THE SYSTEM SHALL PROVIDE the client WITH THE ABILITY TO search for a veterinarian by location.                    |         Yes                |   Sprint 2     |
|   FR14  |        WHILE a client views the map THE SYSTEM SHALL DISPLAY veterinarians near the client's current location.                 |       Yes                  |    Sprint 1    |
|   FR15  |       WHILE a client views a veterinarian's profile THE SYSTEM SHALL DISPLAY the professional information of the veterinarian.                  |      Yes                   |     Sprint 4   |
|   FR16  |           THE SYSTEM SHALL PROVIDE a client WITH THE ABILITY TO request a veterinarian service.              |      Yes                   |  Sprint 1      |
|   FR17  |          THE SYSTEM SHALL PROVIDE a client and a veterinarian WITH THE ABILITY TO communicate VIA an integrated chat AFTER a service has been requested and accepted.               |        Yes                 | Sprint 1       |
|   FR18  |    AFTER a completed service THEN THE SYSTEM SHOULD PROVIDE the client WITH THE ABILITY TO rate the veterinarian.                     |     Yes                    |   Sprint 2     |
|   FR19  |     IN CASE the “Favorite” feature IS INCLUDED THE SYSTEM SHOULD DISPLAY the client’s favorite veterinarian ON the main page WITHIN 2 seconds.                    |        Yes                 |   Sprint 3     |
|   FR20  |      THE SYSTEM SHALL PROVIDE the veterinarian WITH THE ABILITY TO enable or disable the emergency service FROM their profile settings AT ANY TIME, IF AND ONLY IF they are authenticated.                   |     No                   |        |

# 2. System design

## 2.1. Deployment View

<img width="802" height="376" alt="diagrama 1" src="https://github.com/user-attachments/assets/9c438cc0-7d9f-4bed-8a42-67c323a4edca" />

Brief description.

* Users on PC access the app via HTTP.
* The Django project runs on a Linux VM (GCP).
* OS tools: Python, pip3, git.
* Project deps from requirements.txt: Django, Pillow, matplotlib, Math, Request, Tzdata, Sqlparse, Asgiref.
* Apps: vet, vetconnect.
* DB: SQLite3.(chat,appointments y mapa).
* External over HTTP: Bootstrap (UI).

### 2.2. Implementation View 

<img width="710" height="580" alt="image" src="https://github.com/user-attachments/assets/48815628-7971-4f8b-9518-b8bf04bcd9af" />


Brief description

vet: signup, login, logout_view, home, about, edit_profile, chat_view, request_veterinary_service, service_success, calcular_distancia, veterinarios_cercanos, veterinarios_por_especializacion, veterinarios_list, mis_favoritos, toggle_favorites.
In vet, users can register, authenticate, and securely log out from their sessions. Authenticated users are able to edit their profiles depending on their account type — clients can update their personal information, while veterinarians can modify their professional data and availability. Clients can search for veterinarians by name, specialization, and proximity, view nearby professionals based on calculated distance, and request veterinary services directly through the platform. After a service request is accepted, a chat interface enables real-time communication between the client and the veterinarian.
Additional functionalities include marking veterinarians as favorites for quick access, managing the favorites list, and viewing general information about the platform through the About section. All operations related to authentication, veterinarian discovery, profile management, and client–veterinarian interactions are centralized in this module.

#### 2.3. Data Model

<img width="1100" height="1030" alt="image" src="https://github.com/user-attachments/assets/07b6ff89-a329-4459-b1c9-3c78b61ebb55" />


Brief Description

User:
id, username, email, password.
Represents the system’s registered users. Each user can have only one profile that determines whether they are a client or a veterinarian.

Perfil:
id, user_id (FK User), tipo_cuenta (usuario, veterinario), cédula, certificado (nullable), ubicacion_trabajo (nullable), emergency_button (nullable).
Defines the personal or professional information of each user. Veterinarians can activate the emergency button to make themselves available for urgent services.

Veterinario:
id, nombre, dirección, teléfono, email, latitud, longitud, especialidad, distancia.
Stores the details of veterinarians, including their contact information, location, and specialization, allowing clients to search and filter nearby professionals.

VeterinaryServiceRequest:
id, cliente_id (FK Perfil), veterinario_id (FK Veterinario), servicio, fecha_cita, hora_cita, ubicacion, notas, especialización, service_type.
Represents a service request from a client to a veterinarian, including the service type, location, and appointment details.

Message:
id, sender_id (FK Perfil), receiver_id (FK Perfil), text, timestamp.
Enables communication between clients and veterinarians through a chat system linked to each service request.

Favorite:
id, client_id (FK Perfil), veterinario_id (FK Veterinario).
Allows clients to save veterinarians as favorites for faster access and future service requests.

Review:
id, client_id (FK Perfil), veterinario_id (FK Veterinario), rating (1–5), comment.
Stores client feedback and ratings after completing a service, helping evaluate veterinarians’ performance.

Relations

* A User has exactly one Perfil that defines their role (client or veterinarian).

* A Perfil may have multiple VeterinaryServiceRequests, Messages, and Reviews.

* A Message connects two Perfiles, enabling bidirectional communication.

* A Veterinario can appear in multiple VeterinaryServiceRequests, Messages, Favorites, and Reviews.

* A Perfil of type usuario can mark several Veterinarios as favorites for quick access.

* A Review is linked to one Perfil (client) and one Veterinario, representing client feedback on completed services.

# 3. Usability analysis

|Comment/Observation    | Possible improvement action | Improvement implementation (Yes / No) | 
|-----------------------|-----------------------------|---------------------------------------|
| el darle al usuario la opcion de aumentar el rango es algo que meha ayudado mucho en el aspecto de mascotas porque uno siempre quiere buscar la mejor opcion y siempre va a querer lo mejor para la mascota de uno                      |añadir un contacto directo a whatsApp, hacer normalizacion de strings en la arra de busqueda, opcion de aumento de rango de busqueda|    No                  |   
kevinestebanquicenocardenas@gmail.com  
|esta muy bonita, organizada y que se ve como se veria un consultorio medico real   | tener mas detalles del doctor por ejemplo de cual escuela se graduo o como un about de los medicos   | No | 
ssleona1@eafit.edu.co

# 4. Video 

https://youtu.be/3_Nk_KgHafI
