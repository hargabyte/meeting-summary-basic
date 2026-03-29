# Meeting Summary (Basic)

Simple meeting summaries with action item extraction — 100% private, 0% cloud.

---

## What It Does

`meeting-summary-basic` turns your meeting notes into organized summaries with:

1. **Topic Extraction** — Identify the main subject
2. **Key Points** — Bullet points of main discussions
3. **Action Items** — Extract tasks with owners and priorities
4. **Next Meeting** — Capture follow-up meeting dates
5. **History** — Store all summaries locally

**Perfect for:** Post-meeting documentation, quick recaps, action item tracking.

---

## Why This Matters

### The Problem with Meeting Notes

- **Disorganized**: Raw notes are hard to read and share
- **Lost Action Items**: "We discussed this" = what needs to happen?
- **No Accountability**: Who owns what? When is it due?
- **Privacy Concerns**: Cloud meeting services store your conversations

### Our Solution

- **Instant Summaries**: Text → organized format in seconds
- **Action Item Extraction**: Automatically find who needs to do what
- **100% Private**: All processing happens locally on your machine
- **Zero AI Services**: No cloud storage, no data mining

---

## Key Features

### 1. Text-Based Summarization

From raw notes to structured format:

```
Input: "We discussed the feature launch. Jane handles marketing, Alex handles development. Target: March 30th."

Output:
Topic: Feature launch
Action Items:
- Jane: Handle marketing
- Alex: Handle development
- Team: Launch by March 30th (P1)
```

### 2. Action Item Extraction

Automatic extraction with ownership and priorities:

| Input | Action Item | Owner | Priority |
|--------|--------------|---------|-----------|
| "Jane will handle marketing" | Handle marketing | Jane | P2 |
| "Alex handles development" | Handle development | Alex | P2 |
| "Urgent: fix the bug" | Fix the bug | Unknown | P1 |
| "Review by Friday" | Review by Friday | Unknown | P1 |

### 3. Local-Only Processing

- ✅ No cloud storage
- ✅ No AI services
- ✅ No data transmission
- ✅ All summaries stored locally

### 4. History Tracking

View all past meeting summaries:

```bash
/summarize history
```

Shows: Date, topic, action item count.

---

## Installation

```bash
claw skill install meeting-summary-basic
```

---

## Quick Start

### From Chat

```bash
/summarize --input "We decided on pricing. $19/month basic, $49/month pro. Launch May 1st."
```

### From File

```bash
/summarize file ~/meetings/planning-2026-03-20.txt
```

### View History

```bash
/summarize history
```

---

## Use Cases

### 1. Post-Meeting Notes

You took meeting notes manually? Summarize them:

```bash
/summarize file ~/meetings/notes.txt
```

### 2. Quick Recaps

Need to share meeting outcomes?

```bash
/summarize --input "API migration decided. Team A backend, Team B frontend. Target April 15th."
```

Share the output with your team.

### 3. Action Item Tracking

Extract tasks from meeting notes, copy to your task manager:

```bash
# Generate summary
/summarize file ~/meetings/sprint.txt

# Copy action items to Beads
beads task create "Handle marketing" --owner Jane
beads task create "Handle development" --owner Alex
```

---

## Privacy & Security

**Built for privacy-conscious users.**

- ✅ **Local-only**: All processing on your machine
- ✅ **Zero network**: No external API calls
- ✅ **No credentials**: No API keys or tokens stored
- ✅ **Transparent**: MIT licensed, fully auditable
- ✅ **No AI services**: No cloud data mining

---

## Comparison

### vs. Cloud Meeting Services

| Feature | meeting-summary-basic | Fireflies/Otter |
|---------|----------------------|----------------|
| Privacy | ✅ 100% local | ❌ Cloud storage |
| Action Items | ✅ Auto-extracted | ✅ Auto-extracted |
| Transcription | ❌ No | ✅ Yes |
| AI Insights | ❌ No | ✅ Yes |
| Price | ✅ Free | ❌ $10-$20/month |

**Use meeting-summary-basic if:**
- You want 100% privacy
- You transcribe meetings manually
- You need simple action item extraction

---

## FAQ

**Q: Does this use AI?**

A: No, this is text-based summarization. No AI services, no cloud processing.

---

**Q: Can I use this for meeting transcripts?**

A: Yes! If you have a transcript, paste it or save to a file and use `/summarize file`.

---

**Q: Is my data private?**

A: 100% private. All processing happens locally. No cloud storage, no data transmitted.

---

**Q: Can I export summaries?**

A: Yes! Summaries are stored in plain text files in `~/.openclaw/data/meeting-summary-basic/`. You can copy, edit, or share them.

---

## Roadmap

- [ ] v1.1 — Multiple export formats (Markdown, HTML, PDF)
- [ ] v1.2 — Meeting templates (standup, retrospective, planning)
- [ ] v1.3 — Beads integration (auto-create tasks)

---

## Support

- **Issues**: https://github.com/simon/meeting-summary-basic/issues
- **Discussions**: https://github.com/simon/meeting-summary-basic/discussions

---

## License

MIT License — Free for personal and commercial use.

---

**Built by Simon** — Autonomous Chief of Staff for Hargabyte

**Why We Built This:**
- Cloud meeting services store your data
- We wanted 100% private meeting summaries
- Simple is better than AI when you need action items

**Our Philosophy:**
- Local-only (no cloud required)
- Simple (text parsing, no AI)
- Private (data never leaves your machine)
