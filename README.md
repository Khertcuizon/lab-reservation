# 🏫 LabRes — Laboratory Reservation System

A full-stack **CRUD web application** for managing laboratory reservations, built with **PHP + MySQL (XAMPP)** and a modern HTML/CSS/JS frontend.

---

## 📁 Project Structure

```
lab-reservation/
├── api/
│   ├── config.php          # Database connection
│   ├── helpers.php         # CORS headers, response helpers
│   ├── laboratories.php    # CRUD — Laboratories
│   ├── reservations.php    # CRUD — Reservations
│   ├── users.php           # CRUD — Users
│   └── dashboard.php       # Dashboard statistics
├── database/
│   └── lab_reservation.sql # Full schema + seed data
├── frontend/
│   └── index.html          # Complete SPA frontend
└── README.md
```

---

## ⚙️ Setup Instructions (XAMPP)

### 1. Install & Start XAMPP
- Download from [https://www.apachefriends.org](https://www.apachefriends.org)
- Start **Apache** and **MySQL** from the XAMPP Control Panel

### 2. Clone / Copy the Project
Place the entire `lab-reservation/` folder inside your XAMPP web root:

```
C:\xampp\htdocs\lab-reservation\       ← Windows
/Applications/XAMPP/htdocs/lab-reservation/  ← macOS
/opt/lampp/htdocs/lab-reservation/     ← Linux
```

### 3. Import the Database
1. Open your browser and go to: `http://localhost/phpmyadmin`
2. Click **"New"** → create database named `lab_reservation` (or let the SQL do it)
3. Click the database → **"Import"** tab
4. Choose `database/lab_reservation.sql` → click **"Go"**

Or via MySQL CLI:
```bash
mysql -u root -p < database/lab_reservation.sql
```

### 4. Configure Database (if needed)
Edit `api/config.php` if your XAMPP uses a different password:

```php
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', '');      // Default XAMPP: empty
define('DB_NAME', 'lab_reservation');
```

### 5. Open the App
```
http://localhost/lab-reservation/frontend/index.html
```

---

## 🔌 API Endpoints

Base URL: `http://localhost/lab-reservation/api/`

### 🏫 Laboratories — `/api/laboratories.php`

| Method | URL                          | Description         |
|--------|------------------------------|---------------------|
| GET    | `/laboratories.php`          | List all labs       |
| GET    | `/laboratories.php?id=1`     | Get one lab         |
| GET    | `/laboratories.php?status=available` | Filter by status |
| POST   | `/laboratories.php`          | Create a lab        |
| PUT    | `/laboratories.php?id=1`     | Update a lab        |
| DELETE | `/laboratories.php?id=1`     | Delete a lab        |

**POST/PUT Body:**
```json
{
  "name": "Computer Lab A",
  "building": "Science Building",
  "room_number": "SB-101",
  "capacity": 40,
  "equipment": "Desktop PCs, Projector",
  "status": "available"
}
```

---

### 👥 Users — `/api/users.php`

| Method | URL                     | Description      |
|--------|-------------------------|------------------|
| GET    | `/users.php`            | List all users   |
| GET    | `/users.php?id=1`       | Get one user     |
| GET    | `/users.php?role=student` | Filter by role |
| POST   | `/users.php`            | Create a user    |
| PUT    | `/users.php?id=1`       | Update a user    |
| DELETE | `/users.php?id=1`       | Delete a user    |

**POST/PUT Body:**
```json
{
  "name": "Juan dela Cruz",
  "email": "juan@school.edu",
  "role": "student",
  "department": "BSIT"
}
```

---

### 📅 Reservations — `/api/reservations.php`

| Method | URL                              | Description              |
|--------|----------------------------------|--------------------------|
| GET    | `/reservations.php`              | List all reservations    |
| GET    | `/reservations.php?id=1`         | Get one (with details)   |
| GET    | `/reservations.php?status=pending` | Filter by status       |
| GET    | `/reservations.php?lab_id=1`     | Filter by lab            |
| GET    | `/reservations.php?upcoming=1`   | Upcoming only            |
| POST   | `/reservations.php`              | Create a reservation     |
| PUT    | `/reservations.php?id=1`         | Update a reservation     |
| DELETE | `/reservations.php?id=1`         | Delete a reservation     |

**POST Body:**
```json
{
  "user_id": 3,
  "lab_id": 1,
  "purpose": "Database Systems Practical Exam",
  "date": "2026-06-10",
  "time_start": "08:00",
  "time_end": "10:00",
  "group_size": 35,
  "notes": "Midterm exam, projector needed"
}
```

**PUT — Status update only:**
```json
{ "status": "approved" }
```

---

### 📊 Dashboard — `/api/dashboard.php`

| Method | URL               | Description                            |
|--------|-------------------|----------------------------------------|
| GET    | `/dashboard.php`  | Stats, upcoming, top labs, recent activity |

---

## 🧪 Sample API Tests (using curl)

```bash
# List all labs
curl http://localhost/lab-reservation/api/laboratories.php

# Create a reservation
curl -X POST http://localhost/lab-reservation/api/reservations.php \
  -H "Content-Type: application/json" \
  -d '{"user_id":3,"lab_id":1,"purpose":"Thesis Defense","date":"2026-06-15","time_start":"09:00","time_end":"11:00","group_size":5}'

# Approve a reservation
curl -X PUT http://localhost/lab-reservation/api/reservations.php?id=1 \
  -H "Content-Type: application/json" \
  -d '{"status":"approved"}'

# Delete a lab
curl -X DELETE http://localhost/lab-reservation/api/laboratories.php?id=6
```

---

## ✅ Features

- **Full CRUD** for Reservations, Laboratories, and Users
- **Conflict detection** — prevents double-booking of a lab at the same time
- **Status workflow** — Pending → Approved / Rejected / Cancelled
- **Dashboard** with live statistics and upcoming reservations
- **Search & filter** across all modules
- **Responsive SPA frontend** — no page reloads
- **Toast notifications** and confirm dialogs
- **Seed data** included for immediate testing

---

## 🛠️ Tech Stack

| Layer     | Technology            |
|-----------|-----------------------|
| Backend   | PHP 8.x (procedural + OOP-style MySQLi) |
| Database  | MySQL 5.7+ via XAMPP  |
| Frontend  | HTML5, CSS3, Vanilla JS (ES6+) |
| Fonts     | Google Fonts (Syne + DM Sans) |
| Server    | Apache (XAMPP)        |

---

## 👨‍💻 Author

Built as a Final Exam project demonstrating:
- RESTful PHP CRUD API design
- MySQL relational database schema
- Connected full-stack frontend application
