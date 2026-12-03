<div align="center">

# BloodConnect

**A blood donation network that matches patients' requests with nearby, available donors.**

[![PHP](https://img.shields.io/badge/PHP-PDO-777BB4?logo=php&logoColor=white)](https://www.php.net)
[![MySQL](https://img.shields.io/badge/MySQL-16%20tables-4479A1?logo=mysql&logoColor=white)](database_schema.sql)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-UI-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Leaflet](https://img.shields.io/badge/Leaflet-maps-199900?logo=leaflet&logoColor=white)](https://leafletjs.com)

**[Watch the demo video](https://youtu.be/h1OTUqQTMT0)**

</div>

---

## The problem

In Bangladesh, finding blood in an emergency still mostly runs on phone calls and social-media posts. Requests reach the wrong people, donors who gave blood last week get called again, and nobody knows which hospital has stock.

BloodConnect puts the whole process in one place: a requester posts what they need, the system ranks compatible donors by availability, urgency and distance, and the two sides coordinate an appointment through built-in messaging and notifications.

## Features

**For requesters**
- Post a request with blood type, units, urgency and hospital
- See ranked donor matches and track the request until it is fulfilled or cancelled

**For donors**
- Register a donor profile with blood type and medical details
- Toggle availability, share your location on a map, view your donation history
- Schedule, confirm and update donation appointments

**Matching and communication**
- Automatic donor–request matching with a 0–100 score (see below)
- One-to-one messaging between donors and requesters
- In-app and email notifications (PHPMailer), plus a daily appointment reminder job

**For administrators**
- Manage hospitals, admin accounts and hospital blood inventory from a dashboard

**Accounts**
- Registration, login, password reset by email, and role-based access for members and administrators

## How matching works

Every new request is scored against registered donors in [`includes/matching_helper.php`](includes/matching_helper.php):

| Signal | Points |
|---|---|
| Blood type matches the request | required (otherwise 0) |
| Base score | 50 |
| Donor marked available | +20 |
| Request marked high urgency | +15 |
| Distance between donor and hospital | up to +15, closer scores higher |

Scores are capped at 100 and stored in a `Matches` table, so requesters see the most promising donors first.

## Architecture

```text
Browser (Tailwind CSS, Leaflet maps)
        │
        ▼
PHP views (views/*)  ──►  helpers (includes/*)  ──►  domain classes (classes/User, Location)
        │                        │
        │                        ├── matching_helper.php       donor scoring
        │                        ├── notification_helper.php   in-app + email alerts
        │                        └── reminder_helper.php       appointment reminders
        ▼
MySQL via PDO (16 tables: Users, Donor, DonationRequest, Matches, DonationAppointment,
               BloodInventory, Hospital, Location, Message, Notification, Reminder, ...)
```

- **Back end:** PHP with PDO prepared statements, session-based auth middleware
- **Front end:** server-rendered PHP views, Tailwind CSS, Leaflet.js for location picking
- **Email:** PHPMailer over SMTP, configured through `.env`
- **Deployment:** a manual GitHub Actions workflow builds `.env` from repository secrets and deploys over FTP to shared PHP hosting

## Getting started

**Requirements:** PHP 7.4+ with the PDO MySQL extension, MySQL or MariaDB, and a web server (XAMPP works out of the box on Windows).

1. Clone the repository into your web root as `bconnect/` (the app uses `/bconnect` as its base URL):
   ```bash
   git clone https://github.com/rayedriasat/bconnect.git
   ```
2. Create a database named `bloodconnect` and import [`database_schema.sql`](database_schema.sql).
3. For local development the app connects as `root` with no password. For any other environment, create a `.env` file in the project root:
   ```ini
   DB_HOST=...
   DB_USER=...
   DB_PASS=...
   DB_NAME=...
   ```
   and add your SMTP settings (used by `config/mail_config.php`) to enable email.
4. Optionally load realistic Bangladesh-based demo data (users, hospitals, requests and appointments) by opening `setup/populate_demo_data.php` in the browser.
5. Visit `http://localhost/bconnect`.

To send appointment reminders, schedule `php cron/send_reminders.php` to run once a day (cron or Windows Task Scheduler).

## Project structure

```text
bconnect/
├── views/            Pages: auth, dashboard, donors, requests, appointments, messages, admin
├── includes/         Shared layout, auth middleware, matching / notification / reminder helpers
├── classes/          User and Location domain classes
├── actions/          Notification endpoints
├── config/           Database, .env loader, mail settings
├── cron/             Daily reminder job
├── setup/            Demo-data generator and maintenance scripts
├── phpmailer_src/    PHPMailer (third-party)
└── database_schema.sql
```

## Roadmap

- Blood-type compatibility in matching (the `BloodTypeCompatibility` table already exists; matching currently requires an exact type)
- Real SMS delivery for urgent requests
- Great-circle (haversine) distance instead of the current coordinate approximation
- A mobile client

## Acknowledgements

[PHPMailer](https://github.com/PHPMailer/PHPMailer) · [Tailwind CSS](https://tailwindcss.com) · [Leaflet](https://leafletjs.com)
