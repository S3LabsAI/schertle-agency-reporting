# Angela Schertle Agency Reporting

Static GOAL reporting site for Angela Schertle Agency, deployed on Vercel from this repo. Pushes to `main` redeploy automatically.

| File | URL | Page |
| --- | --- | --- |
| `public/index.html` | `/` | Report hub |
| `public/reports/campaign-overview-2026-12-10.html` | `/reports/campaign-overview-2026-12-10` | Campaign Overview (last 60 days) |
| `public/reports/home-campaign-2026-12-10.html` | `/reports/home-campaign-2026-12-10` | Home Campaign |
| `public/reports/auto-campaign-2026-12-10.html` | `/reports/auto-campaign-2026-12-10` | Auto Campaign |
| `public/reports/inbound-call-performance-2026-12-10.html` | `/reports/inbound-call-performance-2026-12-10` | Inbound Call Performance |
| `public/reports/geographic-performance-2026-12-10.html` | `/reports/geographic-performance-2026-12-10` | Geographic Performance |
| `public/reports/lead-timing-2026-12-10.html` | `/reports/lead-timing-2026-12-10` | Lead Timing |
| `public/reports/ok-home-risk-map-2026-10-08.html` | `/reports/ok-home-risk-map-2026-10-08` | Oklahoma home risk map |

Everything under `public/` is served. `vercel.json` pins the output directory to `public`, enables clean URLs, and sends `noindex` headers. There is no build step: Framework Preset **Other**, no build or install command.

County maps live in `public/assets/` and load as `<img>` from the reports. Each report links back to the hub with the "All Reports" button in its sidebar.
