# PATH B Setup Guide — Automated Google Slides Creation

⚠️ **Warning:** This setup requires significant technical configuration. Most users should use PATH A (Gemini) instead.

**Full detailed guide:** https://docs.google.com/document/d/1BaHRbUlAbJNhT5KfMs0LwtbxtPTbsCNuC3kA6FaD3JU/edit?tab=t.0

**Time to complete:** 30-60 minutes  
**Skill level:** Comfortable with command line, API configuration

---

## Prerequisites

1. **Google Cloud account** (free tier available)
2. **macOS, Linux, or Windows with WSL** (for command line tools)
3. **Claude Code installed** (not Claude.ai web)

---

## Step 1: Install Homebrew (macOS/Linux)

**macOS/Linux:**
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

**Windows:** Install WSL (Windows Subsystem for Linux) first, then Homebrew

**Verify:**
```bash
brew --version
```

---

## Step 2: Install Google Cloud CLI

```bash
brew install google-cloud-sdk
```

**Authenticate:**
```bash
gcloud auth login
```

This opens your browser. Sign in with your Google account.

**Verify:**
```bash
gcloud auth list
```

You should see your authenticated account.

---

## Step 3: Create Google Cloud Project

1. Go to https://console.cloud.google.com/
2. Click **"Create Project"**
3. Name: `pm-strategy-deck-automation`
4. Click **"Create"**

**Note:** If you get "You do not have permission to create projects", you're using a work/school Google account with restrictions. Use a personal Gmail account instead.

---

## Step 4: Enable Google Slides API

1. In Google Cloud Console, select your project
2. Go to **APIs & Services** → **Library**
3. Search for "Google Slides API"
4. Click **"Enable"**

---

## Step 5: Install Google Workspace CLI (gws)

**Option A — If available via Homebrew:**
```bash
brew install gws
```

**Option B — Manual installation:**
Check the official gws CLI documentation for installation instructions.

**Note:** `gws` may be an internal Salesforce tool. If you're not at Salesforce, you may need to use the Google Slides API directly via Python (`google-api-python-client`).

**Authenticate:**
```bash
gws auth login
```

**Verify:**
```bash
gws --version
```

---

## Step 6: Test the Setup

In Claude Code, paste:

```
Read CLAUDE_INSTRUCTION.md

Read assets/brand_guide.md

Read context/output_templates/05_current_state_template.md

Generate a Gemini-ready slide spec for: Current State

After generating the spec, create the slide directly via Google Slides API using .claude/skills/gws-slides-creator/

The presentation ID is: [CREATE A NEW BLANK GOOGLE SLIDES DECK AND PASTE ITS ID HERE]
```

Extract the presentation ID from the URL:
```
https://docs.google.com/presentation/d/PRESENTATION_ID_HERE/edit
```

Claude Code will:
1. Generate the slide spec
2. Call the Google Slides API
3. Create the slide in your deck

---

## Troubleshooting

### "gws: command not found"

→ `gws` CLI is not installed or not in PATH  
→ Check installation method for your OS

### "API key invalid"

→ Run `gws auth login` again  
→ Ensure you're authenticated with the correct Google account

### "Permission denied: resourcemanager.projects.create"

→ You're using a work/school Google account with restrictions  
→ Switch to a personal Gmail account  
→ OR ask your IT admin to grant project creation permissions

### "Google Slides API not enabled"

→ Go to Google Cloud Console → APIs & Services → Library  
→ Search "Google Slides API" → Enable

---

## When to Use PATH B

✅ **Good use cases:**
- Generating 10+ slides from templates
- Automating deck updates (e.g., weekly metrics slides)
- Batch-creating decks for multiple products

❌ **Not worth it for:**
- One-time deck creation (use PATH A instead)
- First time trying the methodology (use PATH A to validate before automating)

---

## Alternative: Direct Python Script

If `gws` CLI is unavailable, you can use the Google Slides API directly via Python:

```python
from google.oauth2.credentials import Credentials
from googleapiclient.discovery import build

# See scripts/create_architecture_evolution_slide.py in WhatsApp-DeepDive 
# for a working example
```

This requires OAuth2 credentials setup but doesn't depend on `gws` CLI.

---

## Need Help?

- **Google Cloud setup issues:** https://cloud.google.com/docs/get-started
- **Google Slides API docs:** https://developers.google.com/slides
- **gws CLI (if Salesforce internal):** Search internal Slack for #gws or ask in your PM community channel

---

**Still stuck?** Use PATH A. It's faster, simpler, and works for 95% of use cases.
