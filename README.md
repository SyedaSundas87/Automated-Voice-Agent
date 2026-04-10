# Automated-Voice-Agent
An AI-powered automated receptionist system for hospitals and medical practices that handles appointment bookings, cancellations, and patient communication through natural language processing.
🏥 Medilens AI Receptionist - Automated Hospital Appointment System

An end-to-end automated appointment booking system that combines **Retell AI voice agent** for natural phone conversations with **n8n automation workflow** for backend processing.

## 📋 System Architecture
Patient Call → Retell AI Voice Agent → n8n Webhook → Google Calendar/Sheets → Email Confirmation
↓ ↓
Collects: Name, Phone, Processes booking,
Email, Doctor, Date/Time Checks availability

text

## 🔄 How It Works

### Frontend: Retell AI Voice Agent
- Answers patient calls with a warm, professional voice
- Collects 5 required details in order: Full Name → Phone → Email → Doctor → Date/Time
- Confirms information using proper formatting (spells email, formats phone numbers)
- Calls `book_appointment` function with collected data
- Sends JSON payload to n8n webhook

### Backend: n8n Automation Workflow
1. **Webhook** receives patient data from Retell AI
2. **Google Gemini AI** extracts and structures the information
3. **AI Agent** checks Google Calendar for availability
4. **If available:**
   - Creates Google Calendar event
   - Logs to Google Sheets
   - Sends confirmation email to patient
5. Returns success response to Retell AI for confirmation

## 📊 Data Flow

### Retell AI → n8n Webhook Payload
```json
{
  "patient_name": "John Doe",
  "phone_number": "555-0123", 
  "email_address": "john@example.com",
  "doctor_name": "Dr. Ayesha Khan",
  "appointment_date": "15-01-2024",
  "appointment_time": "02:30 PM"
}
n8n → Google Calendar Event
Event Title: Appointment with Dr. Ayesha Khan - John Doe

Date/Time: As requested (PKT timezone)

Description: Contains patient contact details

🚀 Quick Setup
Prerequisites
Retell AI account

n8n instance (self-hosted or cloud)

Google Cloud Platform account (Calendar, Sheets, Gmail APIs)

Google Gemini API key

Step 1: Import n8n Workflow
Import medilens-workflow.json to your n8n instance

Configure credentials:

Google Gemini API

Google Calendar OAuth2

Google Sheets OAuth2

Gmail OAuth2

Update placeholder values:

Calendar email address

Google Sheets document ID

Webhook path

Activate the workflow

Step 2: Configure Retell AI Agent
Create new voice agent in Retell AI dashboard

Set webhook URL to your n8n endpoint

Configure book_appointment function with required parameters

Copy the agent prompt from retell-agent-config.json

Publish the agent

Step 3: Connect Voice Agent to Phone Number
Link your Twilio or other phone provider to Retell AI

Test with a sample call

🗄️ Google Sheets Structure
Name	Email	Appointment date	Specialists/Doctors	contact no	Call timestamp	booking time
👨‍⚕️ Available Doctors
Doctor	Department	Days	Timings (PKT)
Dr. Ayesha Khan	Cardiology	Mon–Fri	9:00 AM – 1:00 PM
Dr. Ahmed Raza	Orthopedics	Tue–Sat	2:00 PM – 6:00 PM
Dr. Sana Iqbal	Pediatrics	Mon–Fri	10:00 AM – 3:00 PM
Dr. Bilal Malik	Dermatology	Mon, Wed, Fri	3:00 PM – 7:00 PM
Dr. Maria Hassan	Gynecology	Mon–Sat	11:00 AM – 4:00 PM
Dr. Farhan Ali	Neurology	Tue–Sat	11:00 AM – 3:00 PM
Dr. Amina Iqbal	ENT	Mon, Wed, Fri	2:00 PM – 6:00 PM
Dr. Salman Riaz	Gastroenterology	Mon–Fri	9:00 AM – 12:00 PM
📁 Repository Files
medilens-workflow.json - n8n automation workflow (sanitized)

retell-agent-config.json - Retell AI voice agent configuration

.gitignore - Excludes credentials and sensitive data

🔒 Security Notes
All credentials have been removed from JSON files

Add your own API keys, OAuth credentials, and webhook URLs

Never commit actual credentials to GitHub

📝 Key Integration Points
Component	Purpose
Retell AI book_appointment function	Triggers n8n webhook
n8n Webhook node	Receives patient data
Google Gemini AI	Extracts structured data
AI Agent with tools	Orchestrates calendar/sheets/email
Google Calendar	Manages appointments
Google Sheets	Logs patient records
Gmail	Sends confirmations
🧪 Testing
Test the complete flow with a sample call:

Call your Retell AI phone number

Provide: Name, Phone, Email, Doctor, Date/Time

Verify appointment appears in Google Calendar

Check Google Sheets for logged entry

Confirm email receipt

⚠️ Requirements
Timezone: All appointments use Pakistan Standard Time (PKT)

Webhook timeout: 16.5 seconds (configured in Retell AI)

n8n must be publicly accessible (for webhook)
