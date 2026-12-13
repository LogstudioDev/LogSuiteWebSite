# LogSuite Website

Static marketing site for **LogSuite** — four local-first notebooks for professionals.

**Positioning:** Simple, practical notebooks. Free to download, with optional Pro. Speak notes when your hands are busy; notes stay on your device. Available on iPhone, iPad, and Mac. No LogSuite account.

Live: https://logstudiodev.github.io/LogSuiteWebSite/  
Repo: [LogstudioDev/LogSuiteWebSite](https://github.com/LogstudioDev/LogSuiteWebSite)

## Apps

| App | Audience | Site |
| --- | --- | --- |
| **MatterLog** | Solo / small-firm attorneys | [`matterlog/`](matterlog/) |
| **ChartLog** | Clinicians | [`chartlog/`](chartlog/) |
| **LotLog** | Independent car dealers | [`lotlog/`](lotlog/) |
| **FieldsLog** | Site leads / GC | [`fieldslog/`](fieldslog/) |

App Store links (as of the current HTML CTAs):

- MatterLog: https://apps.apple.com/app/id6815061669
- ChartLog: https://apps.apple.com/us/app/chartlog/id6827965052
- LotLog / FieldsLog: store buttons are placeholders (`#download`) until App Store IDs are published

Optional One-Tap Organize is hosted by LogStudio. Users do not paste third-party API keys. Note text is sent only after in-app consent; raw audio is never sent.

## Layout

| Path | Purpose |
| --- | --- |
| `index.html` | Suite landing (hero + four app tiles) |
| `assets/` | Shared suite CSS / JS / images |
| `matterlog/` | MatterLog marketing pages |
| `chartlog/` | ChartLog marketing pages |
| `lotlog/` | LotLog marketing pages |
| `fieldslog/` | FieldsLog marketing pages |

Each app folder typically has `index.html`, `privacy.html`, `terms.html`, and `contact.html`, plus its own `assets/`.

Retired products (RealtyLogs, InspectLog, ClaimLog, and older redirect stubs) were removed from this repo. Do not reintroduce them in docs or links.

## Preview locally

```bash
cd LogSuiteWebSite
python3 -m http.server 8080
```

Then open:

- http://localhost:8080/ — suite landing
- http://localhost:8080/matterlog/
- http://localhost:8080/chartlog/
- http://localhost:8080/lotlog/
- http://localhost:8080/fieldslog/

Asset paths are relative so subdirectory deploys work.

## Edit & deploy

1. Edit files in this directory (`LogSuiteWebSite/`).
2. Preview with the local server above.
3. Commit and push to `main` on [LogstudioDev/LogSuiteWebSite](https://github.com/LogstudioDev/LogSuiteWebSite).
4. GitHub Pages publishes from `main` → https://logstudiodev.github.io/LogSuiteWebSite/

After changing CSS/JS/images that use cache-bust query strings (e.g. `suite.css?v=…`, `banner.jpg?v=…`), bump the version when you want clients to refetch.
