# AI SDR Sales Pipeline — Complete Setup Guide

## What This Workflow Does

This is an AI-powered sales assistant that automatically:
1. **Moves leads** from a "Lead List" sheet to your master CRM
2. **Sends 3 personalized follow-up emails** (AI-written) spaced 2 days apart
3. **Stops emailing** when a lead books a call on your calendar
4. **Handles no-shows** with polite reschedule emails

**Time saved:** 3-5 hours/day per salesperson
**Cost to run:** $0 (all free APIs)

---

## What You Need

### 1. Google Account
- Any Gmail account works
- This is where the workflow reads/writes sheets and sends emails

### 2. Google Sheets (2 sheets)
Create these in your Google account:

**Sheet 1: "Lead List"**
| Column | Header |
|--------|--------|
| A | First Name |
| B | Last Name |
| C | Role |
| D | Company Name |
| E | Contact Email |
| F | Company Address |
| G | Company Industry |
| H | Website (optional) |
| I | Contact Phone (optional) |

**Sheet 2: "CRM"**
Same columns as above PLUS:
| Column | Header |
|--------|--------|
| J | Started Sequence? |
| K | Sequence Last Date |
| L | Follow Ups |
| M | Call Scheduled? |
| N | Showed Call? |

### 3. OpenAI API Key (FREE)
- Go to: https://platform.openai.com/api-keys
- Sign up (free)
- Create API key
- Free tier: $0 (no credit card required for basic usage)

### 4. Google Calendar
- Create a calendar for booking calls
- This is where leads will book meetings

---

## Step-by-Step Setup

### Step 1: Access n8n
1. Open browser
2. Go to: http://localhost:5678
3. Log in with your n8n account

### Step 2: Open the Workflow
1. Click "Workflows" in left sidebar
2. Find "AI SDR Sales Pipeline - Velcora AI"
3. Click to open it

### Step 3: Set Up Google Sheets Credentials
1. Click on any Google Sheets node (e.g., "Email List")
2. In the right panel, click "Credential to connect with"
3. Click "Create New Credential"
4. Click "Sign in with Google"
5. Choose your Google account
6. Allow access
7. Save

**Repeat for Gmail credential:**
1. Click on any Gmail node (e.g., "Send First Follow Up")
2. Create New Credential → Sign in with Google
3. Choose same Google account
4. Allow access
5. Save

### Step 4: Set Up OpenAI API Key
1. Click on "OpenAI Follow Up" node
2. Create New Credential → OpenAI API
3. Paste your OpenAI API key
4. Save

### Step 5: Set Up Google Calendar
1. Click on "Google Calendar Trigger" node
2. Create New Credential → Sign in with Google
3. Choose same Google account
4. Allow access
5. In the node settings, select your calendar from the dropdown

### Step 6: Update Google Sheet IDs
1. Open your "Lead List" Google Sheet
2. Copy the Sheet ID from the URL (the long string between /d/ and /edit)
   - Example: `https://docs.google.com/spreadsheets/d/`**THIS_IS_THE_ID**`/edit`
3. In n8n, click "Email List" node
4. In the "Document ID" field, paste your Sheet ID
5. Repeat for "Reset email list" node

6. Open your "CRM" Google Sheet
7. Copy the Sheet ID
8. In n8n, update ALL Google Sheets nodes that reference the CRM:
   - Update CRM
   - Get row(s) from CRM
   - Finalize Contact Record in Sheet
   - Get rows from CRM
   - Update CRM (Follow Up 1)
   - Update CRM (Follow Up 2)
   - Update CRM (Follow Up 3)
   - Update CRM (Call Scheduled)
   - Check for "No Shows"
   - Update No-Show Status

### Step 7: Update Email Templates
1. Click on "Follow Up 1" node
2. In the "Text" field, update:
   - Replace `https://calendar.app.google/velcora` with YOUR calendar booking link
   - Update the email body to match your voice/brand
3. Repeat for "Follow Up 2" and "Follow Up 3"
4. Update "Send No-Show Follow-Up" node similarly

### Step 8: Update Calendar Trigger
1. Click "Google Calendar Trigger" node
2. In "Calendar ID" field, select YOUR calendar
3. In the "If" node, update the condition:
   - Change `rightValue: "Test"` to match your calendar organizer name

### Step 9: Activate the Workflow
1. Click the "Active" toggle in the top right
2. The workflow should turn green

### Step 10: Test It
1. Add a test lead to your "Lead List" sheet:
   - First Name: John
   - Last Name: Doe
   - Role: CEO
   - Company Name: Test Corp
   - Contact Email: your-test-email@gmail.com
   - Company Industry: Technology
2. Wait for the Schedule Trigger (runs daily) or manually execute
3. Check if the lead moves to CRM
4. Check if follow-up email is sent

---

## How It Works (Technical)

### Flow 1: CRM Agent
```
Schedule Trigger (24h) → Email List (Google Sheets) → Loop Over Items → 
Update CRM (Google Sheets) → Get row(s) from CRM → Wait (15s) → 
Finalize Contact Record → Count → Reset email list
```

### Flow 2: Follow-Up Agent
```
Schedule Trigger → Get rows from CRM → Filter (no call, <3 follow-ups) → 
Which follow-up phase? → Follow Up 1/2/3 (AI writes email) → 
Send Gmail → Update CRM
```

### Flow 3: Concierge Agent
```
Google Calendar Trigger → If (organizer matches) → 
Update CRM (Call Scheduled = true)
```

### Flow 4: No-Show Agent
```
Schedule Trigger (6h) → Check for No Shows → 
Send No-Show Email → Update No-Show Status
```

---

## Troubleshooting

**Problem:** Workflow won't activate
**Solution:** Check all credentials are connected (Google Sheets, Gmail, OpenAI, Calendar)

**Problem:** Emails not sending
**Solution:** Check Gmail credential, check spam folder, verify recipient email

**Problem:** Sheets not updating
**Solution:** Check Google Sheets credential, verify Sheet IDs are correct

**Problem:** AI not personalizing emails
**Solution:** Check OpenAI API key, verify API credits

**Problem:** Calendar trigger not working
**Solution:** Check Google Calendar credential, verify calendar is selected

---

## Cost to Run

| Service | Free Tier | Our Usage |
|---------|-----------|-----------|
| OpenAI | $0 (basic) | ~$0.01/email |
| Google Sheets | Unlimited | Free |
| Gmail | 500/day | Free |
| Google Calendar | Unlimited | Free |
| n8n | Self-hosted | Free |

**Total cost per 100 leads:** ~$1.00

---

## Fiverr Gig Template

**Title:** I will build you an AI sales pipeline that auto-follows up with leads

**Description:**
Tired of manually following up with leads? I'll set up an AI-powered sales pipeline that automatically:
- Moves leads from your spreadsheet to CRM
- Sends 3 personalized follow-up emails (AI-written)
- Stops emailing when they book a call
- Handles no-shows with reschedule emails

Tech: n8n + OpenAI + Google Sheets + Gmail
Delivery: 2-3 days
Support: 30 days

**Pricing:**
- Basic ($150): Workflow import + setup guide
- Standard ($250): Full setup + email customization
- Premium ($400): Complete setup + 30 days support

---

## Next Steps

1. **Customize email templates** for your brand
2. **Create demo video** showing workflow running
3. **Set up Fiverr gig** with screenshots
4. **Start sending Upwork proposals**
5. **Build 2-3 more demo workflows** for portfolio variety
