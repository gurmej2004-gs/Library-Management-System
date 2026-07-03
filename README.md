# 📚 Library Management System (LMS)

> A full-stack web-based Library Management System to digitize and automate book records, user management, and issue/return operations — built with PHP, MySQL & Bootstrap.

**GitHub Repository:** [https://github.com/gurmej2004-gs/Library-Management-System](https://github.com/gurmej2004-gs/Library-Management-System.git)



## 📌 Overview

The **Library Management System (GEHU LMS)** is a web-based application designed to streamline the day-to-day operations of a library. It provides a fully functional admin panel and user portal, enabling efficient management of books, members, and book issue/return workflows — eliminating the need for manual record keeping.

---

## 🎯 Objectives

- Digitize and automate library operations end-to-end
- Improve accuracy and accessibility of book and member records
- Reduce administrative workload through a structured database-driven system
- Provide a clean, user-friendly interface for both admins and students

---

## ✨ Key Features

### 👤 User Side
- 🔐 User registration, login & logout
- 📖 View issued books and due dates
- 👤 View and edit profile
- 🔑 Change password functionality

### 🛠️ Admin Side
- 📚 Add, update, and delete book records
- 👥 Manage student/member registrations
- 📋 Issue and return books
- 📊 View all active book issues and history
- 🔍 Search and filter records

### ⚙️ System
- MySQL database backend with structured schema (`lms.sql`)
- Session-based authentication
- Bootstrap-powered responsive UI

---

## 🛠️ Tools & Technologies

| Technology | Role |
|---|---|
| PHP | Backend server-side logic |
| MySQL | Database for books, users & transactions |
| Bootstrap 5 | Responsive UI framework |
| HTML & CSS | Page structure and styling |
| JavaScript | Frontend interactivity |

---

## 📁 Project Structure

```
Library-Management-System/
│
├── index.php                  # Login page
├── register.php               # New user registration
├── signup.php                 # Signup handler
├── logout.php                 # Session logout
│
├── user_dashboard.php         # Student dashboard
├── view_issued_book.php       # View books issued to user
├── view_profile.php           # User profile viewer
├── edit_profile.php           # Edit profile details
├── change_password.php        # Password change form
├── update_password.php        # Password update handler
├── update.php                 # General update handler
│
├── admin/                     # Admin panel (CRUD for books & members)
├── bootstrap/                 # Bootstrap CSS/JS assets
│
├── lms.sql                    # MySQL database schema & seed data
└── README.md                  # Project documentation
```

---

## 🚀 Getting Started

### Prerequisites

- [XAMPP](https://www.apachefriends.org/) or any PHP + MySQL server (Apache, WAMP, LAMP)
- PHP 7.4+
- MySQL 5.7+
- Web browser (Chrome, Firefox, Safari, Edge)

### Installation Steps

#### Option 1: Using XAMPP (Windows)

```bash
# 1. Clone the repository
git clone https://github.com/gurmej2004-gs/Library-Management-System.git

# 2. Move to your server's web root
# For XAMPP: copy the folder to C:/xampp/htdocs/
cp -r Library-Management-System/ /xampp/htdocs/lms/
```

**3. Import the Database**
- Open **phpMyAdmin** → `http://localhost/phpmyadmin`
- Create a new database named `lms`
- Click **Import** → select `lms.sql` → click **Go**

**4. Configure Database Connection**
- Open the database config file (inside `admin/` or root)
- Update with your local credentials:
```php
$host = "localhost";
$user = "root";
$password = "";
$database = "lms";
```

**5. Run the App**
- Start Apache and MySQL in XAMPP
- Open your browser and navigate to:
```
http://localhost/lms/index.php
```

#### Option 2: Using PHP Built-in Server (macOS/Linux)

```bash
# 1. Clone the repository
git clone https://github.com/gurmej2004-gs/Library-Management-System.git
cd Library-Management-System

# 2. Install MySQL (if not already installed)
# On macOS with Homebrew:
brew install mysql
brew services start mysql

# 3. Import the database
mysql -u root -p < lms.sql

# 4. Start PHP built-in server
php -S localhost:8000

# 5. Open your browser and navigate to:
# http://localhost:8000/index.php
```

---

## 🖥️ Usage

| Role | URL | Default Credentials |
|---|---|---|
| Admin | `/admin/` | Set during setup |
| User | `/index.php` | Register a new account |

### Access Points

- **Login Page:** `index.php`
- **User Registration:** `register.php`
- **User Dashboard:** `user_dashboard.php`
- **Admin Panel:** `admin/`

---

## 🔧 Troubleshooting

### Database Connection Issues

If you encounter database connection errors:

1. **Verify MySQL is running:**
   ```bash
   # On macOS/Linux
   brew services list
   # or
   sudo systemctl status mysql
   ```

2. **Check database credentials** in PHP files:
   - Default: `root` user with empty password
   - Update if your MySQL setup uses different credentials

3. **Ensure database exists:**
   ```bash
   mysql -u root -p -e "SHOW DATABASES;"
   ```
   Look for `lms` database

### PHP Errors

- Ensure PHP version is 7.4 or higher
- Check PHP error logs for detailed error messages
- Verify all file permissions are correct

### Bootstrap Not Loading

- Ensure the `bootstrap/` folder is present in the project directory
- Check file paths in HTML `<link>` and `<script>` tags

---

## 🗃️ Database Schema

The `lms.sql` file includes tables for:

- **users** — member/student records and credentials
- **books** — book catalogue with title, author, category
- **issued_books** — active issue records with dates
- **admin** — admin login credentials

---

## 💡 Use Cases

- 🏫 **School / College libraries** — manage student book borrowing
- 🏢 **Office libraries** — track internal resource lending
- 📖 **Small public libraries** — digitize catalogues and member records

---

## 🎓 Skills Demonstrated

- ✅ Full-stack web development (PHP + MySQL)
- ✅ CRUD operations and relational database design
- ✅ Session-based authentication & access control
- ✅ Responsive UI design with Bootstrap
- ✅ Admin & user role separation
- ✅ Real-world system design and implementation

---

## 🤝 Contributing

Contributions are welcome! If you'd like to contribute to this project:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some amazing feature'`)
5. Push to the branch (`git push origin feature/amazing-feature`)
6. Open a Pull Request

---

## 📸 Screenshots

*(Add screenshots of the application here)*

- Login Page
- User Dashboard
- Admin Panel
- Book Management Interface

---

## 📝 Changelog

### Version 1.0.0
- Initial release
- User registration and authentication
- Admin panel for book management
- Book issue/return functionality
- Profile management for users

---

## 🐛 Known Issues

- Bootstrap version mismatch in some files (uses Bootstrap 4.4.1)
- Session timeout not configured
- No password reset functionality
- Limited input validation

---

## 📄 License

This project is open source and available for educational and personal use.

---

## 👤 Author

**Gurmej Singh**

- GitHub: [@gurmej2004-gs](https://github.com/gurmej2004-gs)

---

## 🙏 Acknowledgments

- Graphic Era Hill University Dehradun
- Bootstrap team for the UI framework
- PHP and MySQL communities

---
