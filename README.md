# AstroMaster — Legal Pages

Static site hosting Privacy Policy, Terms of Service, and Account Deletion for AstroMaster.

Designed to be deployed for free on GitHub Pages.

## What's included

```
astromaster-legal/
├── index.html              Landing page with cards linking to each section
├── privacy/
│   └── index.html          Privacy Policy
├── terms/
│   └── index.html          Terms of Service
├── delete-account/
│   └── index.html          Account deletion instructions + web request form
└── assets/
    └── styles.css          Shared stylesheet (cosmic navy/gold theme)
```

Once deployed, your URLs will be:
- `https://<your-username>.github.io/astromaster-legal/` — index
- `https://<your-username>.github.io/astromaster-legal/privacy/` — privacy policy
- `https://<your-username>.github.io/astromaster-legal/terms/` — terms
- `https://<your-username>.github.io/astromaster-legal/delete-account/` — account deletion

---

## Deployment — GitHub Pages (the free, easy path)

Allow ~15 minutes total.

### Step 1 — Create a GitHub account if you don't have one

Go to https://github.com/signup. Use the email you want to be publicly associated with this project. The username appears in every URL of your hosted pages.

For AstroMaster, consider creating a clean username (e.g. `hood-apps`, `astromaster-app`, `bhuwan-dev`). It appears in your privacy URL on every Play Store listing visit.

### Step 2 — Create a new public repository

1. https://github.com/new
2. Repository name: `astromaster-legal`
3. Visibility: **Public** (required for free GitHub Pages)
4. Don't initialize with README, .gitignore, or license — we'll push our own files
5. Click **Create repository**

GitHub shows you a page with setup commands. Keep that tab open.

### Step 3 — Push these files to the repo

From your terminal, in the directory containing this README:

```bash
git init
git add .
git commit -m "Initial commit — legal pages for AstroMaster"
git branch -M main

# Replace USERNAME with your actual GitHub username
git remote add origin https://github.com/USERNAME/astromaster-legal.git
git push -u origin main
```

If GitHub asks you to authenticate, you'll need a Personal Access Token:
1. https://github.com/settings/tokens/new → name: `astromaster-legal`, expiration: 90 days
2. Scopes: tick **repo**
3. Click **Generate token** and copy the token immediately
4. When git asks for a password, paste the token (not your GitHub password)

### Step 4 — Enable GitHub Pages

1. In your repo on github.com, go to **Settings** (top tab)
2. Left sidebar → **Pages**
3. **Source** dropdown: choose **Deploy from a branch**
4. **Branch** dropdown: choose **main** and folder **/ (root)**
5. Click **Save**

GitHub shows: *"Your site is being built..."*. Wait 1-3 minutes.

Refresh the page. You should see: *"Your site is live at https://USERNAME.github.io/astromaster-legal/"*

### Step 5 — Verify all pages work

Open these URLs in an incognito window (important — Play Console will visit them as a stranger):

- `https://USERNAME.github.io/astromaster-legal/`
- `https://USERNAME.github.io/astromaster-legal/privacy/`
- `https://USERNAME.github.io/astromaster-legal/terms/`
- `https://USERNAME.github.io/astromaster-legal/delete-account/`

Each should load without errors. Check the deletion form on `/delete-account/` — when you click "Submit deletion request", your default email client should open with a pre-filled message.

---

## Wiring into Play Console

Once the site is live, paste the URLs into Play Console:

1. Play Console → AstroMaster → **Policy → App content**
2. **Privacy policy** → paste `https://USERNAME.github.io/astromaster-legal/privacy/`
3. **Account deletion** → choose "Yes, in-app + web URL" → paste `https://USERNAME.github.io/astromaster-legal/delete-account/`
4. Save changes

Both URLs are now declared. Play Console will check them in incognito mode before approving your app — make sure they actually work.

---

## Wiring into your Flutter app

Add a Settings → About → Legal section that links to these URLs. In `lib/presentation/screens/settings/settings_screen.dart`, find the About section (or create one) and add:

```dart
// In your settings list:
ListTile(
  leading: const Icon(Icons.privacy_tip_outlined),
  title: const Text('Privacy Policy'),
  trailing: const Icon(Icons.open_in_new, size: 14),
  onTap: () => launchUrl(Uri.parse('https://USERNAME.github.io/astromaster-legal/privacy/'),
      mode: LaunchMode.externalApplication),
),
ListTile(
  leading: const Icon(Icons.gavel_outlined),
  title: const Text('Terms of Service'),
  trailing: const Icon(Icons.open_in_new, size: 14),
  onTap: () => launchUrl(Uri.parse('https://USERNAME.github.io/astromaster-legal/terms/'),
      mode: LaunchMode.externalApplication),
),
```

`url_launcher` is already in your pubspec.yaml from earlier turns.

You also want a small link on the sign-up screen: *"By creating an account you agree to our [Terms](url) and [Privacy Policy](url)"*. Play Console reviewers check for this.

---

## Customizations to do before publishing

The pages are written for Bhuwan Shrestha specifically. Before going live:

- Search for `bhuwanenoch@gmail.com` across all `.html` files — replace if you use a different support email
- Search for `Bhuwan Shrestha` — change if needed
- Search for `Kathmandu, Nepal` — change if you operate from elsewhere
- Verify the "Last updated: 18 May 2026" date — update to your actual launch date

Quick command to find and review every instance:

```bash
grep -rn "bhuwanenoch@gmail.com\|Bhuwan Shrestha\|Kathmandu, Nepal\|18 May 2026" --include="*.html" .
```

---

## Updating the pages later

When you need to change anything (e.g. add a new third-party service to the privacy policy):

```bash
# Edit the relevant .html file
# Then:
git add .
git commit -m "Update privacy policy: added Stripe to third parties"
git push
```

GitHub Pages redeploys automatically within 1-2 minutes.

---

## Custom domain (optional, $10/year, do later)

If you eventually buy a real domain like `astromaster.app`:

1. Buy the domain at Namecheap, Porkbun, etc.
2. In your domain registrar's DNS, add:
   - `A` records pointing to GitHub's IPs: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - Or `CNAME` `www` pointing to `USERNAME.github.io`
3. In your repo → Settings → Pages → Custom domain → enter `astromaster.app`
4. Enable HTTPS (checkbox appears after DNS propagates, 1-24 hours)

Then your URLs become `astromaster.app/privacy/` etc. Cleaner for marketing but not required for launch.

---

## Why GitHub Pages and not something else

| Option | Cost | Effort | Verdict |
|---|---|---|---|
| **GitHub Pages** | Free | 15 min | **Recommended** — most stable, most professional looking |
| Vercel / Netlify | Free | 10 min | Fine but adds another account to manage |
| Notion public page | Free | 5 min | Looks like a Notion page, less professional, harder to control formatting |
| Custom Cloud Run static site | $1-2/mo | 30 min | Overkill for static HTML, you'd just be running nginx |
| Buying a domain immediately | $10/yr | 1 hour | Not necessary for launch; defer |

GitHub Pages wins for solo developers on a tight launch timeline.
