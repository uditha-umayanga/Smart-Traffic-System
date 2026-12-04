<div align="center">

  # 🚨 TRAFFIX CENTRAL
  **Automated Traffic Enforcement, Geospatial Checkpoint Surveillance & Sri Lankan ANPR Platform**

  [![Node.js](https://img.shields.io/badge/Node.js-Express.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
  [![Python](https://img.shields.io/badge/Python-FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
  [![YOLO](https://img.shields.io/badge/AI-Ultralytics%20YOLO%20%2B%20EasyOCR-00FFFF?style=for-the-badge&logo=opencv&logoColor=black)](https://github.com/ultralytics/ultralytics)
  [![SQL Server](https://img.shields.io/badge/Database-MS%20SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)
  [![Leaflet](https://img.shields.io/badge/Maps-Leaflet.js-199900?style=for-the-badge&logo=leaflet&logoColor=white)](https://leafletjs.com/)
  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

  *A mobile-ready, full-stack roadside policing platform combining real-time AI license plate recognition, live GPS checkpoint mapping, stolen vehicle alerts, and ACID-compliant demerit point enforcement.*

</div>

---

## 📖 Overview

**TRAFFIX CENTRAL** replaces slow, error-prone paper ticketing with an integrated digital enforcement ecosystem built for field traffic police officers. Accessible on both patrol laptops and handheld smartphones via a responsive tactical dark UI, the system connects roadside **Automatic Number Plate Recognition (ANPR)** directly to vehicle registries, stolen-vehicle watchlists, and a 24-point driver demerit ledger.

---

## 📊 Project Presentation

<p align = "center">
<img width="100%" alt="TRAFFIX CENTRAL" src="https://github.com/user-attachments/assets/d0a2c8df-e2d7-466d-b6eb-920e131ceeec" />
</p>
---

## ✨ Key Features

* **🤖 Sri Lankan AI ANPR Pipeline (YOLO + EasyOCR):**
  * Supports both **live camera multi-frame voting** (confirms plates after 2 matching reads) and **high-resolution photo uploads**.
  * Custom post-processing (`plate_reader.py` & `server.js`) strips Sri Lankan state emblem artefacts (`I`/`L`) and small province/category characters (`WP`, `SP`, `CP`, `D`, `P`).
  * **Prefix-Agnostic Database Matching:** Accurately matches scanned plates regardless of province prefix variations (e.g., `NC-9024` ↔ `WP NC-9024`).
* **🚨 Real-Time Stolen Vehicle Alerts:**
  * Instantly cross-checks scanned plates against the `Vehicles` table. If marked `Stolen`, triggers a flashing crimson alert modal and a **Web Audio API police alarm** instructing immediate detention.
* **🗺️ Tactical Geospatial Checkpoint Map (Leaflet.js):**
  * Captures live GPS coordinates via Browser Geolocation + OpenStreetMap Nominatim reverse geocoding.
  * Displays an animated radar pulse marker, a **500m enforcement perimeter**, nearby active patrol units, and a one-click **Tactical Night View** filter.
* **⚖️ 24-Point Driver Demerit Ledger & Atomic Citations:**
  * Audits driver license/NIC histories and applies standardized demerit points (`DUI: +10`, `Over-Speeding: +4`, `Red Light: +3`, `Lane Drift: +3`, `No Seatbelt/Helmet: +2`).
  * Uses **SQL Server ACID Transactions** (`BEGIN TRAN` / `COMMIT`) to record citations with mandatory witness officer verification and automatically flags drivers reaching **≥ 24 points** as `HIGH RISK`.
* **🔐 Role-Based Security & Cross-Page Auto-Fill:**
  * Separates Head Administrator (`ID: 0000`) officer onboarding from Field Officer patrol workflows using `bcryptjs` password hashing, 8-hour `httpOnly` sessions, and seamless `sessionStorage` auto-fill across pages.

---
## 📱 Mobile Interface & Live Demo Preview

| 1. Officer Authentication | 2. GPS Duty Checkpoint Setup | 3. Tactical Checkpoint Map |
| :---: | :---: | :---: |
| <img src="screenshots/login.jpeg" width="250" alt="Officer Login"> | <img src="screenshots/duty-setup.jpeg" width="250" alt="GPS Duty Setup"> | <img src="screenshots/dashboard-map.jpeg" width="250" alt="Dashboard Map"> |
| *Badge ID login & admin onboarding gate* | *Auto-GPS detection & backup officer pairing* | *Live 500m perimeter & patrol surveillance* |

| 4. Live AI ANPR Scanner | 5. Stolen Vehicle Alert | 6. Driver Demerit Audit |
| :---: | :---: | :---: |
| <img src="screenshots/anpr-scanner.jpeg" width="250" alt="Vehicle ANPR"> | <img src="screenshots/stolen-alert.jpeg" width="250" alt="Stolen Vehicle Alert"> | <img src="screenshots/driver-check.jpeg" width="250" alt="Driver Demerit Check"> |
| *Camera/photo plate scan & registry lookup* | *Instant crimson alert & audio siren trigger* | *24-point limit audit & violation log* |

---

## 🏗️ Hybrid System Architecture

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                        CLIENT LAYER (Mobile / Desktop)                  │
│   HTML5 • Tactical Dark CSS3 • Vanilla JS • Leaflet.js • SessionStorage │
└────────────────────────────────────┬────────────────────────────────────┘
                                     │ HTTP / REST / FormData
                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    APPLICATION & API BACKEND (Port 3000)                │
│      Node.js • Express.js • Express-Session • Bcrypt • Multer Proxy     │
└──────────────────┬───────────────────────────────────┬──────────────────┘
                   │ Image Buffer                      │ ODBC / T-SQL
                   ▼                                   ▼
┌──────────────────────────────────────┐  ┌───────────────────────────────┐
│   AI RECOGNITION SERVICE (Port 8000) │  │    DATA LAYER (LocalDB)       │
│  Python FastAPI • YOLOv8 • OpenCV    │  │  Microsoft SQL Server         │
│  EasyOCR • Sri Lankan Plate Cleaner  │  │  (Officers, Vehicles,         │
└──────────────────────────────────────┘  │   Drivers, Violations)        │
                                          └───────────────────────────────┘
