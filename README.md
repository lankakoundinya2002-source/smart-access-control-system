# 🔐 Smart Access Control System Using ID Cards

> **Academic Final Year Project** — PRIST University, 2023
> B.Tech Electronics & Communications Engineering

[![Project Type](https://img.shields.io/badge/Type-Academic%20Project-blue)]()
[![Domain](https://img.shields.io/badge/Domain-Access%20Management-green)]()
[![Tech](https://img.shields.io/badge/Tech-RFID%20%7C%20Microcontroller%20%7C%20Database-orange)]()
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen)]()

---

## 📌 Project Overview

The **Smart Access Control System** is an RFID-based identity verification and access management solution designed to replace manual, error-prone physical security checks in institutional environments such as colleges, laboratories, libraries, and hostels.

Each user is assigned a **unique RFID-enabled ID card**. When the card is scanned at an entry point, the system verifies the identity against a central database in real time — granting or denying access and logging every attempt for audit purposes.

This project directly mirrors enterprise-grade **Physical Identity & Access Management (PIAM)** workflows used in organizations like Microsoft, where badge lifecycle management, SmartCard services, and access logging are critical daily operations.

---

## 🎯 Objectives

| # | Objective |
|---|-----------|
| 1 | Automate identity verification at restricted access points |
| 2 | Maintain tamper-proof digital access logs for audit trails |
| 3 | Track real-time attendance and reduce unauthorized entry |
| 4 | Provide a centralized admin dashboard for monitoring |
| 5 | Replace paperwork with digital record management |

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    SMART ACCESS CONTROL SYSTEM               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   [RFID ID Card]                                            │
│        │                                                    │
│        ▼                                                    │
│   [RFID Reader] ──► [Microcontroller / Processing Unit]     │
│                              │                              │
│                    ┌─────────▼──────────┐                   │
│                    │   Central Database  │                   │
│                    │  (User Identity     │                   │
│                    │   Store)            │                   │
│                    └─────────┬──────────┘                   │
│                              │                              │
│              ┌───────────────▼───────────────┐              │
│              │      Decision Engine          │              │
│              │  ┌──────────┐ ┌────────────┐  │              │
│              │  │ GRANT    │ │   DENY     │  │              │
│              │  │ ACCESS   │ │   ACCESS   │  │              │
│              │  └────┬─────┘ └─────┬──────┘  │              │
│              └───────┼─────────────┼──────────┘             │
│                      │             │                        │
│               [Door Unlock]  [Alert + Log]                  │
│                      │             │                        │
│                      └──────┬──────┘                        │
│                             ▼                               │
│                    [Access Log Database]                     │
│                             │                               │
│                             ▼                               │
│                   [Admin Dashboard & Reports]                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 🛠️ System Components

### Hardware
| Component | Purpose |
|-----------|---------|
| RFID-enabled ID Cards | Unique user identity token (like enterprise SmartCards) |
| RFID Reader Module | Scans and reads card UID at access points |
| Microcontroller (Arduino/Raspberry Pi) | Processes scan data and triggers access decision |
| Display Unit (LCD/LED) | Shows access granted / denied status to user |
| Door Lock Mechanism | Physical actuator controlled by access decision |
| Network Module | Connects to central server for real-time verification |

### Software
| Component | Purpose |
|-----------|---------|
| Central Database | Stores user identities, roles, and access permissions |
| Decision Engine | Validates card UID against authorized users list |
| Access Log Module | Records every scan attempt with timestamp and outcome |
| Admin Dashboard | Real-time monitoring, reporting, and user management |
| Alert System | Triggers notifications for unauthorized access attempts |

---

## 🔄 Access Workflow

```
User approaches access point
        │
        ▼
Scans RFID ID Card
        │
        ▼
RFID Reader captures Card UID
        │
        ▼
Microcontroller sends UID to Central Database
        │
        ▼
Database checks: Is this UID authorized?
        │
   ┌────┴────┐
   │         │
  YES        NO
   │         │
   ▼         ▼
Access    Access
Granted   Denied
Door      Alert
Unlocks   Triggered
   │         │
   └────┬────┘
        │
        ▼
Event logged with:
- Card UID
- Timestamp
- Location
- Access Result (Granted/Denied)
        │
        ▼
Admin Dashboard updated in real time
```

---

## 📁 Repository Structure

```
smart-access-control-system/
│
├── README.md                          # Project overview (this file)
│
├── docs/
│   ├── project-report.md             # Full academic project report
│   ├── system-requirements.md        # Hardware & software requirements
│   ├── architecture-diagram.md       # System architecture description
│   └── future-enhancements.md        # Roadmap for advanced features
│
├── diagrams/
│   ├── system-architecture.png       # High-level system diagram
│   ├── access-flow.png               # Step-by-step access workflow
│   ├── database-schema.png           # User identity database schema
│   └── admin-dashboard-mockup.png    # Admin UI wireframe
│
├── database/
│   ├── schema.sql                    # Database schema for user identity store
│   └── sample-data.sql               # Sample authorized users data
│
├── config/
│   ├── access-policies.md            # Access control policy definitions
│   └── alert-thresholds.md           # Security alert configuration
│
└── reports/
    ├── access-log-sample.csv         # Sample access log output
    └── attendance-report-sample.csv  # Sample attendance tracking output
```

---

## 📊 Features

- ✅ **RFID Card Authentication** — Unique card UID per user, validated against central identity store
- ✅ **Real-Time Access Decision** — Grant or deny in milliseconds
- ✅ **Access Logging** — Every attempt (success + failure) logged with timestamp
- ✅ **Attendance Management** — Automated digital attendance from access events
- ✅ **Admin Dashboard** — Centralized view of all access points and events
- ✅ **Security Alerts** — Instant notification for denied/unauthorized attempts
- ✅ **Centralized Reporting** — Export access and attendance reports

---

## 🔗 Enterprise IAM Mapping

This academic project maps directly to real-world enterprise IAM and Physical Access Management concepts:

| Project Concept | Enterprise IAM Equivalent |
|----------------|--------------------------|
| RFID ID Card | SmartCard / Badge / Physical Access Token |
| Card UID verification | Identity Authentication & Verification |
| Central Database | Identity Store / Active Directory / Entra ID |
| Access Granted / Denied | Authorization Policy Enforcement |
| Access Logging | Audit Logs & Access Governance |
| Admin Dashboard | SIEM / Identity Governance Dashboard |
| Security Alerts | Incident Detection & Response |
| Future Biometric | Multi-Factor Authentication (MFA) |
| Role-based zones | Role-Based Access Control (RBAC) |

---

## 🚀 Future Enhancements

| Enhancement | Description |
|-------------|-------------|
| Biometric Integration | Add fingerprint/facial recognition as second factor (MFA) |
| Mobile Credentials | Replace physical card with smartphone-based NFC credential |
| Cloud Analytics | Move database and dashboard to cloud for scalability |
| AI Anomaly Detection | Flag unusual access patterns using machine learning |
| Zero Trust Model | Continuous verification — never trust, always verify |
| Integration with HRMS | Auto-provision/deprovision access based on HR data (JML) |

---

## 🎓 Academic Details

| Field | Details |
|-------|---------|
| University | PRIST University |
| Degree | B.Tech — Electronics & Communications Engineering |
| Year | 2023 |
| Project Type | Final Year Project |
| Domain | Access Management / Physical Security / IoT |

---

## 👤 Author

**Sai Koundinya Lanka**
IAM & Access Management Enthusiast | SC-300 Aspirant
📧 lankakoundinya2002@gmail.com
🔗 [LinkedIn](https://www.linkedin.com/in/sai-koundinya-iam-engineer/)
📍 Hyderabad, Telangana, India

---

> *"Security is not a product, but a process."* — Bruce Schneier
