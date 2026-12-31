# ⚖️ Legal Advisor Website

### An AI-Powered Legal Advisory and Consultation Platform

## 📌 Project Overview

The **Legal Advisor Website** is a comprehensive, Flask-based web application designed to simplify access to legal services through a centralized digital platform.

The platform connects clients with lawyers and provides intelligent legal assistance, online consultation booking, legal document generation, case tracking, real-time communication, and secure online payments.

It incorporates Artificial Intelligence to provide automated legal guidance and offers dedicated dashboards for clients, lawyers, and administrators to manage legal activities efficiently.

The primary goal of this project is to make legal services more accessible, organized, and convenient through technology.

---

## 🎯 Project Objectives

- To provide a centralized platform for accessing legal advisory services.
- To connect clients with professional lawyers through online consultations.
- To integrate an AI-powered legal assistant for automated legal guidance.
- To simplify legal document creation and PDF generation.
- To provide efficient case management and timeline tracking.
- To enable secure communication between clients and lawyers.
- To implement secure online consultation payments.
- To provide role-based dashboards for clients, lawyers, and administrators.

---

## 🌟 Key Features

### 👤 1. User Roles and Dashboards

The application provides separate dashboards for different types of users.

**Client Dashboard**
- View active consultations.
- Request appointments with lawyers.
- Access the AI Legal Assistant.
- Generate legal documents.
- Track ongoing cases and their timelines.
- Communicate directly with lawyers.
- Manage consultation activities.

**Lawyer Dashboard**
- Manage incoming consultation requests.
- Update professional profiles.
- Modify consultation fee structures.
- Upload profile photographs.
- Access client case records.
- Manage consultation activities.

**Admin Dashboard**
- Manage registered users and lawyers.
- Add and manage legal categories.
- Maintain legal helpline numbers.
- Update consultation fee structures.
- Assign lawyer and administrator roles.
- Manage platform information.

### 🤖 2. AI Legal Assistant

The platform includes an AI-powered legal assistant that helps users explore legal information and receive automated guidance.

Features include:
- Ask legal questions.
- Receive automated responses.
- Explore legal topics based on categories.
- Access preliminary legal information.

### 📅 3. Online Consultation Booking

Clients can request online consultations with lawyers through an interactive appointment scheduling system.

Features include:
- Browse available lawyers.
- Request consultations.
- Manage consultation appointments.
- Access consultation information.
- Make payments for bookings.

### 📂 4. Case Tracking and Timeline Management

The case management module helps clients organize and monitor their legal matters.

Features include:
- Create and maintain case records.
- Track case-related activities.
- Build historical case timelines.
- Upload important case documents.
- Forward uploaded documents directly to lawyers.

### 💬 5. Real-Time Consultation Chat

The platform provides an integrated messaging system that allows clients and lawyers to communicate within active consultations.

Features include:
- Direct client-lawyer messaging.
- Real-time consultation communication.
- File and document attachments.
- Organized consultation conversations.

### 📞 6. Audio Consultation

The application supports voice communication within active consultation sessions, allowing clients and lawyers to communicate through audio calls.

### 📄 7. Legal Document Generator

The document generator simplifies the process of preparing commonly required legal documents.

Features include:
- Interactive document generation wizard.
- Agreement templates.
- Legal notice templates.
- Structured document creation.
- PDF document generation and download.

### 📚 8. Law Library

The platform includes a searchable legal information library.

Features include:
- Categorized legal information.
- Searchable law directory.
- Legal scenarios and related information.
- Organized access to legal topics.

### 💳 9. Secure Payment Gateway

The platform integrates Stripe to facilitate consultation booking payments.

Features include:
- Stripe Checkout Session integration.
- Online payment processing.
- Payment support for consultation bookings.
- Secure payment gateway integration.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask 3.0.0 | Web application framework |
| MySQL | Database management |
| mysql-connector-python | MySQL connectivity |
| HTML | Frontend structure |
| Vanilla CSS | Responsive UI styling |
| JavaScript | Frontend interactions |
| Authlib | Google OAuth2 authentication |
| bcrypt | Password hashing |
| ReportLab | PDF generation |
| APScheduler | Background task scheduling |
| Stripe | Payment gateway integration |
| Jinja2 | Dynamic HTML templating |

---

## 🏗️ System Architecture

The application follows a Flask-based web architecture.

**Frontend Layer**
- HTML templates
- CSS styling
- Interactive user interfaces

**Backend Layer**
- Flask application
- Authentication and authorization
- Business logic
- Consultation management
- Document generation
- Payment processing

**Database Layer**
- MySQL database
- User information
- Lawyer profiles
- Consultation records
- Case information
- Application data

**External Integrations**
- Google OAuth2
- Stripe Payment Gateway
- AI Legal Assistant

---

## 📁 Project Directory Structure

