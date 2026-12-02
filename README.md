### Hi, I'm Louis 👋

DevOps & backend engineer based in Santiago, Chile. I build monitoring, alerting and infrastructure tooling for [gno.land](https://gno.land) validators at [Samourai](https://github.com/samouraiworld), and I ship my own products in Go on the side.

**Stack:** Go · PostgreSQL · Docker · Prometheus / Grafana · GitHub Actions · Shell · React Native (Expo)

---

#### 🛰️ Validator infrastructure — Samourai

| Project | What it does |
|---|---|
| [gnomonitoring](https://github.com/samouraiworld/gnomonitoring) | Monitors the whole gno.land validator set: participation rates, GovDAO proposals, chain-halt alerts, Discord/Slack/Telegram notifications and Prometheus metrics. |
| [yagura](https://github.com/samouraiworld/yagura) | Read-only Prometheus exporter for the cloud and SaaS services a team depends on (Statuspage, Gandi, Scaleway, Supabase, Netlify): status, inventory, costs and budgets. |
| [katana](https://github.com/samouraiworld/katana) | Scores validator health and drafts GovDAO proposals to eject, lower or raise voting power, then follows the vote. |
| [gno-validator-tools](https://github.com/samouraiworld/gno-validator-tools) | Infrastructure-as-code toolkit to deploy and operate validator and sentry nodes. |
| [validator-diagnostics](https://github.com/samouraiworld/validator-diagnostics) | Fire-drill portal: validators prove operator ownership and upload diagnostic archives for automated checks. |

Upstream, I contribute to [gnolang/gno](https://github.com/gnolang/gno/pulls?q=author%3Alouis14448) — chain-halt and upgrade tooling for validators (post-halt handoff, release artifacts in halt proposals, upgrade replay with gnosupervisor) — and to [gnoverse/community-scripts](https://github.com/gnoverse/community-scripts).

#### 🌮 Own projects

- **Syma** *(private)* — scheduling SaaS for restaurants: shift planning, coverage, time clock, payroll summaries. Go + Gin, PostgreSQL, Expo (web/iOS/Android), Clerk, CI/CD.
- [mcp-fudo](https://github.com/louis14448/mcp-fudo) — MCP server exposing FUDO point-of-sale data as LLM tools (sales, tips, expenses).
