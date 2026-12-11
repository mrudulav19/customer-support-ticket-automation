# System Architecture – Customer Support Ticket Automation

## 1. Architecture Overview

The project follows a no-code automation architecture using Google Workspace applications and Make.com.

The system collects customer complaints, processes ticket information, classifies priority and sends automated email notifications.

## 2. Technology Stack

| Component | Technology | Responsibility |
|---|---|---|
| Input | Google Forms | Collect customer complaints |
| Database | Google Sheets | Store ticket information |
| Automation | Make.com | Process and route tickets |
| Notifications | Gmail | Send automated emails |

## 3. System Flow

Google Forms  
↓  
Google Sheets – Store customer response  
↓  
Make.com – Watch New Rows  
↓  
Google Sheets – Update a Row  
↓  
Google Sheets – Search Rows  
↓  
Router – Separate tickets by priority  
↙　　　　　　　　　↘  
High Priority　　　 Normal Priority  
↓　　　　　　　　　↓  
Gmail – High　　　 Gmail – Normal  
Priority Email　　 Notification Email

## 4. Priority Routing Logic

The Make.com router contains two routes:

### Route 1: High Priority Tickets

Condition:
- Priority equals High.

Action:
- Send an urgent email notification to the customer.
- Include ticket details and priority information.

### Route 2: Normal Tickets

Condition:
- Priority equals Medium.

Action:
- Send a standard ticket confirmation email.
- Include ticket details and confirmation information.

## 5. Ticket Management

Each ticket contains:
- Customer name
- Email address
- Order ID
- Issue category
- Complaint description
- Order date
- Ticket ID
- Priority
- Status

Ticket status is initialized as Open.

## 6. Email Automation

Both routes use customized HTML email templates.

The email content includes customer details, ticket ID, order ID, priority and ticket status.

## 7. Expected Outcome

The architecture provides an automated process for complaint registration, ticket classification, tracking and customer notification without requiring custom code.
