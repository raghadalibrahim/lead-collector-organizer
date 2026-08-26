# Lead Collector & Organizer

An end-to-end lead management automation built with n8n, connecting a form webhook to data validation, request classification, and Google Sheets storage.

## Demo

The workflow receives a lead submission, validates the required fields, automatically classifies the request, and stores the organized lead in Google Sheets.
![Lead Collector & Organizer Workflow](2.png)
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
```

## What It Does

The workflow automates the first stage of lead management:

1. Receives a form submission through an n8n Webhook.
2. Extracts and organizes the lead information.
3. Validates the required fields.
4. Classifies the lead based on the submitted request.
5. Assigns the appropriate category.
6. Stores the processed lead in Google Sheets.

## Data Collected

Each lead contains:

- Name
- Email
- Company
- Request
- Category

## Validation

The workflow checks that the following fields are not empty:

- Name
- Email
- Request

Company is optional.

If a required field is missing, the lead does not continue through the valid processing path.

## Lead Classification

The request is classified using an n8n Switch node.

| Request contains | Category |
|---|---|
| `automation` | Automation |
| `website` | Website |
| `cybersecurity` | Cybersecurity |
| Anything else | Other |

## Example

### Form Submission

```text
Name: Raghad
Email: raghad@example.com
Company: Test Company
Request: I need an automation system
```

### Processed Result

```text
Name: Raghad
Email: raghad@example.com
Company: Test Company
Request: I need an automation system
Category: Automation
```

## Google Sheets Structure

The processed leads are stored using the following columns:

| Name | Email | Company | Request | Category |
|---|---|---|---|---|

## Tools Used

- n8n
- Fillout
- Webhooks
- ngrok
- Google Sheets
- Docker

## Local Development

The workflow was developed and tested locally with n8n running inside Docker.

ngrok was used to expose the local n8n webhook endpoint for external form submissions during development.

## Project Architecture

```text
External Form
      │
      ▼
   Webhook
      │
      ▼
 Edit Fields
      │
      ▼
 Validation
      │
      ▼
 Classification
      │
      ├──────────────┬──────────────┐
      ▼              ▼              ▼
 Automation       Website      Cybersecurity
      │              │              │
      └──────────────┴──────────────┘
                     │
                     ▼
                Set Category
                     │
                     ▼
              Google Sheets
```

## Why This Project?

This project demonstrates a practical real-world automation pipeline:

**Collect → Validate → Classify → Organize → Store**

It focuses on practical n8n concepts including:

- Webhook triggers
- Form integration
- Data extraction
- Field mapping
- Data validation
- Conditional logic
- Switch-based routing
- Multiple workflow branches
- External service integration
- Google Sheets data storage
- Local Docker-based development

## Importing the Workflow

The included `workflow.json` is a sanitized version of the workflow prepared for public GitHub use.

Before using it:

1. Import `workflow.json` into n8n.
2. Connect your own Google Sheets credential.
3. Select your own Google Spreadsheet.
4. Configure your own form and webhook integration.
5. Test the workflow.
6. Activate the workflow when ready.

## Security

This repository should never contain:

- OAuth access tokens
- API keys
- Passwords
- Private credentials
- Private webhook URLs
- Real customer information
- Private Google Sheet links

The included workflow JSON has been sanitized for public GitHub use.

Credentials should be configured locally through n8n's credential management system.

## Project Status

**Completed and tested locally.**
