EAFIT University
Systems Engineering
Integrative Project 1
---
Deliverable 1: Project Definition and Software Requirements Specification


Project Title: VetConnect
Version: 1.0
Authors: Mateo Cadavid, Emilton Mena, Alejandro Sepúlveda Posada, Juan Andrés Salcedo
Date: August 24, 2025

---

# Deliverable 1 – VetConnect

## 1. Introduction

### 1.1 Purpose

The purpose of VetConnect is to provide a digital platform that connects pet owners with certified veterinarians quickly, conveniently, and reliably. Unlike traditional veterinary appointment systems, VetConnect allows users to immediately access veterinary services, request online consultations, and facilitate greater visibility for independent veterinarians.

### 1.2 Scope

VetConnect will serve as a web application that provides login and authentication, service request management, communication with veterinarians, medication delivery, and AI-powered pre-diagnosis. The platform covers both pet owners, who are the customers, and veterinarians, who are the service providers. The scope includes ensuring accessibility, usability, and security across devices.

### 1.3 Product Overview

#### 1.3.1 Product Perspective

VetConnect is an independent system designed to run as a cloud-based web application. It will integrate with:

* External APIs (Google Maps API for vet geolocation, payment gateways).
* AI modules for pre-diagnosis suggestions.
* Database systems for persistence of users, veterinarians, and services.
* Communication modules (real-time chat).

The system will interact with pet owners and veterinarians via browsers on PCs, tablets, or smartphones.

#### 1.3.2 Product Functions

* User registration and login
* Choose treatment location (home or clinic)
* Select preferred veterinarian
* Request veterinary services
* Real-time chat with veterinarian
* Delivery of prescribed medicine
* AI-powered pre-diagnosis
* Navigation without registration
* Display of nearby veterinarians
* Compatibility with multiple devices
* Maintain historical records in database

#### 1.3.3 User Characteristics

* **Customers**: Pet owners, ordinary people with basic technical knowledge (apps, notifications, forms).
* **Users**: Veterinarians, professionals seeking greater visibility and reliable service management.

#### 1.3.4 Limitations

* Requires internet connectivity.
* Real-time features (chat, telemedicine, AI) depend on stable, low-latency connections.
* Compliance with telemedicine and data protection regulations.
* Budget constraints may affect hosting and advanced features in early phases.

### 1.4 Definitions

* **AI**: Artificial Intelligence, used for automated pre-diagnosis.
* **API**: Application Programming Interface, for integration with external services.
* **DB**: Database storing veterinarian, user, and service data.
* **VetConnect**: Our product and platform (Navigate, Connect, Care).

---

## 2. References  

This document is based on **ISO/IEC/IEEE 29148:2011**, the international standard for software requirements specification.  
The project references the following technologies and resources:  

- [React documentation](https://react.dev/) – for frontend development.  
- [Django documentation](https://www.djangoproject.com/) – for backend development.  
- [Tailwind CSS](https://tailwindcss.com/docs/installation) – for styling.  
- [Google Maps API](https://developers.google.com/maps) – for vet geolocation.  
- [OpenAI Documentation](https://platform.openai.com/docs) – for AI integration.  
- **VetConnect Requirements Specification Document v1.0 (2025).**  

---

## 3. Specific Requirements

### 3.1 External Interfaces

* **System Interfaces**: Google Maps API, AI modules, payment gateways.
* **User Interfaces**: Responsive web app accessible via PC, tablet, and mobile.
* **Hardware Interfaces**: Runs on devices with modern browsers and stable internet.
* **Software Interfaces**: Django backend, React frontend, Tailwind styling.
* **Communication Interfaces**: Secure protocols for chat, login, and transactions.

### 3.2 Functional Requirements (MoSCoW)

**Must**

* FR01 - The system must allow users to request a veterinary service.
* FR02 - The system must allow users to chat with a veterinarian in real time.
* FR03 - The system must display veterinarians available in the user’s area.
* FR04 - The system must maintain a database of veterinarians and past consultations.
* FR05 - The system must remain functional under high demand.

**Should**

* FR06 - The system should allow secure login for users.
* FR07 - The system should allow users to choose treatment location (home or clinic).
* FR08 - The system should allow users to select a preferred veterinarian.

**Could**

* FR09 - The system could allow browsing without registration.
* FR10 - The system could provide home delivery of prescribed medicine.
* FR11 - The system could integrate AI to suggest pre-diagnosis.

---

### 3.3 Usability Requirements

* UR01 - Consistent visual design (colors, fonts, layout).
* UR02 - Respond to user actions in less than 2 seconds (normal conditions).
* UR03 - Provide clear and useful error messages.
* UR04 - Accessible for users with limited technical knowledge.
* UR05 - Accessible from any location with stable internet.

### 3.4 Performance Requirements

* PR01 - Load homepage in less than 3 seconds after login.
* PR02 - Database queries retrieved within 1 second.
* PR03 - Support at least 50 concurrent service requests.
* PR04 - 90% of server responses under 1 second.
* PR05 - Real-time chat latency below 300 ms.

### 3.5 Logical Database Requirements

* DB01 - A user can be related to multiple veterinarians.
* DB02 - Service records include user, vet, date, type, and status.
* DB03 - Guarantee persistence and data integrity.
* DB04 - Users must access their service history at all times.
* DB05 - Initial limit on number of veterinarians to optimize performance.

### 3.6 Design Constraints

* Must comply with telemedicine and data protection laws.
* Must be scalable for more users and vets.
* Integration with APIs depends on third-party availability.
* Security is mandatory for user data and transactions.

---

## 4. Video

We didn't make a video


---



