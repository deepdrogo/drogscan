<div align="center">

<img src="assets/banner.svg" width="100%" alt="DrogScan — Trace Risk. See Connections."/>

<br/>

<img src="assets/icon.png" width="96" alt="DrogScan icon"/>

# DrogScan

### Trace Risk. See Connections.

<img src="https://img.shields.io/badge/Category-Compliance-c9a855?style=for-the-badge&labelColor=0d0d0d" alt="Category: Compliance"/>
<img src="https://img.shields.io/badge/Status-New-c9a855?style=for-the-badge&labelColor=0d0d0d" alt="Status: New"/>
<a href="https://drogscan.com/"><img src="https://img.shields.io/badge/Website-drogscan.com-1a1a1a?style=for-the-badge&labelColor=0d0d0d&logo=googlechrome&logoColor=white" alt="Website"/></a>
<a href="https://t.me/DrogScanBot"><img src="https://img.shields.io/badge/Telegram-%40DrogScanBot-1a1a1a?style=for-the-badge&labelColor=0d0d0d&logo=telegram&logoColor=white" alt="Telegram"/></a>
<img src="https://img.shields.io/badge/Source-private%20repository-1a1a1a?style=for-the-badge&labelColor=0d0d0d&logo=github&logoColor=white" alt="Source: private repository"/>
<a href="https://drogoz.network"><img src="https://img.shields.io/badge/Part%20of-Drogoz%20Network-c9a855?style=for-the-badge&labelColor=000000" alt="Part of Drogoz Network"/></a>

<br/>

<a href="https://drogscan.com/"><img src="https://img.shields.io/badge/%F0%9F%8C%90%20%20Website-ffffff?style=for-the-badge" alt="Website"/></a>  <a href="https://t.me/drogoz"><img src="https://img.shields.io/badge/%F0%9F%8E%A5%20%20Free%20live%20demonstration-c9a855?style=for-the-badge" alt="Demo"/></a>

</div>

<br/>

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 📋 Table of contents

