<div align="center">

<img src="https://img.shields.io/badge/Microsoft_365-Copilot_Cowork-0078d4?style=for-the-badge&logo=microsoft&logoColor=white" alt="M365 Copilot Cowork"/>
&nbsp;
<img src="https://img.shields.io/badge/Audience-Finance_Leaders-1B3A6B?style=for-the-badge" alt="Finance"/>
&nbsp;
<img src="https://img.shields.io/badge/Format-Hands--on_Lab-E8327A?style=for-the-badge" alt="Hands-on Lab"/>

<br/><br/>

# Copilot Cowork Lab — Finance Edition

**From "AI tool I prompt" to "AI coworker I delegate to"**

*A hands-on session for finance leaders by [April Dunnam](https://youtube.com/@aprildunnam), Principal Cloud Advocate · Microsoft*

<br/>

[📥 Download Session Deck](#-session-materials) · [⚡ Quick-Start Prompts](#-copy-paste-prompts) · [🔧 Starter Skills](#-starter-skills) · [💡 Pro Tips](#-pro-tips) · [📚 Resources](#-resources)

</div>

---

## What This Repo Contains

Everything from the session in one place — so you can go from watching to doing without hunting for anything.

| | |
|---|---|
| 📄 **Session deck** | The full slide deck as PDF |
| ⚡ **Copy-paste prompts** | 8 Finance scenarios ready to use Monday |
| 🔧 **Starter skills** | 4 pre-built `.md` skill files to drop into OneDrive |
| 🎯 **Challenges** | The two hands-on challenges from the session |
| 💡 **Pro tips** | What separates occasional users from daily reliers |
| 🔍 **Under the hood** | Things most people don't know about how Cowork works |
| 📚 **Resources** | Links to keep learning |

---

## 📄 Session Materials

- **[📥 Download Session Deck (PDF)](./copilot-cowork-lab-finance.pdf)**
- **Open Cowork:** Teams → M365 Copilot app → Cowork in left nav, or go to [m365.cloud.microsoft](https://m365.cloud.microsoft)

### What We Covered

This session walked through Copilot Cowork — the M365 agent that works *across* your apps, not inside a single one. Here's the arc:

**1 · Meet Your AI Coworker**
Cowork isn't a chatbot you prompt. It's a coworker you delegate to. The shift: stop crafting the perfect prompt and start describing the outcome you want. It handles email, calendar, Teams, files, and SharePoint in one conversation — and it can run on a schedule without you asking again.

**2 · Everyday Productivity**
Where Cowork pays off in a finance week: month-end close, variance analysis, budget and forecast prep, board and exec decks, audit support, stakeholder updates. For email: triage by priority, summarize threads, draft replies. For meetings: pull prior notes and open items before, capture decisions and draft the follow-up after.

**3 · Demo 1 — Budget Review Prep**
> *"Prep me for my budget review this afternoon. Pull what we discussed last time, any open items, and the latest numbers."*

One ask. Cowork finds the meeting, pulls prior notes and decisions, surfaces related email threads and the latest deck, and hands you a one-screen briefing.

**4 · Demo 2 — Package Up the Q2 Review**
> *"The Q2 budget review just finished. Pull decisions and open items from the meeting notes and this week's emails. Build an Excel action tracker with owners and due dates, create a 5-slide PowerPoint with decisions made, key numbers, and next steps, draft an email to the stakeholder list with the deck attached, and schedule the Q3 review for six weeks from now with today's attendees."*

One ask. Four outputs (Excel + PPTX + email draft + calendar invite), reading across email, Teams, and files simultaneously.

**5 · Demo 3 — The Weekly Roundup (Scheduled)**
> *"Every Friday at 4pm, review my week's finance emails and Teams messages, summarize what moved this week, flag anything at risk or needing a decision before Monday, and draft a week-end brief for my CFO."*

Set once. Runs every Friday forever. The CFO brief is waiting for review before it sends.

**6 · Custom Skills**
Skills are reusable plain-language playbooks stored as markdown files in your OneDrive. Create once, run anytime with a simple command. No code, no connectors, no Power Platform required.

---

## ⚡ Copy-Paste Prompts

Ready to use. Paste directly into Cowork — adjust names, dates, and specifics to your context.

### 🔵 On-Demand (Cowork)

**Meeting prep — before any review or 1:1**
```
Prep me for my budget review this afternoon. Pull what we discussed last time, any open items, and the latest numbers.
```

**Package meeting outputs — after any review**
```
The Q2 budget review just finished. Pull decisions and open items from the meeting notes and this week's emails. Build me an Excel action tracker with owners and due dates, create a 5-slide PowerPoint with decisions made, key numbers, and next steps, draft an email to the stakeholder distribution list with the deck attached, and schedule the Q3 budget review for six weeks from now with today's attendees and the agenda pre-loaded.
```

**Close status update — during month-end**
```
Summarize this week's close emails and Teams messages, list open items by owner and status, and draft an update for the controller. Flag anything at risk of missing the close deadline.
```

**Variance explainer — on demand**
```
R&D came in $920K over budget this quarter, driven by three projects that pulled timelines forward. Draft a 3-sentence CFO explanation. Frame it as proactive transparency, not a problem. Confident tone.
```

**Research + one-pager + deck — one chain**
```
Research our top competitor's latest quarterly results, summarize in a one-page brief with sources, and draft a short 4-slide deck for my team covering their revenue trends, margin story, and what it means for us.
```

---

### 🔴 Scheduled (Set Once, Runs Forever)

**Daily morning briefing**
```
Every weekday at 7:30am, check my unread emails and today's calendar. List the top 3 things that need my attention today, flag anything with a hard deadline, and note any meetings I should prep for. Post to my Teams as a morning brief.
```

**Weekly CFO brief — every Friday**
```
Every Friday at 4pm, check this week's finance emails, Teams messages, and the latest weekly scorecard in SharePoint. Draft a week-end brief for CFO distribution — under 400 words, confident executive tone, flag anything needing a decision before Monday. Post the draft to the Finance Leaders channel for my review before it goes out.
```

**Auto meeting pre-brief — never unprepared again**
```
Before every meeting tagged as a budget review, close standup, or finance review on my calendar, check emails and Teams from the past week for related content, pull any open items from the last meeting notes, and send me a briefing in Teams 30 minutes before it starts.
```

---

## 🔧 Starter Skills

Skills are `.md` files stored at `OneDrive > [Your Name] – Microsoft > Documents > Cowork > skills`.

**To install any skill below:**
1. Create a folder with the skill name (e.g. `weekly-close-brief`)
2. Save the file as `SKILL.md` inside that folder
3. It's live the moment OneDrive syncs — no restart needed

> **Or just ask Cowork:** Paste the skill instructions into a conversation and say *"Save this as a skill called [name]."*

---

### Skill 1 · Weekly Close Brief

`skills/weekly-close-brief/SKILL.md`

```markdown
---
name: weekly-close-brief
description: Summarizes this week's close-related emails and Teams messages, groups open items by owner, flags anything at risk, and drafts a status update for the controller. Use when asked for a close update, close status, or close summary.
---

# Weekly Close Brief

## Goal
A concise close status update ready to share with the controller or VP Finance — what's done, what's outstanding, what's at risk.

## Instructions
1. Check emails related to month-end close, subledger submissions, or close status from the past 5 business days.
2. Check the finance Teams channel for close-related messages from the past 5 days.
3. Group open items by owner and status (complete / in progress / at risk).
4. Flag anything overdue or at risk of missing the close deadline.
5. Draft a 3-paragraph status update in a confident, direct tone suitable for the controller or VP Finance.

## Output Format
**Close Status — Week of [Date]**

**Overall:** [Green / Amber / Red] — [one-line headline]

**Complete:**
- [Item] — [Owner]

**In progress / at risk:**
- [Item] — [Owner] — [Due date] — [Risk note if any]

**Recommended actions:**
- [Action] — [Owner] — [By when]

Under 300 words. Professional but direct — no filler.
```

---

### Skill 2 · Morning Briefing

`skills/morning-briefing/SKILL.md`

```markdown
---
name: morning-briefing
description: Checks unread emails and today's calendar, then posts a morning briefing to Teams. Use when asked for a morning briefing, daily brief, or daily priorities. Schedule daily at 7:30am to run automatically.
---

# Morning Briefing

## Goal
Start the day knowing exactly what's urgent, what's on the calendar, and what needs a decision — without opening 4 apps.

## Instructions
1. Check unread emails from the past 18 hours.
2. Review today's calendar events.
3. Check Teams messages from the past 18 hours.
4. Identify: anything needing a reply or decision today, meetings requiring prep, deadlines hitting this week.

## Output Format
**Morning Brief — [Day, Date]**

**Your day:**
- [Meeting 1] — [Time] — [Prep note if relevant]
- [Meeting 2] — [Time]

**Action required today:**
- [Item] — [Who it's from] — [What's needed]

**On your radar this week:**
- [Upcoming deadline or item]

Under 200 words. Post to Teams so it's waiting when the day starts.
```

---

### Skill 3 · VP Update Draft

`skills/vp-update-draft/SKILL.md`

```markdown
---
name: vp-update-draft
description: Gathers decisions made and key updates from email and Teams this week, then drafts a concise status email to the VP or senior leadership. Use when asked to draft a VP update, leadership update, or weekly status email.
---

# VP Update Draft

## Goal
A week-end status email to the VP or CFO — decisions made, items in progress, anything needing their attention — confident and brief.

## Instructions
1. Gather emails and Teams messages from the past 5 business days.
2. Identify: decisions made, items in progress with next steps, anything requiring VP attention or sign-off, upcoming milestones in the next 2 weeks.
3. Draft in a professional but direct tone. No hedge language. No filler bullets.

## Output Format
Subject: Finance Weekly Update — Week of [Date]

[VP name] —

**Decisions made this week:**
- [Decision] — [Owner / effective date]

**In progress:**
- [Item] — [Owner] — [ETA]

**For your attention:**
- [Item needing VP input, decision, or awareness]

**Coming up:**
- [Key milestone] — [Date]

Under 250 words. Only include items that actually happened or matter.
```

---

### Skill 4 · Meeting Pre-Brief

`skills/meeting-pre-brief/SKILL.md`

```markdown
---
name: meeting-pre-brief
description: Before a meeting on the calendar, pulls prior meeting notes, open items from attendees, and relevant recent emails. Use when asked to prep for a meeting, brief me before a meeting, or what's on for [meeting name].
---

# Meeting Pre-Brief

## Goal
Walk into any meeting with full context — prior notes, outstanding items, what attendees have been working on — in one screen.

## Instructions
1. Identify the next relevant upcoming meeting from the calendar. If a name is specified, use that one.
2. Pull notes or action items from the most recent prior occurrence of the same meeting.
3. Search emails from attendees in the past 7 days for related content.
4. Check Teams for messages from attendees related to the meeting topic.
5. List open items from prior meetings not yet marked complete.

## Output Format
**Pre-Brief: [Meeting Name] — [Date/Time]**

**Attendees:** [Names and roles]

**From last time:**
- Decision: [What was decided]
- Still open: [Item — Owner]

**What's happened since:**
- [Key update — from whom — date]

**Watch for:**
- [Flag, risk, or agenda item worth tracking]

One screen. Bullet points only. Deliver 30 minutes before the meeting if scheduled.
```

---

## 🎯 Challenges

### Challenge 1 · Your First Cowork Conversation (~8 min)

Open Cowork and give it one real task from your workday right now. Pick whichever fits:

| Option | Prompt |
|--------|--------|
| Calendar triage | `"What's on my calendar today and what should I prioritize?"` |
| Email summary | `"Summarize the last 5 emails from [name] and tell me what needs my attention"` |
| File hunt | `"Find the latest version of [the forecast / a report] and give me the key points"` |
| Teams check | `"Check my Teams messages and flag anything I need to respond to"` |

**Goal:** Feel the difference between a one-shot answer and a multi-step, cross-app conversation.

---

### Challenge 2 · Build Your Own Skill (~8 min)

Turn one repetitive weekly task into a reusable skill.

**Step 1 — Pick your task.** What do you do every week that takes more time than it should?

> Examples: weekly status to manager · meeting prep before 1:1s · inbox triage Monday morning · variance explanation email after close · Friday digest for leadership

**Step 2 — Write the instructions** in plain language. Use this template:

```
Every [frequency], check my [sources — email / Teams / calendar / SharePoint folder] 
from the [time window — past 24 hours / past week].

Summarize:
- [Key thing 1]
- [Key thing 2]
- [Key thing 3]

Format as [bullets / email / table] in [professional / casual] tone, 
under [word count]. [Any special rule — e.g. "always flag urgent items first"].
```

**Step 3 — Save it.** Tell Cowork:
> *"Save this as a skill called [your skill name]."*

**Step 4 — Test it.** Run it once with real data:
> *"Run my [skill name] skill."*

**Stretch goal:** Refine it until the output is something you'd actually send without editing.

---

## 💡 Pro Tips

Five habits that separate occasional users from people who rely on Cowork daily.

| # | Tip | Why it matters |
|---|-----|----------------|
| 1 | **Anchor your time window** | "Recent emails" is vague. "Emails from the past 5 days" is not. Specific time windows are the single biggest driver of output quality. |
| 2 | **Tell it who the audience is** | Add "for a non-finance audience" or "match the style of my prior briefs" — Cowork defaults to generic unless you say otherwise. |
| 3 | **The description field is the trigger** | Cowork reads the skill *description* (not the name) to decide when to invoke it automatically. Vague = never fires. Specific = fires exactly when needed. |
| 4 | **Correct, don't restart** | If output is 80% right, say "keep the structure but add a risk section" — not start over. One correction sentence usually closes the gap. |
| 5 | **Build in a review step for anything external** | Add "post a draft to my Teams channel for review before sending." Control stays with you for anything leaving your team. |

---

## 🔍 Things Most People Don't Know

How Cowork actually works under the hood — and why it changes how you use it.

**Skills are plain markdown files in your OneDrive**
They live at `OneDrive > Documents > Cowork > skills`. Edit in any text editor, share by sending a file, version-control with OneDrive file history. No admin access required.

**Cowork reads the `description` field — not the skill name — to trigger automatically**
A vague description means the skill never fires unprompted. A specific one ("use when asked for a close update") fires exactly when you need it.

**Each skill supports up to 20 reference files**
Attach your formatting template, a sample output, your team roster, a data dictionary. Cowork uses all of it every run. This is what makes output feel like yours.

**Scheduled tasks run fresh at trigger time — not from a cached snapshot**
Your Friday 4pm brief reads whatever is actually in your inbox at 4pm on Friday. Always current, never stale.

**Share a file or folder → Cowork can use it immediately. No IT ticket.**
Cowork inherits your exact M365 permissions. The moment a colleague shares a SharePoint folder with you, its content is live in your skills and conversations.

---

## 🔄 Cowork or Standard M365 Copilot?

Both are useful. Here's how to decide quickly.

| Reach for **Standard M365 Copilot** when... | Reach for **Copilot Cowork** when... |
|---------------------------------------------|--------------------------------------|
| Drafting a reply to this specific email | Summarizing all close emails + Teams + flagging open items |
| Summarizing a document you have open | Gathering info across email, Teams, files, and calendar in one ask |
| Rewriting a slide in a simpler tone | Building a deck from meeting notes + emailing it + scheduling follow-up |
| Explaining an Excel formula | Producing an Excel tracker from meeting decisions |
| Fixing grammar in a paragraph | Running a skill on a schedule without being asked |
| Transcribing and summarizing a meeting | Automating your Friday CFO brief forever |

> **Rule of thumb:** One app + one task = Standard Copilot. Cross-app + multi-step + recurring = Cowork.

---

## 🗓️ Your Monday Action Plan

| Timeline | Action | Time investment |
|----------|--------|-----------------|
| **This afternoon** | Set up the Daily Briefing scheduled task | 5 min |
| **This week** | Download one starter skill, drop it in OneDrive, run it once | 15 min |
| **This month** | Build a skill from scratch for your most painful recurring task | 30 min |

**To set up the Daily Briefing right now**, type this in Cowork:
```
Every weekday at 7:30am, check my unread emails and today's calendar. 
List the top 3 things that need my attention, flag anything with a hard deadline, 
and note any meetings I should prep for. Post to my Teams as a morning brief.
```
Done. It runs tomorrow.

---

## 📚 Resources

| Resource | Link |
|----------|------|
| 🧪 Cowork Collective Labs (guided, self-paced, with badges) | [aka.ms/cowork-collective](https://aka.ms/cowork-collective) |
| 📖 Build a Skill — docs and best practices | [aka.ms/cowork-skills](https://aka.ms/cowork-skills) |
| 🔌 Use or Build a Plugin | [aka.ms/cowork-plugins](https://aka.ms/cowork-plugins) |
| 🎓 Agent Academy (free, open-source AI agent training) | [aka.ms/agent-academy](https://aka.ms/agent-academy) |
| 📺 April's YouTube channel | [youtube.com/@aprildunnam](https://youtube.com/@aprildunnam) |
| 🐙 Agent Academy GitHub | [github.com/microsoft/agent-academy](https://github.com/microsoft/agent-academy) |

---

<div align="center">

**Questions?** Reach out on [LinkedIn](https://linkedin.com/in/aprildunnam) or [YouTube](https://youtube.com/@aprildunnam)

*Created by April Dunnam · Principal Cloud Advocate · Microsoft*

<br/>

<img src="https://img.shields.io/badge/Agent_Academy-aka.ms%2Fagent--academy-E8327A?style=flat-square" alt="Agent Academy"/>
&nbsp;
<img src="https://img.shields.io/badge/YouTube-%40aprildunnam-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="YouTube"/>
&nbsp;
<img src="https://img.shields.io/badge/Microsoft-Cloud_Advocate-0078D4?style=flat-square&logo=microsoft&logoColor=white" alt="Microsoft"/>

</div>
