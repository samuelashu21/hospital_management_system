# Hospital Management System

A Django-based hospital management platform for handling patient and doctor workflows, appointments, billing, and notifications.

## Features

- User authentication for doctors and patients
- Doctor and patient dashboards
- Service browsing and appointment booking
- Appointment lifecycle management (scheduled, completed, cancelled)
- Medical records, lab tests, and prescriptions
- Billing and Stripe payment flow
- In-app notifications for appointment events
- Django admin panel (Jazzmin customized)

## Tech Stack

- Python
- Django
- SQLite (default)
- Bootstrap 5 (via crispy-forms)

## Project Structure

The main Django project is inside:

`/home/runner/work/hospital_management_system/hospital_management_system/hms_project`

Key apps:

- `base` – services, appointments, billing, payments
- `doctor` – doctor profile, appointments, medical updates
- `patient` – patient profile, appointments, notifications
- `userauths` – custom user model and auth flows

## Setup

1. Clone the repository and move to the Django project directory:
   ```bash
   cd hms_project
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Create a `.env` file with required variables (examples):
   - `STRIPE_PUBLIC_KEY`
   - `STRIPE_SECRET_KEY`
   - `FROM_EMAIL`
   - `EMAIL_BACKEND`
   - `DEFAULT_FROM_EMAIL`
   - `SERVER_EMAIL`
   - `MAILGUN_API_KEY`
   - `MAILGUN_SENDER_DOMAIN`
5. Apply migrations:
   ```bash
   python manage.py migrate
   ```
6. Run the development server:
   ```bash
   python manage.py runserver
   ```

Open `http://127.0.0.1:8000/` in your browser.

## Admin Access

To access Django admin:

```bash
python manage.py createsuperuser
```

Then visit `http://127.0.0.1:8000/admin/`.

## Notes

- Default database is SQLite (`db.sqlite3`).
- Static and media paths are configured in `hms_project/settings.py`.
# Hospital Management System

A Django-based hospital management platform for handling patient and doctor workflows, appointments, billing, and notifications.

## Features

- User authentication for doctors and patients
- Doctor and patient dashboards
- Service browsing and appointment booking
- Appointment lifecycle management (scheduled, completed, cancelled)
- Medical records, lab tests, and prescriptions
- Billing and Stripe payment flow
- In-app notifications for appointment events
- Django admin panel (Jazzmin customized)

## Tech Stack

- Python
- Django
- SQLite (default)
- Bootstrap 5 (via crispy-forms)

## Project Structure

The main Django project is inside:

`/home/runner/work/hospital_management_system/hospital_management_system/hms_project`

Key apps:

- `base` – services, appointments, billing, payments
- `doctor` – doctor profile, appointments, medical updates
- `patient` – patient profile, appointments, notifications
- `userauths` – custom user model and auth flows

## Setup

1. Clone the repository and move to the Django project directory:
   ```bash
   cd hms_project
   ```
2. Create and activate a virtual environment:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Create a `.env` file with required variables (examples):
   - `STRIPE_PUBLIC_KEY`
   - `STRIPE_SECRET_KEY`
   - `FROM_EMAIL`
   - `EMAIL_BACKEND`
   - `DEFAULT_FROM_EMAIL`
   - `SERVER_EMAIL`
   - `MAILGUN_API_KEY`
   - `MAILGUN_SENDER_DOMAIN`
5. Apply migrations:
   ```bash
   python manage.py migrate
   ```
6. Run the development server:
   ```bash
   python manage.py runserver
   ```

Open `http://127.0.0.1:8000/` in your browser.

## Admin Access

To access Django admin:

```bash
python manage.py createsuperuser
```

Then visit `http://127.0.0.1:8000/admin/`.

## Notes

- Default database is SQLite (`db.sqlite3`).
- Static and media paths are configured in `hms_project/settings.py`.
