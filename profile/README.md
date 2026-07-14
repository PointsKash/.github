<div align="center">

<img src="./assets/hero.png" alt="PointsKash — Bitcoin-anchored rewards, ATM & messaging infrastructure" width="100%" />

<br/>

**Bitcoin-anchored rewards, ATM &amp; messaging infrastructure.**

A unified network for loyalty rewards, Bitcoin ATMs, and consumer wallets — with every
money-critical event committed to a Bitcoin-backed transparency log.

[**Live demo**](https://bitcoinatmsoftware.com) · [Architecture](#architecture-at-a-glance) · [What's inside](#whats-inside-pkx) · [Quickstart](#quickstart)

<br/>

![TypeScript / Node](https://img.shields.io/badge/TypeScript-Node-3178C6?logo=typescript&logoColor=white)
![Transport: Nostr](https://img.shields.io/badge/Transport-Nostr-8E44AD)
![Anchored to Bitcoin (testnet)](https://img.shields.io/badge/Anchored%20to-Bitcoin%20(testnet)-F7931A?logo=bitcoin&logoColor=white)
![Audit: RFC 6962 Merkle log](https://img.shields.io/badge/Audit-RFC%206962%20Merkle%20log-14A0E0)
![Status: Active development](https://img.shields.io/badge/Status-Active%20development-EC0C8E)

</div>

---

## What is PointsKash?

**PointsKash** (a.k.a. **PKX / PK Network**) is the infrastructure behind a connected
rewards-and-cash ecosystem: loyalty **rewards**, a **Bitcoin ATM** network, and consumer
**wallet** apps, tied together by a single event-driven backbone.

Under the hood, services communicate over **PKX** — a protocol layer built on **Nostr**
for transport and a **Bitcoin-anchored transparency log** for tamper-evident auditability.
Every money-critical event (a transaction, a reward, a software update) is committed to an
append-only Merkle log, cosigned by independent witnesses, and periodically timestamped
into the Bitcoin blockchain via OpenTimestamps.

> [!NOTE]
> Actively developed. Bitcoin anchoring currently runs on **testnet** only.

## Architecture at a glance

```mermaid
flowchart LR
  subgraph Edge["Edge & apps"]
    K["Bitcoin ATM kiosks"]
    W["Wallet & rewards apps"]
    D["Operator dashboards"]
  end

  subgraph Bus["PKX messaging bus"]
    R["Nostr relays<br/>strfry · NIP-42 auth"]
  end

  subgraph Trust["Trust & audit spine"]
    L["Transparency log<br/>RFC 6962 Merkle"]
    WI["Witness cosigners"]
    A["Anchor · OpenTimestamps"]
  end

  BTC["Bitcoin<br/>(testnet)"]

  K -->|signed events| R
  W -->|signed events| R
  D -->|signed events| R
  R --> L
  L --> WI
  L --> A
  A --> BTC
```

Signed events flow from the edge over Nostr relays into an append-only transparency log.
Independent witnesses cosign each checkpoint (refusing to sign equivocating history), and
the anchor service timestamps checkpoints into Bitcoin — so the entire event history is
independently verifiable.

## What's inside PKX

| Layer | Component | What it does |
| --- | --- | --- |
| **Protocol** | Protocol / SDK | Message catalog, JSON-Schema validation, event envelope + Nostr kind mapping |
| **Crypto** | Crypto | secp256k1 · BIP-340 Schnorr · MuSig2 (BIP-327) · BIP-32 role keys · NIP-44 |
| **Transport** | Nostr client | Publish / subscribe / ack over the Nostr relay fleet |
| **Audit** | Transparency log | RFC 6962 Merkle log with BIP-340-signed checkpoints |
| **Audit** | Witness | Independent checkpoint cosigning + equivocation refusal |
| **Audit** | Anchor | OpenTimestamps → Bitcoin |
| **Audit** | Archiver | Read-view projections + retention from the event stream |
| **Product** | Money-path services | Kiosk, pricing, fulfillment, overdraft, ledgering |
| **Product** | Apps | Wallet, rewards, operator dashboards, kiosk UI |

## Quickstart

The stack is a **pnpm**-managed **TypeScript / Node** monorepo.

```bash
pnpm install
pnpm build
pnpm test

# Bring up the local dev stack (Nostr relay + transparency log + services)
pnpm dev
```

## Tech &amp; standards

- **Language** — TypeScript / Node
- **Transport** — Nostr (strfry relays, NIP-42 auth, NIP-44 encryption)
- **Audit** — RFC 6962 Merkle transparency log, witness cosigning, OpenTimestamps
- **Crypto** — secp256k1, BIP-340 Schnorr, MuSig2 (BIP-327), BIP-32
- **Software updates** — TUF (The Update Framework)
- **Anchor** — Bitcoin (testnet)

## Links

- 🌐 **Live demo** — [bitcoinatmsoftware.com](https://bitcoinatmsoftware.com)
- 💬 **Investors &amp; partnerships** — [get in touch](https://bitcoinatmsoftware.com)
<!-- TODO: replace the "get in touch" link above with a dedicated investor/partnership contact (email or form) before publishing. -->

<div align="center">
<br/>
<sub>© PointsKash · Built with Bitcoin, Nostr &amp; TypeScript</sub>
</div>
