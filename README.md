# Outreach Pipeline: Public contact discovery and email follow-ups

An outreach pipeline that finds relevant contacts in public sources, qualifies them with Claude, and follows up by email.

> The source code is private. The client is anonymized and all example data is fictional.

## The problem

Outreach starts with scattered public information and continues across a CRM and an inbox. Each contact needs a usable email address, a duplicate check, and a record of what happened before any follow-up goes out.

## How it works

1. **Collect and deduplicate.** Gather contacts from public sources and check for duplicates as records and email addresses are saved.
2. **Find email addresses.** Look for a publicly listed address and save the page where it was found.
3. **Qualify with Claude.** Evaluate contacts with the Claude API before making them eligible for outreach.
4. **Check the CRM.** Skip existing contacts and register new ones before the first email.
5. **Send and track follow-ups.** Send a multi-step sequence over SMTP and check the inbox over IMAP. Recorded replies, opt-outs, and permanent bounces stop further follow-ups.
6. **Report activity.** Store contact and outreach history in SQLite and provide an HTML report and CSV exports.

## Architecture

```mermaid
flowchart LR
    CRON[Linux cron] --> INBOX[Check inbox]
    INBOX --> COLLECT[Collect public contacts]
    COLLECT --> DEDUP[Deduplicate locally]
    DEDUP --> EMAIL[Find public email]
    EMAIL --> QUALIFY[Qualify with Claude]
    QUALIFY --> CRM[Check CRM before first email]
    CRM --> SEND[Send eligible emails]
    INBOX --> STATE[(SQLite)]
    STATE --> SEND
    SEND --> STATE
    STATE --> REPORT[HTML report and CSV exports]
```

## Tech stack

- **Python** for the pipeline
- **SQLite** for contact state and outreach history
- **Claude API** for qualification
- **SMTP and IMAP** for sending and inbox checks
- **Linux and cron** for scheduled runs

## Highlights

- **Email preview.** Renders outgoing emails without sending them and can still save lead and inbox updates.
- **Run lock.** Prevents overlapping runs.
- **Linux installer.** Sets up the Python environment, initializes the database, and offers cron setup.
- **Automated tests.** 80 tests passed locally, including coverage for deduplication, CRM checks, email previews, and inbox handling.

[Back to profile](https://github.com/Ernesto-9)
