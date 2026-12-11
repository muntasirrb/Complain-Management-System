# Complain Management System

A web-based complaint management system built with **PHP** and **MySQL**. Users register and track complaints; administrators review them, change their status and add comments.

> Built in 2020 as a group project for **CSE370: Database Systems** at BRAC University. The project was mainly about designing a relational database from an ER model and connecting it to a working web interface.

---

## Features

### User
- Register with a user ID, name, email, password and phone number
- Log in to a personal dashboard
- View account details
- Update name, email, password or phone number

### Admin
- Separate admin login and dashboard
- View all complaints, joined with the details of the user who filed each one
- Update a complaint's status: **Pending → Processed → Resolved**
- Add an admin comment to any complaint
- Search complaints by **Complain ID, User ID, Status, Subject or Year**
- View admin account details

---

## Tech Stack

| Layer     | Technology                                  |
|-----------|---------------------------------------------|
| Backend   | PHP (procedural, `mysqli`), PHP sessions    |
| Database  | MySQL / MariaDB (InnoDB)                    |
| Frontend  | HTML, CSS, Bootstrap 4                      |
| Local env | XAMPP / WAMP / LAMP + phpMyAdmin            |

---

## Database Design

### ER Diagram

![ER Diagram](image/ER_Diagram_Group2_Sec5_Final.png)

**Entities**
- **User**: `User_ID` (PK), Name, Email, Password, Phone No. (multivalued)
- **Complain**: `Complain_ID` (PK), Subject, Date, Complain_Text, Status, Admin_Comment
- **Admin**: `ID` (PK), Name, Email, Password, Phone No.

**Relationships**
- **Submits** (User 1 : N Complain), with the attribute *Feedback*
- **Managed by** (Complain N : M Admin)

### Relational Schema

The ER model maps to five tables:

| Table        | Columns                                                                   | Keys |
|--------------|---------------------------------------------------------------------------|------|
| `user`       | `id`, `email`, `name`, `password`                                         | PK `id` |
| `phone`      | `id`, `Phone`                                                             | PK `id`, FK `id` → `user.id` |
| `admin`      | `id`, `email`, `name`, `password`, `phone no.`                            | PK `id` |
| `complain`   | `Complain_ID`, `Subject`, `Date`, `Text`, `Comment`, `Status`, `User_ID`, `Feedback` | PK `Complain_ID`, FK `User_ID` → `user.id` |
| `managed by` | `Admin_ID`, `Complain_ID`                                                 | PK (`Admin_ID`, `Complain_ID`), FKs → `admin.id`, `complain.Complain_ID` |

Mapping notes:
- The multivalued **Phone No.** of `User` is stored in a separate `phone` table.
- The 1:N **Submits** relationship becomes the foreign key `User_ID` in `complain`, and its attribute **Feedback** is stored there as well.
- The M:N **Managed by** relationship becomes its own table with a composite primary key.
- All foreign keys use `ON DELETE CASCADE ON UPDATE CASCADE`.

---

## Project Structure

```
Complain-Management-System/
├── index.php              # Landing page (links to user and admin login)
├── register.php           # User registration
├── userlogin.php          # User login
├── userdash.php           # User dashboard
├── userprofile.php        # User account details
├── updateprofile.php      # Profile update form
├── update.php             # Profile update handler
├── adminlogin.php         # Admin login
├── admindash.php          # Admin dashboard
├── adminprofile.php       # Admin account details
├── complain_manage.php    # View complaints, update status, add comments
├── search3.php            # Complaint search
├── logout.php             # Ends the session
├── dbconfig/
│   └── config.php         # Database connection settings
├── SQL/
│   └── complain_management.sql   # Schema and sample data
├── css/, css2/            # Stylesheets (Bootstrap and custom)
└── image/                 # Logos and background images
```

---

## Getting Started

### Prerequisites
- [XAMPP](https://www.apachefriends.org/) (or any Apache + PHP + MySQL setup)
- PHP 7+ with the `mysqli` extension

### Installation

1. **Clone the repository** into your web server's root, such as `C:\xampp\htdocs\`:
   ```bash
   git clone https://github.com/muntasirrb/Complain-Management-System.git
   ```

2. **Start Apache and MySQL** from the XAMPP control panel.

3. **Create the database**
   - Open `http://localhost/phpmyadmin`
   - Create a database named `complain_management`
   - Import `SQL/complain_management.sql`

4. **Check the connection settings** in `dbconfig/config.php` (the defaults suit XAMPP):
   ```php
   $con = mysqli_connect("localhost", "root", "");
   mysqli_select_db($con, "complain_management");
   ```

5. **Open the app** at `http://localhost/Complain-Management-System/`

### Sample Login

| Role  | ID      | Password |
|-------|---------|----------|
| Admin | `admin` | `admin`  |
| User  | `amr`   | `1212`   |

More sample users are in the SQL dump.

---

## Known Limitations

This was a course project focused on database design, and the code has not been hardened for production use:

- **Passwords are stored in plain text.** They should be hashed with `password_hash()`.
- **Queries are built by string concatenation** and are open to SQL injection. They should use prepared statements.
- Pages don't check for an active session, so dashboard URLs can be opened without logging in.
- The user dashboard has no form for submitting a new complaint. Complaints are currently added directly in the database, and the user-side *Feedback* field is not yet editable from the interface.
- The `managed by` table is defined in the schema but not yet filled in by the application.

### Possible Improvements
- Complaint submission and tracking page for users
- Users can give feedback on resolved complaints
- Assign complaints to specific admins through `managed by`
- Password hashing, prepared statements and session guards
- Email notifications when a complaint's status changes

---

## Course Information

- **Course:** CSE370 – Database Systems
- **Institution:** BRAC University
- **Year:** 2020
- **Team:** Group 2, Section 5

---

## License

This project was made for educational purposes. Feel free to use it as a reference for learning.
