![PARKEASE Cover](./cover.png)
# 🚗 PARKEASE — Smart Parking Management & IoT Sharing Platform

**Full Information Systems Analysis & Design Project**  
*Software Engineering (Year 2) — Mahat | December 2026*  
**Author:** Mimi Goldberg

---

## 📌 Project Overview
**PARKEASE** is an end-to-end smart parking platform designed to solve urban parking congestion and reduce wasted search time. The system connects drivers looking for available spaces with private parking spot owners through real-time GPS navigation, automated **IoT smart locks**, regulatory verification, and secure split-payment processing.

This repository contains the complete **System Analysis & Design Specification Document**, covering the full lifecycle from business vision and As-Is/To-Be process modeling to database design, UML architecture, and UI validation.

---

## ✨ Key System Capabilities
* **Dual Regulatory Verification:** Automated driver & vehicle verification against the Ministry of Transport (MOT) and legal property ownership verification against the Land Registry (Tabu) before listing a spot.
* **Smart IoT Lock Control & Safety:** Pre-opening mechanical & proximity **Health Check**, encrypted time-window access tokens, automatic exit locking, battery monitoring (<15% auto-suspension), and **Bluetooth LE** fallback for underground garages.
* **Automated Billing & Split Payouts:** Tokenized payment processing (PCI-DSS / Open Banking), automatic platform fee calculation, owner payout accumulation, and **100% automated refunds** upon hardware failure.
* **Real-Time Navigation & Community:** Google Maps / Waze API integration with verified geofencing polygons, live ETA, traffic alerts, and community spot-availability reporting.
* **Admin Governance:** Central dashboard for fee management, dispute/appeal resolution, demand heatmaps, and an immutable **Audit Log**.

---

## 📂 What's Included in the Specification
1. **Executive Summary & Requirements:** Product vision, key objectives, measurable KPIs & milestones, target audience, functional/non-functional requirements, security architecture (TLS 1.3, AES-256, RBAC, MFA), organizational chart, and system constraints.
2. **Data Flow Diagrams (As-Is & To-Be):** Context Diagram, DFD Level 0, Data Flow Dictionaries, and full DFD Level 1 breakdowns across 6 core processes (`P1–P6`), highlighting To-Be control improvements.
3. **Problem Analysis & System Trees:** 6 core systemic & domain-specific problems, weighted classification matrix (1–10), Menu Tree, and Process Hierarchy Tree.
4. **Full UML Modeling:**
   * **Use Case Diagram & Tables** (covering 9 system actors including System Timer)
   * **State Machine Diagrams** (`Reservation`, `Smart_Lock`, `Parking_Spot`)
   * **Sequence Diagrams** (Booking & Payment, IoT Barrier Opening, Tabu Ownership Verification)
   * **Class Diagram & Class Dictionary** (9 classes with inheritance, associations, and methods)
   * **Activity Diagrams** (Availability scanning, payment reconciliation, owner payout calculation)
5. **Database & Transaction Design:** Chen Notation **ERD** (including M:N junction tables `Reservations` and `Admin_Actions` with PK/FK mapping), DFD1 Transaction Diagrams, and structured pseudocode specifications.
6. **UI/UX & Validation:** 7 Input Screens, a full **Validation Report** covering business logic & error handling for every database field, and an official Output Screen (Booking Confirmation, Receipt & IoT Access Token).

---

## 📄 View the Full Document
* 👉 **[PARKEASE_Full_Specification.pdf](./PARKEASE_Full_Specification.pdf)** *(Click to view directly on GitHub)*
