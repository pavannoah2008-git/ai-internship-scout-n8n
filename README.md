🤖 AI Internship Scout (n8n + Gemini + Discord)

An automated daily job-intelligence pipeline built with n8n, Google Gemini, Google Alerts RSS, and Discord Webhooks. Instead of manually searching job boards every day, this workflow fetches newly indexed internship listings, evaluates candidate fit using an LLM, drafts personalized outreach messages, and delivers structured alerts straight to Discord.

⚙️ Workflow Architecture

Schedule Trigger (9:00 AM) → RSS Read → Limit (Rate-Limit Guard) → Basic LLM Chain (Google Gemini) → JavaScript JSON Parser → Discord Webhook Alert

✨ Key Features

• Automated Daily Monitoring: Tracks newly indexed Data Analyst, Generative AI, and Python internship listings across Chennai, Bengaluru, and Remote locations via RSS feeds.
• LLM Fit Scoring (1–10): Uses Google Gemini (gemini-3.5-flash-lite) with structured prompt engineering to score each opportunity against a SQL, Python, Pandas, and Generative AI tech stack.
• Automated Outreach Drafting: Generates a tailored, 240-character LinkedIn connection note referencing relevant portfolio builds for every matched role.
• API Rate-Limit Protection: Incorporates a batch-limit node and clean JSON parsing in JavaScript to stay within free-tier API quotas reliably.

🛠️ Tech Stack

• Orchestration: n8n (Self-Hosted / Local Node.js)
• LLM: Google Gemini API
• Data Ingestion: RSS Feeds (Google Alerts / Tech Job Feeds)
• Scripting: JavaScript (n8n Code Node)
• Notifications: Discord Webhooks
