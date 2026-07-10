# Legal Advisor Website

A comprehensive, Flask-based legal advisory portal featuring an AI Legal Assistant, consultation bookings, a document generator, case and timeline tracking, integrated messaging, and a secure payment gateway.

---

## 🚀 Tech Stack

- **Backend Framework**: Flask 3.0.0
- **Database**: MySQL (via `mysql-connector-python`)
- **Authentication**: Custom Session Authentication & Google OAuth2 (Authlib)
- **Styling**: Vanilla CSS with modern responsive layouts
- **Security**: Password hashing with `bcrypt`
- **PDF Generation**: ReportLab
- **Background Tasks**: APScheduler
- **Payments**: Stripe Integration

---

## 🌟 Key Features

### 👤 User Roles & Dashboards
- **Client/User Dashboard**: View active consultations, schedule sessions, consult with an AI assistant, generate legal documents, and track active cases.
- **Lawyer Dashboard**: Manage incoming consultation requests, update profiles, change fee structures, upload headshots, and view case records.
- **Admin Dashboard**: Manage users and lawyers, add new law categories, list helpline numbers, edit fee structures, and elevate users to lawyers/admins.

### 🏛️ Core Features
- **AI Legal Assistant**: Ask legal questions and receive automated guidance based on categories.
- **Consultation Bookings**: Interactive scheduler to request online appointments with expert lawyers.
- **Case Tracking & Timeline**: Record cases, build historical timelines, upload case files, and forward files directly to lawyers.
- **Real-time Consultation Chat**: Direct real-time messaging between clients and lawyers inside consultations.
- **Audio Calls**: Voice consultation calling within active sessions.
- **Document Generator**: Interactive wizard to draft agreements, templates, or notices and download them as generated PDFs.
- **Law Library**: Searchable directory of categorised laws and scenarios.
- **Payment Gateway**: Stripe checkout session integration for secure booking payments.

---

## 📁 Directory Structure

```text
├── Legal Advisor/
│   ├── Documentation/       # Project specification documentation
│   └── legal_advisor_db.sql # Project database dump
├── database/
│   ├── project_database.sql # Database backup script
│   └── schema.sql           # Main SQL schema definitions
├── migrations/              # SQL migration files
├── static/                  # Static assets
│   ├── css/                 # Custom stylesheet files
│   ├── images/              # Visual assets and stamps
│   ├── uploads/             # Client-uploaded documents
│   └── chat_uploads/        # Chat attachment files
├── templates/               # Flask Jinja2 HTML templates
├── app.py                   # Main Flask application logic
├── requirements.txt         # Package dependencies
├── .env.example             # Template for configuration keys
└── README.md                # Project documentation
```

---

## 🛠️ Getting Started & Installation

### Prerequisites
Make sure you have the following installed on your machine:
- **Python 3.8+**
- **MySQL Server**

---

### Step 1: Clone the Repository
```bash
git clone https://github.com/ved-26/LegalAdvisorWebsite.git
cd LegalAdvisorWebsite
```

### Step 2: Set Up Virtual Environment
Create and activate a virtual environment to manage dependencies locally:

**On Windows:**
```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**On macOS/Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

### Step 3: Install Dependencies
```bash
pip install -r requirements.txt
```

---

### Step 4: Configure Database
1. Open your MySQL client (e.g., MySQL Workbench, Command Line, or phpMyAdmin).
2. Create a new database named `legal_advisor_db`:
   ```sql
   CREATE DATABASE legal_advisor_db;
   ```
3. Import the schema script:
   - File: `database/schema.sql` or `database/project_database.sql`
   ```bash
   mysql -u root -p legal_advisor_db < database/project_database.sql
   ```

*Note: The application is configured to connect using the following default settings in `app.py`:*
* **Host**: `localhost`
* **User**: `root`
* **Password**: `root123`
* **Database**: `legal_advisor_db`

---

### Step 5: Configure Environment Variables
Copy the `.env.example` file to `.env` and fill in your client keys:
```bash
cp .env.example .env
```

Open `.env` and specify the values for:
- **Google OAuth**: `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`
- **Stripe Integration**: `STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY`

---

### Step 6: Run the Application
Run the Flask server locally:
```bash
python app.py
```
The app will be accessible at `http://127.0.0.1:5000/`.