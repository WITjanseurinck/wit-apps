# apps.wit.agency

Small static site for the apps of WIT bv: an overview and the privacy statement of Core. sip has its own site at https://sipapp.eu.

| Path | What |
| --- | --- |
| `site/index.html` | Overview of the apps (NL and EN) |
| `site/core/privacy/index.html` | Core privacy statement, NL with EN below (`#en`) |
| `nginx.conf`, `Dockerfile` | Container build |

## Coolify settings

- Build pack: Dockerfile
- Base directory: `/`
- Port: `80`
- Domain: `https://apps.wit.agency`
