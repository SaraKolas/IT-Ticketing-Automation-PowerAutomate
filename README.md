# Automated IT Support Ticketing Workflow  
### Power Automate | SharePoint | Microsoft Teams | Adaptive Cards

---

## Overview

This project implements a **fully automated IT support ticketing system** using Microsoft Power Automate, SharePoint, and Microsoft Teams. It streamlines ticket creation, assignment, tracking, and resolution through interactive Adaptive Cards and automated email notifications.

---

## Objective

To eliminate manual ticket handling by:
- Automating ticket assignment and status updates
- Enabling real-time interaction via Microsoft Teams
- Sending dynamic notifications to stakeholders
- Maintaining a structured and traceable ticket lifecycle

---

## Tools & Technologies

- Microsoft Power Automate (Cloud Flows)
- SharePoint Online (List-based storage)
- Microsoft Teams (Adaptive Cards)
- Outlook (Email automation)
- JSON (Adaptive Card design)
- Expressions & Dynamic Content

---

## Workflow Breakdown

### 1. Trigger
- Flow starts when a new item is created in SharePoint
- Captures ticket details such as:
  - Ticket Number
  - Request Type
  - Assigned To
  - Priority

---

### 2. Assignment Notification
- Email sent immediately to **Assigned To**
- CC includes **Created By**
- Informs assignee to take action via Teams

---

### 3. Adaptive Card Integration (Teams)
- Interactive card sent to assigned user
- Buttons:
  - In Progress
  - Completed
  - Cancelled

---

### 4. Status Management (Switch Logic)
Based on user selection:

#### In Progress
- Updates ticket status
- Sends email to requester
- Shows "Modified On" timestamp

#### Completed
- Updates status + sets "Resolved On"
- Sends completion email to requester
- CC includes resolver

#### Cancelled
- Updates status
- Sends cancellation email to requester

---

### 5. Email Automation

| Event        | To                | CC              |
|-------------|------------------|-----------------|
| Assignment   | Assigned To       | Created By      |
| In Progress  | Created For       | Assigned To     |
| Completed    | Created For       | Assigned To     |
| Cancelled    | Created For       | Assigned To     |

---

## UI Enhancements

- Adaptive Cards with:
  - Centered title
  - Color-coded statuses
  - Structured ticket details
- Clean and readable email templates
- Consistent date formatting (IST)

---

## Key Features

- End-to-end ticket lifecycle automation
- Real-time interaction via Teams
- Dynamic email notifications
- Conditional logic using Switch & Do Until
- User-friendly UI with Adaptive Cards
- Error handling using proper expressions (`triggerBody()`)

---

## Outcome

- Reduced manual intervention in ticket handling
- Improved response time and tracking
- Clear communication between stakeholders
- Scalable low-code automation solution

---

## Screenshots

- Flow structure
  <img width="635" height="649" alt="image" src="https://github.com/user-attachments/assets/63615419-ecf3-4fd8-acd8-494b2be71942" />

- Adaptive Cards (Initial / In Progress / Final)
  <img width="540" height="444" alt="image" src="https://github.com/user-attachments/assets/4df98997-90de-4e04-bee2-d2f7277c5504" />

- Email notifications
  <img width="926" height="500" alt="image" src="https://github.com/user-attachments/assets/246f1546-7205-4fcd-a899-ef267f08689f" />
  
---

## Future Enhancements

- SLA tracking and reminders
- Dashboard using Power BI
- Ticket escalation mechanism
- Direct “View Ticket” link in emails

---

## Author

**Sara Kolas**  
Aspiring Cloud & DevOps Professional  
