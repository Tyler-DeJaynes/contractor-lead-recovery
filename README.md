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
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
## Version 0.4 - Automated Lead Recovery

### Implemented Features
- Independent follow-up automation scenario
- Google Sheets customer record searches
- Multi-condition eligibility filtering
- Date and time comparisons
- Dynamic spreadsheet cell mapping
- Personalized estimate follow-up emails
- Follow-up count tracking
- Delivery status tracking
- Delivery timestamp logging
- Basic duplicate-send prevention

### Follow-Up Workflow
Google Sheets - Search Rows
  -> Date Eligibility Filter
  -> Tools - Set Variable
  -> Reserve Follow-Up (Sending)
  -> Gmail - Send Email
  -> Update Follow-Up Count
  -> Record Timestamp
  -> Mark Delivery as Sent

### Safety Controls
- Restricted to designated test lead
- Restricted to controlled test email
- Follow-up permission verification
- Lead and reply status verification
- Follow-up date verification
- Delivery state verification
- Maximum one reminder per lead
- Automatic scheduling disabled

### Known Limitations
- Reply detection is manual
- Opt-out tracking is manual
- Only one automated reminder
- No automated estimate scheduling
- No atomic record locking
- No guaranteed exactly-once delivery
- Incomplete error recovery
- Single-business configuration

### Status
Development prototype.
Controlled email testing only.
Not ready for commercial deployment.
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### Troubleshooting 
- Incorrect Timestamp Time Zone

**Issue:**
Follow-up timestamps were recorded in UTC instead
of Central Time, despite specifying America/Chicago.

**Suspected Root Cause:**
Leading whitespace in the formatDate() time zone
argument caused incorrect time zone handling.

**Troubleshooting Process:**
- Verified Google Sheets formatting.
- Inspected Make module configuration.
- Checked organization time zone settings.
- Isolated the function using a Tools module.
- Removed unnecessary whitespace.

**Resolution:**
formatDate(now;YYYY-MM-DDTHH:mm:ssZ;America/Chicago)

**Lesson Learned:**
Function argument formatting and input validation
are important for reliable automation workflows.
