# Customer Support Ticket Automation – Workflow

## 1. Project Overview

This project automates customer complaint registration, ticket generation, priority classification and email notifications using no-code tools.

## 2. Tools Used

- Google Forms – Collect customer complaints.
- Google Sheets – Store and manage ticket records.
- Make.com – Automate the ticket processing workflow.
- Gmail – Send automated customer notifications.

## 3. Workflow Steps

### Step 1: Customer Complaint Submission
Customers submit their complaints through a Google Form containing:
- Name
- Email address
- Order ID
- Issue category
- Complaint description
- Order date

### Step 2: Capture Responses
Google Forms automatically stores submitted responses in Google Sheets.

### Step 3: Detect New Tickets
Make.com's Google Sheets – Watch New Rows module detects newly submitted complaints.

### Step 4: Generate Ticket ID
A unique ticket ID is generated using the spreadsheet row number.

Example: TKT-16.

### Step 5: Update Ticket Information
The Google Sheets – Update a Row module updates the ticket record with its generated ID, priority and status.

### Step 6: Priority Classification
Tickets are classified based on issue category:
- High: Damaged Product and Payment Issue.
- Medium: Other complaint categories.

### Step 7: Search Ticket Records
Google Sheets – Search Rows retrieves the relevant ticket information for subsequent processing.

### Step 8: Route Tickets
A Make.com Router separates tickets into two routes:

**High Priority Route**
- Filter condition: Priority = High.
- Sends an urgent HTML email notification.

**Normal Priority Route**
- Filter condition: Priority = Medium.
- Sends a standard HTML email notification.

### Step 9: Send Email Notifications
Gmail sends customized emails containing:
- Customer name
- Ticket ID
- Order ID
- Priority
- Ticket status

## 4. Final Outcome

The workflow automates the customer support ticket lifecycle from complaint submission to email confirmation.

It reduces repetitive manual work, improves ticket classification and ensures customers receive timely notifications.
