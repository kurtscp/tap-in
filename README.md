# Tap In

**Event registration with QR check-in — built entirely on Google's free tier.**

Tap In collects registrations with a Google Form, writes them to a Google Sheet, gives each registration a secret `AttendeeID` and a QR code, emails the QR to the attendee, and lets operators check people in from a phone web page. Attendee PII stays in the Sheet; the QR carries only an opaque ID.

---

## 1. What the project is

No paid services. The pipeline is:

**Google Form → Google Sheet → Apps Script (ID + QR + email) → web scanner → Sheet write-back.**

| Layer | Technology |
|---|---|
| Registration | Google Forms |
| Data store | Google Sheets (tab `Registrations`) |
| Backend / automation | Google Apps Script (`.gs`) |
| ID generation | `Utilities.getUuid()` |
| QR rendering | Vendored pure-JS QR encoder in `/backend` (no third-party QR website) |
| QR storage | Google Drive folder shared as "Anyone with the link can view" |
| Email | Gmail via `GmailApp`, from a verified "Send as" alias |
| Check-in client | Apps Script web app (`HtmlService`) with a photo file input decoded by vendored `jsQR` |
| Collaboration | Git and pull requests; no member pushes to `main` |

`SPEC.md` is the single source of truth for the data contract and behavior.

---

## 2. User onboarding

### For attendees

1. Open the **Tap In Registration** Form link (given by the organizer).
2. Fill in FullName, Email, Organization, and Contact (Contact is optional). FullName, Email, and Organization are required; Email must be valid.
3. Submit once. You should receive a **"Your Tap In Event Ticket"** email within seconds.
4. If it is not in your inbox, check **Spam**, then tell the organizer. Do not submit twice.
5. At the door, show the QR from the email. **Never share your QR or email** — anyone with the QR can check in as you.

### For check-in operators

1. Get the **web app URL** and the operator **PIN** from the organizer.
2. Open the URL on a phone in Chrome, Edge, or Safari. Enter the PIN once per browser session.
3. Tap **Take / choose QR photo** and photograph the attendee's QR. Keep the whole QR sharp and centered. On a computer, the button opens a file picker instead.
4. Read the result:
   - **Checked in** — green banner with name and time.
   - **Already checked in** — amber banner with the original time. Do not overwrite it.
   - **Unknown attendee** — the QR does not match a registration in this event.
   - **Connection error** — check internet, then retry.
5. No offline queue exists: a failed scan is not recorded. Retake the photo if needed.

> Photos are downscaled before decoding, so recognition stays fast. The photo never leaves the browser — only the AttendeeID and PIN are sent to the server. If you are photographing a screen, raise brightness and avoid zoom, or open the QR link from the Sheet on another device.

### For organizers

- Watch column **H (EmailSent)**, **I (CheckedIn)**, and **J (CheckInTime)** in the `Registrations` tab.
- Columns **A–E** are written by the Form only; columns **F–J** are written by scripts. Do not hand-edit F–J. To retry a check-in, untick **CheckedIn** and scan again.
- One event per spreadsheet. For another event, copy the Sheet and the script project.

### For developers

Start with section 5 (developer notes), then follow the team workflow in section 6.

---

## 3. How it works

1. The Form appends a row: Timestamp in A, form answers in B–E.
2. The `onFormSubmit` trigger runs Apps Script: generates the `AttendeeID` in F, renders a QR PNG into Drive with its link in G, emails the QR, and sets H.
3. The scanner reads the QR, which contains **only the AttendeeID**, and calls `checkIn(id, pin)`.
4. `checkIn` finds the row by F, verifies the PIN, and writes only I and J.

### Sheet columns (tab `Registrations`)

| A | B | C | D | E | F | G | H | I | J |
|---|---|---|---|---|---|---|---|---|---|
| Timestamp | FullName | Email | Organization | Contact | AttendeeID | QRUrl | EmailSent | CheckedIn | CheckInTime |

