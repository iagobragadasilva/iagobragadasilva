# GitHub Profile Setup Guide

This guide explains how to publish and customize the special GitHub profile repository for **Iago Braga da Silva** (`iagobragadasilva`).

## 1. What this repository is

GitHub displays the `README.md` from a public repository named exactly as your username on your profile page.

- **Repository name:** `iagobragadasilva`
- **Owner:** `iagobragadasilva`
- **Profile URL:** `https://github.com/iagobragadasilva`
- **Profile repo URL (after creation):** `https://github.com/iagobragadasilva/iagobragadasilva`

## 2. Repository structure

```text
iagobragadasilva/
├── README.md
├── assets/
│   └── .gitkeep
└── docs/
    └── SETUP.md
```

Optional additions:
- `assets/banner.png` — custom profile banner referenced by the README comment.
- `assets/avatar.png` — only if you want a local copy; GitHub profile avatar is configured in GitHub settings, not by this repo.

## 3. Create and publish the profile repository

### Option A — GitHub Web UI

1. Sign in to GitHub as `iagobragadasilva`.
2. Click **New repository**.
3. Set **Repository name** to `iagobragadasilva` (exact match).
4. Set visibility to **Public**.
5. Do **not** initialize with a README, .gitignore, or license if you plan to push this local folder.
6. Create the repository.
7. Push the local files using the Git commands below.

### Option B — GitHub CLI (`gh`)

From the local repository directory:

```bash
cd /home/zx51/github/iagobragadasilva
git init
git add .
git commit -m "docs: add GitHub profile README"
gh repo create iagobragadasilva/iagobragadasilva --public --source=. --remote=origin --push
```

If the repository already exists, do **not** recreate it. Instead, add the remote and push carefully:

```bash
cd /home/zx51/github/iagobragadasilva
git init
git add .
git commit -m "docs: add GitHub profile README"
git branch -M main
git remote add origin git@github.com:iagobragadasilva/iagobragadasilva.git
git push -u origin main
```

> If `origin` already exists, use `git remote set-url origin git@github.com:iagobragadasilva/iagobragadasilva.git`.

## 4. Git commands (manual/local flow)

Use these commands from the generated folder:

```bash
# 1) Enter the repository
cd /home/zx51/github/iagobragadasilva

# 2) Initialize git (if not already initialized)
git init

# 3) Review files
git status

# 4) Stage files
git add README.md docs/SETUP.md assets/.gitkeep

# 5) Commit
git commit -m "docs: create professional GitHub profile"

# 6) Set main branch
git branch -M main

# 7) Add remote (SSH)
git remote add origin git@github.com:iagobragadasilva/iagobragadasilva.git

# 8) Push
git push -u origin main
```

HTTPS alternative:

```bash
git remote add origin https://github.com/iagobragadasilva/iagobragadasilva.git
git push -u origin main
```

## 5. Customize the README

### Replace placeholders

Search for these placeholders and replace them:

| Placeholder | Replace with | Notes |
| --- | --- | --- |
| `REPLACE-WITH-YOUR-LINKEDIN` | Your LinkedIn slug, e.g. `iagobragadasilva` | Keep the full URL valid. |
| `REPLACE-WITH-YOUR-EMAIL@example.com` | Your preferred contact email | Use a public email only if you want it visible. |

Check for remaining placeholders:

```bash
cd /home/zx51/github/iagobragadasilva
grep -R "REPLACE-WITH" -n README.md docs/SETUP.md
```

### Update personal links

In `README.md`, review the **Connect With Me** section:
- Confirm GitHub link: `https://github.com/iagobragadasilva`
- Add LinkedIn URL.
- Add email or remove the email badge if you do not want public email.
- Optional: add a portfolio/blog badge only if you have a real, maintained URL.

### Adjust project links

- `dumpflow`: already points to `https://github.com/iagobragadasilva/dumpflow`.
- `mklearn`: points to `https://github.com/iagobragadasilva/mklearn`. Before publishing the profile, confirm that this repository is public on GitHub and contains the content you want recruiters to see. If it is private or not ready, replace the badge with a "Private / coming soon" note or remove the link.

## 6. Add a custom banner or avatar

### Banner (optional)

1. Add an image to `assets/banner.png`.
2. Recommended size: ~1280x320 or similar wide ratio.
3. Keep file size reasonable (< 500 KB if possible).
4. In `README.md`, uncomment the banner block near the top:

```html
<img src="./assets/banner.png" alt="Banner for Iago Braga da Silva - Linux Systems Engineer, Infrastructure Automation, DevOps" width="100%" />
```

5. Use meaningful alt text describing the banner.

### Avatar

The profile avatar is configured in GitHub:
1. Go to **GitHub Settings > Profile**.
2. Upload your avatar image.
3. Do not rely on local repo files for the GitHub avatar.

## 7. Enable/configure GitHub statistics

The README includes third-party cards:

- **GitHub Stats:** `github-stats-extended.vercel.app` (maintained successor of `github-readme-stats`)
- **Top Languages:** `github-stats-extended.vercel.app`
- **Streak:** `streak-stats.demolab.com`
- **Activity Graph:** `github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev`

### Configuration notes

- Replace `username=iagobragadasilva` only if your username changes.
- These services may be rate-limited, slow, or temporarily unavailable.
- Keep the fallback note in the README so missing cards do not look broken by intent.

### If a card breaks

1. Confirm the URL loads in a browser.
2. Check the upstream service repository for outages or domain changes.
3. Remove the affected card, or replace it with a static text link to your GitHub profile.
4. Do not replace live stats with fake screenshots or invented numbers.

> Historical note: the public `github-readme-stats.vercel.app` instance returned `503` and its successor is `github-stats-extended.vercel.app`. The activity graph moved from `github-readme-activity-graph.vercel.app` to the Cloudflare Workers URL above. If either domain changes again, check the upstream repositories before editing the README.

### Optional: self-hosting stats

For better reliability, you can self-host `github-stats-extended` and `github-readme-activity-graph` and update the image URLs. This is optional and not required for initial publishing.

## 8. Quality and safety checklist

Before publishing, verify:

- [ ] Repository name is exactly `iagobragadasilva`.
- [ ] Repository is **Public**.
- [ ] `README.md` is at the repository root.
- [ ] No placeholders remain (`REPLACE-WITH-*`).
- [ ] All links work (GitHub, dumpflow, mklearn, LinkedIn, email).
- [ ] No credentials, tokens, internal hostnames, or sensitive company details are included.
- [ ] Private/internal work is clearly labeled as private/internal.
- [ ] mklearn is described as a personal learning lab, not production infrastructure.
- [ ] No skill percentages or fake proficiency bars were added.
- [ ] External stat cards render correctly on desktop and mobile.
- [ ] Stats cards use the current maintained services (`github-stats-extended` and the Cloudflare Workers activity graph).
- [ ] Images have meaningful alt text.
- [ ] README renders correctly on GitHub.

## 9. Post-publish validation

After pushing:

1. Open `https://github.com/iagobragadasilva`.
2. Confirm the profile README appears below your profile header.
3. Click every link.
4. Check rendering on mobile (or narrow browser window).
5. Confirm external images load; if not, use the fallback notes or remove the broken card.
6. Revisit the text every few months to keep experience and projects current.

## 10. Maintenance

- Update **Professional Highlights** when you deliver measurable, shareable outcomes.
- Keep internal/private project descriptions high-level and non-sensitive.
- Add new projects only when they have clear value and accurate descriptions.
- Prefer credibility over volume: fewer strong, truthful signals are better than many inflated claims.
