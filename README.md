# SRKC Mega Hedge Convention 2026 Volunteer Website

Files: `index.html`, `srkc-logo.png`, `Code.gs`, and this README.

## Connect to the existing Google Sheet
1. Open the existing response spreadsheet and choose **Extensions → Apps Script**. This must be the Apps Script project bound to the spreadsheet containing `Form Responses 1`.
2. Back up the current script before changing anything.
3. Replace the project code with this `Code.gs` and save.
4. Run `checkVolunteerSheetSetup` once and authorize the requested Google permissions.
5. In Apps Script → **Triggers**, confirm `sendVolunteerBadge` is configured for **From spreadsheet → On form submit**. If missing, create that trigger. This preserves Google Form submissions.
6. Deploy → **New deployment** → **Web app**. Set **Execute as: Me** and **Who has access: Anyone**. Deploy and copy the URL ending in `/exec`.

## Connect the website
1. Open `index.html` in a text editor.
2. Replace `PASTE_YOUR_GOOGLE_APPS_SCRIPT_WEB_APP_URL_HERE` with the deployed `/exec` URL, keeping the quotation marks.
3. Save and upload the updated `index.html` to the root of the GitHub repository, replacing the old file. Commit changes. GitHub Pages will republish automatically.

## Test before launch
Submit one test using an email address you can access. Check `Form Responses 1` for the new row and Badge Number, then check Gmail for the PDF badge. Check spam if necessary. Do not announce registration until this succeeds.

## Notes
- Website fields now align with the existing spreadsheet columns. Church Branch, Preferred Volunteer Role, Days Available to Serve, and Emergency Contact details are optional on the website.
- Both `Email Address` and `Email address` columns are populated with the same email because both exist in the supplied header row.
- Website submissions call the badge generator directly; they do not trigger the Google Forms submit event. The existing Google Form trigger remains in place for Google Form submissions.
- The badge QR points to `https://jeremiahuforo.github.io/srkc-mega-hedge-volunteers/`.
- Keep the spreadsheet private. The browser uses `no-cors`, so it cannot read the Apps Script response. Confirm the test row and badge email manually.
