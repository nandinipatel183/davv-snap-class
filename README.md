# IIPS-SNAP Attendance System

An AI-powered smart attendance management system developed using Face Recognition and Voice Recognition technologies. The application enables automated student attendance tracking through facial and voice authentication, integrated with a modern web interface and cloud database services.

## Live Application

https://davvsnapclass-main.streamlit.app/

---

# Overview

The IIPS-SNAP Attendance System is designed to simplify and automate classroom attendance management. The system provides separate interfaces for teachers and students while leveraging machine learning models for biometric verification.

The platform supports:

* Face-based attendance
* Voice-based attendance
* Student enrollment
* Subject management
* Attendance analytics
* Secure authentication

---

# Features

## Teacher Module

* Teacher registration and authentication
* Subject creation and management
* Student enrollment into subjects
* Face-based classroom attendance
* Voice-based attendance processing
* Attendance log generation
* Attendance monitoring dashboard

## Student Module

* FaceID-based login
* Student profile registration
* Voice enrollment for recognition
* Subject enrollment
* Attendance history tracking
* Personalized student dashboard

---

# Artificial Intelligence Components

## Face Recognition Pipeline

The face recognition module:

* Detects faces using dlib
* Generates 128-dimensional facial embeddings
* Uses Support Vector Machine (SVM) classification
* Performs identity prediction and verification

## Voice Recognition Pipeline

The voice recognition module:

* Generates speaker embeddings using Resemblyzer
* Identifies students from classroom audio
* Supports bulk audio attendance processing
* Performs similarity-based speaker matching

---

# Technology Stack

## Frontend

* Streamlit

## Backend

* Python

## Database

* Supabase (PostgreSQL)

## Machine Learning and AI Libraries

* dlib
* scikit-learn
* face_recognition_models
* resemblyzer
* librosa
* numpy
* pandas

## Additional Libraries

* bcrypt
* pillow
* segno

---

# Project Structure

```bash
AI_CLASS/
│
├── .streamlit/
│   └── secrets.toml
│
├── src/
│   ├── components/
│   ├── database/
│   ├── pipelines/
│   ├── screens/
│   └── ui/
│
├── app.py
├── requirements.txt
├── runtime.txt
└── README.md
```

---

# Installation Guide

## Clone the Repository

```bash
git clone https://github.com/nandinipatel183/davv-snap-class.git
```

---

## Create a Virtual Environment

```bash
python -m venv venv
```

---

## Activate the Virtual Environment

### PowerShell

```bash
.\venv\Scripts\Activate.ps1
```

---

## Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Configure Streamlit Secrets

Create the following file:

```bash
.streamlit/secrets.toml
```

Add your Supabase credentials:

```toml
SUPABASE_URL = "your-url"

SUPABASE_KEY = "your-key"
```

---

## Run the Application

```bash
streamlit run app.py
```

---

# Database Design

The system uses the following database tables:

* teachers
* students
* subjects
* subject_students
* attendance_logs

---

# Deployment

The application is deployed using Streamlit Community Cloud.

Deployment URL:

https://davvsnapclass-main.streamlit.app/

---

# Security Features

* Password hashing using bcrypt
* Secure cloud database integration
* Session-based authentication
* Protected environment secrets

---

# Future Enhancements

* Real-time webcam attendance monitoring
* Mobile application integration
* QR code-based attendance system
* Attendance report export in PDF and Excel formats
* Administrative dashboard
* Email and notification support
* Advanced attendance analytics

---

# Developer

Nandini Patel
M.Tech (Information Technology)
International Institute of Professional Studies (IIPS), DAVV

GitHub: https://github.com/nandinipatel183

---

# License

This project has been developed for educational and academic purposes.
