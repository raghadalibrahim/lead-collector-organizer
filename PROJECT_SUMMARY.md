# Project Summary

## Project Name

Lead Collector & Organizer

## Objective

Build an automated lead collection pipeline that receives form submissions, validates required information, classifies the lead based on the request, and stores the result in Google Sheets.

## Workflow

```text
Form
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