- **AttendeeID:** `Utilities.getUuid()`, lowercased, hyphens removed, stored as plain text, checked for collisions. It is never the email and is never guessable.
- **QR contents:** the AttendeeID only — no name, email, URL, or logo. Possession of the QR is authority to check in.
- **Duplicate scans:** rejected with the original check-in time; the first time is never overwritten.

---

## 4. Configuration and ownership

All settings live in the live Apps Script project, not in git.

| Setting | Where | Who controls it |
|---|---|---|
| `SHEET_NAME`, `EVENT_TIMEZONE`, `DRIVE_FOLDER_ID` | `Config.gs` in Apps Script | Project owner |
| `SENDER_ALIAS` | `Config.gs` in Apps Script (repo keeps `PASTE_LATER`) | Project owner |
| `SCANNER_PIN` | Project Settings → Script Properties, key `SCANNER_PIN` | Project owner |
| `onFormSubmit` trigger | Apps Script → Triggers | Project owner (must run as owner) |
| Web app deployment | Deploy → Manage deployments (Execute as: Me, Anyone) | Project owner |
| QR Drive folder | Drive folder ID in `Config.gs` | Project owner |

**Secrets are never committed.** Never put a PIN, password, real sender address, or real attendee data in a file. The repo only contains placeholders.

**Setup status:** the Form, Sheet, Script, alias, PIN, Drive folder, and web app are already set up. Members work inside them — do not recreate or reconfigure them.

---

## 5. Developer notes

### Repository structure

```text
tap-in/
├── README.md              # this file: onboarding, developer notes, workflow, help
├── SPEC.md                # product specification and the data contract
├── AI_RULES.md            # A1 Rules Block — paste into the AI first
├── OWNERS.md              # who may edit what
├── form/                  # Form questions, field IDs, setup notes
├── backend/               # Config.gs, Code.gs, QRCode.gs (QR encoder)
├── email/                 # Email.gs and template.html
├── scanner/               # index.html (scanner page + vendored jsQR), doGet.gs snippet
└── docs/                  # prompts, handoff notes, QA outputs
    ├── BUILD_PROMPTS.md   # A1 rules + one task prompt per member (PART B)
    └── handoff/           # one Z3 handoff note per task
```

### File responsibilities

| File | Role |
|---|---|
| `backend/Config.gs` | Constants: sheet name, timezone, Drive folder ID, sender alias placeholder. |
| `backend/Code.gs` | `onFormSubmit`, `checkIn`, internal helpers. Only writes F–J. |
| `backend/QRCode.gs` | Pure-JS QR encoder and PNG writer. No network calls. |
| `email/Email.gs` | `sendTicketEmail`, quota check, alias handling, alias helper. |
| `email/template.html` | Ticket email subject and HTML body. Must never contain the AttendeeID. |
| `scanner/doGet.gs` | Serves the scanner page via `HtmlService`. |
| `scanner/index.html` | PIN gate, photo capture, `jsQR` decoding, result display. |

### Function contracts

```text
sendTicketEmail({ to, fullName, attendeeId, qrBlob, qrUrl }) -> { sent, error }
checkIn(id, pin) -> { ok, status, fullName?, checkInTime?, message }
doGet() -> HtmlOutput
```

### Making code changes in Apps Script

The repo is the source of truth, but Apps Script does **not** sync automatically. After changing a file:

1. Copy the full repo file into the matching file in the Apps Script editor opened **from the Sheet** (Extensions → Apps Script).
2. **Deploy → Manage deployments** → edit the active Web app → **Version: New version** → **Deploy**. The `/exec` URL stays the same.
3. Re-run the affected stage test (section 3) and record the result.

Notes:

- The QR encoder in `backend/QRCode.gs` was corrected for format-info placement. QRs generated by older versions are invalid — regenerate them.
- The scanner cannot use `getUserMedia()`: Apps Script's iframe blocks camera permissions by design. It uses `capture="environment"` on a file input instead, opens the phone's camera app, and decodes the image with vendored `jsQR` after downscaling to 1280 px.
- Free-tier email quota is 100 recipients/day (consumer Gmail) or 1,500 (Workspace). `sendTicketEmail` checks `MailApp.getRemainingDailyQuota()` before sending.

