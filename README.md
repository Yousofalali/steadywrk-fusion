# SteadyWrk — public showcase

**Work you can see before you pay.** The public showcase for SteadyWrk — a proof-first studio in Aqaba & Amman, Jordan. Open tools that check what AI agents actually do; local work that no data centre can do: field visits, shop audits and consented Jordanian Arabic speech.

- Live: https://yousofalali.github.io/steadywrk-fusion/
- Public index: https://yousofalali.github.io/steadywrk-fusion/public-index/
- Trust page: https://yousofalali.github.io/steadywrk-fusion/trust/
- Machine-readable: https://yousofalali.github.io/steadywrk-fusion/public-index.json
- Main site: https://steadywrk.app
- QAT 2.6.0: https://github.com/Yousofalali/qat/releases/tag/v2.6.0

## Verified public snapshot — 27 Dec 2026, 06:10 UTC

| Fact | Count |
|---|---:|
| Public repositories | 26 (12 original + 14 forks: 19 curated works + 7 contribution forks for open external awesome-list PRs) |
| Public releases | 35, across 7 repositories |
| GitHub Pages sites | 8 |
| Live endpoints checked | 16 (16/16 returned HTTP 200) |
| Trackers, cookies, third-party scripts on this site | 0 |

Public-release breakdown: QAT 11, Guarana 14, Proteus 6, GZAL 1, LARPER 67 1, Store Guard 1, Yansooni 1 = 35. The seven contribution forks are public forks used to open upstream list PRs; they are listed on the public index and are not counted as curated works.

These are public-only counts from the public GitHub API and direct HTTPS checks. The site replaces an earlier machine-readable inventory that has been retired; that inventory is not reproduced here in any form.

## What is in this repository

| Path | What it is |
|---|---|
| `index.html` | The showcase: positioning, services, live products, open tools, evidence, Made in Jordan, trust and FAQ |
| `public-index/index.html` | Curated public index: 16 endpoints, 35 releases, 26 repositories (19 curated works + 7 contribution forks), method |
| `trust/index.html` | "Trust, without the theatre": what exists, what does not exist yet, how to verify, disclosure, licences |
| `public-index.json` | Public-only machine-readable index (products, endpoints, releases, repositories, counts) |
| `styles.css` | The design system: cream/forest green, editorial type, responsive layout |
| `fonts/` | Self-hosted Instrument Serif, Manrope and JetBrains Mono (SIL OFL; licence texts alongside) |
| `og.jpg` | 1200×630 social card with the verified snapshot |
| `llms.txt` | Plain-text map for people and agents |
| `sitemap.xml`, `robots.txt` | Search discovery for the three pages |
| `.well-known/security.txt` | Security contact and policy (RFC 9116 fields) |
| `404.html` | Custom not-found page |
| `favicon.svg`, `.nojekyll` | Icon and static GitHub Pages marker |

## Trust and limits — the short version

- **QAT 2.6.0 is a research preview, not audited.** Aegis observes file contents only (not network calls, processes, messages, payments or screens); there is no persistent Aegis ledger, witness or external anchor yet.
- **Not held yet:** SOC 2, ISO 27001, ISO 42001, an independent audit, insurance, enterprise customers, an SLA, 24/7 support, a dedicated security operations team, a paid bug-bounty programme.
- **No partnership or endorsement** by Anthropic or any model vendor. QAT is independent and open source; Claude Code is named only to describe documented wrap paths and a safety model we respect.
- **No online checkout** is live; nothing on the site charges you. Spend Firewall's 93.4% / 93.1% figures are fixture measurements, not customer results.
- **No signed speech dataset yet** — the Jordanian Arabic pilot is planned for January 2027 and nothing has been recorded. No sponsor or buyer is claimed for the films.
- **In progress, not shipped:** QAT Claude Code plugin signed-evidence hooks.
- **QAT's own trust page and verifier are live:** [QAT trust](https://qat.steadywrk.app/trust/) · [QAT verifier](https://qat.steadywrk.app/verify) (both 200 at 06:10 UTC, 27 Dec 2026).
- Full detail: [trust page](https://yousofalali.github.io/steadywrk-fusion/trust/) · [public index](https://yousofalali.github.io/steadywrk-fusion/public-index/) · [security.txt](https://yousofalali.github.io/steadywrk-fusion/.well-known/security.txt).

## Content policy

Only public facts and links appear here. No private repository names or counts, no credentials, no customer data or recordings, and no operational detail. Counts are dated and sourced; demo, testnet and data-snapshot boundaries are labelled on the page.

## Preview locally

No build step, no dependencies:

```sh
python -m http.server 8000
# http://localhost:8000/
# http://localhost:8000/public-index/
# http://localhost:8000/trust/
```

The site is plain HTML and CSS with a tiny inline script for the mobile menu. Fonts are self-hosted; the pages make no analytics, advertising or third-party requests.

## Verification

The verification record for this build is in `D:\_HUB\_ops\ship\visibility\showcase\SHOWCASE_REPORT.md` (link status for every page, leak-term scan result, mobile 390/412 checks, console errors, page weight, and the list of claims deliberately not published). The public index is generated from the public GitHub API plus direct endpoint checks; the source snapshot and build script live under `D:\_HUB\_ops\ship\visibility\showcase\`.

## Fonts and licences

Instrument Serif, Manrope and JetBrains Mono are self-hosted under the SIL Open Font License; see `fonts/OFL-*.txt`. Product licences are listed on the trust page: QAT Apache-2.0, Store Guard MIT, LARPER 67 MIT, Proteus MIT, Guarana GPL-3.0. GZAL, Yansooni, scoop-bucket and this showcase do not carry a root licence file at the snapshot; that is stated rather than guessed.

## Contact

hello@steadywrk.app · [steadywrk.app/contact](https://steadywrk.app/contact) · [GitHub](https://github.com/Yousofalali)
