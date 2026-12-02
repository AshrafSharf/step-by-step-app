# step-by-step-app

The public site: free, static, no backend. Interactive maths lessons for the classroom: steppers (each working revealed
one step at a time) and explorers.

**Generated, never edited by hand.** Everything here is written by `step-by-step-cms`:

| Path | What | Written by |
|---|---|---|
| `index.html`, `lessons.json` | the catalogue, lessons grouped by topic | `devops/catalogue.js` |
| `lessons/<name>/index.html` | one lesson: a single self-contained page, minified and obfuscated | `devops/app-build.js` |
| `lessons/<name>/lesson.json`, `thumb.png` | its catalogue record and cover picture | `devops/app-build.js` |
| `sfx/` | the shared celebration sounds | `devops/catalogue.js` |
| `_headers` | security headers (written at deploy, not tracked) | `devops/deploy-cloudflare.sh` |

Build from the cms (`./devops/build-app.sh <name>`), commit and push here, then deploy from the cms
(`./devops/deploy-cloudflare.sh`, Cloudflare Pages). Preview locally: `npx serve .`
