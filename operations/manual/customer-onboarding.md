---
team: "Customer Success"
owner: "Maya Chen"
status: "Active"
last_verified: "2026-01-10"
---

# Lead-to-Onboard Pipeline SOP

> *Example file for the fictional company Stackwise. Replace with your own company's process.*

*Drafting date: 2026-01-10 | Team: Customer Success | Frequency: Per new customer*

---

## 🔵 START HERE: Overview

When Sales closes a deal, Customer Success takes ownership and guides the new customer from signed contract to active, engaged user — within 14 days. This process protects against churn caused by slow starts and unclear expectations.

## 📋 Prerequisites

- **Systems**: HubSpot (CRM), Stackwise Admin Panel, Google Calendar, Notion (internal CS notes)
- **Permissions**: CS admin access to Stackwise workspace provisioning
- **Inputs**: Closed-won notification from HubSpot, signed contract, Sales handoff note (see Step 1)

## 🛠️ Step-by-Step Instructions

### Step 1: Receive Sales Handoff
1. When a deal moves to `Closed-Won` in HubSpot, Sales must complete the **Handoff Note** (HubSpot deal field) before CS is notified. If missing, request it before proceeding — do not start onboarding blind.
2. Review the Handoff Note for: company size, primary use case, key stakeholder name and role, any commitments made during the sales process.
   - *Pro-tip: Flag any promises Sales made that are outside standard scope (e.g. custom integrations, white-glove setup). Align with Sales before the kickoff call — never let the customer surface a mismatch first.*
3. Create a CS record in Notion under `Customers > Active Onboarding` using the onboarding tracker template.

### Step 2: Send Welcome Email (Day 0)
1. Within 4 business hours of handoff, send the welcome email from the CS owner's address (not a no-reply alias).
2. The email must include: a personal intro, workspace setup link, kickoff call scheduling link (Calendly), and expected timeline (active in 14 days).
   - *Pro-tip: Reference something specific from the sales process ("I heard you're trying to solve X") — it signals continuity and builds trust immediately.*
3. Log the send date in the Notion onboarding tracker.

### Step 3: Provision Workspace (Day 0–1)
1. In the Stackwise Admin Panel, create the customer's workspace using their company domain.
2. Set the plan tier as confirmed in the contract. Do not upgrade or downgrade without written confirmation.
3. Add the primary stakeholder as Workspace Admin and send their invite separately from the welcome email.
   - *Pro-tip: If the customer has SSO requirements, flag this immediately to Engineering via the `#cs-escalations` Slack channel — SSO setup takes 2–3 business days and will block activation if left late.*

### Step 4: Run Kickoff Call (Day 2–4)
1. Confirm the call 24 hours in advance with a calendar reminder and a one-line agenda.
2. During the call, cover: their top 3 goals for using Stackwise, who else on their team will be users, any technical constraints, and agreed success milestones for Day 14.
3. Record the call (with consent) and drop the transcript into `inbox/pending/` for processing.
   - *Pro-tip: Ask "What would make this a failure in 90 days?" — the answer reveals unstated expectations and gives you something concrete to work against.*
4. After the call, send a follow-up summary email with the agreed milestones within 2 hours.

### Step 5: Monitor Activation Milestones
1. **Day 3 check**: Has the primary stakeholder logged in? Have they created at least one document? If not, send a short check-in message (not a call).
2. **Day 7 check**: Are there 3+ team members active? Has the first SOP or process been documented? If not, offer a 20-minute working session.
3. **Day 14 review**: Schedule a 30-minute review call. Review the milestones agreed in the kickoff. Mark onboarding complete or flag for extended support.
   - *Pro-tip: Use the Day 14 call to ask for a short testimonial or case study intro if the customer is visibly successful. Strike while the value is fresh.*

### Step 6: Hand Off to Ongoing Customer Success
1. Move the Notion record from `Active Onboarding` to `Active Customers`.
2. Set the next scheduled touchpoint (30-day check-in) in HubSpot.
3. Write a one-paragraph handoff note summarising: what the customer uses Stackwise for, who the key contacts are, any open risks or follow-ups, and what made onboarding go well or poorly.
   - *Pro-tip: The handoff note is the most important thing you write. If you leave this vague, the next CS person starts from zero — which is exactly the "Dave Risk" this Company OS exists to prevent.*

## ⚠️ Edge Cases & Troubleshooting

- **If the customer goes dark after signing**: Send one email and one LinkedIn message on Day 3. If no response by Day 5, loop in the Sales rep who closed the deal — they have the relationship. Do not chase more than twice without Sales involvement.
- **If the primary stakeholder leaves the company during onboarding**: Pause the process, contact the Sales rep, and identify a new champion before continuing. Do not proceed with a workspace that has no internal owner.
- **If SSO setup is blocking activation**: Escalate immediately to `#cs-escalations`. Offer the customer a temporary password login as a workaround so the rest of onboarding can proceed in parallel.
- **If Sales made a commitment not in the contract**: Do not fulfil it unilaterally. Escalate to CS Lead and Sales Manager within 24 hours. Document the commitment in HubSpot.

## 🔗 Related Documentation

- [_template.md](operations/manual/_template.md) — Base SOP template
- [foundation/objectives.md](foundation/objectives.md) — Reducing churn is a current company priority; onboarding quality is a direct input

---

*AI Agent Note: When updating this doc from an inbox transcript, add any new edge cases or tips discovered during the process. Pay particular attention to new failure modes in Step 5 (activation milestones) as this is the most variable part of the process.*
