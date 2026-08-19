# sherpa-assets

Public host for one icon.

`sherpa-peak.png` — 64x64, transparent, the peak mark from the Sherpa Tracking
internal app.

## Why this repo exists

Google Apps Script sets a web app's browser-tab favicon through
`HtmlService.HtmlOutput.setFaviconUrl(url)`. Measured behaviour, 2026-08-19:

| Route | Result |
|---|---|
| `<link rel="icon">` inside the Apps Script HTML | Ignored — the app HTML runs in a nested iframe |
| `data:image/svg+xml` passed to `setFaviconUrl` | Throws `The favicon icon image type is not supported.` |
| `data:image/png` passed to `setFaviconUrl` | Throws the same |
| `ContentService` serving the bytes from the script itself | Impossible — no image MIME type |
| A fetchable URL ending in `.png` | Works |

So the icon has to be hosted somewhere public. The app itself is private, and a
private repo's raw URLs need a token, so the icon lives here on its own.

Nothing else belongs in this repo.
