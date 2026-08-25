# Library_Management_System📚 College Library Management System

A professional and user-friendly Library Management System designed to help colleges manage books, students, book issues, returns, and library transactions efficiently.

🚀 Features
📊 Dashboard — Centralized dashboard for managing the library.
📚 Manage Books — Add, update, delete, and view library books.
👨‍🎓 Manage Students — Maintain student/library member records.
📖 Issue Books — Issue books to registered students.
🔄 Return Books — Process returned books and update availability.
🧾 Transactions — View book issue and return transaction records.
📱 Responsive Design — Works on desktop, tablet, and mobile devices.
🎨 Modern UI — Clean and professional college-library interface.
🛠️ Technologies Used
HTML5 — Page structure
CSS3 — Styling and responsive layout
PHP — Backend functionality
MySQL — Database management
Font Awesome — Icons
Google Fonts — Typography
📁 Project Structure
library-management-system/
│
├── index.php
├── books.php
├── students.php
├── issue.php
├── return.php
├── transactions.php
│
├── css/
│   └── style.css
│
├── js/
│   └── script.js
│
├── config/
│   └── database.php
│
├── database/
│   └── library.sql
│
└── README.md

💻 Installation
1. Clone the Repository
git clone https://github.com/USERNAME/library-management-system.git


Replace USERNAME with your GitHub username.

2. Move the Project

If you are using XAMPP, place the project inside:

C:\xampp\htdocs\


For example:

C:\xampp\htdocs\library-management-system

3. Start XAMPP

Open XAMPP Control Panel and start:

Apache
MySQL
4. Create the Database

Open:

http://localhost/phpmyadmin


Create a database named:

library_management


Import the SQL file:

database/library.sql

5. Configure the Database

Open:

config/database.php


Configure your database connection:

<?php

$host = "localhost";
$username = "root";
$password = "";
$database = "library_management";

$conn = new mysqli(
    $host,
    $username,
    $password,
    $database
);

if ($conn->connect_error) {
    die("Database connection failed: " . $conn->connect_error);
}
?>

6. Run the Application

Open your browser and visit:

http://localhost/library-management-system/

🖥️ Main Pages
Page	Description
index.php	Main dashboard
books.php	Manage library books
students.php	Manage students
issue.php	Issue books
return.php	Return books
transactions.php	View transactions
📸 Dashboard

The dashboard provides quick access to all major library management functions.

┌────────────────────────────────────────────────────┐
│                 Library Dashboard                  │
├───────────────┬────────────────────────────────────┤
│ Dashboard     │ Welcome to the Library System     │
│               │                                    │
│ Manage Books  │  📚 Manage Books                  │
│               │  👨‍🎓 Manage Students              │
│ Students      │  📖 Issue Book                    │
│               │  🔄 Return Book                   │
│ Issue Book    │  🧾 Transactions                  │
│               │                                    │
│ Return Book   │                                    │
│               │                                    │
│ Transactions  │                                    │
└───────────────┴────────────────────────────────────┘

🔐 Security Recommendations

For production use, consider implementing:

User authentication and authorization
Password hashing using password_hash()
Prepared SQL statements
Input validation and sanitization
CSRF protection
Session security
Environment variables for database credentials
Regular database backups

Never commit real database passwords, API keys, or other secrets to GitHub.

🌐 Deployment
GitHub

GitHub can be used to store and manage the source code.

However, GitHub Pages does not execute PHP or MySQL.

For the complete PHP + MySQL application, use a hosting provider that supports PHP and MySQL and connect it to your GitHub repository.
