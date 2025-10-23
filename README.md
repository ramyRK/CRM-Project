# Django CRM Application

A simple CRM app built with Django, Python, and PostgreSQL. Supports user authentication (register, login, logout) and CRUD operations for customer records (name, email, phone, address, etc.). Uses Bootstrap for styling.

## Setup

1. **Clone the Repo**:
   git clone https://github.com/your_username/Django-CRM.git
   cd Django-CRM

2. **Virtual Environment**:
   python3 -m venv virt
   source virt/bin/activate

3. **Install Dependencies**:
   pip install django psycopg2-binary

4. **Install PostgreSQL** (Linux Mint):
   sudo apt update
   sudo apt install postgresql postgresql-contrib
   sudo systemctl start postgresql
   sudo systemctl enable postgresql

5. **Create Database**:
   sudo -u postgres psql
   CREATE DATABASE elderco;
   CREATE USER root WITH PASSWORD 'password123';
   GRANT ALL PRIVILEGES ON DATABASE elderco TO root;
   \q

6. **Configure Django**:
   Edit `dcrm/settings.py`:
   DATABASES = {
       'default': {
           'ENGINE': 'django.db.backends.postgresql',
           'NAME': 'elderco',
           'USER': 'root',
           'PASSWORD': 'password123',
           'HOST': 'localhost',
           'PORT': '5432',
       }
   }

7. **Run Migrations**:
   python manage.py migrate

8. **Create Superuser**:
   python manage.py createsuperuser

9. **Run Server**:
   python manage.py runserver
   Visit `http://localhost:8000/`.

## Usage
- **Admin**: `/admin/` for user and record management.
- **Register/Login**: `/register/` and `/login/`.
- **Records**: View at `/`, add at `/add_record/`, edit/delete at `/record/<id>/`.

## Notes
- **Security**: Use secure credentials in production and keep the repo private.
- **Troubleshooting**: Verify PostgreSQL status (`sudo systemctl status postgresql`) or install `libpq-dev` if `psycopg2-binary` fails:
  sudo apt install libpq-dev python3-dev
