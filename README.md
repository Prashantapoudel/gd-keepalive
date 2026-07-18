# gd-keepalive

Keeps [Ghar Dahilo](https://ghar-dahilo.onrender.com) — a Nepal-first travel
platform — warm on Render's free tier.

Free-tier services sleep after ~15 minutes of no traffic, so the next visitor
waits ~50 seconds for a cold start. The workflow here pings the public stats
endpoint every 10 minutes so first-time visitors always get a fast load.

- Public repo on purpose: GitHub Actions minutes are **unlimited for public
  repos**, so this costs $0 forever.
- Render free tier grants 750 instance-hours/month; one always-warm service
  uses ~730, which fits with room to spare.
- Nothing secret here — the URL is the live public site.
