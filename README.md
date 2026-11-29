# Brookkeep legal pages

Public Terms of Use, End User License Agreement, and Privacy Policy for the Brookkeep iOS app (bundle ID `com.shawnwright.brookkeep`), published by Shawn Wright.

Effective date: November 28, 2026.

## Intended GitHub Pages URLs

After this repository is published at `KetchupDrool/brookkeep-legal` with GitHub Pages enabled from the `main` branch root:

- https://ketchupdrool.github.io/brookkeep-legal/
- https://ketchupdrool.github.io/brookkeep-legal/terms.html
- https://ketchupdrool.github.io/brookkeep-legal/eula.html
- https://ketchupdrool.github.io/brookkeep-legal/privacy.html

## Publish

```bash
cd /workspace/brookkeep/legal
gh auth login   # if not already signed in as KetchupDrool
gh repo create KetchupDrool/brookkeep-legal --public --source=. --remote=origin --push
gh api -X POST repos/KetchupDrool/brookkeep-legal/pages -f "source[branch]=main" -f "source[path]=/"
```

If the repo already exists, add the remote, push `main`, then enable Pages with the same `gh api` call (or reuse Pages if it is already on).

## Files

- `index.html` — landing page linking all three documents
- `terms.html` — Terms of Use
- `eula.html` — EULA (Apple Standard Licensed Application EULA plus Brookkeep-specific terms)
- `privacy.html` — Privacy Policy
- `styles.css` — shared styling; no external scripts, fonts, or trackers
