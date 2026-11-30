# apps.wit.agency

Small static site for the apps of WIT bv: an overview and the privacy statement of Core. sip has its own site at https://sipapp.eu.

| Path | What |
| --- | --- |
| `site/index.html` | Overview of the apps (NL and EN) |
| `site/core/index.html`, `site/core/privacy/index.html` | Doorverwijzing naar coreapp.rocks (landing en privacy staan nu in de core-repo) |
| `site/.well-known/assetlinks.json` | Android App Links: invites to `apps.wit.agency/core/#CODE` open in the Core app (same file as in the core repo) |
| `nginx.conf`, `Dockerfile` | Container build |

## Coolify settings

- Build pack: Dockerfile
- Base directory: `/`
- Port: `80`
- Domain: `https://apps.wit.agency`

## Design

Each app keeps its own look: the Core privacy page and the Core card follow the app (Unbounded, Manrope, purple, stickers), the sip card follows sipapp.eu (Fraunces, DM Sans, cream and plum, the wine-ring logo from `assets/sip-sprite.svg`). Fonts are served from this site (`assets/fonts`, SIL Open Font License), so nothing is loaded from Google.
