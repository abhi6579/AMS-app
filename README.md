# **Attendance Management System (AMS)**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A **comprehensive attendance management system** that includes both **Web App and Android App**. It allows offline attendance recording, easy tracking, and efficient management for schools, colleges, and organizations.

---

## **Features**

### Web App

* Built with **Laravel PHP** and **MySQL**.
* Add, view, and manage students, classes, and departments.
* Take attendance online and offline.
* Role-based access (Admin, Teacher).

### Android App

* Built with **Java** and **SQLite**.
* Mark attendance on mobile devices.
* Offline support for uninterrupted tracking.

### General Features

* User authentication (login/signup).
* Dashboard with attendance overview.
* Reports and analytics.
* Responsive design for mobile and desktop.

---

## **Screenshots**

### Web App

**Dashboard**
![Dashboard](Minor-Project/Automated%20Attedence%20System/a52ee832-b8b1-4021-87f3-fa19eeab8715.jpg)

**Take Attendance**
![Take Attendance](screenshots/take_attendance.png)

**View Attendance**
![View Attendance](screenshots/view_attendance.png)

### Android App

**Login Screen**
![Login](screenshots/login.png)

**Home Screen**
### Home Screen
![Home Screen](Minor-Project/Automated%20Attedence%20System/5f3d32a6-504d-4bdc-9fc0-8d1e1e37f4d7.jpg)


---

## **Installation**

### Web App

1. Clone the repository:

   ```bash
   git clone https://github.com/abhi6579/AMS-app.git
   cd AttendanceMS-Server
   ```
2. Install dependencies using Composer:

   ```bash
   docker run --rm -v $(pwd):/app composer install
   ```
3. Start Docker containers:

   ```bash
   docker-compose up -d
   ```
4. Run migrations and generate key:

   ```bash
   docker-compose exec web php artisan migrate
   docker-compose exec web php artisan key:generate
   ```
5. Open the app in your browser: `http://localhost:8080/`

### Android App

1. Open the project in **Android Studio**.
2. Use **Gradle 3.3** and Android plugin 2.3.3.
3. Run the app on an emulator or real device.

---

## **Usage**

* Login as **Admin** or **Teacher** (credentials set in DB).
* Add classes, students, and subjects.
* Take attendance daily.
* Check attendance reports and analytics.

---

## **Project Structure**

```
AttendanceMS/
├── AttendanceMS-Server/   # Laravel Web App
├── AttendanceMS-App/      # Android App
├── screenshots/           # App screenshots
└── README.md
```

---

## **Technologies Used**

* PHP (Laravel)
* MySQL
* Docker
* Java (Android)
* SQLite
* HTML, CSS, JavaScript

---

## **Contributing**

Contributions are welcome!

1. Fork the repo.
2. Create a new branch: `git checkout -b feature-name`
3. Make changes and commit: `git commit -m "Feature details"`
4. Push and create a Pull Request

---

## **License**

This project is licensed under **MIT License** – see the [LICENSE](LICENSE) file for details.
