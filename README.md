# Customer Support Ticket Automation

An automated customer support ticket management system built using Make.com, Google Forms, Google Sheets, and Gmail.

The system captures customer complaints, generates unique ticket IDs, automatically classifies ticket priority, and sends customized email notifications based on ticket priority.

## 1. Business Problem

Customer support teams often handle incoming complaints manually. This can lead to:

- Delayed responses to customers.
- Inconsistent ticket prioritization.
- Manual tracking of support requests.
- Difficulty identifying urgent complaints.
- Repetitive email communication.

## 2. Solution

This project automates the initial customer support ticket management process.

Customers submit complaints through Google Forms. The workflow processes the submission, stores the information in Google Sheets, assigns a ticket ID, classifies its priority, and sends an appropriate email notification.

## 3. Technology Stack

| Tool | Purpose |
|---|---|
| Google Forms | Customer complaint collection |
| Google Sheets | Ticket storage and priority classification |
| Make.com | Workflow automation and conditional routing |
| Gmail | Automated customer email notifications |
| HTML | Email template formatting |

## 4. System Architecture

```mermaid
flowchart TD
    A[Customer submits Google Form] --> B[Google Sheets]
    B --> C[Make.com: Watch New Rows]
    C --> D[Generate Ticket ID and Update Row]
    D --> E[Search Rows]
    E --> F{Priority Router}
    F -->|High| G[High Priority Email]
    F -->|Medium| H[Normal Priority Email]
    G --> I[Customer receives notification]
    H --> I
```

## 5. Workflow Explanation

### Step 1: Customer Ticket Submission
Customers submit their complaints through a Google Form.

Information collected includes:
- Customer name
- Email address
- Order ID
- Issue category
- Complaint description
- Order date

### Step 2: Google Sheets Integration

Form responses are automatically stored in Google Sheets.

The spreadsheet acts as the ticket database.

### Step 3: Ticket ID Generation

Make.com generates a ticket identifier using the spreadsheet row number.

Example:

`TKT-12`

### Step 4: Automatic Priority Classification

Google Sheets automatically classifies tickets using an ARRAYFORMULA.

Priority classification rules:

| Issue Category | Priority |
|---|---|
| Damaged Product | High |
| Payment Issue | High |
| Refund Request | Medium |
| Delayed Delivery | Medium |

Formula:

```excel
=ARRAYFORMULA(IF(E2:E="","",IF(REGEXMATCH(LOWER(E2:E),"damaged|payment"),"High","Medium")))
```

The formula automatically classifies new entries based on their issue category.

### Step 5: Conditional Routing

Make.com uses a Router to separate tickets into two routes.

**High Priority Route**
- Condition: Priority equals High.
- Sends an urgent ticket registration email.
- Communicates that the request will be prioritized.

**Normal Priority Route**
- Condition: Priority equals Medium.
- Sends a standard ticket registration email.
- Confirms successful complaint registration.

### Step 6: Automated Email Notifications

Gmail sends customized HTML email notifications.

Emails include:
- Customer name
- Ticket ID
- Order ID
- Priority
- Ticket status
- Appropriate confirmation message

## 6. Testing and Validation

The automation was tested using multiple customer submissions.

Four end-to-end email tests were successfully completed.

Validation included:
- Successful Google Forms submissions.
- Correct ticket ID generation.
- Automatic priority classification.
- Correct routing of high and normal priority tickets.
- Successful delivery of corresponding email notifications.

## 7. Key Features

- Automated complaint collection.
- Automatic ticket ID generation.
- Rule-based priority classification.
- Conditional workflow routing.
- Separate high and normal priority notifications.
- Customized HTML email templates.
- Centralized ticket tracking.

## 8. Business Value

This solution demonstrates how no-code automation can streamline an initial customer support process.

Potential business benefits include:
- Reduced manual ticket processing.
- Faster identification of urgent complaints.
- Consistent customer acknowledgements.
- Improved visibility into incoming support requests.
- Reduced repetitive administrative work.

## 9. Future Enhancements

Potential improvements include:

- SLA-based ticket escalation.
- Automated follow-up reminders.
- Support team assignment.
- Ticket resolution tracking.
- Dashboard for ticket analytics.
- AI-powered complaint categorization.
- CRM integration.

## 10. Project Status

**Status:** Working MVP

The core workflow has been implemented and tested successfully.

## 11. Author

Built as a practical no-code automation project to demonstrate workflow design, business process automation, application integration, and problem-solving.

---

*This project is intended as a demonstration of an automated customer support workflow. It does not currently implement a complete enterprise ticketing or SLA management platform.*
## 12. Project Screenshots

### Automation Workflow
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/5934578e-3169-49e9-96dd-c851905b8b23" />


### Ticket Tracking
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/04cfef93-5a40-437b-9695-f89b12b2ff50" />


### High Priority Email
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/7901c4ba-fa5e-44c7-9ea1-6039e7f6d1dc" />


### Normal Priority Email
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/bc6a8f3f-c43f-45bb-bbd0-23dab4c31013" />


### Customer Submission Form
<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/bf79424c-e36a-4e0e-8d94-b2dddb2c5bbb" />

## 13. Project Documentation

Detailed documentation is available below:

- [Workflow Documentation](docs/workflow.md)
- [System Architecture](docs/architecture.md)
- [Testing Documentation](docs/testing.md)

## 14. Key Learnings

Through this project, I gained practical experience in:

- Designing no-code automation workflows.
- Integrating multiple applications.
- Implementing conditional routing.
- Mapping data between automation modules.
- Using spreadsheet formulas for business logic.
- Creating automated HTML email notifications.
- Testing and debugging end-to-end workflows.
