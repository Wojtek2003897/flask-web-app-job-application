# Flask Form Submission Application

A lightweight web application built with Flask that allows users to submit personal data through a form, stores the data in a database, and sends a confirmation email upon successful submission.

---

## Features

* Persistent data storage using SQLite
* Email confirmation sent to users after submission
* Flash messaging for user feedback

---

## Tech Stack

* **Backend:** Python, Flask
* **Frontend:** HTML, Bootstrap 5
* **Database:** SQLite with Flask-SQLAlchemy
* **Email Service:** Flask-Mail (SMTP via Gmail)

---

## Data Model

The application defines a single database model:

### `Form`

| Field      | Type       | Description          |
| ---------- | ---------- | -------------------- |
| id         | Integer    | Primary key          |
| first_name | String(80) | User's first name    |
| last_name  | String(80) | User's last name     |
| email      | String(80) | User's email address |
| date       | Date       | Submitted date       |
| occupation | String(80) | User's occupation    |

---

## Configuration

The application uses the following configuration:

* **Database URI:** `sqlite:///data.db`
* **Mail Server:** Gmail SMTP
* **Port:** 465 (SSL)
* **Secret Key:** Used for session management and flash messages

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/your-repo.git
cd your-repo
```

### 2. Install dependencies

```bash
pip install flask flask_sqlalchemy flask_mail
```

### 3. Set environment variables (recommended)

```bash
MAIL="your-email@gmail.com"
PASSWORD="your-app-password"
```

### 4. Run the application

```bash
python app.py
```

### 5. Open in browser

```
http://127.0.0.1:5001/
```

---

## Application Workflow

1. The user accesses the homepage and fills out the form.
2. Data is submitted via a POST request.
3. The date string is converted into a Python `datetime` object.
4. The form data is stored in the SQLite database.
5. A confirmation email is sent to the user.
6. A success message is displayed using Flask's flash system.

---

## Email Functionality

After submission, the user receives an email containing:

* A thank-you message
* A summary of the submitted data

SMTP configuration is handled via Flask-Mail.

---

## Database Initialization

The database is automatically created on application startup:

```python
with app.app_context():
    db.create_all()
```

---



