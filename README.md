# n8n Patient Reactivation

Two n8n workflows that win back past patients. The first emails patients who haven't visited in 6+ months with a short, personal "we'd love to see you again" email. The second reads each reply, sorts it, updates the sheet and alerts the team when someone wants to book or has a question.

The demo business is Bright Smile Dental, a dental clinic in Lekki, Lagos. The past patients live in a Google Sheet.

## The problem it solves

Most clinics have hundreds of past patients who never came back, and nobody has time to reach out to them one by one. Winning back a past patient is cheaper than finding a new one. This build does the outreach in small batches and only hands the team the replies worth acting on.

## What it does

- Picks past patients whose last visit was 6+ months ago and who haven't been contacted yet, up to 20 per run.
- Sends each one a short, personal email written by AI, inside a fixed template.
- Marks each emailed patient `Sent`, so nobody is emailed twice.
- When a patient replies, AI sorts the reply: wants to book, question, not interested or other.
- Replies that want to book or ask a question alert the team by email. Not interested replies update the sheet with no alert.
- A reply containing STOP unsubscribes the patient. This is a rule in code, not an AI decision.

## How it works

### Workflow 1: Reactivation Campaign (`reactivation-campaign.json`)

1. **Start campaign** (Manual Trigger). Campaigns are launched on purpose, not on a timer.
2. **Get old patients** (Google Sheets). Reads every row of the `Old Patients` tab.
3. **Pick patients** (Code). Keeps only patients that:
   - have a usable email address
   - have an empty `status` (not already sent, replied or unsubscribed)
   - have a `last_visit` date at least 6 months ago (6 x 30 days)
   It stops at 20 patients per run (`BATCH_SIZE`) to protect the sender's reputation.
4. **Write win-back email** (Basic LLM Chain with an OpenAI Chat Model, `gpt-4o-mini`, temperature 0.5, JSON output). Writes a subject and a body under 70 words. The prompt forbids health or home-care advice, prices, discounts, offers, durations and promises.
5. **Build email** (Code). Reads the AI's JSON and removes any greeting the AI wrote. If it can't be read, it uses a safe fallback text.
6. **Send win-back email** (Gmail). Wraps the AI text in a fixed template: greeting, the one offer line, booking link, sign-off and the STOP line.
7. **Mark sent** (Google Sheets). Sets `status` to `Sent` and writes `sent_at`.

### Workflow 2: Reactivation Replies (`reactivation-replies.json`)

1. **New email** (Gmail Trigger). Polls every minute.
2. **Who replied** (Code). Finds the sender, ignores your own emails, and checks for STOP.
3. **Find patient** (Google Sheets). Looks the sender up by `email`. No match means the run ends here.
4. **Read reply** (Basic LLM Chain, `gpt-4o-mini`, temperature 0, JSON output). Classifies the reply as `Wants to book`, `Question`, `Not interested` or `Other`, with a one-sentence summary.
5. **Decide status** (Code). Turns that into a status. STOP always wins and sets `Unsubscribed`; `Not interested` sets `Not interested`; everything else sets `Replied`. Only `Wants to book` and `Question` raise an alert.
6. **Update patient** (Google Sheets). Writes `status`, `replied_at`, `reply_type` and `reply_summary`.
7. **Needs the team?** (IF). Only continues when the alert flag is true.
8. **Alert team** (Gmail). Emails you who replied, what kind of reply it was and what they said.

## Why the rules are code and the AI only writes and reads

Who gets emailed, how many per run, and STOP are rules. They have to work the same way every time and be easy to check, so they live in code: the `Pick patients` constants and the STOP check in `Who replied`.

The only offer in the email ("We have appointment slots open this month for returning patients.") is fixed in the template, so the AI can't invent discounts or promises.

The template adds the greeting, so code removes any greeting the AI writes.

The AI does the two things code can't do well: write a short email that sounds human, and read a free-text reply. It writes and reads, but it never decides who gets emailed or who is unsubscribed.

## Google Sheet columns

A tab named `Old Patients` with these headers in row 1:

