# TEMP NOVA

A dark-themed temporary inbox frontend using the Mail.tm public API directly from the browser.

## Run locally
Open `index.html` in a modern browser, or serve this folder with any static file server.

## Deploy on Render
1. Create a GitHub repository and upload `index.html` and `README.md`.
2. In Render choose **New + → Static Site** and connect the repository.
3. Set **Build Command** to blank (or leave the default if Render accepts it).
4. Set **Publish Directory** to `.`.
5. Deploy. Render will provide a free `onrender.com` URL.

## Email API
This project calls `https://api.mail.tm` directly from the browser. It intentionally does not proxy or mirror the Mail.tm API. Mail.tm's terms require attribution and prohibit proxying/reselling; see https://docs.mail.tm/.
The inbox session is kept only in JavaScript memory for this tab. Refreshing/closing the tab loses access to that generated inbox from this UI.

## Ads
The two advertisement placeholders are empty. Only an authorized account holder should add ad-network code after checking that network's current publisher terms and site policies. Do not paste untrusted scripts.

## Important
- Public temporary inboxes are not private or suitable for sensitive information.
- Third-party sites may block disposable email domains.
- The upstream API controls domain availability, rate limits, and uptime.
- This is a starter project, not a production-grade mail service.
