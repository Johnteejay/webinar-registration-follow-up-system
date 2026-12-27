# Registration Flow Specification

## Trigger

A new webinar registration is received from the registration surface.

## Steps

1. Validate name, email and session identifier. Reject malformed payloads.
2. Create or update the CRM contact and apply the session tag.
3. Send the confirmation email with joining details and a calendar hold.
4. Schedule reminders at 24 hours, 1 hour and 10 minutes before start.
5. After the session, import attendance and branch:
   - Attended: replay, resources and booking invitation.
   - No show: replay with a shorter viewing window and a second invitation.
6. If the booking link is clicked without a booking, send one reminder
   after a day, then stop.
7. On booking, exit all sequences, notify the owner and send preparation
   questions.

## Exit Conditions

- Call booked
- Unsubscribed or opted out
- Replied asking to stop
- Sequence completed without engagement

## Reporting

Registrations, attendance, replay views, booking page visits and calls
booked are reported as separate stages for each session.
