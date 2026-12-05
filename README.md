# Job Hunt Toolkit — website

Static landing page for Job Hunt Toolkit: one-on-one job search coaching:
resume rewrites, targeting and interview prep.

- `index.html` is the whole site. No build step.
- Hosted on GitHub Pages from the `main` branch.
- Prices live in the `#pricing` section, marked `EDIT PRICES HERE`.
- Booking link: set `BOOKING_URL` in the script at the bottom of `index.html`
  (Calendly or similar). While empty, booking buttons go to the contact form.
- `terms.html` holds the coaching terms (payment, refunds, no outcome guarantee).
- The contact form composes an email to applybotai@gmail.com in the visitor's
  mail app. To collect submissions without relying on the visitor's email
  client, swap the form handler for a Formspree or Netlify Forms endpoint.

Extension source: https://github.com/wolfeypackey/LinkedIn-Easy-Apply-Bot
