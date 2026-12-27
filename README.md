# Dayflow: HR management system

**Live demo:** https://odoo-gcet01.vercel.app

Dayflow is a human resource management front end. It has separate views for employees and for admins or HR officers.

> Front-end prototype: data lives in the browser and resets on reload. There is no backend yet.

## Features
- **Login and sign up** (`index.html`)
- **Employee dashboard** (`system_dashboard/`): employee cards, check in and check out with a running timer, profile
- **Attendance** (`attendence/`): employees see days present, leaves and working days by month; admins see everyone's check-in, check-out, work hours and extra hours by date
- **Time off** (`timeoff/`): employees request paid, sick or unpaid leave and see what's left; admins review requests and allocations

## Run locally
No build step:
```bash
git clone https://github.com/Harshil-Maru/odoo-gcet0.1.git
cd odoo-gcet0.1
python -m http.server 8000
# open http://localhost:8000
```

## Built with
HTML · CSS · JavaScript
