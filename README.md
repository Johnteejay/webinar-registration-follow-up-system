# Webinar Registration Follow-Up System

A CRM and marketing automation workflow that carries a webinar registrant
from sign up to attendance to a booked conversation, with every step logged
on one contact timeline so no interested person is left without a next step.

## Overview

Coaches, consultants and service businesses run webinars and live trainings
to turn attention into enquiries. Registrations alone do not create clients.
This repository documents the follow-up system that sits around the webinar:

- Capture the registration and create or update the CRM contact
- Confirm the seat straight away with joining details and a calendar hold
- Send a short reminder sequence before the session
- Separate attendees from no shows after the session
- Send the replay and a clear next step to each group
- Invite engaged attendees to book a discovery call
- Stop promotional messages as soon as a call is booked

All names, addresses and identifiers in this repository are example
placeholders (for example `hello@example-business.com`,
`example-business.com/webinar`).

## Structure

```text
webinar-registration-follow-up-system/
  README.md
  docs/
    architecture.md        Components and event flow
    security.md            Consent, privacy and data controls
  workflows/
    registration-flow.md   Step by step workflow specification
```

## Workflow / Architecture

```text
Registration page or form
    |
    v
CRM contact created or updated, tag applied for the session
    |
    +--> Confirmation email with joining link and calendar hold
    +--> Reminder sequence: 24 hours, 1 hour, 10 minutes before
    |
    v
Live session on the webinar platform
    |
    v
Attendance import: attended, stayed to the offer, no show
    |
    +--> Attendees: replay, key resources, booking invitation
    +--> No shows: replay with a shorter window, second invitation
    |
    v
Booking page: discovery call booked, sequence stops,
owner notified, preparation questions sent
```

Key design decisions:

- **One contact, one timeline.** Registration, reminders, attendance and
  booking all write to the same CRM record, so the owner can see the full
  story before a call.
- **Behaviour based branching.** Attendees and no shows receive different
  follow-up, and people who click the booking link but do not book get one
  gentle reminder rather than the full sequence again.
- **Suppression rules.** Anyone who books, unsubscribes or replies asking to
  stop leaves the sequence immediately.
- **Capacity aware.** When seats or call slots fill, the form switches to a
  waitlist message instead of overbooking.

## Implementation Notes

- Registration can start on a landing page, a CRM form or the webinar
  platform itself, as long as each registration fires a webhook or syncs to
  the CRM in near real time.
- Use session level tags or a custom object so repeat registrants keep a
  clean history across multiple webinars.
- Reminder copy stays short, names the topic and the start time in the
  registrant time zone, and repeats the joining link in every message.
- Track each stage separately: registrations, attendance rate, replay views,
  booking page visits and calls booked. Stage level tracking shows where
  people drop off instead of hiding it in one total.
- Keep the booking step to one page with a small number of qualifying
  questions, and send those answers to the CRM before the call.

## Security Considerations

- Store webinar, email and CRM API credentials in a secrets manager or
  environment variables, never in this repository or in workflow exports.
- Verify webhook signatures from the registration and webinar platforms
  before acting on an event.
- Collect only the fields needed for the session and the follow-up, and
  record the consent basis on the contact record.
- Honour unsubscribe and opt out requests across every sequence, and keep
  suppression lists synced between the email tool and the CRM.
- Use example placeholders in documentation and screenshots. Never commit
  real registrant lists, email addresses or client data.

## About

**John Adetoye**: Marketing & CRM Automation | Business Growth Systems.
I help coaches, consultants and business owners turn attention into clients
and clients into growth through digital marketing, CRM automation and
connected business systems.

- Behance: https://www.behance.net/arieldigital2024
- GitHub: https://github.com/Johnteejay
