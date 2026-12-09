# Government School Management System (Nepal)

A full-stack Django web application built for public government schools in Nepal, implementing Curriculum Development Centre (CDC) letter grading standards, CEHRD IEMIS data exports, fee management, and printable academic documents.

## Core Features
- **CDC Letter Grading Engine:** Automated calculation of theory and practical marks into official Nepal CDC grades (`A+` to `NG`) and Grade Point Averages (GPA).
- **Role-Based Access Control (RBAC):** Dedicated workflows and permissions for **Admins**, **Teachers**, and **Students**.
- **Printable Academic Documents:** Print-optimized (`@media print`) A4 **Progress Report Cards** and **Character Certificates**.
- **IEMIS Data Export:** One-click CSV and XML student data exports formatted for CEHRD Integrated Educational Management Information System (IEMIS) reporting.
- **Attendance & Fee Management:** Daily classroom attendance tracking alongside fee category, fee structure, and student invoice management.
- **Audit Trail:** Integrated `django-simple-history` tracking for mark modifications.

## Tech Stack
- **Backend:** Python 3.13, Django 6.1
- **Database:** SQLite (Development) / PostgreSQL (Production)
- **Frontend:** Django Templates, Tailwind CSS
- **Apps Architecture:** `core`, `users`, `academics`, `fees`

## Local Setup (Windows PowerShell)
```powershell
git clone [https://github.com/akarshanpoudel/gov-school-management-nepal.git](https://github.com/akarshanpoudel/gov-school-management-nepal.git)
cd gov-school-management-nepal
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver