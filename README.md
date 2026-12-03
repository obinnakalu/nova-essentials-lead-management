# nova-essentials-lead-management
An automated customer inquiry and lead management system built with Zapier, Google Forms, Google Sheets, and Gmail.
# Nova Essentials – Automated Lead Management System

## Project Overview

The Nova Essentials Automated Lead Management System is a business workflow automation project built with Zapier. It automates the process of collecting customer inquiries, recording customer information, and sending email notifications.

The goal is to reduce manual data entry, improve inquiry management, and ensure customers receive confirmation after submitting an inquiry.

## Problem Statement

Businesses often receive customer inquiries through different channels and may have to manually record customer details, respond to customers, and notify the relevant team members.

This process can be time-consuming and may result in missed inquiries or delayed responses.

This project demonstrates how workflow automation can simplify the process.

## Project Objectives

- Automate the collection of customer inquiries.
- Store customer information in Google Sheets.
- Send automatic confirmation emails to customers.
- Notify the business owner when a new inquiry is received.
- Maintain an organized record of incoming leads.

## Tools and Technologies

- **Zapier:** Workflow automation and integration.
- **Google Forms:** Customer inquiry collection.
- **Google Sheets:** Lead database and record management.
- **Gmail:** Automated customer confirmations and business notifications.

## Workflow Architecture

1. A customer submits an inquiry through Google Forms.
2. Zapier detects the new form response.
3. Customer information is automatically added to Google Sheets.
4. Gmail sends a confirmation email to the customer.
5. Gmail sends a notification containing the inquiry details to the business owner.

## Lead Database Structure

The Google Sheets database contains the following fields:

| Field | Description |
|---|---|
| Timestamp | Date and time of inquiry |
| Full Name | Customer's name |
| Email | Customer's email address |
| Phone Number | Customer's phone number |
| Product | Product the customer is interested in |
| Inquiry Type | Category of inquiry |
| Message | Additional customer message |
| Lead Status | Initial status of the lead |

## Implementation

The workflow was created in Zapier using a series of connected application steps.

**Trigger:** Google Forms – New Form Response

**Action 1:** Google Sheets – Create Spreadsheet Row

**Action 2:** Gmail – Send Customer Confirmation Email

**Action 3:** Gmail – Send Business Owner Notification

Dynamic fields from the Google Forms response were mapped to the corresponding Google Sheets columns and email templates.

## Testing and Results

The workflow was tested using sample customer inquiries.

The tests confirmed that:

- Form submissions trigger the Zap.
- Customer information is recorded in Google Sheets.
- Customers receive automated confirmation emails.
- The business owner receives new inquiry notifications.

## Skills Demonstrated

- Workflow automation
- No-code automation with Zapier
- Application integration
- Google Forms and Google Sheets
- Gmail automation
- Data collection and organization
- Workflow testing and troubleshooting

## Future Improvements

- Add automatic lead categorization.
- Introduce AI-powered inquiry classification.
- Add follow-up reminders for unanswered inquiries.
- Create a dashboard for monitoring incoming leads.

## Project Status

Completed – Functional workflow tested successfully.

