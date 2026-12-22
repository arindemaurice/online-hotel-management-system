# Online Hotel Management System

A web-based **Hotel Management System** built with **Python**, **Flask**, **MySQL**, **HTML/CSS**, and **JavaScript** for managing hotel room reservations, amenities, restaurant bookings, guest billing, and staff administration.

## System Overview

Streamlines hotel operations for both guests and staff through a unified web portal:

- Enables guests to browse facilities, register accounts, and place bookings online.
- Provides staff and administrators with tools to create, update, and remove facility availability.
- Automates guest billing and supports PDF invoice generation via `pdfkit`.

## Functional Specifications

- **Guest Accounts & Authentication:** Registration, login, session management, and SHA-256 password hashing via `passlib`.
- **Facility & Room Bookings:** Online reservations for rooms, amenities, and restaurant facilities.
- **Guest Billing & Invoices:** Billing summary and downloadable invoice generation (`pdfkit`).
- **Admin Console:** Staff management of facility catalog and real-time availability (create, modify, delete).

## Technical Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask, WTForms, Flask-WTF |
| Security & Auth | Passlib (`sha256_crypt`), Flask sessions |
| Database | MySQL (`Flask-MySQLdb`) |
| PDF Generation | `pdfkit` |
| Frontend | HTML, CSS, JavaScript |

## Database ER Diagram

![Hotel Management ER Diagram](./ERDiagramHotelManagement.png)

## Repository Structure

```text
├── static/                   # CSS, JavaScript, and static assets
├── templates/                # Flask Jinja2 HTML templates
├── app.py                    # Flask application routes and controllers
├── data.py                   # Seed / helper data module
├── ERDiagramHotelManagement.png # Database ER diagram
├── .env.example              # Environment variable template
├── requirements.txt          # Python dependencies
├── LICENSE                   # Copyright & Multi-License Notice (Arinde Maurice)
└── README.md
```

## Setup & Configuration

1. **Create a virtual environment and install dependencies:**
   ```bash
   python -m venv .venv
   source .venv/bin/activate   # On Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. **Configure MySQL environment variables:**
   Copy `.env.example` to `.env` (or export the variables in your shell):
   ```env
   MYSQL_HOST=localhost
   MYSQL_USER=root
   MYSQL_PASSWORD=your_mysql_password
   MYSQL_DB=hotel_management
   MYSQL_CURSORCLASS=DictCursor
   ```
3. **Run the application:**
   ```bash
   python app.py
   ```
   *(Note: PDF export requires `wkhtmltopdf` installed on your system path for `pdfkit`.)*

## License

Copyright (c) 2026 Arinde Maurice. All Rights Reserved. Maintained as an authorized personal copy with multi-license options (Proprietary / MIT / Apache-2.0) — see [LICENSE](./LICENSE) for details.
