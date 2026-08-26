# Lead Collector & Organizer

An end-to-end lead management automation built with n8n, connecting a form webhook to data validation, request classification, and Google Sheets storage.

## Demo

The workflow receives a lead submission, validates the required fields, automatically classifies the request, and stores the organized lead in Google Sheets.

## Workflow

```text
Fillout Form
     ↓
Webhook
     ↓
Edit Fields
     ↓
IF — Validation
     ↓
Switch — Classification
     ├── Automation
     ├── Website
     ├── Cybersecurity
     └── Other
             ↓
        Set Category
             ↓
       Google Sheets
