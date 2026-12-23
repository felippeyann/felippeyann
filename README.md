<!-- profile readme -->
<p align="center">
  <img src="assets/banner.svg" alt="Felippe Yann" width="100%">
</p>

Data engineer focused on revenue data. I build and operate the data layer behind commercial operations: operational data stores, API ingestion, entity resolution, reverse ETL back into the CRM, and the BI that leadership reads. I also ship data-heavy products end to end, and I am building **[AgentFi](https://agentfi.cc)**: spend controls and a payment ledger for AI agents that pay. Based in Florianópolis, Brazil.

**Portfolio: [felippeyann.github.io](https://felippeyann.github.io)** &middot; **[CV (PDF)](https://felippeyann.github.io/assets/Felippe_Yann_CV.pdf)**

## Featured projects

| Project | What it is |
|---|---|
| **[AgentFi](https://agentfi.cc)**, building now | Spend controls and a payment ledger for AI agents that buy paid APIs and pay invoices. The budget is enforced before anything is signed, payment and delivery are recorded separately, and uncertain payments are reconciled against the chain instead of retried. Self-hosted TypeScript API + MCP server, developer alpha, open source (Apache-2.0). Submitted to the [QDay Aevum Builder Challenge #1](https://qday.io/builder-challenge) (Invoice Payments): an agent pays vendor-signed invoices through a vault that settles each invoice id at most once, [verifiable on Aevum Testnet without a wallet](https://www.agentfi.cc/verify/index.html?vault=0xA0BfD474378bB8F7Ee96294313a3832B26f4D7A3&invoice=QDAY-2026-12-04-001). [Repo](https://github.com/felippeyann/agentfi) &middot; [Demo video](https://youtu.be/PsCmIwNTgRY) &middot; [Vision](https://www.agentfi.cc/vision) &middot; [Project page](https://felippeyann.github.io/agentfi.html) |
| [Marionette ODS](https://felippeyann.github.io/marionette-ods/) | Interactive demo of a unified revenue data platform: operational data store, golden record (MDM) with provenance, and reverse ETL that writes decisions back into the CRM. Mirrors the architecture I run in production, with 100% synthetic data. [Repo](https://github.com/felippeyann/marionette-ods) |
| [Auditor ATS](https://cvaudit.com.br) | AI resume-analysis SaaS (B2C, Brazil), solo-built and running in production on serverless Firebase: LLM report pipeline, payments, LGPD by design, and a 10-view internal admin console I built to run it. [Case study](case-studies/auditor-ats.md) &middot; [Admin console](https://felippeyann.github.io/auditor-admin.html) |
| [sales-analytics-dashboards](https://github.com/felippeyann/sales-analytics-dashboards) | 8 interactive sales & marketing BI dashboards (vanilla JS + ECharts), built for a B2B SaaS revenue operation. [Live demo](https://felippeyann.github.io/sales-analytics-dashboards/) with synthetic data. |
| [worldcup-2026-forecasting](https://github.com/felippeyann/worldcup-2026-forecasting) | Dixon-Coles + Elo probabilistic model for the 2026 World Cup, operated live during the tournament. Brier 0.531 over 100 real matches (uniform baseline 0.667). |

## Visual tour

<table>
  <tr>
    <td width="34%">
      <a href="https://felippeyann.github.io/auditor-admin.html"><img src="https://raw.githubusercontent.com/felippeyann/felippeyann.github.io/main/assets/admin/overview.webp" alt="Auditor ATS admin console"></a>
      <b>The admin I built</b><br>10-view console running a live SaaS
    </td>
    <td width="33%">
      <a href="https://felippeyann.github.io/sales-analytics-dashboards/"><img src="https://raw.githubusercontent.com/felippeyann/sales-analytics-dashboards/main/docs/previews/index.webp" alt="Dashboards live demo"></a>
      <b>8 BI dashboards, live</b><br>Click and explore, no install
    </td>
    <td width="33%">
      <a href="https://github.com/felippeyann/worldcup-2026-forecasting"><img src="https://raw.githubusercontent.com/felippeyann/worldcup-2026-forecasting/main/docs/mc_convergence.gif" alt="Monte Carlo convergence"></a>
      <b>Monte Carlo in motion</b><br>P(champion) converging, real model output
    </td>
  </tr>
</table>

## Case studies

Work I can't open-source lives here as engineering write-ups:

- [RevOps data platform for a financial-market consultancy](case-studies/revops-analytics.md)
- [BI and analytics for a B2B CRM SaaS company](case-studies/crm-saas-bi.md)
- [Auditor ATS: a solo-built AI SaaS in production](case-studies/auditor-ats.md)
- [Lexi: AI news curation, from RSS ingestion to adaptive synthesis](case-studies/lexi.md)

## Stack

- **Data engineering**: SQL, Python, PostgreSQL, Supabase, BigQuery, layered modeling (raw, conformed, serving), API and webhook ingestion, scheduled jobs (pg_cron), Edge Functions (TypeScript), entity resolution and golden record, reverse ETL into the CRM, sync health checks
- **Revenue operations**: CRM data modeling and hygiene, funnel and pipeline analytics, forecasting, lead scoring, field retirement with history snapshots
- **BI**: ECharts, executive dashboards, auditable reports tied to data snapshots
- **LLM engineering**: Claude API, Gemini API, structured-output pipelines, evaluation architectures where the LLM never does arithmetic, MCP servers
- **Agent payments**: x402, MCP tools for agents, spend policies enforced before signing, payment ledgers with on-chain reconciliation, Solidity vaults (Foundry) on EVM testnets
- **Product / full-stack**: Firebase (Functions, Firestore, Hosting), Node.js, TypeScript, vanilla JS, Expo / React Native
- **Practices**: PR-gated migrations, CI with test gates, LGPD-compliant data design, honest metrics

## Contact

- Portfolio: [felippeyann.github.io](https://felippeyann.github.io)
- CV: [PDF](https://felippeyann.github.io/assets/Felippe_Yann_CV.pdf)
- LinkedIn: [in/felippeyann](https://www.linkedin.com/in/felippeyann/)
- Email: felippe.yann@gmail.com