### Verification

Per-task tests are in `SPEC.md` §6 and `docs/BUILD_PROMPTS.md`. The end-to-end test: submit 3 fake registrations, confirm 3 emails with working QRs, scan all 3, scan one again and confirm "already checked in". QA outputs belong in `docs/TEST_LOG.md` and `docs/GO_NO_GO.md`.

---

## 6. Team workflow

**Prerequisites:** a Google account, Editor access to the shared files, Git, a code editor, and any AI tool.

```bash
git clone <repo-url>
cd tap-in
git checkout -b feature/task-1-form       # use your own branch
git add .
git commit -m "Task 1: Registration Form"
git push -u origin feature/task-1-form
git checkout main
git pull origin main
```

| Order | Task | Member | Folder | Branch |
|---|---|---|---|---|
| 1 | Registration Form | JM (M1) | `/form` | `feature/task-1-form` |
| 2 | Backend: ID + QR | Ching (M2) | `/backend` | `feature/task-2-backend` |
| 3 | Email | Chezter (M3) | `/email` | `feature/task-3-email` |
| 4 | Scanner | Ali (M4) | `/scanner` | `feature/task-4-scanner` |
| 5 | Lead/QA | Kurt (M5) | `/docs` | `feature/task-5-qa` |

**Merge order:** Form → Backend → Email → Scanner → QA. Only Member 5 merges into `main`.

**PR process:** finish your task and run its test → write `docs/handoff/task-<N>.md` using the Z3 template → commit and push → open a PR with the A2 Report → address review findings → lead merges.

**AI guardrails:** paste the Rules Block from `AI_RULES.md` (A1) into a fresh AI chat first, then paste **only your own** prompt from PART B of `docs/BUILD_PROMPTS.md`. The AI must say "I'm not sure" rather than invent names or settings, must not change columns or QR rules, must not write secrets, and must stop at the CHECKPOINT with the A2 Report.

See `OWNERS.md` for the full edit-permission map.

---

## 7. Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| No email after submit | `onFormSubmit` trigger missing or installed by another user; alias mismatch; spam | Confirm trigger is yours and runs "From spreadsheet → On form submit"; check Executions log; run `getAvailableAliases()`; check spam. |
| `Access denied: DriveApp` in Executions | Trigger runner lacks write access to the QR folder, or Drive scope not authorized; view-only sharing is not enough | Reinstall trigger as the folder owner; re-authorize the script (Run → Review permissions → Allow). |
| QR email arrives but QR will not scan | Generated with the old QR encoder, or blurry/partial photo | Regenerate the QR; retake a sharp photo with the whole QR visible. |
| Camera permission prompt never appears | Expected: Apps Script blocks `getUserMedia` in its iframe | Use the **Take / choose QR photo** button; it opens the camera app via a file input. |
| Scanning feels slow | Large photo being decoded | Already fixed by downscaling to 1280 px. Avoid extreme zoom and screen glare. |
| "Unknown attendee" | QR is from another event/sheet or was not written to column F | Use the QR from this event's ticket email or the Drive link in column G. |
| "Already checked in" | The QR was scanned before | Expected behavior. The first `CheckInTime` is preserved. |

---

## 8. Need help?

- **Setup, Google access, Sheet/Form/Script, Gmail alias, Script Properties, triggers, deployment, or Drive sharing** → the **project owner**.
- **Git conflicts, branch names, PRs, or merges** → the **team lead (Member 5)**.
- **"Am I allowed to edit this file?"** → `OWNERS.md` first; if still unclear, ask the team lead.
- **A bug or error during a task** → use the Z1 debugging prompt and Appendix D in `docs/BUILD_PROMPTS.md`. If a setting or access item is missing, report it — do not fix it yourself.
