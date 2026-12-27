# Security and Privacy

- Keep all API keys and webhook secrets in a secrets manager or environment
  variables. Rotate them on a schedule and after any staff change.
- Verify webhook signatures and reject events that fail validation.
- Record the consent basis for marketing follow-up on each contact, and
  separate essential session messages from promotional messages.
- Honour unsubscribe requests immediately and sync suppression lists between
  the email platform and the CRM.
- Limit who can export registrant lists, and log exports.
- Set a retention period for attendance and replay viewing data, then delete
  or anonymise records past that period.
- Use example placeholders such as `hello@example-business.com` in every
  document, screenshot and workflow export. Never commit real registrant
  data.
