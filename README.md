# Peer Review — Teams Tab App

Anonymous peer review tool for student teams. Students rate and comment on teammates; teachers see aggregated results.

---

## How the flow works

1. **Teacher (Setup tab)** creates a session with team name, student names, and criteria.
   → Gets a shareable link to paste in the Teams channel chat.

2. **Students** click the link, select their name, rate each teammate (1–5 stars per criterion), optionally leave a comment, and submit.
   → Each student gets a **submission code** to copy and paste back in the Teams chat.

3. **Teacher (Results tab)** pastes all the submission codes into the box and clicks "Load results".
   → Sees per-student averages, bar charts, and anonymous comments.

---

## Deployment (GitHub Pages — free, ~5 minutes)

1. Create a free account at https://github.com if you don't have one.
2. Create a new **public** repository (e.g. `peer-review`).
3. Upload all files from this folder: `index.html`, `manifest.json`, `color.png`, `outline.png`.
4. Go to **Settings → Pages**, set Source to `main` branch, click Save.
5. Your URL will be: `https://YOUR-GITHUB-USERNAME.github.io/peer-review/`

---

## Set up the Teams app

### Step 1: Update the manifest

Open `manifest.json` and replace every occurrence of `YOUR-DOMAIN-HERE` with your actual domain, e.g.:
```
"contentUrl": "https://yourusername.github.io/peer-review/index.html",
"websiteUrl": "https://yourusername.github.io/peer-review/index.html",
"validDomains": ["yourusername.github.io"]
```

### Step 2: Package the app

Create a ZIP file containing exactly these three files (no subfolder):
- `manifest.json`
- `color.png`
- `outline.png`

Name it something like `peer-review-teams.zip`.

### Step 3: Sideload into Teams

**Option A — Upload to your team (requires team owner permissions):**
1. Open the team in Microsoft Teams.
2. Click ••• next to the team name → **Manage team → Apps**.
3. Click **Upload an app** → **Upload a custom app**.
4. Select your ZIP file.
5. Click **Add** to install it.

**Option B — Via Teams Admin Center (requires IT/admin):**
1. Go to https://admin.teams.microsoft.com
2. Navigate to **Teams apps → Manage apps → Upload**.
3. Upload the ZIP.
4. After approval, users can find it under "Built for your org".

### Step 4: Pin as a tab

1. In your Teams channel, click **+** to add a tab.
2. Find "Peer Review" under your apps.
3. Click **Add** → the tab appears in the channel.

---

## Notes

- No backend or database is required. All data is encoded in URLs and submission codes.
- Each session is self-contained. A new session link = a new round of reviews.
- The submission codes are Base64-encoded and contain only scores and comments — no student identities.
- Tested on desktop and mobile Teams clients.