- [Overview](#-overview)
- [Key features](#-key-features)
- [Screenshots](#-screenshots)
- [How it works](#%EF%B8%8F-how-it-works)
- [Use cases](#-use-cases)
- [Pricing](#-pricing)
- [Free live demonstration](#-free-live-demonstration)
- [Links](#-links)

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 🧭 Overview

**DrogScan** is a blockchain AML intelligence platform: analyze wallet risk, trace counterparties, monitor how risk changes over time, visualize on-chain relationships, and turn complex blockchain data into clear, readable intelligence. *Know the wallet before you trust it.*

One address in — a complete intelligence report out. Enter a wallet, pick its network and DrogScan collects **provider risk, labels, address profile, behavior, counterparties and transaction intelligence** — each section with its own status — normalizes it into an immutable snapshot and explains the result. Scan the same wallet again and DrogScan **computes a deterministic diff** against your previous observation (score delta, new and absent labels, new indicators, new counterparties, activity and behavior changes) and charts the wallet's risk history.

Paste up to dozens of wallets and DrogScan builds an **interactive relationship graph** of direct connections and shared counterparties; scan hundreds at once with **Multi Scan**; or use the whole platform from the **Telegram bot** with the same account, balance and history. An **evidence-bound AI analyst** reasons only over the supplied evidence — it never invents labels, transactions or ownership — and every report is exportable as monochrome **PDF, CSV and JSON**.

DrogScan supports **16 networks** — Ethereum, BNB Smart Chain, Polygon, Arbitrum One, OP Mainnet, Base, Avalanche C-Chain, zkSync Era, TRON, Bitcoin, Litecoin, Dogecoin, Bitcoin Cash, Solana, TON and Sui — and is built for compliance teams, investigators, exchanges, OTC desks and everyone who needs to know a wallet before trusting it. The source code is private; the product is live at [drogscan.com](https://drogscan.com/).

<table>
<tr>
<td align="center" width="25%"><b>Category</b><br/><sub>Compliance</sub></td>
<td align="center" width="25%"><b>Status</b><br/><sub>New</sub></td>
<td align="center" width="25%"><b>Bundle</b><br/><sub>Standalone product — not bundled</sub></td>
<td align="center" width="25%"><b>Pricing</b><br/><sub>Shown in-app before you pay</sub></td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## ✨ Key features

### 🎯 AML wallet screening

- **Risk score & level** — the provider score normalized into **LOW · MODERATE · HIGH · SEVERE**, expressed with contrast and typography, never colour.
- **Risk indicators & exposure details** — e.g. *Involved Illicit Activity*, *Interact With High-risk Tag Address*; exposure per entity with type (sanctioned entity, illicit activity…), **direct or indirect with hop count**, volume and share.
- **Labels** — provider-supplied labels exactly as observed; nothing is inferred by DrogScan.
- **Address profile** — exchanges, DEXs, mixers, bridges, NFT platforms the address touched; malicious associations (phishing, ransom, stealing, laundering); identity signals (gas source, ENS, linked wallets, social).
- **Wallet overview** — balance, transaction count, incoming / outgoing, total received / spent, first and last observed activity, provider and scan ID.
- **Behavior** — transaction action categories (transfer, exchange, …) and their share of incoming and outgoing activity.
- **Counterparty intelligence** — entities that exchanged value with the address, ranked by observed volume, with icons for exchanges, DEXs, mixers, bridges and services; unknown entities get a clean generic mark.
- **Transaction investigation** — top incoming and outgoing counterparties with labels, types, transaction counts, amounts and **transaction hashes**; searchable, paginated.
- **Evidence first** — every section keeps its provider evidence, status and latency; facts and interpretation are always separated. One unavailable section never blocks the report.
- **Automatic network detection** — paste an address and its network lights up; EVM `0x…` addresses always require an explicit network because the same address exists on many chains.
- **Professional reports** — monochrome **PDF, CSV and JSON** exports, reproducible from stored snapshots; report downloads are free.

### 📈 Historical risk tracking

- **Every scan is an immutable snapshot** for wallet + network — never overwritten.
- **Automatic comparison on repeat scans** — Previous vs Current score, the delta, days between scans, new and absent labels, new risk indicators, new counterparties, platform, activity and behavior changes.
- **Wallet history** — the full risk chart over time, labels over time and a change timeline; every event references a stored snapshot.
- **Trend classification** — e.g. *rapidly rising* — classified deterministically, then explained by AI.
- **Compare any two stored scans manually** — without a new charge.
- **Wallet identity is network + normalized address** — snapshots are never compared across networks.

### 🕸️ Relationship mapping

- **Multi-wallet graph** — paste up to 50 wallets (one per line, comma-separated or CSV), choose a period (1 month · 3 months · 1 year) and DrogScan fetches each wallet's transaction history, deduplicates it and builds a **deterministic graph** of direct relationships and shared counterparties.
- **Interactive monochrome map** — zoom, pan, search; filter by asset, direction and strength; *submitted-only* and *shared-counterparty* modes; fullscreen on mobile.
- **Strongest connections, top wallets, flow timeline and detailed transactions** next to the graph.
- **Optional AML enrichment** — risk and labels for submitted wallets and major hubs when enabled by the administrator.
- **No false ownership claims** — a shared counterparty is exposure, not proof that wallets share an owner, and the product says so.

### 📦 Multi Scan

- **Hundreds of wallets at once** — one address per line (optionally `address,network`) or a CSV upload, with a default network.
- **Validation table** — valid, invalid and duplicate rows and the exact total before you start.
- **Results with deltas** — every wallet with risk, previous score and change, live progress per row, an **aggregate AI summary**, and PDF / CSV download.

### 🤖 Evidence-bound AI analyst

- **Structured analysis** — executive summary, current risk assessment, primary activity, important findings, risk factors, suspicious patterns, counterparty observations, recommended manual review and explicit limitations — with a confidence figure.
- **Reasons only over supplied evidence** — the AI never invents labels, transactions or ownership, and is instructed never to claim wrongdoing.
- **Change explanation** — on repeat scans the AI receives both snapshots plus the deterministic diff and explains what changed and why it matters.
- **Deterministic first** — backend code computes every difference before the AI sees anything; AI sections are always marked as interpretation, not provider fact. AI retries are free.

### ✈️ Telegram bot — the same platform, in your pocket

- **Start from Telegram** without registering on the website — [@DrogScanBot](https://t.me/DrogScanBot) creates your account, shares **one balance and one history**, and streams scan progress in a single message that updates in place.
- **AML Scan** — choose network, paste wallet, confirm, receive the summary with previous risk and change.
- **Multi Scan & Relationships** — paste lists, get aggregate results and links to the interactive graph.
- **Secure linking** — cryptographic one-time deep links (valid 10 minutes) bind Telegram to a website account; no typed usernames are trusted. Accounts created from the bot get a temporary password replaced on first web login.
- **Deposits & reports** — top up with a QR code and TXID, receive PDF reports as documents.

### 🖥️ Dashboard & account

- **Live dashboard** — balance, wallets checked, risk increases, high-risk wallets; scanning activity and average risk over 30 days; risk distribution; the wallets you monitor sorted by current risk with the change since your previous scan; networks; recent scans; largest recent risk increases. Everything updates live.
- **Scan history** — every scan with network, risk level, previous score, delta, source (website · Telegram · Multi Scan) and status filters (completed · completed with warnings · running · failed).
- **Reports, Wallets & Risk Changes, Relationship Jobs** — dedicated views for stored reports, monitored wallets and graph jobs.
- **Balance top-ups** — pick an asset and network, send funds to the shown address (QR available), paste the transaction hash; an operator verifies it and the page and Telegram update automatically. Each hash can be credited once.
- **Notifications, light / dark appearance, help & documentation** built in.

### 🔐 Security & privacy

- **Built like the infrastructure it investigates** — Argon2 password hashing, secure HttpOnly session cookies, CSRF protection, brute-force lockouts, encrypted provider secrets, rate limiting and strict backend authorization.
- **Immutable ledger & snapshots** — balances are an append-only ledger with an audit log; historical AML snapshots are never overwritten; charging is idempotent.
- **Strict privacy** — your reports belong to your account. Nobody sees your history because they scanned the same public wallet.
- **Responsible reading, by design** — provider intelligence and AI interpretation are decision support, not legal conclusions; interaction with a labeled entity is exposure, not guilt.

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 🌐 Supported networks

| Family | Networks |
|---|---|
| EVM | Ethereum · BNB Smart Chain · Polygon · Arbitrum One · OP Mainnet · Base · Avalanche C-Chain · zkSync Era |
| Bitcoin-like | Bitcoin · Litecoin · Dogecoin · Bitcoin Cash |
| Other | TRON · Solana · TON · Sui |

> Wallet identity is **network + normalized address**. The same `0x…` address on Ethereum and BNB Chain is treated as two different wallets, so the network is always required for EVM addresses.

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 📖 What an AML report contains

| Section | Content |
|---|---|
| **Risk gauge** | DrogScan risk level (LOW / MODERATE / HIGH / SEVERE), provider score `/100`, scan time, report ID, first-observation or previous-vs-current badge |
| **Risk breakdown** | Provider score and level, risk indicators, risk exposure details — entity, type, direct / indirect + hops, volume (USD), share |
| **Changes since previous scan** | Score delta, new risk indicators, new / absent labels, new counterparties, transaction activity change, trend |
| **Wallet overview** | Balance, transactions, incoming / outgoing, total received / spent, first / last activity, provider, scan ID |
| **Labels** | Provider-supplied labels, nothing inferred |
| **Address profile** | Exchanges, DEX, mixers, NFT, malicious associations, identity signals (gas source, ENS, wallets, social) |
| **Behavior** | Action categories and share of incoming / outgoing transactions |
| **Counterparties** | Entities by observed volume and share |
| **Transaction investigation** | Top incoming / outgoing counterparties with labels, types, tx counts, amounts and hashes |
| **Historical risk timeline & activity timeline** | Every observation of the wallet in your account, oldest first |
| **Evidence & technical details** | Per-section status and latency, normalized snapshot JSON, schema version, requested via, created / completed, previous scan |
| **AI interpretation** | Executive summary, current risk assessment, primary activity, important findings, risk factors, suspicious patterns, counterparty observations, confidence |

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 🖼️ Screenshots

> The official key visual and real screenshots from [drogscan.com](https://drogscan.com/) — the public site and the signed-in product (a live AML report of a public TRON address).

<table>
<tr>
<td width="50%" align="center"><img src="assets/drogscan-og.png" alt="DrogScan — Trace Risk. See Connections. Blockchain AML intelligence · historical risk tracking · relationship graphs"/><br/><sub>DrogScan — Trace Risk. See Connections. Blockchain AML intelligence · historical risk tracking · relationship graphs</sub></td>
<td width="50%" align="center"><img src="assets/drogscan-networks.png" alt="AML Scan — paste any address; 16 supported networks, detected automatically"/><br/><sub>AML Scan — paste any address; 16 supported networks, detected automatically</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="assets/drogscan-landing.png" alt="drogscan.com — the landing page with a live session preview: scan, compare, relationships, report"/><br/><sub>drogscan.com — the landing page with a live session preview: scan, compare, relationships, report</sub></td>
<td width="50%" align="center"><img src="assets/drogscan-report.png" alt="AML Report — DrogScan risk level, provider score, risk indicators and exposure details with hop distance, volume and share"/><br/><sub>AML Report — DrogScan risk level, provider score, risk indicators and exposure details with hop distance, volume and share</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="assets/drogscan-profile.png" alt="Address profile — exchanges, DEXs, mixers, NFT, malicious associations and identity signals; behavior distribution"/><br/><sub>Address profile — exchanges, DEXs, mixers, NFT, malicious associations and identity signals; behavior distribution</sub></td>
<td width="50%" align="center"><img src="assets/drogscan-counterparties.png" alt="Counterparties ranked by volume and the transaction investigation with hashes"/><br/><sub>Counterparties ranked by volume and the transaction investigation with hashes</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="assets/drogscan-ai.png" alt="AI interpretation — executive summary, current risk assessment, primary activity and findings, generated only from the normalized evidence"/><br/><sub>AI interpretation — executive summary, current risk assessment, primary activity and findings, generated only from the normalized evidence</sub></td>
<td width="50%" align="center"><img src="assets/drogscan-risk-history.png" alt="Historical risk tracking — every scan is an immutable snapshot; the chart shows how a wallet's risk changed over time"/><br/><sub>Historical risk tracking — every scan is an immutable snapshot; the chart shows how a wallet's risk changed over time</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="assets/drogscan-relationships.png" alt="Relationship mapping — a deterministic, interactive graph of direct connections and shared counterparties"/><br/><sub>Relationship mapping — a deterministic, interactive graph of direct connections and shared counterparties</sub></td>
<td width="50%" align="center"><img src="assets/drogscan-live-graph.png" alt="Live 3D network scene — nodes, transfers, the scanner ring and hop depth, with anonymised live activity"/><br/><sub>Live 3D network scene — nodes, transfers, the scanner ring and hop depth, with anonymised live activity</sub></td>
</tr>
<tr>
<td width="50%" align="center"><img src="assets/drogscan-screening.png" alt="AML wallet screening — risk score and indicators, counterparty intelligence"/><br/><sub>AML wallet screening — risk score and indicators, counterparty intelligence</sub></td>
<td width="50%" align="center"><img src="assets/drogscan-telegram.png" alt="Telegram bot — AML scan, Multi Scan & relationships, secure linking, deposits and reports"/><br/><sub>Telegram bot — AML scan, Multi Scan & relationships, secure linking, deposits and reports</sub></td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## ⚙️ How it works

**From a wallet address to actionable intelligence**

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': { 'primaryColor': '#1a1a1a', 'primaryTextColor': '#ffffff', 'primaryBorderColor': '#c9a855', 'lineColor': '#c9a855', 'secondaryColor': '#0d0d0d', 'tertiaryColor': '#0d0d0d', 'clusterBkg': '#0d0d0d', 'clusterBorder': '#404040', 'edgeLabelBackground': '#0d0d0d', 'fontFamily': 'Inter, Segoe UI, sans-serif' } } }%%
flowchart LR
    A["Wallet address<br/>+ network (16 supported)"] --> B["Collect provider intelligence<br/>risk · labels · profile · behavior<br/>counterparties · transactions"]
    B --> C["Normalize<br/>immutable snapshot · per section status"]
    C --> D{"Previous snapshot<br/>for this wallet?"}
    D -- "yes" --> E["Deterministic diff<br/>score Δ · labels · indicators<br/>counterparties · activity"]
    D -- "no" --> F["Baseline stored"]
    E --> G["Evidence-bound AI<br/>summary · findings · risk factors<br/>limitations · change explanation"]
    F --> G
    G --> H["Report<br/>web · Telegram · PDF / CSV / JSON"]
    subgraph Graph["Relationship Search & Multi Scan"]
        direction LR
        P["Up to 50 wallets<br/>1M · 3M · 1Y"] --> Q["Fetch & deduplicate<br/>transaction history"] --> R["Deterministic graph<br/>direct links · shared counterparties"] --> S["Interactive monochrome map"]
    end
    A -.-> Graph
```

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 🎯 Use cases

<table>
<tr>
<td width="50%" valign="top"><b>🏦 Compliance & AML teams</b><br/><sub>Screen deposits and withdrawals before you accept them, document exposure with provider evidence and hop distance, and export PDF/CSV for the case file.</sub></td>
<td width="50%" valign="top"><b>🔎 Investigators & analysts</b><br/><sub>Trace counterparties and transaction hashes, map relationships between dozens of wallets, and read an AI analysis that never goes beyond the evidence.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>💱 Exchanges, OTC desks & payment providers</b><br/><sub>Risk-score client wallets at onboarding, re-scan them over time and get alerted to the ones whose risk is climbing.</sub></td>
<td width="50%" valign="top"><b>🤝 Businesses paid in crypto</b><br/><sub>Know a wallet before you trust it — one address in, a readable report out, on the web or straight from Telegram.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><b>🧾 Auditors & risk officers</b><br/><sub>Immutable snapshots, deterministic diffs and a change timeline make every risk conclusion reproducible and explainable.</sub></td>
<td width="50%" valign="top"><b>📊 Bulk due diligence</b><br/><sub>Multi Scan hundreds of wallets from a CSV, with validation, live progress, risk deltas and an aggregate AI summary.</sub></td>
</tr>
</table>

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 💳 Pricing

> **DrogScan is a standalone product with its own account and balance** — it is not part of the drogoz.network bundles. A public price list is not published here yet: every price is shown **inside the product before anything is charged**, and your **first AML scan is free**. Questions about pricing — [ask @drogoz on Telegram](https://t.me/drogoz) or write to [hello@drogoz.network](mailto:hello@drogoz.network).

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 🎥 Free live demonstration

<div align="center">

**A live demonstration is 100% free on every product.**<br/>
See DrogScan in action before you pay — our agent gets in touch and walks you through a live demonstration.

<a href="https://t.me/drogoz"><img src="https://img.shields.io/badge/Request%20a%20free%20demonstration%20on%20Telegram-c9a855?style=for-the-badge&logo=telegram&logoColor=black" alt="Request a demonstration"/></a>

<sub>Registration is handled by our team — get in touch and receive personal access.</sub>

</div>

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

## 🔗 Links

| Channel | Link |
|---|---|
| 🌐 **Website** | [drogscan.com](https://drogscan.com/) |
| 📄 **Details page** | — standalone product; not in the drogoz.network catalogue |
| 🔒 **Source code** | Private repository — this public repo documents the product only |
| ✈️ **Telegram bot** | [@DrogScanBot](https://t.me/DrogScanBot) |
| 📚 **Help & documentation** | [drogscan.com/help](https://drogscan.com/help) |
| 🏛️ **Drogoz Network** | [drogoz.network](https://drogoz.network) · [Services](https://drogoz.network/#services) · [Packages](https://drogoz.network/#packages) · [Pricing](https://drogoz.network/pricing/) · [Presentation](https://drogoz.network/presentation/) |
| ⚖️ **Legal** | [Terms of Service](https://drogoz.network/legal/terms-of-service/) · [Acceptable Use](https://drogoz.network/legal/acceptable-use-policy/) · [Privacy](https://drogoz.network/legal/privacy-policy/) · [Refunds](https://drogoz.network/legal/refund-policy/) · [Disclaimer](https://drogoz.network/legal/disclaimer/) · [Compliance](https://drogoz.network/legal/compliance-policy/) |
| 🐙 **GitHub** | [deepdrogo](https://github.com/deepdrogo/deepdrogo) |

<br/>

<img src="assets/divider.svg" width="100%" height="4" alt=""/>

<div align="center">
  <br/>
  <a href="https://drogoz.network"><img src="assets/drogoz-logo.svg" width="64" alt="Drogoz Network"/></a>
  <br/><br/>
  <b>Made by <a href="https://drogoz.network">Drogoz Network</a></b><br/>
  <sub>One network — all your services · Premium SaaS Network</sub>
  <br/><br/>
  <a href="https://github.com/deepdrogo/deepdrogo"><img src="https://img.shields.io/badge/%E2%86%90%20Back%20to%20the%20Drogoz%20Network%20profile-0d0d0d?style=flat-square" alt="Profile"/></a>
  <a href="https://drogoz.network"><img src="https://img.shields.io/badge/drogoz.network-1a1a1a?style=flat-square&logo=googlechrome&logoColor=white" alt="Website"/></a>
  <a href="https://t.me/drogoz"><img src="https://img.shields.io/badge/%40drogoz-1a1a1a?style=flat-square&logo=telegram&logoColor=white" alt="Telegram"/></a>
  <a href="mailto:hello@drogoz.network"><img src="https://img.shields.io/badge/hello%40drogoz.network-1a1a1a?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
  <br/><br/>
  <sub><b>More from the network:</b> <a href="https://github.com/deepdrogo/drog-ai">Drog AI</a> · <a href="https://github.com/deepdrogo/mymask-ai">MyMask AI</a> · <a href="https://github.com/deepdrogo/replika">Replika</a> · <a href="https://github.com/deepdrogo/lidaro-ai">Lidaro AI</a> · <a href="https://github.com/deepdrogo/imperatori">IMPERATORI</a> · <a href="https://github.com/deepdrogo/zoi-talks">ZOI Talks</a> · <a href="https://github.com/deepdrogo/riderswap-io">RiderSwap</a> · <a href="https://github.com/deepdrogo/hyperblast-ai">HyperBlast AI</a> · <a href="https://github.com/deepdrogo/verifhub-ai">VerifHub AI</a> · <a href="https://github.com/deepdrogo/vadira-net">Vadira</a> · <a href="https://github.com/deepdrogo/skriper-io">Skriper</a> · <a href="https://github.com/deepdrogo/mytasker">MyTasker</a> · <a href="https://github.com/deepdrogo/mamont-tech">Mamont</a></sub>
  <br/><br/>
  <sub>© 2026 Drogoz Network. All rights reserved. Provided strictly for lawful use — see the <a href="https://drogoz.network/legal/">Legal Center</a>. Each user is solely responsible for how they use the software.</sub>
</div>
