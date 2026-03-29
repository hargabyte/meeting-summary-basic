# Installation Guide

Install `meeting-summary-basic` for OpenClaw.

---

## Prerequisites

Before installing this skill, ensure you have:

### 1. OpenClaw Installed

```bash
# Check OpenClaw version
claw --version

# Should show v2026.2.26 or later
```

**If not installed:**
```bash
# macOS
brew install openclaw

# Linux
curl -fsSL https://get.openclaw.com | bash

# Windows
winget install OpenClaw.OpenClaw
```

---

## Installation Methods

### Method 1: ClawHub (Recommended)

**Quickest installation, automatic updates.**

```bash
claw skill install meeting-summary-basic
```

**Verify installation:**
```bash
claw skill list | grep meeting-summary-basic
```

**Update to latest version:**
```bash
claw skill update meeting-summary-basic
```

---

### Method 2: Manual Install

**For development or offline installation.**

```bash
# Clone skill
git clone https://github.com/simon/meeting-summary-basic.git ~/.openclaw/skills/meeting-summary-basic

# Verify installation
claw skill list | grep meeting-summary-basic

# Should show: meeting-summary-basic (1.0.0)
```

**Manual updates:**
```bash
cd ~/.openclaw/skills/meeting-summary-basic
git pull origin main
```

---

## Verification

After installation, verify everything works:

### 1. Check Skill Installation

```bash
claw skill list | grep meeting-summary-basic
```

**Expected output:**
```
meeting-summary-basic (1.0.0)
  - /summarize
  - /summarize file
  - /summarize history
```

### 2. Test Text Input

```bash
# Start a test summary
/summarize --input "We discussed API migration. Team A handles backend, Team B handles frontend. Target: April 15th."

# Should generate meeting summary with action items
```

### 3. Test File Input

```bash
# Create test file
echo "Meeting notes: Discussed Q1 planning. Action items: Hire 2 engineers, allocate $50K budget." > ~/test-meeting.txt

# Summarize from file
/summarize file ~/test-meeting.txt

# Should generate meeting summary
```

---

## Quick Start

### From Chat

```bash
/summarize --input "We decided on pricing. $19/month basic, $49/month pro. Launch May 1st."
```

### From File

```bash
/summarize file ~/meetings/notes-2026-03-20.txt
```

### View History

```bash
/summarize history
```

---

## Troubleshooting

### Skill Not Found

**Error:** `Command not found: /summarize`

**Solution:** Check skill installation
```bash
claw skill list | grep meeting-summary-basic

# If empty, re-install
claw skill install meeting-summary-basic
```

---

### No Action Items Detected

**Error:** Summary shows "No action items found"

**Solution:** Use action-oriented language
- "Jane will handle marketing" (better than "Jane mentioned marketing")
- "We need to deploy by Friday" (better than "Deployment discussed Friday")
- "Urgent: Fix bug" (better than "Bug fix discussed")

---

### History Not Showing

**Issue:** `/summarize history` shows no recent summaries

**Solution:** Create a new summary first
```bash
/summarize --input "Test meeting summary"
```

---

## Uninstallation

Remove skill from OpenClaw:

```bash
claw skill uninstall meeting-summary-basic
```

**Remove data:**
```bash
# Remove summary history (optional)
rm -rf ~/.openclaw/data/meeting-summary-basic
```

---

## Upgrading

Update to latest version:

### Method 1: ClawHub (Automatic)

```bash
claw skill update meeting-summary-basic
```

### Method 2: Manual (Git)

```bash
cd ~/.openclaw/skills/meeting-summary-basic
git pull origin main
```

### Check Version After Upgrade

```bash
claw skill list | grep meeting-summary-basic
```

---

## Next Steps

After installation:

1. **Test**: Run your first summary
2. **Customize**: Use flags for meeting duration, attendees
3. **Integrate**: Copy action items to your task manager
4. **Document**: Build meeting history over time

---

## Support

- **Issues**: https://github.com/simon/meeting-summary-basic/issues
- **Discussions**: https://github.com/simon/meeting-summary-basic/discussions
- **Mattermost Community**: https://community.mattermost.com

---

**Installation Guide** — Last updated: March 20, 2026
