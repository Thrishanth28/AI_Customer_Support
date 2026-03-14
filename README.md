# AI_Customer_Support
🤖 AI Customer Support Bot — n8n Automation Workflow
An automated customer support system built with n8n, Google Gemini, and Gmail. Monitors your inbox every minute for support emails, generates a professional AI reply, and sends it back automatically — zero human involvement.

🚀 What It Does
Every minute, this workflow automatically:

📨 Reads unread emails from Gmail with "support" in the subject
🔍 Checks if the email has content
🧠 Sends the query to Google Gemini to generate a professional, empathetic reply
📤 Replies directly to the customer's email
✅ Handles empty inbox gracefully — stops without errors


📸 Workflow Overview
Schedule Trigger (every minute)
        │
        ▼
Read Support Emails (Gmail — unread + "support" in subject)
        │
        ▼
Has Content? (IF node)
    │                   │
   YES                  NO
    │                   │
    ▼                   ▼
Generate AI Reply    No New Emails (stop)
(Google Gemini)
    │
    ▼
Send AI Reply (Gmail — replies to original thread)

🛠️ Tools & Technologies
ToolPurposen8nWorkflow automation platformGoogle Gemini (PaLM API)AI reply generationGmail API (OAuth2)Read emails + send repliesIF NodeChecks if email has contentSchedule TriggerRuns every minute automatically

📧 Sample AI Reply Output
Subject: Re: Support - My order hasn't arrived

Dear John,

Thank you for reaching out to us. I completely understand
how frustrating it can be when an order doesn't arrive
on time, and I sincerely apologize for the inconvenience.

I have flagged your case and our team will investigate
the status of your order immediately. You can expect
a detailed update within 24 hours.

Thank you for your patience and understanding.

Best regards,
Support Team

⚙️ Setup Instructions
Prerequisites

n8n installed (cloud or self-hosted)
Google Gemini API key
Gmail OAuth2 credentials configured in n8n

Steps

Clone this repo

bash   git clone https://github.com/Thrishanth28/n8n-automation-agents.git

Import the workflow into n8n

Open your n8n dashboard
Go to Workflows → Import from File
Select AI_Customer_Support_Bot.json


Configure credentials in n8n

Add your Google Gemini API credentials
Add your Gmail OAuth2 credentials


Test the workflow

Send yourself an email with subject: support - test query
Run the workflow manually once
Check if you received an AI-generated reply ✅


Activate the workflow

Toggle the workflow to Active
It will now check for support emails every minute ✅




🔧 Customization
Change the email filter:
In the Read Support Emails node, update the Gmail filter:
is:unread subject:support
Change support to any keyword that fits your use case.
Change the AI tone:
In the Generate AI Reply node, update the system prompt:
You are a professional, friendly and helpful customer
support agent...
Change the tone to match your brand voice.
Change the trigger frequency:
In the Schedule Trigger node, change from every minute to any interval — every 5 mins, every hour, etc.

🔐 Security Note

⚠️ Never commit real API keys or credentials to GitHub.
All credentials in this repo are placeholders.
Add your real keys only inside your n8n credential manager.


💡 Use Cases

🛒 E-commerce — Auto-reply to order, shipping, return queries
🏢 Agencies — Handle client support emails automatically
🧑‍💻 Freelancers — Professional auto-replies while you focus on work
📱 SaaS products — First-response automation for user support


🙋‍♂️ Built By
S. Thrishanth Reddy — AI Automation Developer
Skills: n8n · Prompt Engineering · HTML/CSS · Python · SQL
📎 LinkedIn | 🔗 GitHub

📄 License
MIT License — free to use, modify, and share!
