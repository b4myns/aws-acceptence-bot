# AWS Cloud Club Discord invite sender

This script reads member names and email addresses from the first worksheet, creates a personal Discord invite, and emails it to each member. By default it uses the Google Sheet specified for this sender in `.env.example`; set `SPREADSHEET_ID` in `.env` to override it.

## Sheet format

- The first row must have a `Name` (or `Full Name`) column and an `Email` column.
- The script adds `Discord Invite`, `Discord Invite Expires`, and `Discord Status` columns if they are missing.
- Each invite is limited to one use and expires after seven days. The invite URL and expiration are saved before the email is sent so an unsent invitation can be retried.
- Successful sends are marked `SENT`; rows already marked `SENT` or `ENVOYÉ` are skipped.

## Setup

1. Install Python 3.10 or newer.
2. Install dependencies: `python -m pip install -r requirements.txt`.
3. Copy `.env.example` to `.env` (or update your existing `.env`) and set your Discord bot token, SMTP sender email, and Gmail app password.
4. Create your Discord server and invite the bot. Set `DISCORD_CHANNEL_ID` to a channel in that server where the bot can create invites. The bot needs permission to create instant invites.
5. Place the Google service-account JSON at the path in `GOOGLE_CREDENTIALS_FILE` (default: `credentials.json`) and share the spreadsheet with the service-account email from that JSON file.
6. Run `python send_aws_acceptances_auto_discord.py`.

`.env` and `credentials.json` are excluded by `.gitignore`; never commit them. Do not put secrets in source code or issue comments.
