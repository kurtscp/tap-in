<h1 align="center">Tap In</h1>

<p align="center">Event registration with QR check-in — built entirely on Google's free tier.</p>

<p align="center">
  <a href="https://docs.google.com/spreadsheets/d/1kGzy95AEUvQ73FOAfCtrKwNtTnZJvNEAGq4t-evTe8c/edit?usp=sharing"><strong>📊 Sample Sheet</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://docs.google.com/forms/d/e/1FAIpQLSfvtibAtW6cQ5GJm_fjTQHBRFtEdYHy1EMP3735yv2tBtV4gQ/viewform"><strong>📝 Sample Form</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="https://script.google.com/macros/s/AKfycbytop_72CF-Zy59-yknOEK_XcpGuU-LVIDkYZjaZSy--wzJ1AfXrkzvh87Q4SPL1DOK/exec"><strong>📱 Live Scanner</strong></a>
</p>

---

## What it does

A Google Form collects registrations into a Sheet. Apps Script gives each attendee a secret `AttendeeID`, renders a QR, and emails it. An operator scans the QR on a phone to check the attendee in — writing back to the same Sheet.

- **No paid services** — Forms, Sheets, Drive, Gmail, Apps Script only.
- **Private by design** — the QR contains only the `AttendeeID`; no name or email.
- **Fast check-in** — photograph the QR with a phone camera; no app install.
- **Duplicate-safe** — re-scanning shows "already checked in" and keeps the first time.

---

## Outputs for review

| Output | Link |
|---|---|
| Sample Google Sheet (`Registrations` tab, columns A–J) | [Open Sheet](https://docs.google.com/spreadsheets/d/1kGzy95AEUvQ73FOAfCtrKwNtTnZJvNEAGq4t-evTe8c/edit?usp=sharing) |
| Sample Google Form (4 questions) | [Open Form](https://docs.google.com/forms/d/e/1FAIpQLSfvtibAtW6cQ5GJm_fjTQHBRFtEdYHy1EMP3735yv2tBtV4gQ/viewform) |
| Deployed scanner web app | [Open Scanner](https://script.google.com/macros/s/AKfycbytop_72CF-Zy59-yknOEK_XcpGuU-LVIDkYZjaZSy--wzJ1AfXrkzvh87Q4SPL1DOK/exec) |

To try the scanner: open the Form, submit a test registration, then open the Scanner link on a phone, enter the operator PIN, and photograph the QR from the ticket email.

---

## How it works

1. Form submission → row in `Registrations`: `Timestamp | FullName | Email | Organization | Contact | AttendeeID | QRUrl | EmailSent | CheckedIn | CheckInTime` (A–J).
2. `onFormSubmit` trigger → generates `AttendeeID` with `Utilities.getUuid()` (lowercased, hyphens removed, collision-checked), saves a QR PNG to Drive, emails it, sets `EmailSent`.
3. Scanner → reads the QR (ID only), sends `id + PIN` to `checkIn()`, which writes `CheckedIn` and `CheckInTime`.

`SPEC.md` has the full data contract, rules, and test steps.

---

## Developer setup

**Prerequisites:** Google account, Git, code editor.

```bash
git clone https://github.com/kurtscp/tap-in.git
cd tap-in
```

1. Open the Sheet → **Extensions → Apps Script**. Copy the repo files into the matching Apps Script files (`Config.gs`, `Code.gs`, `QRCode.gs`, `Email.gs`, `template.html`, `doGet.gs`, `index.html`).
2. **Create a Google Drive folder** for QR images, share it as **Anyone with the link can view**, and put its ID in `Config.gs` → `DRIVE_FOLDER_ID`. The account running the trigger must own or be able to write to this folder.
3. Set `EVENT_TIMEZONE` and leave `SENDER_ALIAS = "PASTE_LATER"` in the repo. Put the real verified Gmail alias only in the live `Config.gs`.
4. In Script Properties, add `SCANNER_PIN`. Never commit it.
5. Add the installable trigger: `onFormSubmit` → **From spreadsheet → On form submit** (must be installed by the account that owns the alias).
6. Deploy: **Deploy → New deployment → Web app**, Execute as **Me**, Who has access **Anyone**. Copy the `/exec` URL.

After changing repo files, paste them into Apps Script again and redeploy a **New version**.

The scanner uses a photo file input (`capture="environment"`) and vendored `jsQR`, because Apps Script's iframe blocks `getUserMedia`. Images are downscaled to 1280 px before decoding; only the ID and PIN are sent.

---

## Project structure

```text
tap-in/
├── form/        # Form questions and setup notes
├── backend/     # Config.gs, Code.gs, QRCode.gs (QR encoder)
├── email/       # Email.gs, template.html
├── scanner/     # index.html (scanner + jsQR), doGet.gs
├── docs/        # BUILD_PROMPTS.md, handoff notes, QA outputs
├── SPEC.md      # Data contract and behavior
├── AI_RULES.md  # Rules block for AI-assisted work
├── OWNERS.md    # Who can edit what
└── README.md
```

---

## Team

| Member | Task | Folder |
|---|---|---|
| JM (M1) | Registration Form | `/form` |
| Ching (M2) | ID + QR backend | `/backend` |
| Chezter (M3) | Email | `/email` |
| Ali (M4) | Scanner | `/scanner` |
| Kurt (M5) | Lead / QA | `/docs` |

`OWNERS.md` and `docs/BUILD_PROMPTS.md` cover permissions, prompts, and handoffs.
