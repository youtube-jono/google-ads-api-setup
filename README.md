# Google Ads API Setup

Connect Claude Code to your Google Ads account with one command: `/api-setup`.

```
git clone https://github.com/youtube-jono/google-ads-api-setup.git
cd google-ads-api-setup
claude
/api-setup
```

## What it does

1. Walks you through the Google Cloud project, one click at a time
2. Gets you Explorer access, then Basic access
3. Reads your `credentials.json`, signs you in and saves your keys in `.env`
4. Finds your Google Ads account and tests the connection
5. Checks your website for what Google wants to see. No website yet? It builds a simple four-page one with you and puts it on your domain

**Already downloaded `credentials.json`?** Drag it into this folder and say: "please read credentials.json and connect me into Google Ads".

**Publish your OAuth app.** If it stays in Testing, your login expires after 7 days. `/api-setup` checks this for you.

## What you need

- [Claude Code](https://claude.com/claude-code)
- Python 3.10 or newer
- A Google Ads account, even a brand new one
- For Basic access: a website on a domain you own. Building one here also needs Node.js 18 or newer, plus free GitHub and Vercel accounts

Your keys stay in `.env` on your computer. They are never committed, and nothing here sends them anywhere except Google.

## Want the rest?

The full free version, with the audit, keywords, campaigns and ads: [google-ads-agent](https://github.com/youtube-jono/google-ads-agent)

Questions? Join the [free community](https://jonocatliff.com/skool-free/github/google-ads-api-setup).
