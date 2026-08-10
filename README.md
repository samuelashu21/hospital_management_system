# Hospital Management System

A Django-based hospital management system for handling services, appointments, patient and doctor workflows, notifications, billing, and payments.

## Features

- User authentication (doctor and patient roles)
- Service listing and appointment booking
- Doctor dashboard for appointment management
- Patient dashboard for appointments and payments
- Medical records, lab tests, and prescriptions
- Billing with Stripe payment integration
- Notification support for doctor and patient activities
- Django admin interface with Jazzmin styling

## Tech Stack

- Python
- Django
- SQLite (default)
- Stripe
- Mailgun (via Anymail)

## Project Structure

```text
hospital_management_system/
└── hms_project/
    ├── base/
    ├── doctor/
    ├── patient/
    ├── userauths/
    ├── templates/
    ├── static/
    ├── media/
    ├── hms_project/
    ├── manage.py
    └── requirements.txt
```

## Setup Instructions

1. Clone the repository and move into the Django project directory:

   ```bash
   git clone <repository-url>
   cd hospital_management_system/hms_project
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   # Linux/macOS
   source venv/bin/activate
   # Windows
   venv\Scripts\activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Create a `.env` file in `hms_project/` and set:

   - `STRIPE_PUBLIC_KEY`
   - `STRIPE_SECRET_KEY`
   - `MAILGUN_API_KEY`
   - `MAILGUN_SENDER_DOMAIN`
   - `FROM_EMAIL`
   - `EMAIL_BACKEND`
   - `DEFAULT_FROM_EMAIL`
   - `SERVER_EMAIL`

5. Apply database migrations:

   ```bash
   python manage.py migrate
   ```

6. Create an admin user:

   ```bash
   python manage.py createsuperuser
   ```

7. Run the development server:

   ```bash
   python manage.py runserver
   ```

8. Open in browser:

   - Application: `http://127.0.0.1:8000/`
   - Admin panel: `http://127.0.0.1:8000/admin/`

## Notes

- Default database is SQLite (`db.sqlite3`).
- Static files are served from `static/`; uploads are stored in `media/`.
- Ensure debug and secret settings are configured properly for production.
