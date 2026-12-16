# FindIt – Secure Lost and Found Management System

FindIt is a web-based application designed to simplify the reporting, tracking, and recovery of lost and found belongings. It provides a centralized platform where users can report lost or found items, upload images, browse reports, and contact finders.

## Features
- Secure user registration and login.
- Report lost and found items.
- Upload item photographs.
- Browse reported items.
- Contact finders through their registered details.
- Delete personal item reports.

## Tech Stack
- **Language:** Python
- **Frontend:** Streamlit
- **Backend:** Flask
- **Database:** SQLite / PostgreSQL
- **Communication:** REST APIs, HTTP, JSON
- **Deployment:** Streamlit Community Cloud, Render

## Architecture
FindIt follows a three-tier client-server architecture:
- **Presentation Layer:** Streamlit
- **Application Layer:** Flask REST API
- **Data Layer:** SQLite / PostgreSQL

## Installation

```bash
git clone <repository-url>
cd FindIt
pip install -r requirements.txt
```

Configure the backend and frontend environment variables, then run the respective applications.

## Purpose
Developed as a Computer Networks academic project to demonstrate client-server communication, REST API integration, HTTP protocols, authentication, and database operations.

