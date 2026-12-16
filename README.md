# Email Scheduling System

## 1. Project Overview

The Email Scheduling System is a backend application developed using Django and Django REST Framework.

The main purpose of this project is to allow users to schedule emails for future delivery using SMTP integration.

Users can manage multiple email accounts, configure separate SMTP settings for each account, and schedule emails independently.

For example, a user can connect two different Gmail accounts, configure their SMTP settings separately, and schedule emails using either account.

## 2. Key Features

- User Registration and Authentication.
- User Login and Logout.
- Multiple Email Account Management.
- Separate SMTP Configuration for Each Email Account.
- Add, Update, View and Delete Email Accounts.
- Schedule Emails for Future Delivery.
- View Scheduled Emails.
- Update Scheduled Email Details.
- Cancel Scheduled Emails.
- Track Email Delivery Status.
- Send Emails Using SMTP.
- Automated Email Processing Using Django Management Commands.
- PostgreSQL Database Integration.
- REST API Development Using Django REST Framework.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend Programming |
| Django | Backend Framework |
| Django REST Framework | REST API Development |
| PostgreSQL | Database |
| SMTP | Email Sending |
| Git & GitHub | Version Control |
| Postman | API Testing |

## 4. Installation and Setup

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project

```bash
1- cd Email_sender 
2- cd backend
```

### Step 3: Create a Virtual Environment

```bash
python -m venv venv
```

### Step 4: Activate Virtual Environment

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

### Step 5: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 6: Configure Environment Variables

Create a `.env` file in the root directory and configure the required settings.

```env
SECRET_KEY=your_django_secret_key
DEBUG=True

DB_NAME=your_database_name
DB_USER=your_database_user
DB_PASSWORD=your_database_password
DB_HOST=localhost
DB_PORT=5432
```

Configure additional SMTP-related settings if required by your implementation.

Never upload actual passwords, secret keys, or email credentials to GitHub.

### Step 7: Apply Database Migrations

```bash
python manage.py makemigrations
python manage.py migrate
```

### Step 8: Create Superuser

```bash
python manage.py createsuperuser
```

### Step 9: Run the Development Server

```bash
python manage.py runserver
```

The application will be available at:

```text
http://127.0.0.1:8000/
```

## 5. Email Scheduling Workflow

1. User registers and logs in.
2. User adds an email account.
3. User configures SMTP settings for that account.
4. User creates an email.
5. User selects the sender account.
6. User enters recipient, subject and message.
7. User selects the scheduled date and time.
8. The system saves the scheduled email.
9. The management command checks pending emails.
10. When the scheduled time arrives, the system sends the email using the selected account's SMTP configuration.
11. The system updates the email status.

## 6. Project Architecture

```text
User
  |
  v
Django REST Framework APIs
  |
  v
Authentication
  |
  v
Email Account Management
  |
  v
Email Scheduling
  |
  v
PostgreSQL Database
  |
  v
Django Management Command
  |
  v
SMTP Server
  |
  v
Recipient Email
```

## 7. API Testing

Postman is used to test the REST APIs.




## 8. Future Improvements

- Recurring Email Scheduling.
- Email Attachments.
- Email Templates.
- Email Delivery Reports.
- Retry Mechanism for Failed Emails.
- Email Sending History.
- Dashboard for Email Analytics.

## 9. Developer

**Developed as a Django Backend Development Project.**

Technologies: Python, Django, Django REST Framework, PostgreSQL and SMTP.

---