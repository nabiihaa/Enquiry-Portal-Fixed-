# Smart Enquiry Management System

An AI-powered enquiry management platform designed to help businesses collect, organize, analyze, and manage client enquiries through a centralized system.

The system integrates chatbot-based enquiry collection, automated email workflows, and manually recorded enquiries to streamline enquiry handling and improve follow-up management.

## Overview

Businesses often receive enquiries through multiple channels, making it difficult to track client requirements, maintain records, and ensure timely follow-ups.

The Smart Enquiry Management System provides a centralized platform to manage enquiries from different sources while using AI to understand client requirements, classify enquiries, and assist in enquiry processing.

## Key Features

### 🤖 AI-Powered Chatbot – Eva
- Conversational interface for collecting client enquiries.
- Collects client information such as name, email, phone number, company, and requirements.
- Understands natural-language responses.
- Identifies missing information and asks relevant follow-up questions.
- Analyzes and structures client requirements.
- Collects user confirmation before submitting the enquiry.

### 📧 Automated Email Enquiry Management

**Incoming Email Processing**
- Retrieves incoming emails from a dedicated Gmail inbox using Gmail IMAP.
- Fetches unread emails and extracts sender name, sender email, subject, and email body.
- Detects duplicate emails to prevent duplicate enquiry creation.
- Identifies whether an email represents a new enquiry or a follow-up to an existing enquiry.
- Uses AI to classify and summarize incoming enquiries.
- Automatically identifies enquiry category and priority.
- Creates new enquiry records or associates follow-up emails with existing enquiries.

**Automatic Email Replies**
- Sends automated email replies using the official Gmail API.
- Uses OAuth 2.0 authentication with refresh-token-based access token generation.
- Preserves email reply headers to maintain email threading.
- Handles email-sending errors without losing enquiries already saved in the database.

**Manual Email Replies**
- Allows administrators to send manual replies through the admin dashboard.
- Uses the Gmail API for outgoing communication.
- Shares the same `send_reply()` function used by automated email replies.

**Email Synchronisation**
- Allows administrators to manually trigger email synchronisation from the Email Automation page.
- Fetches and processes incoming emails.
- Implements duplicate detection to prevent repeated imports.
- Supports optional email read-status updates through the `mark_seen` setting.

### 📋 Centralized Enquiry Management
- Stores enquiries from different channels in a centralized database.
- Enables viewing and managing enquiry records.
- Supports enquiry status tracking and management.
- Maintains enquiry information and associated communication records.

### 📊 Dashboard & Tracking
- Provides an overview of enquiry information.
- Helps monitor enquiry records and their statuses.
- Supports organized enquiry management.

### 👥 Client Management
- Maintains client-related information associated with enquiries.
- Helps organize client records and enquiry history.

---

## System Architecture

The application follows a frontend-backend architecture.

**Frontend**
- React.js
- JavaScript
- Bootstrap

**Backend**
- Python
- Flask
- Flask Blueprints
- SQLAlchemy

**Database**
- PostgreSQL

**AI Integration**
- Groq API
- Llama 3.3 70B Versatile
- AI-powered enquiry classification and summarisation

**Email Integration**
- Gmail IMAP for incoming email retrieval.
- Gmail API for outgoing email communication.
- OAuth 2.0 for Gmail API authentication.
- Email threading and duplicate detection.

---

## Workflow

```text
              Client Enquiry
                    │
                    ▼
           ┌──────────────────┐
           │  Enquiry Sources │
           └──────────────────┘
                    │
          ┌─────────┼──────────┐
          ▼         ▼          ▼
       Chatbot    Email     Manual Entry
          │         │          │
          │    Gmail IMAP      │
          │         │          │
          │    Email Extraction│
          │         │          │
          │    Duplicate Check│
          │         │          │
          │    New Enquiry /   │
          │    Follow-up Check │
          │         │          │
          └─────────┼──────────┘
                    ▼
          AI Requirement Analysis
                    │
          Classification & Summary
                    │
                    ▼
          Central Enquiry Database
                    │
                    ▼
          Enquiry Record Management
                    │
                    ▼
          Status Tracking & Follow-up
                    │
                    ▼
             Email Communication
                    │
             Gmail API + OAuth 2.0
```

---

## Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React.js, JavaScript, Bootstrap |
| Backend | Python, Flask |
| API Architecture | Flask Blueprints |
| ORM | Flask-SQLAlchemy |
| Database | PostgreSQL |
| AI | Groq API, Llama 3.3 70B Versatile |
| Incoming Email | Gmail IMAP |
| Outgoing Email | Gmail API |
| Authentication | OAuth 2.0 |
| Version Control | Git, GitHub |

---

## Project Structure

```text
Enquiry-Portal-Fixed-/
│
├── poc/
│   ├── backend/
│   │   ├── routes/
│   │   ├── services/
│   │   │   └── email_service.py
│   │   ├── models/
│   │   └── ...
│   │
│   └── frontend/
│       ├── src/
│       │   ├── components/
│       │   ├── pages/
│       │   └── ...
│       └── ...
│
└── package-lock.json
```

---

## Getting Started

### Prerequisites

- Python 3.10+
- Node.js and npm
- Git
- Groq API key
- PostgreSQL database
- Gmail API credentials and OAuth 2.0 refresh token

### 1. Clone the Repository

```bash
git clone https://github.com/nabihaa/Enquiry-Portal-Fixed-.git
cd Enquiry-Portal-Fixed-
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd poc/backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Linux/macOS**

```bash
source venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables in your `.env` file.

Start the backend server using the project's Flask entry point.

### 3. Frontend Setup

Open another terminal and navigate to:

```bash
cd poc/frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm start
```

> The exact startup commands may vary depending on the project's configured scripts and entry points.

---

## Environment Configuration

Create a `.env` file in the backend directory for configuration values such as API keys, database credentials, and Gmail API authentication details.

### Required Environment Variables

**AI Configuration**

```env
GROQ_API_KEY=your_groq_api_key
```

**Gmail API Configuration (Outgoing Emails)**

```env
GMAIL_CLIENT_ID=your_gmail_client_id
GMAIL_CLIENT_SECRET=your_gmail_client_secret
GMAIL_REFRESH_TOKEN=your_gmail_refresh_token
GMAIL_SENDER_EMAIL=nas4.crm@gmail.com
```

**Incoming Email Configuration**

Existing IMAP environment variables are still required for Gmail IMAP connectivity and incoming email retrieval. Configure them according to the backend implementation.

**Database Configuration**

Configure the PostgreSQL database connection using the database environment variable expected by the backend.

### Email Integration Notes

- Gmail IMAP is used for incoming email retrieval.
- Gmail API with OAuth 2.0 is used for both automatic and manual outgoing email replies.
- The `send_reply()` function in `services/email_service.py` handles outgoing email communication.
- `mark_seen` controls whether imported emails are marked as read.
- The previous SMTP-based outgoing email implementation has been replaced by the Gmail API.
- `RESEND_API_KEY` and `EMAIL_FROM` are no longer used by the outgoing email sender.

**Security Note:** Never commit API keys, OAuth credentials, refresh tokens, database passwords, email credentials, or other secrets to GitHub. Keep them in environment variables and configure deployment secrets securely.

---

## Deployment

The backend is deployed on Render.

The deployed backend uses:
- PostgreSQL for database storage.
- Gmail IMAP for incoming email retrieval.
- Gmail API with OAuth 2.0 for outgoing email communication.
- Groq API for AI-powered enquiry classification and summarisation.

The Render environment must be configured with the required Gmail API credentials, existing IMAP configuration, Groq API key, and PostgreSQL database connection settings.

---

## Collaboration

Both contributors collaborated on the development of the Smart Enquiry Management System, contributing to its frontend, backend, AI integration, and email automation functionality.

---

## Future Enhancements

- Integration with additional communication channels.
- Advanced enquiry prioritization.
- Improved analytics and reporting.
- Automated follow-up recommendations.
- Enhanced AI-based enquiry classification.
- Further database and application scalability improvements.

---

## Project Information

**Project:** Smart Enquiry Management System  
**Organization:** Oraiyan Innovations  
**Project Type:** Internship Project  
**Domain:** Full Stack Development, Artificial Intelligence

---

## Acknowledgements

We would like to thank Oraiyan Innovations for providing us with the opportunity to work on this project as part of our internship and for their guidance throughout the development process.

---

⭐ If you find this project interesting, feel free to explore the repository.
