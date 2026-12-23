# AgentRail Reddit dashboard

Private dashboard for AgentRail's Reddit work: posts, analytics and tracking, and qualified leads with their outreach status.

Private repo. Do not make it public and do not enable GitHub Pages, because Pages sites are publicly reachable.

## Open it

Open `index.html` directly in a browser (double-click works, `file://`). There is no build step. It also works when served over HTTP, for example `python3 -m http.server` in this folder.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The dashboard: Overview, Reddit Posts, Analytics & Tracking, Qualified Leads & Outreach. Vanilla HTML/CSS/JS; Chart.js loads from a CDN, and a table is shown instead if the CDN is unavailable. |
| `data.json` | All dashboard data. This is the source of truth for daily updates. |
| `data.js` | Mirror of `data.json` as `window.AGENTRAIL_DATA = {...}`. Lets `index.html` load data from `file://` without CORS errors. Keep it identical to `data.json`. |
| `README.md` | This file. |

## Data structure

```jsonc
{
  "meta": {
    "last_updated": "2026-12-23T11:25:00+05:30",
    "last_updated_label": "11:25 AM IST, Dec 23, 2026",   // shown in the header and KPI card
    "data_status": "awaiting_data",                          // set to "active" once real data is in
    "update_log": [ { "date": "YYYY-MM-DD", "time_ist": "h:mm AM IST", "summary": "..." } ]
  },
  "client": { ... AgentRail context ... },
  "statuses": { "post": [...], "lead": ["Identified", "Reached Out", "Replied", "Call Booked", "Closed", "Not Interested"] },
  "posts": [
    { "id": "p1", "date": "YYYY-MM-DD", "time_ist": "h:mm AM IST", "title": "...", "subreddit": "r/...",
      "url": "https://www.reddit.com/...", "author": "u/...", "type": "Post" | "Comment", "topic": "...",
      "status": "Live", "upvotes": 0, "comments": 0, "views": 0, "clicks": 0, "utm_campaign": "...", "notes": "..." }
  ],
  "analytics": {
    "daily":     [ { "date": "YYYY-MM-DD", "views": 0, "upvotes": 0, "comments": 0, "clicks": 0, "signups": 0 } ],
    "utm":       [ { "campaign": "...", "source": "reddit", "medium": "...", "post_id": "p1", "clicks": 0, "conversions": 0, "notes": "..." } ],
    "referrals": [ { "source": "reddit.com", "sessions": 0, "conversions": 0, "notes": "..." } ]
  },
  "leads": [
    { "id": "l1", "handle": "u/...", "name": "...", "company": "...", "context": "...",
      "source_post_id": "p1", "source_subreddit": "r/...", "channel": "DM" | "Comment" | "Email" | "...",
      "status": "Reached Out", "qualified": true, "reached_out_date": "YYYY-MM-DD", "last_touch": "YYYY-MM-DD", "notes": "..." }
  ]
}
```

Only real, supplied numbers go in. Leave a metric out (or `null`) if it is unknown; the dashboard shows "—" rather than guessing. Empty sections show "Awaiting data".

How the KPIs are calculated:
- Total views: sum of `analytics.daily[].views`, or the sum of post views if there are no daily rows.
- Upvotes and comments: summed from posts, or from daily rows if there are no posts.
- Clicks: summed from daily rows, else posts, else UTM rows.
- Qualified leads reached out: qualified leads (`qualified` is not `false`) that have a `reached_out_date` or a status past Identified.
- Reply rate: leads at Replied, Call Booked or Closed, divided by leads reached out.
- Conversion rate: Closed leads divided by leads reached out.

## Daily updates

1. Add or update posts in `posts`, daily numbers in `analytics.daily`, UTM/referral rows, and leads (new leads, or status and `last_touch` changes on existing ones).
2. Update `meta.last_updated` and `meta.last_updated_label` to the current IST time, and add an entry to `meta.update_log`.
3. Regenerate `data.js` from `data.json`:
   ```bash
   python3 -c "import json; d=json.load(open('data.json')); open('data.js','w').write('// Auto-generated mirror of data.json. Keep both files in sync.\nwindow.AGENTRAIL_DATA = '+json.dumps(d, indent=2)+';\n')"
   python3 -m json.tool data.json > /dev/null && node -c data.js
   ```
4. Open `index.html` to check, then commit and push.

Current state: created Dec 23, 2026, 11:25 AM IST. No AgentRail Reddit posts, analytics or leads had been shared yet, so every tracking section is empty and marked "Awaiting data".
