# Speed-to-Lead Machine (n8n + Claude)

Replies to a new website lead in seconds, scores it, and alerts the owner when it's hot.

Built for a sample home-services business (plumbing & HVAC). A lead fills in the service form and within seconds gets a personalized WhatsApp message and email that reference what they actually wrote. The owner gets an instant alert for urgent jobs.

## How it works

1. **FormSubmitted**: n8n form trigger captures name, email, phone, request and source.
2. **SetFields**: normalizes the data (lead ID, phone cleaned to international format, timestamp, status `new`).
3. **AddIntoSheet**: logs the raw lead to Google Sheets immediately, so nothing is lost even if a later step fails.
4. **DraftReply**: Claude Haiku 4.5 with a structured output parser returns:
   - `sms_reply`: short WhatsApp message that echoes the lead's own words
   - `email_reply` + `email_subject`
   - `priority`: hot / warm / cold, using an explicit rubric
   - `intent`: one-line summary for the owner
5. In parallel:
   - **SendEmail**: Gmail reply to the lead
   - **WhatsApp message**: Twilio WhatsApp reply (retries on failure)
   - **ScoreLead**: updates the same Sheet row with priority, intent, status `contacted`, last-contacted time
   - **If → OwnerHotLeadAlert**: emails the owner only for `hot` leads

## Error handling
- **WhatsApp node:** retries once, then routes failures to its error output instead of stopping the run. Email and lead scoring still complete.
- **WhatsAppFailAlert:** emails the owner the lead's details and the Twilio error, so they can follow up by hand.
- **Workflow-level Error Workflow:** a separate Error Trigger → Gmail workflow alerts on any other failed production execution.

Added after the Twilio account hit its usage cap while the workflow was running: WhatsApp replies stopped silently, and the inline failure also blocked the step that marks the lead as contacted.

## Prompt design
- The persona ("Sarah, front desk") is written to sound like a person, not an autoresponder. No "thanks for reaching out".
- Hard rules: never quote prices, availability or timelines, and never invent business facts. A human follows up with specifics.
- Blank requests are handled without inventing an interest. The reply asks one short question instead.

## Stack
n8n · Anthropic Claude (Haiku 4.5) · Twilio WhatsApp · Gmail · Google Sheets

## Setup
1. Import `speed-to-lead.json` into n8n.
2. Connect your own Google Sheets, Gmail, Anthropic and Twilio credentials.
3. Replace `YOUR_GOOGLE_SHEET_ID`, `YOUR_TWILIO_WHATSAPP_NUMBER` and `owner@example.com`.
4. Create an Error Trigger → Gmail workflow and set its ID as this workflow's Error Workflow (replaces `YOUR_ERROR_WORKFLOW_ID`).
5. Sheet columns: `name, email, phone, interest, source, priority, status, last_contacted, timestamp, lead_id, intent`.
