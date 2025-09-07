# Deliverable 2: Solution Design + Functionality Preview
# 1.1 Deployment Diagram
<img width="1600" height="748" alt="image" src="https://github.com/user-attachments/assets/22f88e92-cdec-48ff-8c52-59b8b38f0a2c" />
Brief description.

* Users on PC access the app via HTTP.
* The Django project runs on a Linux VM (GCP).
* OS tools: Python, pip, git.
* Project deps from requirements.txt: Django, Pillow, matplotlib, Math.
* Apps: vet, vetconnect.
* DB: SQLite3.(chat,appointments y mapa).
* External over HTTP: Bootstrap (UI).

## 1.2 Component Diagram
<img width="1447" height="708" alt="image" src="https://github.com/user-attachments/assets/109f3473-4616-45dd-bb86-612056596edc" />

The component diagram represents the main modules and integrations of VetConnect. The architecture follows a client–server model with a React-based UI, a Django REST API backend, and external services.

* Client UI (React + Vite):
Provides the user interface for pet owners and veterinarians. Here, users can log in, request services, chat with a veterinarian, and view available vets.

* Backend API (Django REST):
Core of the system that manages all requests. It ensures database persistence, high-demand resilience, and communication between modules.

* Auth Services:
Handles user authentication and access management. This module directly supports login and authentication.

* VET_Search:
Manages veterinarian queries and integrates with Google Maps API to provide geolocation services. This component satisfies displaying veterinarians in the user’s area.

* Notifications:
Sends system alerts to users, covering reminders and notifications.

* Request:
Processes and tracks veterinary service requests. It connects to the Payment Gateway for online payments.

* Database (PostgreSQL):
Stores persistent data about users, veterinarians, consultations, and chat history.

External APIs:

* Google Maps API: provides geolocation for nearby veterinarians.

* Payment Gateway: processes online payments.

### 1.3 Data Model
<img width="2383" height="523" alt="image" src="https://github.com/user-attachments/assets/ec092eca-e248-466b-932d-722455681ed5" />

Brief description.
ER model with eight main entities:

* User: id, email, password_hash, role (CLIENT, VET, ADMIN), created_at, is_active.

* VetProfile: id, user_id (FK User), full_name, license_number, specialization, years_experience, clinic_address, lat, lng, is_emergency_enabled, avg_rating.

* ClientProfile: id, user_id (FK User), full_name, phone, lat, lng.

* Pet: id, owner_id (FK ClientProfile), name, species, breed, sex, birthdate.

* ServiceRequest: id, client_id (FK ClientProfile), vet_id (FK VetProfile), pet_id (FK Pet), status (REQUESTED, ACCEPTED, ONGOING, COMPLETED, CANCELED), emergency, location_type (HOME, CLINIC), address, requested_at, scheduled_at, completed_at.

* Payment: id, request_id (FK ServiceRequest), amount, currency, status (INITIATED, PAID, FAILED, REFUNDED), gateway_ref, paid_at.

* Review: id, request_id (FK ServiceRequest), client_id (FK ClientProfile), vet_id (FK VetProfile), rating (1–5), comment, created_at.

* Notification: id, user_id (FK User), type, payload, is_read, created_at.

* ChatMessage: id, request_id (FK ServiceRequest), sender_id (FK User), body, sent_at.

* Favorite: id, client_id (FK ClientProfile), vet_id (FK VetProfile), created_at.

Relations:

* A User may have zero or one VetProfile or ClientProfile.

* A ClientProfile may own many Pets and create many ServiceRequests.

* Each ServiceRequest can have associated Payments, Reviews, and many ChatMessages.

* A ClientProfile may save multiple Favorites for different vets.

* A User may receive multiple Notifications.

# 2. Mockups

# 3. Video