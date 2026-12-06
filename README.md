# Job Hunt Toolkit — website

Static site for Job Hunt Toolkit: one-on-one job search coaching
(resume rewrites, targeting and interview prep). No build step.
Hosted on GitHub Pages from the `main` branch.

## Files

- `index.html` — the coaching sales page. Its one job is to get a free
  resume teardown booked.
- `extension.html` — the free Chrome extension (Easy Apply Assistant). Kept
  off the sales page on purpose; it ends with a link back to the coaching.
- `terms.html` — coaching terms (payment, refunds, the interview promise).
- `privacy.html` — the extension's privacy policy (linked from the Chrome
  Web Store listing; keep the URL stable).
- `images/og.png` — the picture shown when the link is shared.

## Things you edit

- **Booking link:** `BOOKING_URL` in the script at the bottom of
  `index.html` and `extension.html`. Every booking button uses it.
- **Prices:** the `#pricing` section of `index.html`, marked
  `EDIT PRICES HERE`. The founding price also appears in the
  "Founding clients" box in `#proof`.
- **Email address:** search for `bradgetsjobs@gmail.com` in `index.html`.
- **Client results:** uncomment the `CLIENT RESULTS` block in `#proof`
  once founding clients finish. Real results only, with permission.
- **Analytics:** paste your snippet where `ANALYTICS SNIPPET GOES HERE`
  appears in both pages. Nothing is measured until you do.
- **Domain:** if you move to a custom domain, update the `canonical`,
  `og:url` and `og:image` addresses at the top of both pages.

Extension source: https://github.com/wolfeypackey/LinkedIn-Easy-Apply-Bot
