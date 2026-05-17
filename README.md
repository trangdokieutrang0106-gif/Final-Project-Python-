# Library Catalog and Circulation Management System

> A comprehensive desktop library management system — managing physical books, ebooks, members, borrowing/returning, statistics, and role-based access control.

---

## Project Overview

**Library Catalog and Circulation Management System** is a Python-based desktop application designed to help modern libraries manage all operations — from book inventory and borrow/return tracking to staff permissions and statistical reporting.

### Key Features

| Feature | Description |
|---|---|
| 3-tier Role System | Admin / Staff / User with distinct privileges |
| Physical Book Management | CRUD, search, borrow/return, reservations |
| Ebook Management | Free & paid ebooks, membership subscriptions |
| Email Notifications | Due date reminders, membership renewals, availability alerts |
| Reports & Statistics | Interactive charts by month/quarter/year |
| QR Code Payments | Rental fees, ebook purchases, membership payments |

---

##  Technologies Used

### Backend & Core
| Library | Version | Purpose |
|---|---|---|
| `Python` | 3.10+ | Primary programming language |
| `MySQL` | 8.0+ | Relational database |
| `mysql-connector-python` | 8.x | MySQL connection driver |
| `SQLAlchemy` | 2.x | ORM (optional) |

### GUI Framework
| Library | Version | Purpose |
|---|---|---|
| `PyQt6` or `CustomTkinter` | Latest | Desktop user interface |
| `Pillow` | 10.x | Image processing |

### Utilities
| Library | Version | Purpose |
|---|---|---|
| `qrcode` | 7.x | Generate payment QR Codes |
| `matplotlib` | 3.x | Statistical charts & graphs |
| `smtplib` (built-in) | — | Send notification emails |
| `schedule` | 1.x | Automated reminder scheduling |
| `bcrypt` | 4.x | Password hashing |
| `python-dotenv` | 1.x | Environment variable management |
| `fpdf2` | 2.x | Export reports to PDF |

---

##  Database Schema

### ERD Overview

```
users ──────────< transactions >────────── books
  │                                           │
  └──< reservations >──────────────────────────
  │
  └──< memberships
  │
  └──< ebook_purchases >────────────────── ebooks
```

---

### Table Definitions

#### 1. `users` — System Users
```sql
CREATE TABLE users (
    user_id       INT AUTO_INCREMENT PRIMARY KEY,
    username      VARCHAR(50)  UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    full_name     VARCHAR(100) NOT NULL,
    email         VARCHAR(100) UNIQUE NOT NULL,
    phone         VARCHAR(20),
    address       TEXT,
    role          ENUM('admin', 'staff', 'user') DEFAULT 'user',
    card_number   VARCHAR(20)  UNIQUE,           -- Library card number
    avatar_path   VARCHAR(255),
    is_active     BOOLEAN      DEFAULT TRUE,
    created_at    DATETIME     DEFAULT CURRENT_TIMESTAMP,
    updated_at    DATETIME     ON UPDATE CURRENT_TIMESTAMP
);
```

#### 2. `permissions` — Custom Role Permissions
```sql
CREATE TABLE permissions (
    perm_id     INT AUTO_INCREMENT PRIMARY KEY,
    role        ENUM('staff', 'user') NOT NULL,
    module      VARCHAR(50) NOT NULL,            -- Accessible module name
    can_read    BOOLEAN DEFAULT FALSE,
    can_write   BOOLEAN DEFAULT FALSE,
    can_delete  BOOLEAN DEFAULT FALSE,
    granted_by  INT,                             -- Admin user_id who granted
    FOREIGN KEY (granted_by) REFERENCES users(user_id)
);
```

#### 3. `categories` — Book Categories
```sql
CREATE TABLE categories (
    category_id   INT AUTO_INCREMENT PRIMARY KEY,
    name          VARCHAR(100) NOT NULL,
    description   TEXT,
    parent_id     INT,                           -- Supports hierarchical categories
    FOREIGN KEY (parent_id) REFERENCES categories(category_id)
);
```

#### 4. `books` — Physical Books
```sql
CREATE TABLE books (
    book_id            INT AUTO_INCREMENT PRIMARY KEY,
    isbn               VARCHAR(20)  UNIQUE,
    title              VARCHAR(255) NOT NULL,
    author             VARCHAR(255) NOT NULL,
    publisher          VARCHAR(100),
    publish_year       YEAR,
    category_id        INT,
    description        TEXT,
    cover_image_path   VARCHAR(255),
    total_quantity     INT DEFAULT 1,
    available_quantity INT DEFAULT 1,
    daily_fee          DECIMAL(10,2) DEFAULT 0.00,  -- Rental fee per day
    location           VARCHAR(50),                  -- Shelf location
    created_at         DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at         DATETIME ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);
```

