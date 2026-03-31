# E-Record Management System

E-Record is a desktop hospital record management application built with Python Tkinter and MySQL. It provides a modern UI for managing users, doctors, patients, appointments, and payments.


## Features

- Secure login screen for system users.
- Dashboard-oriented hospital management UI.
- MySQL-backed data for:
   - Users (Admin, Doctor, Patient)
   - Doctors
   - Patients
   - Appointments
   - Payments
- Preloaded sample records for quick testing.

## Requirements

- Windows 10/11
- Python 3.10+
- MySQL Server 8+
- Python package:
   - `mysql-connector-python`

Install dependency:

```bash
pip install mysql-connector-python
```

## Database Setup

1. Open MySQL Workbench (or MySQL CLI).
2. Run `query.sql` to create the database and tables.
3. Ensure the database name is available as `e_health_record`.

## Configuration

In `python.py`, update database connection details in `get_connection()` if needed:

- `host="localhost"`
- `user="root"`
- `password="system"`
- `database="hospital_management"`

Note: `query.sql` creates `e_health_record`. For consistency, either:

- Update `python.py` database to `e_health_record`, or
- Change SQL script to create/use `hospital_management`.

## Run the Project

From the project folder:

```bash
python python.py
```

## Sample Login

Use any user seeded in `query.sql`, for example:

- Email: `admin@gmail.com`
- Password: `admin123`

## Future Improvements

- Password hashing and stronger authentication.
- Role-based access controls per module.
- Export reports (CSV/PDF).
- Input validation and audit logs.

