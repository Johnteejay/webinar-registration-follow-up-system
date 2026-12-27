# Architecture

## Components

- Registration surface: landing page, CRM form or webinar platform form.
- CRM: contact records, tags, timeline activity, tasks and booking status.
- Email and messaging: confirmation, reminders, replay and booking invites.
- Webinar platform: session delivery and attendance reporting.
- Booking page: discovery call scheduling with qualifying questions.
- Automation layer: CRM workflow builder or a small webhook service joining
  the pieces together.

## Event Flow

1. Registration submitted. The automation validates the payload, upserts the
   contact and applies a session tag such as `webinar-example-topic`.
2. Confirmation sent with the joining link and a calendar hold.
3. Reminder jobs scheduled relative to the session start time.
4. Session ends. Attendance data is imported and matched to contacts.
5. Branching follow-up starts for attendees and no shows.
6. A booking event closes the sequence and creates a preparation task.

## Data Model Notes

- Contact fields: name, email, time zone, consent status, source campaign.
- Session fields: topic, start time, joining link, replay link, replay expiry.
- Activity events: registered, reminded, attended, replay viewed,
  booking page visited, call booked.

## Failure Handling

- Duplicate registrations for the same session are merged, not duplicated.
- Failed reminder sends are logged on the timeline and retried once.
- Attendance rows that cannot be matched are queued for manual review
  instead of creating orphan contacts.