```text
LegalAdvisorWebsite/
│
├── Legal Advisor/
│   ├── Documentation/
│   └── legal_advisor_db.sql
│
├── database/
│   ├── project_database.sql
│   └── schema.sql
│
├── migrations/
│   └── SQL migration files
│
├── static/
│   ├── css/
│   ├── images/
│   ├── uploads/
│   └── chat_uploads/
│
├── templates/
│   └── HTML templates
│
├── app.py
├── requirements.txt
├── .env.example
└── README.md
```

### Important Files and Directories

| File/Folder | Description |
|---|---|
| `app.py` | Main Flask application and backend logic |
| `templates/` | Contains HTML and Jinja2 templates |
| `static/css/` | Custom CSS stylesheets |
| `static/images/` | Images and visual assets |
| `static/uploads/` | Uploaded client documents |
| `static/chat_uploads/` | Chat attachment storage |
| `database/` | Database schema and backup files |
| `migrations/` | SQL database migration scripts |
| `requirements.txt` | Python project dependencies |
| `.env.example` | Environment configuration template |
| `Documentation/` | Project specification documentation |

---

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Ensure that the following software is installed:

- Python 3.8 or above
- MySQL Server
- pip (Python package manager)
- Git
- Visual Studio Code or another Python IDE

### Step 1: Clone the Repository

```bash
git clone https://github.com/ved-26/LegalAdvisorWebsite.git
```

Navigate to the project directory:

```bash
cd LegalAdvisorWebsite
```

### Step 2: Create a Virtual Environment

Create an isolated Python environment:

```bash
python -m venv .venv
```

**For Windows:**

```powershell
.venv\Scripts\Activate.ps1
```

**For macOS/Linux:**

```bash
source .venv/bin/activate
```

### Step 3: Install Dependencies

Install all required Python packages:

```bash
pip install -r requirements.txt
```

### Step 4: Configure the MySQL Database

Open MySQL Workbench or your preferred MySQL client.

Create the database:

```sql
CREATE DATABASE legal_advisor_db;
```

Import the database backup:

```bash
mysql -u root -p legal_advisor_db < database/project_database.sql
```

Alternatively, import `database/schema.sql` if setting up the database from the schema.

### Step 5: Configure Environment Variables

Create a `.env` file using the provided example:

```bash
cp .env.example .env
```

Configure the required environment variables.

**Google OAuth Configuration**

```env
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REDIRECT_URI=your_google_redirect_uri
```

**Stripe Configuration**

```env
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_PUBLISHABLE_KEY=your_stripe_publishable_key
```

Also configure the database connection settings and application secret key as required by your application.

**Security Note:** Never upload your actual `.env` file, database passwords, OAuth secrets, or Stripe secret keys to a public GitHub repository.

### Step 6: Run the Application

Start the Flask application:

```bash
python app.py
```

Open your browser and navigate to:

```text
http://127.0.0.1:5000/
```

The Legal Advisor Website should now be accessible locally.

---

## 🔐 Security Features

The application incorporates several security-related technologies:

- **Password Hashing:** Uses bcrypt for password protection.
- **Session Authentication:** Maintains authenticated user sessions.
- **Google OAuth2:** Supports Google-based authentication.
- **Role-Based Access:** Provides separate access levels for clients, lawyers, and administrators.
- **Payment Integration:** Uses Stripe for payment processing.
- **Environment Configuration:** Supports external configuration through environment variables.

---

## 🌍 Applications

The Legal Advisor Website demonstrates how digital technologies can support legal service delivery in different areas:

- Online legal consultation.
- Legal information accessibility.
- Lawyer-client communication.
- Legal case management.
- Legal document preparation.
- Digital appointment scheduling.
- Online consultation payments.

---

## 🚀 Future Enhancements

The platform can be extended with additional capabilities:

- Multilingual AI legal assistance.
- Advanced AI-based legal document analysis.
- Automated appointment reminders.
- Video consultation functionality.
- Advanced case analytics and reporting.
- Mobile application integration.
- Improved document verification.
- Enhanced lawyer recommendation system.
- Advanced notification management.

---

## 🎓 Learning Outcomes

This project provides practical experience in:

- Python and Flask web development.
- MySQL database design and integration.
- Full-stack application development.
- User authentication and authorization.
- Google OAuth2 integration.
- AI-powered application development.
- PDF generation using ReportLab.
- Payment gateway integration using Stripe.
- File upload and document management.
- Background task scheduling.
- Responsive web interface development.

---

## 👨‍💻 Author

**Ved**

GitHub: [ved-26](https://github.com/ved-26)

Project Repository: [LegalAdvisorWebsite](https://github.com/ved-26/LegalAdvisorWebsite)

---

## ⚖️ Disclaimer

This platform is intended for educational and informational purposes. AI-generated legal guidance and automatically generated documents should not be considered a substitute for professional legal advice. Important legal matters and documents should be reviewed by a qualified legal professional.

---

## ⭐ Support

If you find this project interesting, please consider giving the repository a ⭐ on GitHub.

Your support and feedback are appreciated!

---
**Built with Python, Flask, MySQL, and AI.**
