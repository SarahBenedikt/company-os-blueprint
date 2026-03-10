# Onboarding Process Brain-Dump — Zoom Transcript
*Date: 2025-11-14 | Participants: Maya Chen (CS Lead), Tom Reyes (CS), Jake Park (Sales)*
*Session goal: Document the onboarding process before Maya goes on leave. "Write it down or it doesn't exist."*

---

**[00:02]**
**Maya:** Okay so the goal today is just to get everything out of my head about how we onboard customers. Tom, you've done it with me enough times — jump in if I miss anything. Jake, you're here because Sales needs to know what happens after you hand a customer to us.

**Jake:** Yeah I've been flying blind on that honestly.

**Maya:** Exactly. Okay so — it starts the moment a deal moves to Closed-Won in HubSpot. That's our trigger. But here's the thing — I need a handoff note from Sales before I do anything. If it's not there, I'm going in blind and that always goes badly.

**Jake:** What do you need in the note?

**Maya:** Company size, what they told you they're trying to solve, who the main contact is and their actual role — not just "champion" — and anything you promised them that isn't in the standard offering.

**Jake:** Oh god. The custom integration thing.

**Maya:** Yes. The custom integration thing. [laughs] I found out about that on the kickoff call once. Never again. If Sales has made a commitment outside scope, I need to know before I pick up the phone.

**[04:31]**
**Tom:** What's the SLA on the welcome email?

**Maya:** Same day, ideally within four hours of the handoff. And it has to come from me or whoever owns the account — not a no-reply. People ignore those. The email has a Calendly link for the kickoff, their workspace setup link, and a rough timeline so they know what to expect.

**Tom:** Do you write it from scratch each time?

**Maya:** I have a template but I always change the first paragraph. I'll try to reference something specific from what Jake told me about the deal — like "I heard you're dealing with X" — it matters. It tells the customer that Sales actually talked to us.

**[08:15]**
**Maya:** Then provisioning. We create the workspace in the admin panel using their domain, set the plan tier from the contract — don't guess, don't upgrade them, just what's in the contract — and the primary contact gets an Admin invite. That goes out separately from the welcome email.

**Tom:** What about SSO?

**Maya:** Good catch. SSO is a nightmare if we leave it late. If they have SSO requirements, Engineering needs to know on day one. It takes two to three business days minimum. I always check in the welcome email now — I ask if they have strict IT policies on external domains. Most people don't think to tell us unless we ask.

**Jake:** That's why Hartfield Corp took so long to activate?

**Maya:** Exactly. Their invite emails were blocked by their corporate filter for four days. We thought they were ghosting us. They thought we were ghosting them. It was a disaster. Now I ask upfront.

**[14:47]**
**Maya:** Kickoff call is day two or three, ideally. I send the Calendly link in the welcome email so they can book directly. If I wait to coordinate manually it slips to day five, day six. The call itself — I cover their top three goals, who else on the team will be using it, any tech constraints, and we agree on what success looks like at day fourteen.

**Tom:** The failure question.

**Maya:** Yes. "What would make this a failure in ninety days?" I ask it every single time. You get stuff out of that question that you'd never get otherwise. It surfaces what they're actually worried about.

**Tom:** I ask that now too. It's gold.

**Maya:** After the call I send a summary within two hours. Not the next day. Two hours. While it's fresh and while they're still thinking about it.

**[19:03]**
**Maya:** Then it's milestone monitoring. Day three — have they logged in? Have they done anything? If not, I send one message. Not a call, just a short note. Day seven — are there at least three team members active? Have they documented something? If the answer is no on both, I offer a twenty minute working session. Not a pitch, just "let me help you get started."

**Tom:** And day fourteen?

**Maya:** Thirty minute review call. We go through the milestones we agreed on the kickoff. If they hit them, great — I try to get a testimonial reference at that point, the value is freshest. If they didn't hit them, we figure out why and either extend support or flag it as an at-risk account.

**Jake:** What happens after that?

**Maya:** I write a handoff note — I know, ironic — and move them to Active Customers. The note has to have: what they use it for, who the key contacts are, any open risks, and what went well or badly in onboarding. That note is the whole point. If I get hit by a bus, the next CS person needs to be able to pick it up without calling me.

**[24:19]**
**Tom:** What if they go dark after signing?

**Maya:** One email, one LinkedIn message on day three. If nothing by day five, loop in Jake's team — Sales has the relationship. I don't chase more than twice without Sales involved.

**Jake:** That's fair.

**Maya:** And if the champion leaves mid-onboarding — which has happened twice this year — we stop. We don't keep going with nobody owning the workspace on their side. We find a new champion first.

**Tom:** What about the IT firewall thing again, is there a fix?

**Maya:** Ask in the welcome email. That's it. We can't fix their IT policy, we can just get ahead of it.

**[27:44]**
**Maya:** I think that's most of it. Tom, anything I missed?

**Tom:** The Calendly thing. We used to try to coordinate manually and it was chaos. That was a big one.

**Maya:** Right. Yeah. Calendly link in the email. That's the fix. Simple but we weren't doing it.

**Jake:** This is really useful. I didn't realise how much was in your head.

**Maya:** That's why we're doing this. Okay, can someone turn this into a proper doc? Because I'm not going to have time before I'm out.

---

## 🤖 AI Processing Summary
*This file was processed on 2025-11-15 using the `process-inbox` prompt.*

**Source file**: `inbox/pending/2025-11-14-onboarding-process-braindump.md`
**Output**: New document created — `operations/manual/customer-onboarding.md`

**What was extracted:**
- Full 6-step onboarding process (Sales handoff → Welcome email → Provisioning → Kickoff call → Milestone monitoring → Handoff to ongoing CS)
- 4 edge cases: customer goes dark, champion leaves, SSO firewall block, out-of-scope Sales commitments
- Pro-tips: "What would make this a failure?" question, two-hour follow-up rule, Calendly link in welcome email
- Linked to `foundation/objectives.md` (churn reduction is a current priority)

**Flagged for human review**: None — Maya's walkthrough was unambiguous. Tom and Jake's contributions were incorporated as edge cases and confirmations.

**Moved to**: `inbox/processed/` ✅

> *This is the transcript that generated the [Lead-to-Onboard Pipeline SOP](../../operations/manual/customer-onboarding.md). Read that doc to see what the AI produced from this conversation.*
