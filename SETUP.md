# Setup Guide — Lead Generation Pipeline

## Prerequisites

Before importing this workflow, you need:

### 1. n8n Instance
- **Self-hosted:** `docker run -it --rm --name n8n -p 5678:5678 -v ~/.n8n:/home/node/.n8n n8nio/n8n`
- **Cloud:** Sign up at n8n.io (free tier available)

### 2. API Keys
| Service | How to Get | Cost |
|---------|-----------|------|
| **OpenAI** | platform.openai.com → API Keys | ~$0.01 per lead scored |
| **Slack** | api.slack.com → Create App → Bot Token | Free |
| **Gmail** | n8n → Credentials → Gmail OAuth2 | Free |
| **Google Sheets** | n8n → Credentials → Google Sheets OAuth2 | Free |

### 3. Google Sheet
Create a Google Sheet with these columns:
```
Name | Email | Company | Phone | Score | Tier | Reason | Message | Timestamp | Status
```

## Installation

### Step 1: Import Workflow
1. Open n8n dashboard
2. Click "Add workflow" → "Import from File"
3. Select `workflow.json` from this folder
4. Click "Import"

### Step 2: Configure Credentials
1. Go to Settings → Credentials
2. Add these credentials:
   - **OpenAI API Key:** Header Name = `Authorization`, Header Value = `Bearer sk-...`
   - **Slack Bot Token:** Your Slack bot OAuth token
   - **Gmail OAuth2:** Follow n8n's Gmail setup guide
   - **Google Sheets OAuth2:** Follow n8n's Google Sheets setup guide

### Step 3: Update Settings
1. Open the imported workflow
2. Click on "Slack Hot Lead Alert" node → Set your Slack channel
3. Click on "Google Sheets Log" node → Set your Google Sheet ID
4. Click on all Gmail nodes → Verify sender email is `hello@velcora.ai`
5. Update email templates with your brand voice and Calendly link

### Step 4: Test
1. Activate the workflow
2. Send a test POST to your webhook URL:
```bash
curl -X POST https://your-n8n-url/webhook/lead-capture \
  -H "Content-Type: application/json" \
  -d '{"name":"Test Lead","email":"test@example.com","company":"Test Corp","message":"Interested in AI automation","phone":"+1234567890"}'
```
3. Check:
   - [ ] Webhook receives data
   - [ ] AI scores the lead
   - [ ] Lead appears in Google Sheets
   - [ ] Correct email sent based on tier
   - [ ] Slack alert sent for HOT leads

### Step 5: Embed on Website
Add this to your website's contact form:
```javascript
fetch('https://your-n8n-url/webhook/lead-capture', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    name: form.name.value,
    email: form.email.value,
    company: form.company.value,
    phone: form.phone.value,
    message: form.message.value
  })
});
```

## Customization

### Change AI Scoring Prompt
Edit the "AI Score Lead" node → JSON Body → messages[0].content

### Change Email Templates
Edit each Gmail node → HTML field

### Change Slack Channel
Edit "Slack Hot Lead Alert" node → Channel field

### Add More Follow-up Steps
Add Wait nodes + Gmail nodes after "Gmail Warm Follow-up 2"

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Webhook not receiving | Check n8n is accessible, firewall allows incoming |
| OpenAI error | Verify API key, check billing is active |
| Gmail not sending | Re-authenticate OAuth2, check sender email |
| Sheets not updating | Verify Sheet ID, check OAuth2 permissions |
| Slack not posting | Verify bot is in the channel, check token scope |

## Support

Questions? Email hello@velcora.ai
