# WorkTrack: Employee Attendance and Work Tracking

Node.js (Express) + SQLite + plain HTML/CSS/JS. No build step, no separate database server.

## Run it
1. Install **Node.js 22.13 or newer** (https://nodejs.org).
2. In this folder:
   ```
   npm install
   cp .env.example .env        (Windows: copy .env.example .env)
   npm start
   ```
3. Open http://localhost:3000
4. Log in as `ADMIN001`. The password is printed in the terminal on first run
   (or set `ADMIN_PASSWORD` in `.env` before the first run).
5. Change the password, then **Employees > Register employee**.

Other computers/phones on the same office Wi-Fi: `http://<server-pc-ip>:3000` (allow port 3000 in the firewall).

## Email notifications
Fill these in `.env` and restart. Gmail needs 2-Step Verification and an **App Password**.
```
ADMIN_EMAIL=boss@company.com
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=yourmail@gmail.com
SMTP_PASS=your16charapppassword
MAIL_FROM=yourmail@gmail.com
```
Sent when an employee starts work, adds/updates/deletes a task, submits the daily report, and ends work.
New employees (and password resets) get their ID and temporary password by email; set `APP_URL` to include the login link.
Failed admin mails are retried (5 attempts). Check **Email Log** in the admin panel.

## Rules built in
- Timestamps come from the server. Set the server PC clock correctly.
- One open session per employee, and one session per day (`ALLOW_MULTIPLE_SESSIONS=true` to change).
- Attendance rows cannot be deleted, and closed sessions cannot be edited (enforced by database triggers).
- Tasks can be changed only while the session is open.
- A night shift counts on the date it started.

## Folder layout
```
src/server.js            app, login, profile, private files
src/db.js                database tables
src/auth.js  mail.js  upload.js  reports.js  util.js
src/routes/employee.js   clock in/out, tasks, daily report
src/routes/admin.js      dashboard, employees, reports, exports
public/                  frontend (core, employee, admin screens)
test/e2e.test.js         run with: npm test
data/                    created on first run (database + uploads)
```

## Before real use
- **Backup:** stop the app and copy the whole `data/` folder regularly.
- **Internet hosting:** put it behind HTTPS and set `COOKIE_SECURE=true`, `TRUST_PROXY=true`.
  Use a server with a persistent disk, otherwise the database is lost on redeploy.
- Do not share or commit `.env`.

## Current limits
- If someone forgets END WORK, the session stays open until they end it; hours count up to that moment.
- PDF export uses a built-in font that does not show Tamil text. Excel export does.
- No leave / holiday module.
