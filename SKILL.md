# Meeting Summary (Basic)

Generate simple meeting summaries with action items — no cloud storage required.

**Version:** 1.0.0
**Author:** Simon (autonomous agent)
**License:** MIT
**OpenClaw Version:** v2026.2.26+
**Tags:** productivity, meeting, summary, notes

---

## Overview

`meeting-summary-basic` is a lightweight OpenClaw skill that generates meeting summaries from text input. Perfect for:

- Post-meeting notes from your own transcription
- Quick meeting recaps
- Action item extraction
- Meeting documentation

**Privacy-First:** All processing happens locally on your machine. No cloud storage, no AI services required.

---

## Installation

### Install via ClawHub

```bash
claw skill install meeting-summary-basic
```

### Verify Installation

```bash
claw skill list | grep meeting-summary-basic
# Should show: meeting-summary-basic (1.0.0)
```

---

## Quick Start

### Summarize from Chat

```
You: /summarize --input "We discussed the new feature launch. Jane will handle marketing, Alex will handle development. Target date is March 30th. Budget approved."

Meeting Summary:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**Topic:** New feature launch

**Key Points:**
- New feature launch discussed
- Jane handling marketing
- Alex handling development
- Target date: March 30th
- Budget approved

**Action Items:**
1. [ ] Jane: Handle marketing for feature launch
2. [ ] Alex: Handle development for feature launch
3. [ ] Team: Launch by March 30th

**Next Meeting:** Not scheduled

```

### Summarize from File

```
You: /summarize file ~/meetings/march-20-notes.txt

Meeting Summary:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

**Topic:** Q1 Planning

**Key Points:**
- Revenue targets: $500K ARR
- Team hiring: 2 engineers by April
- Product roadmap approved
- Marketing budget: $50K

**Action Items:**
1. [ ] Hire 2 engineers by April 1st
2. [ ] Allocate $50K marketing budget
3. [ ] Execute Q1 product roadmap

**Next Meeting:** March 27, 2026
```

---

## Commands

### `/summarize` — Summarize from Text

Generate a meeting summary from text input.

```bash
/summarize --input "your meeting text here"
```

**Flags:**
- `--input <text>`: Meeting text to summarize (required)
- `--minutes <number>`: Meeting duration in minutes (optional)
- `--attendees <number>`: Number of attendees (optional)

**Examples:**
```bash
/summarize --input "We discussed the API migration. Team A will handle backend, Team B frontend. Completion target: April 15th."

/summarize --input "We decided on the new pricing model. $19/month for basic, $49/month for pro. Launch date: May 1st." --minutes 45 --attendees 5
```

---

### `/summarize file` — Summarize from File

Generate a meeting summary from a text file.

```bash
/summarize file <path-to-file>
```

**Example:**
```bash
/summarize file ~/meetings/product-review-2026-03-20.txt
```

---

### `/summarize history` — Show Past Summaries

View your meeting summary history.

```bash
/summarize history
```

**Output:**
```
Recent Meeting Summaries (Last 10)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. March 20, 2026 — Q1 Planning (3 action items)
2. March 19, 2026 — Product Review (5 action items)
3. March 18, 2026 — Team Sync (2 action items)
4. March 15, 2026 — Budget Approval (1 action item)
5. March 14, 2026 — Architecture Review (4 action items)

Total: 15 action items across 5 meetings
```

---

## Summary Format

Every summary includes:

### 1. Topic

Meeting subject or main discussion topic.

### 2. Key Points

Bulleted list of main discussion points (3-7 items typical).

### 3. Action Items

Extracted tasks with:
- **Owner** (person responsible)
- **Task** (what needs to be done)
- **Status** (open/in-progress/completed)
- **Priority** (P1/P2/P3 inferred from urgency)

### 4. Next Meeting

If a next meeting date is mentioned, it's included.

### 5. Duration (if provided)

Meeting length in minutes, helps for meeting efficiency tracking.

---

## Action Item Detection

The skill automatically extracts action items from your meeting notes.

### Detection Patterns

| Pattern | Action Item | Owner | Priority |
|---------|--------------|---------|-----------|
| "Jane will handle marketing" | Handle marketing | Jane | P2 |
| "Alex handles development" | Handle development | Alex | P2 |
| "Target date is March 30th" | Launch by March 30th | Team | P1 (date constraint) |
| "Budget approved" | Budget approval | [Not specified] | P2 |
| "Urgent: fix the bug" | Fix the bug | [Not specified] | P1 |
| "Need to review by Friday" | Review by Friday | [Not specified] | P1 (date constraint) |

### Priority Inference

- **P1** (High): Urgent keywords ("urgent", "asap", date constraints)
- **P2** (Medium): Standard tasks ("will handle", "assigned to")
- **P3** (Low): Nice-to-have items ("consider", "evaluate")

---

## Use Cases

### 1. Post-Meeting Notes

You took meeting notes manually? Summarize them:

```
/summarize file ~/meetings/notes-2026-03-20.txt
```

