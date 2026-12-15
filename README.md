# EMS FitPro – EMS Fitness Booking & Management Platform

<p align="center">
  <img src="docs/images/01.jpeg" alt="EMS FitPro Preview" width="100%">
</p>

<p align="center">
  **Smart Fitness Booking & Management Solution**
  
  React.js · Node.js · Express.js · MySQL · Prisma · Google OAuth 2.0
</p>

---

## Overview

**EMS FitPro** is a modern and responsive web platform designed for fitness centers specializing in Electro Muscle Stimulation (EMS) training.

The platform provides an integrated solution for managing memberships, scheduling training sessions, processing payments, monitoring member balances, and organizing fitness center operations.

Members can access their personal accounts, select available training days and time slots, book appointments, manage their balances, and track their training history.

Administrators benefit from a comprehensive management dashboard to control members, schedules, reservations, payments, and business activities.

## Key Features

### Public Landing Page
- Modern and responsive design.
- Professional presentation of EMS training services.
- Training programs and pricing.
- Membership registration.
- Contact and information sections.
- Optimized user experience.

### Member Portal
- Secure authentication.
- Google OAuth 2.0 integration.
- Personal profile management.
- Member account and balance overview.
- Available balance visualization.
- Transaction history.
- Upcoming and previous appointments.
- Booking and cancellation management.

### Intelligent Booking System
- Interactive booking calendar.
- Daily and weekly schedule visualization.
- Selection of preferred training dates.
- Dynamic availability of time slots.
- Real-time slot availability management.
- Prevention of double bookings.
- Automatic reservation confirmation.
- Appointment history and tracking.
- Configurable booking and cancellation rules.

### Payment & Balance Management
- Member account balance management.
- Balance recharge operations.
- Payment transaction tracking.
- Payment history.
- Session payment management.
- Automatic balance updates.
- Transaction status monitoring.

### Administration Dashboard

**Member Management**
- Create, edit, and manage member accounts.
- View member profiles and activity.
- Track balances and transactions.
- Monitor booking history.
- Manage membership status.

**Schedule & Session Management**
- Create and configure training sessions.
- Define available days and time slots.
- Manage trainer availability.
- Configure session capacity.
- Daily, weekly, and monthly calendars.
- Manage reservations and cancellations.

**Booking Management**
- View and manage all appointments.
- Monitor reservation statuses.
- Manage member bookings.
- Handle schedule modifications.
- Track attendance.

**Financial Management**
- Monitor payments and transactions.
- Track member balances.
- View payment history.
- Financial reporting.

**Statistics & Analytics**
- Total registered members.
- Daily and monthly reservations.
- Training session occupancy.
- Revenue monitoring.
- Booking activity and trends.

## Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Node.js | Backend runtime |
| Express.js | REST API framework |
| MySQL | Relational database |
| Prisma ORM | Database access and management |
| REST API | Frontend/backend communication |
| Google OAuth 2.0 | Authentication |
| Docker | Containerization |
| Nginx | Reverse proxy and web server |
| Linux | Server infrastructure |

## System Architecture

The application follows a modular client-server architecture.

```text
             CLIENT / MEMBERS
                    |
                    v
              NGINX SERVER
                    |
          +---------+---------+
          |                   |
          v                   v
    REACT FRONTEND       EXPRESS.JS API
                              |
                       GOOGLE OAUTH 2.0
                              |
                              v
                         PRISMA ORM
                              |
                              v
                            MYSQL
```

## Security & Reliability

- Secure user authentication.
- Google OAuth 2.0 integration.
- Role-based access control.
- Protected REST API endpoints.
- Server-side data validation.
- Secure database operations.
- Transactional booking and balance updates.
- Prevention of duplicate reservations.
- Nginx reverse proxy configuration.

## Deployment & Infrastructure

Designed for deployment on Linux servers using Docker and Nginx.

- Docker-based application deployment.
- Linux server environment.
- Nginx reverse proxy.
- Database persistence.
- Environment-based configuration.
- Maintainable deployment architecture.

## Screenshots

### Landing Page

### Member Portal

### Intelligent Booking System

### Administration Dashboard

### Calendar & Schedule Management

### Payment & Balance Management

---

## Project Objectives

- Digitize EMS fitness center operations.
- Simplify appointment scheduling.
- Optimize training slot availability.
- Centralize membership and financial management.
- Improve the member experience.
- Provide administrators with efficient management tools.
- Deliver a scalable and maintainable solution.

## Project Status

**Development in progress.**

## Author

**Multisphere IT**

Full Stack Development | Software Architecture

Website: https://multisphere-it.com

GitHub: https://github.com/Abderrahim-Gharbi

---

<p align="center">
  **EMS FitPro – Train Smarter. Get Stronger.**
</p>
