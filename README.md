# Contractor Lead Recovery Automation

## Project Overview
A business automation system designed to help
home service contractors capture inquiries,
manage potential customers, and automate
customer follow-ups.

## Business Problem
Contractors may lose potential customers due
to delayed responses and inconsistent follow-ups.

## Technology Stack
- Tally
- Make
- Google Sheets
- Python (planned)
- REST APIs and Webhooks

## Development Roadmap
- [ ] Lead intake automation
- [ ] Automated customer confirmation
- [ ] Business owner notifications
- [ ] Lead status management
- [ ] Automated follow-up sequences
- [ ] Reporting dashboard
- [ ] Error handling and security
- [ ] Customer onboarding
- [ ] Commercial deployment

## Version 0.1
Initial prototype for automatically collecting
customer inquiries and storing structured
lead information.

## Project Status
In development. Not ready for production use.

-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Version 0.2 - Automated Communication

### Implemented Features
- Automated customer inquiry collection
- Structured lead storage in Google Sheets
- Automated business owner notifications
- Personalized customer confirmation emails
- Dynamic data mapping
- Gmail integration using OAuth

### Workflow
Tally -> Google Sheets -> Gmail (Owner)
      -> Gmail (Customer)

### Testing
- Successful form submissions
- Dynamic email personalization
- Optional field handling
- Multiple lead processing
- Automatic scenario execution
- Recipient validation

### Known Limitations
- No automated lead follow-up system
- No duplicate submission protection
- Limited error handling
- No customer reply detection
- No reporting dashboard
- Single-business configuration

- ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Version 0.3 - Lead Management System

### Implemented Features
- Customer lifecycle management
- Structured lead status tracking
- Follow-up permission tracking
- Customer reply status tracking
- Follow-up date scheduling
- Dynamic follow-up eligibility queue
- Conditional business logic

### Follow-Up Eligibility
A lead is eligible for review only when:
- A valid lead record exists
- An email address is present
- The lead status is Estimate Sent
- The follow-up date is valid and due
- No automated reminders have been sent
- Follow-up permission is Approved
- Reply status is Awaiting Reply

### Architecture
Tally
  -> Make
  -> Google Sheets Lead Database
  -> Automated Gmail Notifications

Google Sheets Lead Database
  -> Conditional Filtering
  -> Follow-Up Queue

### Known Limitations
- Follow-up messages are not sent automatically
- Customer replies are tracked manually
- Permission management is manual
- Lead status updates are manual
- Duplicate protection is not implemented
- Reporting dashboard is not implemented

### Status
Development prototype.
Not ready for commercial deployment.

### Status
Development prototype.
Not ready for commercial deployment.
