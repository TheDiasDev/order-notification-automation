# Order Notification Automation

An automated order processing and email notification system built with n8n, Google Forms, Google Sheets, and Gmail API.

Designed to reduce manual work, improve operational reliability, and recover failed email notifications automatically.

## Business Problem

Manual order processing can lead to:

- Delayed customer confirmations.
- Repetitive administrative tasks.
- Missing or duplicate notifications.
- Limited visibility into processing failures.
- Manual intervention when external services become unavailable.

## Solution

This project implements two integrated automation workflows responsible for processing customer orders, sending email confirmations, tracking execution results, and recovering failed notifications.

## Key Features

- Automated order collection through Google Forms.
- Google Sheets integration.
- Personalized email confirmations.
- Order processing and execution logging.
- Automatic error handling.
- Scheduled recovery of failed notifications.
- Controlled retry attempts.
- Permanent failure classification.
- Execution traceability.

## System Architecture

### Workflow 1 — Order Notification Automation

Responsible for processing incoming customer orders and sending confirmation emails.

### Workflow 2 — Order Recovery Automation

Responsible for recovering failed notifications.

The recovery workflow runs every 15 minutes, retrieves failed orders, checks the retry limit, and attempts to resend confirmation emails.

Orders that reach the maximum of three attempts are classified as permanent failures.

## Processing Status

| Status | Description |
|---|---|
| SUCCESS | Email notification successfully sent. |
| FAILED | Notification failed and is eligible for recovery, subject to the retry limit. |
| PERMANENT_FAILURE | Maximum number of attempts reached. |

## Technology Stack

- n8n — Workflow automation
- Google Forms — Order collection
- Google Sheets API — Data storage and processing logs
- Gmail API — Automated email delivery
- Google Cloud — OAuth 2.0 authentication
- Self-hosted VPS — Automation infrastructure
- JSON — Workflow configuration

## Error Handling and Recovery

The system was tested against real Gmail API rate-limit errors (HTTP 429).

The recovery workflow successfully demonstrated:

- Detection and registration of failed email requests.
- Retry attempt tracking.
- Successful email delivery after service availability was restored.
- Permanent failure classification after reaching the retry limit.
- Processing log updates with timestamps and execution IDs.

## Business Value

- Reduced manual administrative work.
- Improved customer communication.
- Increased visibility into operational failures.
- Automated recovery from temporary service interruptions.
- Improved process traceability.
  
## Setup and Security

The published workflow files contain no personal credentials, private spreadsheet IDs, or personal email addresses.

To run these workflows:

1. Import both JSON files into n8n.
2. Configure your Google Sheets and Gmail credentials.
3. Configure your spreadsheet and matching column headers.
4. Replace the placeholder email address.
5. Test both workflows before activating them.

## Project Status

Functional portfolio project with core workflows implemented and tested in a self-hosted n8n environment.

## Author

**TheDiasDev**

Business Process Automation | API Integration | n8n Workflow Development
