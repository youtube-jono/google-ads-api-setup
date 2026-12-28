# Google Ads API Setup

This repo does one job: connect Claude Code to the owner's Google Ads account. The command is `/api-setup`.

- "Read credentials.json and connect me to Google Ads", or any version of it, IS `/api-setup`. Open `.claude/commands/api-setup.md` and follow it from the top.
- Always run the scripts in `code/` before writing a new one.
- Never print a client secret or a refresh token, and never ask the owner to paste one into chat. Write them to `.env` yourself.
- `.env` missing? `cp .env.example .env` and carry on. Packages missing? `python3 -m pip install -r requirements.txt`. If pip refuses with "externally-managed-environment", make a virtual environment first (`python3 -m venv .venv`, then `source .venv/bin/activate`). Screenshots need `python3 -m playwright install chromium` once.
- Once connected, anything created in the Google Ads account is created PAUSED, and nothing is changed without the owner's yes.

## My setup
<!-- /api-setup records the account, the Cloud project, the access level, the domain and the dates here -->