| Column | Filled by |
| --- | --- |
| `name` | you |
| `first_name` | you |
| `email` | you |
| `last_visit` | you (`YYYY-MM-DD`, keep the column as Plain text) |
| `last_service` | you |
| `status` | the workflows (empty, `Sent`, `Replied`, `Not interested`, `Unsubscribed`) |
| `sent_at` | Reactivation Campaign |
| `replied_at` | Reactivation Replies |
| `reply_type` | Reactivation Replies (`Wants to book`, `Question`, `Not interested`, `Other`, `STOP`) |
| `reply_summary` | Reactivation Replies |

Format the `last_visit` column as Plain text (Format > Number > Plain text) so dates are read exactly as typed.

## Setup

1. Create the sheet above. For a test, paste `old-patients-test-data.csv` and replace the `@example.com` addresses with addresses you control.
2. In n8n, import `reactivation-campaign.json` and `reactivation-replies.json`.
3. Connect your credentials: Google Sheets OAuth2, Gmail OAuth2 and an OpenAI API key (or your n8n AI credit).
4. In the Google Sheets nodes (`Get old patients`, `Mark sent`, `Find patient`, `Update patient`), replace `PASTE_YOUR_SHEET_URL` with your sheet URL and select the `Old Patients` tab.
5. Replace `YOUR_GMAIL_ADDRESS` in two places: the `OWN_EMAIL` line in `Who replied`, and the `To` field of `Alert team`.
6. Replace `YOUR_BOOKING_LINK` in `Send win-back email`.
7. Set each workflow's timezone (Workflow settings) to your own.
8. Publish Reactivation Replies. Run Reactivation Campaign by hand whenever you want to send a batch.

If another workflow also watches the same inbox for replies (for example a lead follow-up sequence), make it ignore closed leads, so a past patient's reply doesn't trigger both.

## Test results

The test sheet had 8 past patients, built so that only 3 should be emailed.

**Test 1, who gets emailed: passed on the picking rules.**

- The first run sent exactly 3 emails: Chioma (last visit 2026-04-10), Femi (2025-10-05) and Augustina (2026-05-12). Their rows were set to `Sent` with a `sent_at` time.
- Nobody else got an email: Kunle (recent visit), Yemi (`Unsubscribed`), Sade (already `Sent`), Musa (no email) and Ifeoma (no visit date).
- A second run sent 0 emails.
- Each email had the offer line exactly once, and no prices or health advice.
- Found during testing: the AI started every body with "Hi <name>," even though the prompt says no greeting, so the first emails showed the greeting twice. `Build email` now removes any greeting the AI writes. A re-test sent one email with exactly one "Hi <name>," and the offer line once.

**Test 2, a reply that wants to book: passed.**

- The test patient replied "Yes, I'd love to come in next week." The live trigger set her row to `Replied`, `reply_type` = `Wants to book`, with a `replied_at` time and a one-sentence summary, and sent one "Old patient replied" alert for that reply.
- An earlier reply from the same address ("Yes, I am still interested.") was also classified `Wants to book` and sent its own alert, so the inbox got one alert per reply.
- The lead follow-up workflow, which watches the same inbox, found the same address in its leads sheet with every row `Closed`, and did nothing: no alert and no change to those rows.

Tests for "not interested" and STOP replies were not run in this round.

## Known limits

- A month is counted as 30 days.
- STOP is detected in the first 300 characters of a reply.
- Each reply raises its own alert, so a patient who replies twice triggers two alerts.

## Screenshots

Workflow 1, Reactivation Campaign:

![Reactivation Campaign canvas](screenshots/1-campaign-canvas.png)

Workflow 2, Reactivation Replies:

![Reactivation Replies canvas](screenshots/2-replies-canvas.png)

A win-back email (address hidden):

![Win-back email](screenshots/3-win-back-email.png)

The team alert after a "wants to book" reply:

![Old patient replied alert](screenshots/4-old-patient-replied-alert.png)

The sheet after testing (email column hidden). Augustina shows `Sent` with her earlier `Wants to book` reply because her status was cleared and the campaign emailed her again for a test that was not finished:

![Old Patients sheet](screenshots/5-old-patients-sheet.png)
