
<h1 align="center">NestHub</h1>

<p align="center">
  <strong>Multi-Tenant Community Management App</strong>
</p>

<p align="center">
  A centralized platform for managing residential communities through dedicated Manager, Resident, and Security portals.
</p>

---

## Overview

NestHub is a residential community management application designed to simplify apartment operations. It replaces fragmented communication and manual record-keeping with a centralized digital platform.

## Features

### Manager Portal
- Building, flat, and resident management
- Resident and security account provisioning
- Digital notice and announcement management
- Bill generation and financial tracking
- Visitor monitoring and entry records
- Complaint and maintenance request management
- Facility configuration and booking management
- Vehicle registry and package tracking
- Building activity reports and analytics
- AI-assisted building queries and notice drafting

### Resident Portal
- Personalized dashboard and building updates
- Bill overview and payment history
- QR-based visitor invitations
- Complaint and maintenance request submission
- Facility browsing and booking
- Vehicle registration
- Package and delivery tracking
- Notices and notifications

### Security Portal
- QR-based visitor verification
- Visitor check-in and check-out
- Walk-in visitor registration
- Vehicle entry and exit logging
- Package and delivery registration
- Relevant resident and flat information lookup

## Key Capabilities

- **Multi-Tenant Architecture:** Building-scoped data management and access isolation.
- **Role-Based Access Control:** Dedicated access for Managers, Residents, and Security personnel.
- **Account Provisioning:** Manager-controlled account creation with email-based temporary credentials.
- **QR Visitor Management:** Digital invitations and visitor entry verification.
- **Facility Booking Engine:** Hourly scheduling, capacity management, pricing, and approval workflows.
- **AI Integration:** Gemini-powered assistance for building-related queries and professional notice drafting.
- **RESTful API:** Structured communication between the mobile application and backend.

## Technology Stack

| Category | Technologies |
|---|---|
| Mobile | React Native, Expo, TypeScript |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas |
| Authentication | JWT |
| AI Integration | Google Gemini API |
| Email | Nodemailer |
| API Architecture | REST API |

## System Architecture

<p align="center">
  <strong>System Architecture</strong>
</p>

<pre>
             NestHub Mobile App
                      |
          +-----------+-----------+
          |           |           |
       Manager     Resident    Security
          |           |           |
          +-----------+-----------+
                      |
                RESTful API
             Node.js / Express.js
                      |
                MongoDB Atlas
                      |
             External Integrations
                |            |
            Gemini API   Nodemailer
</pre>

## Project Status

Currently under development. Features and modules are being developed progressively.

## Future Scope

- Real-time push notifications
- Online payment gateway integration
- Advanced financial analytics
- Expanded reporting and operational insights

---

<p align="center">
  <strong>NestHub</strong> — Simplifying residential community management.
</p>
