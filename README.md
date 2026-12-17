# Clinic Appointment Schedule Form

An automated appointment-booking workflow for a clinic: patients submit a form, receive an email confirmation automatically, and every booking is saved to a spreadsheet for record-keeping.

**Status:** ✅ Completed project

## The problem

Booking appointments manually means staff spend time collecting patient details, sending confirmations one by one, and copying information into records. Details get missed, confirmations get delayed, and records become inconsistent.

## The solution

A single automated workflow handles the whole booking:

1. **Form submission** — the patient fills in a simple appointment form with their details and preferred appointment information.
2. **Automatic confirmation** — as soon as the form is submitted, a confirmation email is sent to the patient through Gmail, so they immediately know their request was received.
3. **Automatic record-keeping** — the booking details are saved to a Google Sheet, giving the clinic one organised, always-updated list of appointments.

## Tools used

- **Online form** — collects the appointment details
- **Gmail** — sends the automatic confirmation email
- **Google Sheets** — stores every booking as a structured record
- **Workflow automation** — connects the form, email, and spreadsheet so they work together without manual steps

## How the workflow runs

```text
Patient submits form
        │
        ▼
Workflow is triggered
        │
        ├──► Gmail sends confirmation email to the patient
        │
        └──► Google Sheets adds a new row with the booking details
```

## What this project demonstrates

- Designing an end-to-end automation around a real business process
- Connecting everyday tools (forms, email, spreadsheets) into one reliable workflow
- Removing repetitive manual work: no hand-typed confirmations, no copied records
- Keeping business records organised and up to date automatically

## Author

**Onyinyechi Mary Okwu** — AI Automation Specialist
🌐 https://onyinyechiokwu22-ship-it.github.io · 💼 [LinkedIn](https://www.linkedin.com/in/onyinyechi-okwu-208849268)