#### 5. `transactions` — Borrow/Return Records
```sql
CREATE TABLE transactions (
    transaction_id  INT AUTO_INCREMENT PRIMARY KEY,
    user_id         INT NOT NULL,
    book_id         INT NOT NULL,
    staff_id        INT,                              -- Staff who processed
    borrow_date     DATE NOT NULL,
    due_date        DATE NOT NULL,
    return_date     DATE,
    status          ENUM('borrowed', 'returned', 'overdue', 'renewed') DEFAULT 'borrowed',
    fine_amount     DECIMAL(10,2) DEFAULT 0.00,
    fine_paid       BOOLEAN DEFAULT FALSE,
    notes           TEXT,
    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id)   REFERENCES users(user_id),
    FOREIGN KEY (book_id)   REFERENCES books(book_id),
    FOREIGN KEY (staff_id)  REFERENCES users(user_id)
);
```

#### 6. `reservations` — Book Reservations
```sql
CREATE TABLE reservations (
    reservation_id  INT AUTO_INCREMENT PRIMARY KEY,
    user_id         INT NOT NULL,
    book_id         INT NOT NULL,
    reserved_at     DATETIME DEFAULT CURRENT_TIMESTAMP,
    expires_at      DATETIME,                         -- Reservation hold expiry
    status          ENUM('pending', 'notified', 'fulfilled', 'cancelled', 'expired')
                    DEFAULT 'pending',
    notified_at     DATETIME,                         -- Email notification timestamp
    FOREIGN KEY (user_id) REFERENCES users(user_id),
    FOREIGN KEY (book_id) REFERENCES books(book_id)
);
```

#### 7. `ebooks` — Digital Books
```sql
CREATE TABLE ebooks (
    ebook_id         INT AUTO_INCREMENT PRIMARY KEY,
    title            VARCHAR(255) NOT NULL,
    author           VARCHAR(255) NOT NULL,
    publisher        VARCHAR(100),
    publish_year     YEAR,
    category_id      INT,
    description      TEXT,
    cover_image_path VARCHAR(255),
    file_path        VARCHAR(255),                   -- Stored file path
    file_size_mb     DECIMAL(8,2),
    format           ENUM('pdf', 'epub', 'mobi'),
    is_free          BOOLEAN DEFAULT FALSE,
    price            DECIMAL(10,2) DEFAULT 0.00,     -- Individual purchase price
    download_count   INT DEFAULT 0,
    view_count       INT DEFAULT 0,
    uploaded_at      DATETIME DEFAULT CURRENT_TIMESTAMP,
    updated_at       DATETIME ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);
```

