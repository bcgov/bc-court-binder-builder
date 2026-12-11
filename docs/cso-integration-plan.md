# Plan: working with Court Services Online (CSO) when the user is already logged in

**Status:** draft for discussion. Nothing in this plan is built except Phase 0.

## What exists today (Phase 0)

The **File with CSO** screen asks whether the person has a CSO account, is logged on and has a card registered. It opens only the official pages listed in `references/cso_links.json` in the person's own browser, works out the upload route from the PDF size (up to 20 MB direct, up to 50 MB through Upload Large Files, over 50 MB not accepted), and shows the filing checklist (4:00 p.m. deadline, sequence number, $7.00 fee, Application Records rather than Submit Package).

The app never sees the person's CSO session. That is deliberate, and this plan keeps it unless CSO says otherwise.

## Rules that do not change

These come from `cso-account-and-efiling.md` and apply to every phase.

- Never type, request, store or repeat a password, one-time code, card number or payment detail.
- Never press **Submit**, register a card or pay for the person. The person does the final step on CSO's own page.
- Never put a file number, name or any case detail in a URL.
- Open only addresses from `cso_links.json`.
- Do not read the browser's cookies, saved passwords or history.

## The core problem: "already logged in" cannot be seen

The person logs on in their own browser (Edge, Chrome or Safari) with a BCeID or BC Services Card. A desktop app cannot and should not see that session, so **"logged in" stays a question the person answers**. The useful work is making the next steps fast and hard to get wrong once they say yes.

## Options considered

| Option | What it does | Verdict |
| :--- | :--- | :--- |
| A. Guided hand-off (recommended) | App prepares everything and opens the right CSO page in the person's own browser; person pastes and uploads | Safe, works with any login method, no CSO permission needed |
| B. Embedded CSO window inside the app | App opens CSO in its own webview; the person logs on there; the app watches the page address to tick checklist steps | Rejected for now: BCeID and BC Services Card sign-in can redirect to a phone app or use a passkey, which embedded webviews often block; the app would host a login page, which blurs who is asking for the password; terms of use not checked |
| C. Page automation in the person's browser (an agent or extension fills fields) | Fills file number, location, class, sequence number, even picks the file | Possible only as an opt-in assistant, never inside the shipped app, never for the final click; the upload file picker is an operating-system dialog that page scripts cannot drive; CSO page changes would break it silently |
| D. Official integration | An API or bulk-filing agreement with Court Services Branch | No public API is known (*not verified*). Worth asking CSO Support (Courts.CSO@gov.bc.ca) before building anything heavier |

## Recommended path: Option A, in three steps

### Phase 1: "Ready to file" packet (small, no new risk)

When the person says they are logged on and the binder passes all 20 gates, the screen shows one panel:

1. **Binder check.** Re-run the validator and show the result. Block "Open CSO" on any `HARD_STOP`.
2. **Upload route.** Direct, Upload Large Files first, or too large, with the exact size.
3. **Filing sheet.** The values CSO asks for, each with a Copy button, filled from the saved case details:
   - file number, location (3-letter registry code), level (S), class, appearance date;
   - document type: Application Record (or Book of Authorities);
   - sequence number: 1 for the application record, 2 for a book of authorities, with a warning that reusing a number overwrites the earlier upload and that a correction must reuse the same number.
4. **Show in folder.** Opens the folder holding the PDF, so the person can pick it in CSO's file dialog.
5. **Open Application Records.** One button that opens the E-file home page; the screen reminds them to choose **Application Records** in the left menu, not Submit Package.
6. **Deadline.** Shows the 4:00 p.m. cut-off for the day before the hearing, computed from the appearance date and the BC statutory holidays, with a plain warning when it has passed.

Nothing here talks to CSO. It is a better checklist.

### Phase 2: After-filing record (local only)

After submitting, CSO shows a confirmation and sends an email. The person can tick "I submitted it" and record, on their own computer:

- date and time submitted, sequence number used, binder file name and its SHA-256;
- a note field for the confirmation reference they copy from CSO.

Rules: stored next to the binder in a small `filing-log.json`, never uploaded, never including card or login details. Purpose: when a correction is needed, the person can see which sequence number and which file they sent. Optional, off by default.

### Phase 3: Ask CSO about an official route (no code)

Write to Court Services Branch and ask whether a supported way exists to (a) pre-fill an application record submission or (b) check a submission's status. Decide on Option C or D only from their answer. If they say no, the app stays on Option A.

## If an assistant in the person's own browser is wanted later (Option C)

Keep it separate from the app (an agent skill used in a browser the person controls), and:

- start only after the person says they are logged on and on the Application Records page;
- fill only non-sensitive fields from the filing sheet and read each one back for the person to confirm;
- stop before the file picker and before **Submit**, and say what the person must do next;
- stop and ask if the page does not look as described, instead of guessing.

## Changes to the code (Phase 1 only)

| Where | Change |
| :--- | :--- |
| `engine.py` | `filing_sheet(case_details, binder_path)` returns the values, the route and the deadline; `business_days_before(date)` using a BC holiday list kept in `references/` |
| `api.py` | `filing_sheet(binder_path)`, `reveal_in_folder(path)` (opens only the folder of a chosen binder, via the OS file manager) |
| `ui/` | The "Ready to file" panel with Copy buttons; deadline banner |
| `cso_links.json` | No new addresses needed; re-verify the dates |
| Skill `SKILL.md` and `cso-account-and-efiling.md` | Same filing sheet, so an agent gives the same answer as the app |
| Tests | Deadline across weekends and holidays; route boundaries (20 MB, 50 MB); sheet never contains anything outside the saved case details; no URL ever built from case details |

## Open questions (need the person, or CSO, to answer)

1. The **Application Records** screen itself has not been seen. Screenshots so far show Submit Package. Its fields and wording must be captured before the sheet's labels are final.
2. Is a corrected application record charged the $7.00 again? (CSO says so for e-file packages; not confirmed here.)
3. BC statutory holidays: which source do we trust, and who keeps it up to date each year?
4. Should the filing log exist at all? It helps with corrections but is more personal data on the computer.

## How we will know it works

- A person who says "I'm logged on" reaches the right CSO page and has every value ready in under a minute.
- No password, code, card number or case detail is ever read, stored or put in a URL (tested).
- A late filing is flagged before the person opens CSO.
