<div align="center">

<img src="https://img.shields.io/badge/Microsoft_365-Copilot_Cowork-0078d4?style=for-the-badge&logo=microsoft&logoColor=white" alt="M365 Copilot Cowork"/>
&nbsp;
<img src="https://img.shields.io/badge/Audience-Finance_Leaders-1B3A6B?style=for-the-badge" alt="Finance"/>
&nbsp;
<img src="https://img.shields.io/badge/Format-Hands--on_Lab-E8327A?style=for-the-badge" alt="Hands-on Lab"/>

<br/><br/>

# Copilot Cowork Lab — Finance Edition

**From "AI tool I prompt" to "AI coworker I delegate to"**

*A hands-on session by [April Dunnam](https://youtube.com/@aprildunnam), Principal Cloud Advocate · Microsoft*

<br/>

[📥 Download Session Deck](#-session-materials) · [⚡ Quick-Start Prompts](#-copy-paste-prompts) · [🔧 Starter Skills](#-starter-skills) · [💡 Pro Tips](#-pro-tips) · [📚 Resources](#-resources)

</div>

---

## What This Repo Contains

Everything from the session in one place — so you can go from watching to doing without hunting for anything.

| | |
|---|---|
| 📄 **Session deck** | The full slide deck |
| ⚡ **Copy-paste prompts** | 8 Finance scenarios ready to use |
| 🔧 **Starter skills** | 4 pre-built `.md` skill files to drop into OneDrive |
| 🎯 **Challenges** | The two hands-on challenges from the session |
| 💡 **Pro tips** | What separates occasional users from daily reliers |
| 🔍 **Under the hood** | Things most people don't know about how Cowork works |
| 📚 **Resources** | Links to keep learning |

---

## 📄 Session Materials

- **[📥 Download Session Deck (PDF)](./assets/copilot-cowork-lab-finance.pptx)**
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

### Skill 1 · Variance Flash Report

`skills/variance-flash-report/SKILL.md`

```markdown
---
name: variance-flash-report
description: Builds a formatted variance flash report comparing actuals to plan. Use when asked to build a variance report, flash report, actuals vs plan, or budget vs actuals. Produces a structured Excel file with metrics, variances, flags, and narrative notes.
---

# Variance Flash Report

## Goal
Produce a ready-to-share Excel variance report that a CFO or VP Finance could open and immediately understand — no manual reformatting required. The output should follow the standard structure every time so recipients know exactly where to look.

## Sources to Check
1. Most recent actuals file in the Finance SharePoint folder (look for filenames containing "actuals," "close," or the current month/quarter)
2. Budget or plan file (look for "budget," "plan," or "forecast" in the Finance SharePoint folder)
3. Any emails this week referencing actuals, variances, or close numbers
4. Teams messages from the finance channel referencing updated figures

If specific files or numbers are provided in the conversation, use those instead.

## Excel Structure to Build

### Tab 1: Variance Summary
Build a table with these exact columns in this order:
| Category | Metric | Budget ($K) | Actual ($K) | Variance ($K) | Variance % | Flag | Notes |

**Rows to include (standard finance P&L structure):**
- Revenue section header (bold, shaded)
  - Product Revenue
  - Services Revenue
  - SaaS / Subscriptions
  - **Total Revenue** (bold, subtotal)
- Operating Expenses section header (bold, shaded)
  - Compensation & Benefits
  - Cost of Goods Sold
  - Sales & Marketing
  - Research & Development
  - General & Administrative
  - **Total OpEx** (bold, subtotal)
- **EBITDA** (bold, calculated row)
- **EBITDA Margin %** (bold, calculated row)

**Flag logic (populate the Flag column):**
- ✅ Favorable — actual better than budget (revenue over / expense under)
- ⚠️ Watch — variance between 3–7% unfavorable
- 🔴 Over — variance greater than 7% unfavorable or any item flagged in emails as escalation

**Formatting rules:**
- Unfavorable variances in red text
- Favorable variances in green text
- Section headers: dark navy fill, white text
- Subtotal rows: light blue fill, bold
- Alternate row shading on detail rows
- Freeze panes at row 5 (below column headers)
- Number format: #,##0 for dollar amounts, 0.0% for percentages

### Tab 2: Variance Notes
A plain table with three columns: Metric | Driver | Action Required

For each 🔴 or ⚠️ flagged item, write a concise one-sentence explanation of the driver and note whether action is required or it's a timing/explanation item.

### Tab 3: Trend (if prior period data is available)
A simple table showing the current metric vs. the prior 2 periods. If data is not available, leave this tab with a note: "Add prior period data here."

## Narrative Block
After the Excel is created, produce a short narrative block (5–7 bullets) summarizing:
- The headline number (revenue beat/miss, EBITDA position)
- The top 2–3 variance drivers
- Any items requiring executive attention
- Recommended framing for the CFO (e.g., "timing shift," "one-time item," "run-rate concern")

Label this: **CFO Talking Points — [Period]**

## Output Instruction
Create the Excel file, then paste the CFO Talking Points block directly in the chat so it's ready to copy into an email or deck without opening the file.

## Tone & Audience
Direct and factual. Numbers first, explanation second. This goes to finance leadership — no softening language, no filler. If a variance is bad, say it plainly and say what's being done about it.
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

### Skill 3 · Executive Update Deck

`skills/executive-update-deck/SKILL.md`

```markdown
---
name: executive-update-deck
description: Builds a structured executive update PowerPoint deck from numbers, meeting notes, or a topic brief. Use when asked to build an exec deck, leadership update, CFO presentation, board update, or quarterly business review slides. Follows a fixed 5-slide structure every time.
---

# Executive Update Deck

## Goal
Produce a polished, ready-to-present PowerPoint deck that follows the same proven structure every time — so reviewers know exactly what's on each slide and presenters don't have to rebuild the architecture from scratch. This is the deck you send to the CFO, present to the board, or use for a QBR.

## Fixed 5-Slide Structure
Every deck this skill builds follows this structure. Do not add slides. Do not reorder. If content is thin for a slide, fill it with what's available and note what the presenter should add.

---

### Slide 1: Situation & Headline
**Purpose:** One slide, one message. What is the overall status and what's the single most important thing the audience needs to know?

**Content to include:**
- A one-line headline that a CFO could read in 3 seconds and know the state of affairs (e.g., "Q2 revenue beat by 5.1%; EBITDA margin 1.9 pts below target — one-time cost event, no run-rate concern")
- An overall traffic light: 🟢 On Track / 🟡 Watch / 🔴 Needs Attention
- Period covered and date prepared
- Presenter name and distribution

**Design note:** This slide sets the tone. The headline should be confident and specific — not "Q2 Results Update."

---

### Slide 2: Key Numbers
**Purpose:** The metrics that matter, laid out so comparisons are instant.

**Content to include:**
Build a 2×3 or 2×4 grid of metric cards. Each card contains:
- Metric name
- Actual value (large, prominent)
- vs. Budget/Plan comparison
- Variance amount and percentage
- A directional indicator (↑ favorable / ↓ unfavorable)

**Standard metrics to include if data is available:**
- Total Revenue
- Total Operating Expenses
- EBITDA
- EBITDA Margin %
- Cash / Burn Rate (if relevant)
- New ACV or ARR (if revenue-generating entity)

If specific metrics are provided in the conversation, use those instead of the defaults.

---

### Slide 3: What Changed — Variance Deep Dive
**Purpose:** Explain the numbers from Slide 2. Every meaningful variance gets a plain-language driver.

**Content to include:**
For each flagged variance (anything over 5% unfavorable or specifically called out):
- Line item name
- Variance amount
- One-sentence driver explanation
- Classification: Timing | One-Time | Run-Rate Concern | Favorable
- Action being taken (or "No action required — timing only")

Format as a clean table or card layout — not a wall of bullets.

**Framing rule:** Classify every variance as one of the four types above. This forces precision and makes the CFO conversation much faster.

---

### Slide 4: Risks & Decisions Needed
**Purpose:** What does the audience need to know, decide, or approve before the next meeting?

**Content to include:**
Two sections on one slide:

**Risks / Items to Watch:**
- Item name
- Potential impact ($)
- Likelihood: High / Medium / Low
- Mitigation in place (yes/no, one line)

**Decisions Needed:**
- Decision statement (phrased as a question: "Do we approve Scenario B headcount?")
- Owner of the decision
- Deadline
- Recommended answer (state a recommendation — do not leave blank)

If there are no open decisions, say so explicitly: "No decisions required this period."

---

### Slide 5: Next Steps & Timeline
**Purpose:** Leave the audience knowing exactly what happens next and who owns it.

**Content to include:**
A clean timeline or action table with:
- Action item
- Owner (name, not just role)
- Due date
- Status (if already in progress)

Add a "Next Review" block at the bottom:
- Date of next meeting
- Pre-read owner and due date
- Key question to be answered by then

---

## Sources to Use
Pull content from (in priority order):
1. Numbers, decisions, or notes provided directly in the conversation
2. Meeting notes documents in OneDrive or SharePoint
3. Emails from the past week referencing the relevant topic
4. Prior version of a similar deck (for comparison and structure reference)
5. Teams messages from the finance channel

## Slide Design Principles
- Maximum 5 bullet points per slide — if there's more content, cut it
- Every slide has a clear header and a one-line "so what" subheader
- No slide should require the presenter to explain what they're looking at
- Numbers are always: actual first, comparison second, variance third
- Traffic lights and directional arrows help the eye move faster than prose

## Tone
Executive. Confident. No hedge language ("it appears," "seems to suggest," "may potentially"). Every statement is either a fact, a clearly labeled estimate, or a clearly labeled recommendation. If something is unknown, say it's unknown and note when it will be resolved.

## Delivery
After building the deck, provide:
1. The PowerPoint file
2. A one-paragraph "presenter notes" summary in chat — the key things to say on each slide in spoken form, not reading the slides verbatim---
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

### Skill 4 · Month End Close Checklist

`skills/month-end-close-checklist/SKILL.md`

```markdown
---
name: month-end-close-checklist
description: Reads the close calendar, emails, and Teams to build a prioritized close checklist by owner with due dates. Posts the checklist to the finance Teams channel and sets up a daily 9am status ping until close is complete. Use when close starts, when asked to set up the close tracker, or when asked what's left to close.
---

# Month-End Close Checklist

## Goal
Take the chaos of month-end close — emails in 6 threads, deadlines scattered across calendars, owners unclear — and turn it into a single source of truth that the whole team sees and updates. Run this at the start of close. It does the setup work so you can focus on the actual close.

## Phase 1: Intelligence Gathering
Before building the checklist, collect from these sources:

**Calendar:**
- Any events in the next 2 weeks with "close," "subledger," "CFO package," "consolidation," or "[month] close" in the title
- Extract: event name, date, time, attendees

**Email (past 7 days and upcoming):**
- Emails referencing close deadlines, subledger submissions, CFO package timing, or month-end
- Extract: sender, deadline mentioned, task implied, any escalations

**Teams — finance channel (past 5 days):**
- Any messages about close status, outstanding items, blockers, or assignments
- Extract: who said what, what task was referenced, any "I'll have it by [date]" commitments

**SharePoint / OneDrive:**
- Look for a prior month's close checklist or close calendar document
- If found, use it as the template for task structure and ownership

## Phase 2: Build the Checklist

Create a structured checklist with these columns:

| # | Task | Owner | Due Date | Due Time | Dependencies | Status | Notes |
|---|------|-------|----------|----------|--------------|--------|-------|

**Standard close tasks to include (supplement with anything found in sources above):**

**Week 1 — Subledger Close**
- Accounts Payable subledger submission
- Payroll accrual confirmation
- Fixed assets / depreciation posting
- Intercompany eliminations
- Revenue recognition entries
- Deferred revenue schedule
- Warranty / reserves true-up
- FX translation (if applicable)

**Week 2 — Consolidation & Review**
- Consolidated trial balance review
- Management accounts first draft
- Variance analysis vs. plan (link to Variance Flash Report skill)
- CFO package draft
- Controller review and sign-off
- CFO package final submission

**Cross-cutting (add owners from emails/Teams):**
- Cash reconciliation
- Bank reconciliation sign-off
- Intercompany confirmation
- Audit support items (if applicable)

**Dependency logic:**
- Mark any task that cannot start until another is complete with the dependency task number
- Flag circular dependencies if found

**Status values:**
- ⬜ Not Started
- 🟡 In Progress
- ✅ Complete
- 🔴 Overdue
- ⏸️ Blocked

## Phase 3: Ownership Assignment
For each task, assign the owner based on:
1. Explicit assignment found in emails or Teams
2. Prior month's checklist ownership (if file was found)
3. Role-based default (AP = Treasury/Accounting, Payroll = Payroll/HR Finance, Revenue Rec = FP&A, Consolidation = Controller)
4. If owner cannot be determined: mark as "⚠️ Owner TBD" in red

## Phase 4: Post to Teams
After the checklist is built:

1. Post a formatted summary to the Finance Teams channel with this structure:

---
**📋 [Month] Close — Tracking Starts Now**
Close period: [start date] → [CFO package due date]

**This week's critical deadlines:**
- [Task] — [Owner] — Due [Date]
- [Task] — [Owner] — Due [Date]

**[X] tasks assigned | [X] owners | [X] items need owner confirmed**

Full checklist: [link to file]

---

2. Tag each named owner with an @mention so they see their assignments
3. Pin the message to the channel

## Phase 5: Daily Status Ping (Schedule This)
Set up a recurring daily message at 9:00am on each close business day that reads:

---
**☀️ Close Day [N] — Daily Status Check**
[Date] | [X] days until CFO package due

**Still open:**
- [Task] — [Owner] — Due [Date] — [Days remaining/overdue]

**Completed since yesterday:**
- ✅ [Task] — [Owner]

**Needs attention:**
- 🔴 [Any overdue or at-risk items]

---

Continue the daily ping until all tasks are marked complete or the CFO package is submitted.

## Output
1. The complete checklist (offer as Excel or paste as formatted table in Teams)
2. The Teams channel post (drafted and ready to send — ask for confirmation before posting)
3. Confirmation that the daily 9am ping is scheduled

## Important Behaviors
- Never mark a task complete without evidence from email, Teams, or a direct statement in the conversation
- Always flag tasks with no owner rather than guessing
- If a deadline has already passed for an open task, mark it 🔴 immediately and flag it prominently
- Ask before tagging individuals in Teams if names are uncertain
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

## 🗓️ Your Action Plan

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

*Contributor: [hrithik8050](https://github.com/hrithik8050)*

<br/>

<img src="https://img.shields.io/badge/Agent_Academy-aka.ms%2Fagent--academy-E8327A?style=flat-square" alt="Agent Academy"/>
&nbsp;
<img src="https://img.shields.io/badge/YouTube-%40aprildunnam-FF0000?style=flat-square&logo=youtube&logoColor=white" alt="YouTube"/>
&nbsp;
<img src="https://img.shields.io/badge/Microsoft-Cloud_Advocate-0078D4?style=flat-square&logo=microsoft&logoColor=white" alt="Microsoft"/>

</div>