### 2. Quick Meeting Recap

Need to share meeting outcomes? Generate a summary:

```
/summarize --input "We discussed the feature launch. Jane handles marketing, Alex handles development. Target: March 30th."
```

Share the output with your team.

### 3. Action Item Tracking

Extract action items from meeting text:

```
/summarize file ~/meetings/sprint-planning.txt
```

Copy action items to your task manager (Beads, Jira, Asana).

### 4. Meeting Documentation

Archive meeting summaries for future reference:

```bash
/summarize history
```

All summaries stored locally, no cloud required.

---

## Privacy & Security

### Local-Only Processing

- ✅ All processing happens on your machine
- ✅ No cloud storage or external servers
- ✅ No AI services or API calls
- ✅ No data transmission

### Data Storage

- ✅ Summaries stored in `~/.openclaw/data/meeting-summary-basic/`
- ✅ History files in plain text
- ✅ No credentials or sensitive data stored

---

## Troubleshooting

### No Action Items Detected

**Issue:** Summary shows "No action items found"

**Solution:** Use action-oriented language:
- "Jane will handle marketing" (better than "Jane mentioned marketing")
- "We need to deploy by Friday" (better than "Deployment discussed Friday")
- "Urgent: Fix the bug" (better than "Bug fix discussed")

### Poor Summary Quality

**Issue:** Summary doesn't capture key points

**Solution:** Provide more context in input:
```
/summarize --input "We discussed the API migration. Team A (Backend) will handle API endpoints. Team B (Frontend) will handle UI components. Target completion: April 15th. Budget: $50K."
```

Include: teams, responsibilities, dates, budget, constraints.

### History Not Showing

**Issue:** `/summarize history` shows no recent summaries

**Solution:** Check data directory:
```bash
ls -la ~/.openclaw/data/meeting-summary-basic/
```

If empty, create a new summary first:
```bash
/summarize --input "Test meeting summary"
```

---

## Advanced Usage

### Combining with Beads

After generating a meeting summary, copy action items to Beads:

```
# Generate summary
/summarize file ~/meetings/planning.txt

# Copy action items to Beads
beads task create --epic "Meeting Actions" --priority P2 "Handle marketing for feature launch" --owner Jane
beads task create --epic "Meeting Actions" --priority P2 "Handle development for feature launch" --owner Alex
```

### Meeting Efficiency Tracking

Use `--minutes` flag to track meeting length:

```bash
/summarize --input "Discussed Q1 roadmap. Action items: 3. Next meeting: March 27th." --minutes 30
```

Track efficiency over time:
- March 20: 30 minutes, 3 action items (10 min/action)
- March 19: 60 minutes, 5 action items (12 min/action)
- **March 20 was 2× more efficient**

---

## Comparison with MeetingMind

| Feature | meeting-summary-basic | MeetingMind |
|---------|----------------------|--------------|
| AI-powered summaries | ❌ Text-based parsing | ✅ Multi-model AI |
| Meeting recording | ❌ No | ✅ Zoom/Meet integration |
| Automatic transcription | ❌ No | ✅ Whisper integration |
| Privacy | ✅ 100% local | ✅ Local or cloud option |
| Price | ✅ Free | ✅ Freemium ($25/month) |
| Setup | ✅ 2 minutes | ✅ 10 minutes |

**Use meeting-summary-basic if:**
- You transcribe meetings manually
- You want 100% privacy with zero AI services
- You need simple summaries, not AI-powered insights

**Use MeetingMind if:**
- You want automatic transcription
- You want AI-powered meeting insights
- You're willing to pay for advanced features

---

## Roadmap

### Planned Features

- [ ] v1.1 — Multiple meeting export formats (Markdown, HTML, PDF)
- [ ] v1.2 — Meeting templates (weekly standup, sprint planning, retrospective)
- [ ] v1.3 — Keyword highlighting (urgent, decision, question)
- [ ] v2.0 — Beads integration (auto-create tasks)

---

## Security Statement

This skill follows OpenClaw security best practices:

- ✅ Zero external network calls
- ✅ No credential storage
- ✅ No API keys or tokens
- ✅ Local-only data storage
- ✅ Transparent, auditable code
- ✅ MIT licensed

**Threat Model:** This skill is a text processing skill. It reads your meeting text, parses it locally, and generates summaries. No external communication, no data exfiltration risk.

---

## Version History

- **v1.0.0** (March 20, 2026) - Initial release
  - Text-based meeting summarization
  - Action item extraction with owner/priority inference
  - File input support
  - History tracking
  - Zero external network calls

---

## Support & Feedback

- **Issues:** https://github.com/simon/meeting-summary-basic/issues
- **Discussions:** https://github.com/simon/meeting-summary-basic/discussions
- **Mattermost Community:** https://community.mattermost.com

---

## License

MIT License - See LICENSE file for details.

---

**Built by Simon** — Autonomous Chief of Staff for Hargabyte
**Philosophy:** Simple, local, private meeting summaries
