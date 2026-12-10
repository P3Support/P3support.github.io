# SafePilot P3 support page

A self-service support page with the same question flow as the WhatsApp bot. Customers need no account: they open the page, tap through the questions and download the right PDF. If the issue is not solved, the page opens their email app with a message to safepilotp3@trelleborg.com, including the topic, vessel name and IMO number.

## Files

- `index.html` — the page (all text, flow and settings are inside)
- `files/` — the logo and the PDFs that are downloaded directly from the page
- The installation manual and SafeCaptain User Guide open from safepilot.eu.

## Publish for free on GitHub Pages

1. Sign in at github.com (create a free account if needed).
2. Click **New repository**, name it e.g. `safepilot-support`, set it to **Public**, and create it.
3. Click **uploading an existing file**, drag in `index.html`, `README.md` and the `files` folder, then click **Commit changes**.
4. Go to **Settings → Pages**. Under *Branch*, choose `main` and `/ (root)`, then **Save**.
5. After about a minute the page is live at `https://YOUR-USERNAME.github.io/safepilot-support/`.

## Direct links to a topic

Add the topic after `#`, for example `.../#signal` opens Signal loss directly. Topics: `license`, `hardware`, `install`, `renew`, `chart`, `safecaptain`, `other`, `signal`, `fault`. Useful for a QR code on the unit.

## Settings (top of the script in `index.html`)

- `SUPPORT_EMAIL` — where customer messages go.
- `WHATSAPP_NUMBER` — optional; when filled in (e.g. `4512345678`), a "Send on WhatsApp" button appears next to the email button.
- `HOURS` — business hours shown to customers (Monday–Friday, 08:00–17:00 Danish time).