#### 8. `memberships` — Ebook Subscriptions
```sql
CREATE TABLE memberships (
    membership_id   INT AUTO_INCREMENT PRIMARY KEY,
    user_id         INT NOT NULL UNIQUE,
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    plan            ENUM('monthly', 'quarterly', 'yearly') NOT NULL,
    fee_paid        DECIMAL(10,2),
    payment_qr_ref  VARCHAR(100),                    -- QR payment reference code
    status          ENUM('active', 'expired', 'cancelled') DEFAULT 'active',
    reminder_sent   BOOLEAN DEFAULT FALSE,
    created_at      DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

#### 9. `ebook_purchases` — Individual Ebook Purchases
```sql
CREATE TABLE ebook_purchases (
    purchase_id     INT AUTO_INCREMENT PRIMARY KEY,
    user_id         INT NOT NULL,
    ebook_id        INT NOT NULL,
    purchased_at    DATETIME DEFAULT CURRENT_TIMESTAMP,
    amount_paid     DECIMAL(10,2),
    payment_qr_ref  VARCHAR(100),
    FOREIGN KEY (user_id)  REFERENCES users(user_id),
    FOREIGN KEY (ebook_id) REFERENCES ebooks(ebook_id),
    UNIQUE KEY unique_purchase (user_id, ebook_id)
);
```

#### 10. `fine_payments` — Overdue Fine Payments
```sql
CREATE TABLE fine_payments (
    payment_id      INT AUTO_INCREMENT PRIMARY KEY,
    transaction_id  INT NOT NULL,
    amount          DECIMAL(10,2) NOT NULL,
    paid_at         DATETIME DEFAULT CURRENT_TIMESTAMP,
    payment_qr_ref  VARCHAR(100),
    received_by     INT,                             -- Staff who confirmed payment
    FOREIGN KEY (transaction_id) REFERENCES transactions(transaction_id),
    FOREIGN KEY (received_by)    REFERENCES users(user_id)
);
```

#### 11. `email_logs` — Email Notification Logs
```sql
CREATE TABLE email_logs (
    log_id      INT AUTO_INCREMENT PRIMARY KEY,
    user_id     INT,
    email_type  ENUM('overdue_reminder', 'reservation_available',
                     'membership_reminder', 'renewal_confirm') NOT NULL,
    sent_at     DATETIME DEFAULT CURRENT_TIMESTAMP,
    status      ENUM('sent', 'failed') DEFAULT 'sent',
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

---

## Project Structure

```
library_system/
│
├── main.py                        # Application entry point
├── config.py                      # Global configuration
├── requirements.txt               # Python dependencies
├── .env                           # Environment variables (DB, Email, ...)
├── .env.example                   # Environment variable template
├── README.md
│
├── database/
│   ├── connection.py              # MySQL connection handler
│   ├── schema.sql                 # Database creation script
│   └── seed.sql                   # Sample data
│
├── models/                        # Database models
│   ├── user.py
│   ├── book.py
│   ├── ebook.py
│   ├── transaction.py
│   ├── reservation.py
│   ├── membership.py
│   └── category.py
│
├── services/                      # Business logic layer
│   ├── auth_service.py            # Authentication & authorization
│   ├── book_service.py            # Borrow/return operations
│   ├── ebook_service.py           # Ebook management
│   ├── email_service.py           # Email notifications
│   ├── qr_service.py              # QR Code generation
│   ├── fine_service.py            # Fine calculation
│   └── report_service.py          # Reports & statistics
│
├── ui/                            # User interface
│   ├── login_window.py
│   ├── main_window.py
│   ├── admin/
│   │   ├── dashboard.py
│   │   ├── user_management.py
│   │   ├── permission_management.py
│   │   └── reports.py
│   ├── staff/
│   │   ├── borrow_return.py
│   │   ├── card_management.py
│   │   └── user_history.py
│   └── user/
│       ├── profile.py
│       ├── book_search.py
│       ├── ebook_browser.py
│       ├── my_borrows.py
│       └── reservation.py
│
├── utils/
│   ├── validators.py
│   ├── formatters.py
│   └── scheduler.py               # Automated reminder scheduler
│
└── assets/
    ├── icons/
    ├── images/
    └── fonts/
```

---

## Installation Guide

### System Requirements
- Python **3.10** or higher
- MySQL Server **8.0** or higher
- OS: Windows 10/11, macOS 12+, or Ubuntu 20.04+

---

### Step 1 — Clone the Repository

```bash
git clone https://github.com/your-username/library-management-system.git
cd library-management-system
```

### Step 2 — Create a Virtual Environment

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

`requirements.txt` contents:
```
PyQt6>=6.6.0
mysql-connector-python>=8.3.0
bcrypt>=4.1.0
qrcode[pil]>=7.4.0
Pillow>=10.2.0
matplotlib>=3.8.0
schedule>=1.2.0
python-dotenv>=1.0.0
fpdf2>=2.7.0
```

### Step 4 — Configure MySQL

1. Open MySQL and create the database:

```sql
CREATE DATABASE library_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'library_user'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON library_db.* TO 'library_user'@'localhost';
FLUSH PRIVILEGES;
```

2. Run the schema creation script:

```bash
mysql -u library_user -p library_db < database/schema.sql
```

3. (Optional) Load sample data:

```bash
mysql -u library_user -p library_db < database/seed.sql
```

### Step 5 — Configure Environment Variables

Copy `.env.example` to `.env` and fill in your details:

```bash
cp .env.example .env
```

`.env` contents:
```env
# Database
DB_HOST=localhost
DB_PORT=3306
DB_NAME=library_db
DB_USER=library_user
DB_PASSWORD=your_password

# Email (Gmail SMTP or other provider)
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_app_password
EMAIL_FROM=Library System <your_email@gmail.com>

# Application Settings
APP_NAME=Library Management System
FINE_PER_DAY=5000          # Overdue fine per day (in local currency)
BORROW_DAYS_DEFAULT=14     # Default borrowing period in days
RESERVATION_HOLD_DAYS=3    # Days to hold a book after availability notification

# QR Code Payment (VietQR or equivalent)
BANK_ID=970422
ACCOUNT_NO=1234567890
ACCOUNT_NAME=LIBRARY ABC
```

---

## Running the Application

### Start the Application

```bash
# Ensure you are in the project root and the venv is activated
python main.py
```

### Default Accounts (after seeding)

| Role | Username | Password |
|---|---|---|
| Admin | `admin` | `Admin@123` |
| Staff | `staff01` | `Staff@123` |
| User | `user01` | `User@123` |

> **Important**: Change all default passwords immediately after the first login.

---

### Automated Reminder Scheduler

The background scheduler sends automatic email reminders for overdue books, membership renewals, and reservation availability:

```bash
python utils/scheduler.py &
```

> The scheduler is also launched automatically via threading when `main.py` starts — no separate command is required in normal usage.

---

## Security Notes

- Never commit the `.env` file to version control — it is listed in `.gitignore` by default.
- Use a **Gmail App Password** instead of your regular account password for SMTP configuration.
- All user passwords are hashed with `bcrypt` before being stored in the database.

---

## Application Flow

```
[Login] → Authenticate & resolve role → Navigate to role dashboard
    │
    ├── Admin  → Manage users / Configure permissions / View system-wide reports
    ├── Staff  → Process borrow & return / Issue library cards / View user history
    └── User   → Search books / Place reservations / Renew loans / Purchase ebooks
```

---
