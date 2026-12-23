# brains-follower-sync

Keep-alive scheduler for the BrainsFollower dashboard (a Cloudflare Worker hosted on Freebuff Sites).

BrainsFollower only polls Telegram, follows new signals and checks open positions when its Worker runs. Freebuff Sites has no cron setting in its deploy manifest, so this public repository runs a GitHub Actions workflow that calls the Worker's protected background endpoint about once a minute, even when no dashboard tab is open.

- **Workflow:** `.github/workflows/sync.yml`
- **Schedule:** four runs a day (00:10, 06:10, 12:10 and 18:10 UTC). Each run stays alive for 5 h 50 min and pings about once a minute. Expect a short handover gap every six hours, plus any delay GitHub adds to scheduled runs.
- **Secrets:** `SYNC_URL` (the `/api/cron` endpoint) and `SYNC_KEY` (the `CRON_KEY` secret set on the site). Both are GitHub Actions secrets and are not stored in this repository.
- **Manual run:** Actions → "BrainsFollower background sync" → Run workflow.
- **To stop it:** disable the workflow in the Actions tab, or delete this repository. The dashboard still works while its tab is open.

No application code or keys live here. The app itself lives in the Freebuff workspace.
