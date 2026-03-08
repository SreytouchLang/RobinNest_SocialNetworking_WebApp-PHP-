# Robin's Nest 🐦
### A PHP & MySQL Social Networking Web App

---

## 📖 Overview

Robin's Nest is a lightweight social networking web application built with **PHP**, **MySQL**, **JavaScript**, **jQuery**, and **jQuery Mobile**. It allows users to sign up, create profiles, connect with other members, and send public or private messages — all within a mobile-friendly interface.

This project was developed as part of **DEV640 | Spring 2026** following the *Learning PHP MySQL & JavaScript* project sample.

---

## 👥 Team Members

- Your Name *(replace with your full name)*
- Shehroz Mirza
- M. Panchal

---

## 🚀 Features

- ✅ User Registration with real-time username availability check
- ✅ Secure session-based Login & Logout
- ✅ User Profiles with photo upload and "About Me" bio
- ✅ Member Directory with follow/unfollow functionality
- ✅ Friends & Followers with mutual friend detection
- ✅ Public & Private Messaging between members
- ✅ Mobile-friendly UI using jQuery Mobile
- ✅ MySQL database with PDO for secure data access

---

## 📁 Project File Structure

```
robinsnest/
│
├── functions.php       # DB connection (PDO) & core helper functions
├── header.php          # Shared page header, session check & navigation menu
├── setup.php           # Creates all required MySQL database tables
│
├── index.php           # Home / landing page
├── signup.php          # User registration form
├── checkuser.php       # Async username availability checker (used by signup)
├── login.php           # User login form
├── logout.php          # Destroys session and logs user out
│
├── profile.php         # View & edit user profile, upload profile image
├── members.php         # Browse all members, follow/unfollow
├── friends.php         # View mutual friends, followers & following
├── messages.php        # Send & view public or private messages
│
├── styles.css          # Project stylesheet
└── javascript.js       # Utility JS functions (O, S, C helpers)
```

---

## 🗄️ Database Tables

| Table      | Columns                                              |
|------------|------------------------------------------------------|
| `members`  | `user` VARCHAR(16), `pass` VARCHAR(16)               |
| `messages` | `id`, `auth`, `recip`, `pm`, `time`, `message`       |
| `friends`  | `user` VARCHAR(16), `friend` VARCHAR(16)             |
| `profiles` | `user` VARCHAR(16), `text` VARCHAR(4096)             |

---

## ⚙️ Requirements

- PHP 7.4 or higher
- MySQL 5.7 or higher
- A web server (Apache or Nginx)
- jQuery 2.2.4
- jQuery Mobile 1.4.5

---

## 🛠️ Installation & Setup

### Step 1 — Clone or Download the Project

```bash
git clone https://github.com/your-username/robinsnest.git
```
Or download and extract the ZIP file into your web server's root directory (e.g., `htdocs` or `www`).

---

### Step 2 — Create the MySQL Database

Log into MySQL and run:

```sql
CREATE DATABASE robinsnest;

CREATE USER 'robinsnest'@'localhost' IDENTIFIED BY 'your_secure_password';

GRANT ALL PRIVILEGES ON robinsnest.* TO 'robinsnest'@'localhost';

FLUSH PRIVILEGES;
```

---

### Step 3 — Configure Database Credentials

Open `functions.php` and update the following lines:

```php
$host = 'localhost';    // Your DB host
$data = 'robinsnest';  // Your DB name
$user = 'robinsnest';  // Your DB username
$pass = 'your_secure_password'; // Your DB password
```

---

### Step 4 — Download jQuery Libraries

Download and place the following files in the project root:

- [`jquery-2.2.4.min.js`](https://code.jquery.com/jquery-2.2.4.min.js)
- [`jquery.mobile-1.4.5.min.js`](https://jquerymobile.com/download/)
- [`jquery.mobile-1.4.5.min.css`](https://jquerymobile.com/download/)

---

### Step 5 — Initialize the Database Tables

Open your browser and navigate to:

```
http://localhost/robinsnest/setup.php
```

You should see confirmation that all tables were created successfully.

> ⚠️ **Important:** You must run `setup.php` before accessing any other page.

---

### Step 6 — Launch the App

Navigate to:

```
http://localhost/robinsnest/index.php
```

You're ready to go! Sign up for an account and start using the app.

---

## 🔐 Security Notes

> ⚠️ This project stores passwords in plain text for simplicity and educational purposes.
> **Do NOT use this in a production environment** without the following improvements:

- Hash passwords using `password_hash()` and verify with `password_verify()`
- Use prepared statements with bound parameters instead of string interpolation
- Add CSRF token protection on all forms
- Implement HTTPS

---

## 📱 Mobile Support

The app uses **jQuery Mobile** for responsive design and works on:
- 📱 Smartphones
- 📲 Tablets
- 🖥️ Desktop browsers

---

## 📚 References

- [Learning PHP MySQL & JavaScript — Robin Nixon](https://github.com/RobinNixon/lpmj6)
- [jQuery Mobile Documentation](https://jquerymobile.com/)
- [PHP PDO Documentation](https://www.php.net/manual/en/book.pdo.php)

---

## 📄 License

This project is for **educational purposes only** as part of DEV640 coursework.

---

*DEV640 | Spring 2026 | Professor Jamsa*