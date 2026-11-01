# 🕵🏽 OSINT Username Intelligence Dashboard

![Last Commit](https://img.shields.io/github/last-commit/reory/osint_dashboard?cacheSeconds=60)
![Repo Size](https://img.shields.io/github/repo-size/reory/osint_dashboard?cacheSeconds=60)
![License](https://img.shields.io/badge/License-MIT-green)

![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi)
![Maigret Engine](https://img.shields.io/badge/Powered_By-Maigret-1e40af?style=plastic&logo=terminal&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)
![Uvicorn](https://img.shields.io/badge/uvicorn-2094f3?style=for-the-badge&logo=uvicorn&logoColor=white)

A powerful, full-stack Open Source Intelligence (OSINT) workstation that automates username footprinting across the web. The platform utilises an asynchronous decoupled architecture to execute background investigations, stream network telemetry, and compile raw data into a clean, human-readable visual intelligence dossier.

The project combines Django, FastAPI, SQLite, and the Maigret framework to automate profile discovery, process results asynchronously, and present findings through a structured dashboard experience.

---

## 📑 Table of Contents

- [Why This Project Exists](#-why-this-project-exists)
- [Screenshots](#-screenshots)
- [Key Features](#-key-features)
- [Project Structure](#-project-structure)
- [Installation & Setup](#-installation--setup)
- [How To Run A Search](#-how-to-run-a-search)
- [Testing](#-testing)
- [Tech Stack](#-tech-stack)
- [Roadmap](#-roadmap)

---

## 🎯 Why This Project Exists

Public usernames are often reused across multiple online platforms, creating fragmented digital footprints that can be difficult to analyse manually.

This project was created to explore how modern Python web technologies can automate the collection, processing, and presentation of publicly available profile data in a structured and user-friendly format.

The application demonstrates asynchronous task processing, multi-service communication, data persistence, and dashboard development within a real-world OSINT workflow.

---

## 📸 Screenshots

![main dashboard1](screenshots/dashboard1.png)
![view discovered profiles1](screenshots/dashboard2.png)
![main dashboard2](screenshots/dashboard3.png)
![view discovered profiles2](screenshots/dashboard4.png)

---

## 🚀 Key Features
- **Decoupled Architecture:** Utilises a Django web user interface backed by a high-performance, asynchronous FastAPI scanning engine.
- **Automated Username Discovery:** Leverages `Maigret` via robust CLI execution pipelines to scan across 100+ top platforms simultaneously.
- **Windows-Hardened Pipelines:** Built-in environment encoding overrides to completely prevent terminal-pipe string glitches (`UnicodeDecodeError`).
- **Disk-Reader File Syncing:** Bypasses buggy network webhooks on local machines by dynamically mapping and analysing raw JSON report footprints right off the disk.
- **Profile Reports:** Automatically extracts profile imagery, user bios, tags, location vectors, and platform metrics from raw nested data streams.

---

## 📂 Project Structure
```python
osint_dashboard/
│
├── api/                       # FASTAPI ASYNC SCANNING ENGINE
│   ├── main.py                # Core background worker & Pydantic request models
│   └── requirements.txt       # Engine specific dependencies (fastapi, pydantic, uvicorn)
│
├── core/                      # DJANGO WEB APPLICATION ROOT
│   ├── manage.py              # Django management CLI wrapper
│   ├── core/                  # Main settings and project routing configuration
│   │   ├── settings.py
│   │   └── urls.py
│   │
│   └── scanner/               # WEB DASHBOARD APPLICATION INTERFACE
│       ├── models.py          # Database schema (TargetSearch tracking, DiscoveredProfile)
│       ├── views.py           # Human-readable JSON engine logic & web handlers
│       ├── urls.py            # App routing paths
│       └── templates/
│           └── scanner/
│               ├── dashboard.html # Search entry center & historic hunt listing
│               └── results.html   # Modern cleaned OSINT visual dossier
│
└── reports/                   # Disk storage directory for raw Maigret output
└── screenshots                # Images of the dashboard
└── tests/                     # Pytest/Hypothesis suite
|   ├── test_api_worker.py
│   ├── test_models.py
|   ├── test_views_logic.py
```

---

# 🛠️ Installation & Setup
### Prerequisites
Python 3.11+ installed (Verified stable on Python 3.13)

```bash
git clone https://github.com/reory/osint_dashboard.git
cd osint_dashboard
```

```Bash
# Windows OS (PowerShell / Command Prompt access)
cd api
pip install -r requirements.txt
```
### In the terminal input
```bash
uvicorn api.main:app --host 127.0.0.1 --port 8001 --reload
```
- The background scanner is now operational on port 8001.

### Configure the Django Web UI Front-End
Open a second terminal window, navigate to your core project directory, prepare your database migrations, and activate the server:

```Bash
cd core
python manage.py makemigrations
python manage.py migrate
python manage.py runserver 127.0.0.1:8000
```
- The web front-end interface is now operational on port 8000.

---

## 🎯 How To Run A Search
- Fire up your web browser and open http://127.0.0.1:8000/.

- Input a target username (e.g., reory35) into the dashboard form search bar and click Initiate Scout Search.

- The dashboard UI logs the status as pending and immediately pushes the workload to the FastAPI worker via a background thread.

- Once the scan is marked complete, click View Intelligence Feeds to pull the disk-parsed visual dossier straight into view.

---

## 🧪 Testing

Run all tests:

```bash
pytest
```
The test suite validates:

- API worker logic
- Model behaviour
- Dashboard processing
- Data parsing workflows

---
## 🏭 Tech Stack 

### Django 
- Frontend dashboard and data presentation.

### FastAPI 
- Asynchronous task processing engine. 

### Pydantic 
- Data validation and API schemas. 

### SQLite 
- Persistence layer and result storage.

### Maigret
- Username discovery and profile enumeration. ### Pytest Automated testing framework.

---

## 🛣️ Roadmap Features

- [ ] PDF report exports
- [ ] Interactive network visualisations
- [ ] Email and domain enrichment modules
- [ ] Avatar similarity analysis
- [ ] Search history dashboard
- [ ] Advanced result filtering
- [ ] Username comparison mode
- [ ] Scheduled background scans
- [ ] Change detection and profile monitoring

---

* **Built by Roy Peters** 😁
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Roy%20Peters-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/roy-p-74980b382/)