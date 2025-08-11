# Email-Drafter (HubSpot → Gmail via GPT-4o-mini)

This project automates the creation of personalized Gmail drafts whenever a new note/engagement is added to a HubSpot deal. The workflow uses GPT-4o-mini to generate professional outreach messages based on deal notes, contact details, and owner data, then saves the draft directly into the deal owner’s Gmail for review.

## 🔧 Project Scope
- Detect new engagement (note) in HubSpot deals.
- Retrieve deal details and owner information.
- Generate a short, personalized outreach email using GPT-4o-mini.
- Clean and format AI-generated content.
- Save the draft directly into Gmail for manual review or sending.

## 🧩 Tech Stack
- HubSpot CRM (deal & engagement data)
- OpenAI GPT-4o-mini (email drafting)
- Gmail API (draft creation)
- Zapier Formatter (text cleaning & structuring)

## 🔁 Workflow Overview

### 1. 📥 Trigger – New Engagement (HubSpot)
- Watches for new notes added to any deal.
- Captures engagement content for AI processing.

### 2. 🔍 Get Deal (HubSpot)
- Pulls full deal data (name, stage, company, amount).

### 3. 👤 Get Deal Owner (HubSpot)
- Retrieves owner’s name & email for personalization.

### 4. 🧠 AI Content Generation (GPT-4o-mini)
- Custom prompt uses engagement + deal + owner data.
- Generates concise, professional outreach email.

### 5. 🛠 Formatter (Zapier)
- Cleans unwanted characters or text artifacts.
- Structures message for subject/body format.

### 6. ✉️ Create Gmail Draft
- Saves email content into deal owner’s Gmail account.

## 📈 Outcomes & Use Cases
- Eliminates manual email drafting after HubSpot updates.
- Ensures consistent, professional tone in outreach.
- Speeds up follow-up process while allowing final human review.
- Can be adapted for other CRMs and AI models.
