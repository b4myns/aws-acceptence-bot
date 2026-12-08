# AWS Cloud Club certificate sender

This script walks through the certificate folder's team subfolders in order. For each certificate file, it matches the filename to a member in the first tab of a Google Sheet, gets that member's email, sends the certificate as an attachment, and then moves on to the next file.

## Sheet and certificate format

- The first row must contain a `Name` (or `Full Name`) column and an `Email` column.
- Save each certificate as a PDF, PNG, JPG, or JPEG whose filename (without its extension) matches the member's name. For example, `BEDDIAF_yakoub_moussa.png` matches `Beddiaf Yakoub Moussa` in the sheet. Matching ignores capitalization, spaces, underscores, other punctuation, and accents.
- You can put certificates in team subfolders under `certificates/`; the folder names do not need to match anything in the sheet.
- The script creates a `Certificate Status` column if needed and marks successful sends as `SENT`, so rerunning it skips those members.
- The console reports the folder/file being processed, the matched member and email, attachment details, skips/errors, and a final summary.

## Setup

1. Install Python 3.10 or newer.
2. Install dependencies: `python -m pip install -r requirements.txt`.
3. Copy `.env.example` to `.env` and fill in the Google Sheets and SMTP settings. `CERTIFICATES_DIR` defaults to `~/Desktop/zertifikat club`; change it if your folder is elsewhere.
4. Place the Google service account JSON at the path in `GOOGLE_CREDENTIALS_FILE` (default: `credentials.json`). Share the spreadsheet with the service account email from that JSON file.
5. Run `python send_aws_acceptances_auto_discord.py`.

`.env` and `credentials.json` are excluded by `.gitignore`; never commit them. Do not put secrets in source code or issue comments.