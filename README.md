# Radar Pet 🐾

![Project Status](https://img.shields.io/badge/status-active-brightgreen)
![Python Version](https://img.shields.io/badge/python-3.8+-blue.svg)
![Framework](https://img.shields.io/badge/framework-Flask-black.svg)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

**A full-stack web platform to help the community find lost pets and reunite them with their families.**

### ➡️ **[Access the Live Application](https://radarpet.onrender.com)** ⬅️

Radar Pet was developed as a complete solution to the common problem of lost animals. The platform allows users to register, post detailed listings for lost or found pets, and manage their posts — all backed by a moderation system to ensure a safe environment.

![RadarPet Demo Video](https://caminho/para/seu/gif_ou_video.mp4)

---

## 📋 Table of Contents

* [Key Features](#-key-features)
* [Tech Stack](#️-tech-stack)
* [Running the Project Locally](#-running-the-project-locally)
* [System Administration](#-system-administration)
* [Project Structure](#-project-structure)
* [Roadmap (Next Steps)](#-roadmap)

---

## ✨ Key Features

* **Full Authentication:** User registration and login system for content management.
* **Listing Creation:** Detailed forms for lost or found pets, with image upload and essential information.
* **Dynamic Gallery:** A main page displaying all listings, loaded asynchronously via API.
* **Moderation System (Admin):**
    * **Admin Panel:** A protected route where only administrators can view and manage reports.
    * **Reporting System:** Users can report listings for inappropriate content.
    * **Content Management:** Administrators can delete listings that violate the terms of use.
* **Responsive Design:** Adaptive interface for a consistent user experience on desktops and mobile devices.

## 🛠️ Tech Stack

The project was built with a modern and robust stack, with a clear separation of responsibilities.

* **Backend:**
    * **Language:** Python 3
    * **Framework:** Flask
    * **Production Server:** Gunicorn
* **Frontend:**
    * HTML5, CSS3, JavaScript
* **Database:**
    * PostgreSQL
    * **Driver:** `psycopg2`
* **Infrastructure & Deploy:**
    * **Platform:** Render
    * **Environment Management:** `python-dotenv`

---

## 🚀 Running the Project Locally

Follow the steps below to set up and run the project in your environment.

### Prerequisites
* Python 3.8+
* Git
* PostgreSQL

### Installation Guide

1.  **Clone the Repository:**
    ```bash
    git clone [https://github.com/gabriel-wav/RadarPet.git](https://github.com/gabriel-wav/RadarPet.git)
    cd RadarPet
    ```

2.  **Create and Activate a Virtual Environment:**
    ```bash
    python -m venv venv
    # Windows
    .\venv\Scripts\activate
    ```

3.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Configure Environment Variables (`.env`):**
    Create a `.env` file in the project root and set your local PostgreSQL credentials.
    ```ini
    DB_USER=your_postgres_user
    DB_PASSWORD=your_password
    DB_HOST=localhost
    DB_PORT=5432
    DB_DATABASE=radar_pet
    ```

5.  **Initialize the Database:**
    This command will create the `radar_pet` database and all the required tables.
    ```bash
    python database.py
    ```

6.  **Run the Application:**
    ```bash
    flask run
    ```
    Access: [http://127.0.0.1:5000](http://127.0.0.1:5000)

---

## 🔑 System Administration

### Making a User an Administrator

The system does not have an interface for creating administrators for security reasons. The operation is performed directly in the database.

1.  **Register** on the web application as usual.
2.  **Connect** to your PostgreSQL database using a tool such as DBeaver or pgAdmin.
3.  **Run the following SQL command**, replacing the value with the email of the user you want to promote:
    ```sql
    UPDATE usuario
    SET is_admin = TRUE
    WHERE e_mail = 'your-admin-email@email.com';
    ```

### Accessing the Admin Panel

After a user is set as an administrator in the database, they need to refresh their session for the new permissions to be recognized.

1.  If the user is logged in, they must first **log out**.
2.  Then, **log in again**.

After logging back in, an **"Admin"** button will appear in the header, granting access to the moderation panel.

---

## 📂 Project Structure

The folder structure was organized to promote separation of responsibilities and maintainability.

```
radar-pet/
├── static/
│   ├── css/
│   │   ├── anunciar.css
│   │   ├── cadastro.css
│   │   ├── denuncia.css
│   │   ├── index.css
│   │   ├── login.css
│   │   ├── pet-perdido.css
│   │   └── verpet.css
│   ├── imagens/
│   ├── js/
│   │   └── main.js
│   └── uploads/
├── templates/
│   ├── admin.html
│   ├── anunciar.html
│   ├── cadastro.html
│   ├── denuncia.html
│   ├── index.html
│   ├── login.html
│   ├── pet-perdido.html
│   └── verpet.html
├── .env
├── app.py
├── config.py
├── database.py
├── models.py
├── Procfile
└── requirements.txt
```

## 🗺️ Roadmap

This project is under active development. The next planned steps include:

* [ ] Implement search by filters (species, breed, location).
* [ ] Add a comment system on listings.
* [ ] Integrate a geolocation API to display a map.
* [ ] Implement proactive image moderation with an AI API (Google Cloud Vision).
