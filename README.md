# Asset Request Management System (ARMS)

A ServiceNow application for managing employee asset requests through a controlled, role-based approval and delivery workflow. ARMS provides separate Employee and Administrator Service Portal experiences, automated approval routing, request visibility, and secure record access.

> **https://saigautam3.github.io/Asset-Request-Management-System/**
>  **Project type:** ServiceNow application / Service Portal  
> **Platform:** ServiceNow Personal Developer Instance (PDI)  
> **Application:** Asset Request Management System  
> **Scope:** `x_2061288_asset_0`

## Overview

Employees often need workplace assets such as laptops, desktops, monitors, peripherals, printers, and software licences. Managing these requests through informal communication can make it difficult to track approvals, ownership, and fulfilment.

ARMS centralizes the process. Employees submit and track requests, while administrators review requests, make approval decisions, and mark approved assets as delivered. ServiceNow Flow Designer automates the approval lifecycle, and role-based access controls protect request data.

## Key capabilities

### Employee workspace
- Dashboard overview of total, pending, approved, delivered, and rejected requests.
- Create an asset request with category, quantity, and business justification.
- Save a request as a draft and submit it for approval.
- View request history, search requests, filter by status, and inspect request details.
- Follow request progress through a visual lifecycle tracker.
- View clear rejected and delivered outcomes.

### Administrator workspace
- Dashboard statistics for overall request activity.
- Approval Command Center for reviewing assigned pending requests.
- Approve or reject requests through the approval workflow.
- Review approved requests awaiting fulfilment.
- Mark approved requests as delivered and record the delivery date.

### Asset categories
Laptop, Desktop, Monitor, Keyboard, Mouse, Headset, Printer, Software License, and Other. When **Other** is selected, an additional asset-name field is displayed and made mandatory.

## Workflow

```text
Employee creates request
        |
        v
      Draft
        |
        | Submit for Approval
        v
    Submitted
        |
        | Flow Designer updates status
        v
 Pending Approval
        |
        | Ask for Approval
        v
 Administrator decision
      /       \
     /         \
 Approved    Rejected
    |
    | Administrator marks delivered
    v
 Delivered
```

- Draft requests can be saved and edited by the requesting employee.
- Submission moves the request into the automated approval flow.
- The administrator approval outcome updates the request to **Approved** or **Rejected**.
- Approved requests can subsequently be marked **Delivered**, with the delivery date recorded.

## ServiceNow implementation

### Tables and data model

| Table / record | Purpose |
|---|---|
| Asset Request — `x_2061288_asset_0_asset_request` | Stores employee asset requests, request details, status, comments, and delivery information |
| `sysapproval_approver` | ServiceNow approval records used by the approval workflow |

The Asset Request table includes request number, requested by, request date, asset category, asset name (for Other), quantity, business justification, status, administrator comments, and delivery date.

### Flow Designer

**Flow:** ARMS – Asset Request Approval

1. Triggers when an Asset Request is created or updated with status **Submitted**.
2. Updates the request status to **Pending Approval**.
3. Uses **Ask For Approval** to request an administrator decision.
4. Updates the request status to **Approved** when approved.
5. Updates the request status to **Rejected** when rejected.

### Roles and access control

| Role | Responsibilities |
|---|---|
| `x_2061288_asset_0.employee` | Create requests, read own requests, and edit own requests while they are drafts |
| `x_2061288_asset_0.admin` | Review requests, make approval decisions, and manage delivery |

Access is enforced with ServiceNow ACLs, including:
- Employee read access restricted to records requested by the current user.
- Employee write access restricted to their own draft requests.
- Administrator write access for request management.
- Field-level administrator-only write access for status, administrator comments, and delivery date.
- Role checks in the application and portal experience.

## Service Portal experience

ARMS uses custom Service Portal pages and widgets with HTML, CSS, and client/server-side widget logic.

**Employee experience**
- Employee Dashboard
- New Asset Request
- My Asset Requests
- Live Request Tracker

**Administrator experience**
- Admin Dashboard
- Approval Command Center
- Pending Asset Requests review
- Approved Requests & Delivery

The interface uses a consistent light visual theme, responsive card layouts, status indicators, interactive controls, and progress visualizations.

## Validation and testing

The application was tested end-to-end across employee and administrator workflows, including:
- Saving a request as Draft.
- Submitting a request and confirming the Pending Approval transition.
- Administrator approval and rejection.
- Approved request delivery and delivery-date population.
- Employee request history and live status tracking.
- Employee restrictions on submitted or decided requests.
- Role and ACL behaviour for employee and administrator accounts.

## Technology stack

- **Platform:** ServiceNow
- **Application development:** Scoped ServiceNow application
- **Workflow automation:** Flow Designer, Ask For Approval
- **Portal UI:** Service Portal, HTML, CSS, JavaScript, AngularJS widget controllers
- **Server-side scripting:** ServiceNow JavaScript, GlideRecord / GlideRecordSecure
- **Security:** Roles, table ACLs, field-level ACLs
- **Client-side behaviour:** Client Scripts and widget client controllers

## Repository contents

```text
Asset-Request-Management-System/
├── README.md
└── index.html
```

The repository contains project documentation and a standalone HTML project showcase. The ServiceNow application itself runs on the configured ServiceNow instance; this repository does not contain an exported application update set or instance credentials.

## Important notes

- Do not publish instance credentials, passwords, access tokens, private user data, or sensitive instance URLs.
- Screenshots and exported application files can be added to this repository separately when prepared for public sharing.
- This project is a demonstration of ServiceNow application development and workflow automation; it is not a replacement for an organization's production asset-management controls.

---

**Asset Request Management System (ARMS)**  
*Request. Approve. Deliver.*
