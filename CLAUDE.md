# Prevoditelj (Translator): brief for Claude Code

Single-page Croatian ⇄ English translator for the family. `index.html` is the whole app, published
from this repo with GitHub Pages. **The repo is public.**

## Rule one: no keys in files
- Never put an API key, or anything key-like, in any file here. Keys are typed into the app's
  Settings on each device and live only in that browser's storage.
- Before every commit, check: `git diff --cached | grep -n 'sk-ant'` must find only the
  placeholder in the Settings key box.

## Conventions that keep the key safe
- Render Claude's replies with `textContent`, never `innerHTML`.
  `innerHTML` is used only for fixed button icons.
- Add no external scripts or CDN libraries.

## Housekeeping
- `SPECIFICATION.md` describes the app as built. Read it first; update the matching section with every change.
- Every change: raise the version under the app name and add a line to the README version history.
- Since v5.0 the app is a translator only: flash cards moved to a separate, newer app. Don't add flash-card features back here.
- The flash-card word-list files were deleted in v5.1; the newer app has its own. The repo holds only `index.html`, `icon-180.png` and the three .md files.
- Repo location moved on 13 Nov 2026 from `Documents/Taka Lako Class/Translator` to `~/Claude/Code/Translator`.
