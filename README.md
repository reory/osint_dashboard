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

A full-stack Open Source Intelligence (OSINT) The application uses Maigret to search for publicly available username profiles and presents the results in a Django dashboard. Searches are processed asynchronously through a FastAPI service and stored for later review.

---

## 📑 Table of Contents

- [Why This Project Exists](#-why-this-project-exists)
- [Screenshots](#-screenshots)
- [Key Features](#-key-features)
- [Project Structure](#-project-structure)
- [Installation & Setup](#️-installation--setup)
- [How To Run A Search](#-how-to-run-a-search)
- [Testing](#-testing)
- [Tech Stack](#-tech-stack)
- [Roadmap Features](#️-roadmap-features)

---

## 🎯 Why This Project Exists

Public usernames are often reused across multiple online platforms, creating fragmented digital footprints that can be difficult to analyse manually.

This project was created to explore how modern Python web technologies can automate the collection, processing, and presentation of publicly available profile data in a structured and user-friendly format.

The application demonstrates asynchronous task processing, multi-service communication, data persistence, and dashboard development within a real-world OSINT workflow.

---

## 📸 Screenshots

### Search Dashboard

- Launch new username investigations, review search history, and access completed profile reports from a single interface.
![main dashboard1](screenshots/dashboard1.png)

### Profile Discovery Results

View discovered profiles, account metadata, profile summaries, and direct links to matching platforms.
![view discovered profiles1](screenshots/dashboard2.png)

---

## 🚀 Key Features

- **Decoupled Architecture:** Uses a Django frontend with a separate FastAPI scanning service.
- **Automated Username Discovery:** Leverages Maigret to automate username discovery across hundreds of supported platforms.
- **Windows-Hardened Pipelines:** Handles common Windows encoding issues when processing Maigret output.
- **Local File Processing:**
Reads generated Maigret reports directly from disk and imports the results into the dashboard.
- **Profile Reports:** Extracts profile information such as images, biographies, locations, and platform metadata from Maigret reports.

---

## 📂 Project Structure

```plaintext
osint_dashboard/
│
├── api/                       # FastAPI scanning service
│   ├── main.py                # Core background worker & Pydantic request models
│   └── requirements.txt       # Engine specific dependencies (fastapi, pydantic, uvicorn)
│
├── core/                      # DJANGO WEB APPLICATION ROOT
│   ├── manage.py              # Django management CLI wrapper
│   ├── core/                  # Main settings and project routing configuration
│   │   ├── settings.py
│   │   └── urls.py
│   │
│   └── scanner/               # Dashboard application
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

## 🛠️ Installation & Setup

### Prerequisites

- Python 3.12+
- uv package manager

```bash
git clone https://github.com/reory/osint_dashboard.git
cd osint_dashboard
```

### Create a Virtual Environment

```Bash
uv venv.venv
```

### Activate the Virtual Environment

```bash
# Windows (PowerShell / Command Prompt access)
.venv\Scripts\activate
```

```bash
# Linux / macOS
source .venv/bin/activate
```
### Install Dependencies

```bash
uv sync
```

### In the terminal input

- Running the service in terminal 1

```bash
uv run uvicorn api.main:app --host 127.0.0.1 --port 8000 --reload
```

### Configure the Django Web UI Front-End

Open a second terminal window, navigate to your core project directory, prepare your database migrations, and activate the Django server:

```Bash
uv python manage.py makemigrations
uv python manage.py migrate
uv python manage.py runserver 127.0.0.1:8000
```

- The web front-end interface is now operational on port 8000.

---

## 🎯 How To Run A Search

- Fire up your web browser and open http://127.0.0.1:8000/.

- Enter a username (for example, reory35) and click Start Search.

- The dashboard UI logs the status as pending and immediately pushes the workload to the FastAPI worker via a background thread.

- Once the scan is marked complete, click `View Discovered Profiles` to pull the disk-parsed visual information straight into view.

---

## 🧪 Testing

Run all tests:

```bash
uv run pytest
```
The test suite validates:

- API worker logic
- Model behaviour
- Dashboard processing
- Data parsing workflows

---

## 🏭 Tech Stack 

### UV
- Modern Python package and environment management.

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

- [ ] Advanced result filtering
- [ ] Search history dashboard
- [ ] PDF report exports
- [ ] Username comparison mode
- [ ] Email and domain enrichment modules
- [ ] Avatar similarity analysis
- [ ] Interactive network visualisations
- [ ] Scheduled background scans
- [ ] Change detection and profile monitoring

---

* **Built by Roy Peters** 😁
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Roy%20Peters-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/roy-p-74980b382/)