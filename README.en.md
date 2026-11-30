<div align="center">

# 📊 Subscription Monitor

**One Worker to see quota, expiry, and node status for all your subscriptions**

A self-hosted dashboard on Cloudflare Workers + KV that aggregates used / remaining traffic, expiry dates, daily usage, and node TCP connectivity across multiple subscriptions.<br>No server, database, or proxy core required. Paste one file and it's live.

[![Stars](https://img.shields.io/github/stars/chenran71ran-oss/subscription-monitor?style=flat-square&logo=github)](https://github.com/chenran71ran-oss/subscription-monitor/stargazers)
[![CI](https://img.shields.io/github/actions/workflow/status/chenran71ran-oss/subscription-monitor/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/chenran71ran-oss/subscription-monitor/actions/workflows/ci.yml)
[![Version](https://img.shields.io/badge/version-v01-6d5ce7?style=flat-square)](CHANGELOG.md)
[![Runtime](https://img.shields.io/badge/runtime-Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/workers/)
[![License](https://img.shields.io/github/license/chenran71ran-oss/subscription-monitor?style=flat-square)](LICENSE)

[🚀 Quick start](#-quick-start) · [📖 Deployment](docs/deployment.md) · [🔌 API](docs/api.md) · [🤝 Contributing](CONTRIBUTING.md) · [简体中文](README.md)

</div>

![Desktop dashboard with synthetic data](docs/assets/desktop-light.png)

> [!NOTE]
> The user interface is currently **Chinese only**, and the linked docs are written in Chinese. This English README is an overview. An English UI is on the [roadmap](docs/roadmap.md).

## 📖 About

Subscriptions are spread across different clients and provider dashboards, so finding out which one is running low, which one expires soon, and which nodes are still reachable usually means opening each one. Subscription Monitor puts all of that on a single page you control. It's compact on phones, shows more on desktops, and with a Cron trigger keeps collecting after you close the browser.

It **observes** subscriptions. It does not convert them or run proxy protocols. Quota data comes only from subscription responses or content you import or push, and any field the upstream doesn't provide is shown as unknown rather than guessed.

**Looking for something else?** For subscription conversion, see [Sub-Store](https://github.com/sub-store-org/Sub-Store). For general service uptime monitoring, see [Uptime Kuma](https://github.com/louislam/uptime-kuma).

## ✨ Features

- **Quota & usage**: used, remaining, total, expiry, status, and node count. Daily usage is calculated from snapshot deltas on Asia/Shanghai day boundaries, and partial history is flagged. Older snapshots are kept with their timestamps.
- **Sources**: HTTPS subscription fetch (manual or Cron), UTF-8 YAML / JSON / text file import, and push ingestion from a trusted device.
- **Input formats**: VMess, VLESS, Trojan, SS, SSR, Hysteria / Hysteria2, and TUIC URIs; Base64; Clash YAML / JSON; sing-box JSON; and a subset of `[Proxy]` text configs.
- **Quota fields**: the `subscription-userinfo` header, body metadata, Quantumult X `bytes_used` / `bytes_remaining` / `expire_date`, Shadowrocket `STATUS`, and traffic notes in node names.
- **Nodes**: Cloudflare → endpoint TCP connect timing, protocol breakdown, and regions inferred from node names on a dot-matrix globe. UDP / QUIC nodes are marked as unsupported instead of offline.
- **UI**: four layouts (detail / compact / tiles / table), light / system / dark themes, drag-to-reorder, a full-screen central display, collection logs, an issue summary, and JSON snapshots. No runtime CDN is used.

## 📸 Screenshots

<div align="center">
<table align="center">
<thead>
<tr><th align="center">Mobile · Light</th><th align="center">Mobile · Dark</th></tr>
</thead>
<tbody>
<tr><td align="center"><img src="docs/assets/mobile.png" width="300" alt="Mobile, light theme"></td><td align="center"><img src="docs/assets/mobile-dark.png" width="300" alt="Mobile, dark theme"></td></tr>
</tbody>
</table>
</div>

All screenshots use synthetic data. See [all four layouts](docs/screenshots.md).

## 🚀 Quick start

### Option 1: Cloudflare dashboard (no local tools)

1. Create a **Worker** and paste the full contents of [worker.js](worker.js) into the editor (or the identical [worker.txt](worker.txt)). Save and deploy.
2. Create a Workers KV namespace and bind it to the Worker as **`SUB_KV`**.
3. Add an encrypted secret **`ADMIN_TOKEN`** set to a long random value, then redeploy.
4. Open the Worker URL, enter your token, and add a subscription or import a file.
5. Optional: add a Cron trigger such as `*/30 * * * *` so collection continues while the browser is closed.

### Option 2: Wrangler CLI

Requires Node.js 22+.

```bash
git clone https://github.com/chenran71ran-oss/subscription-monitor.git
cd subscription-monitor
npm ci
cp wrangler.example.toml wrangler.toml
npx wrangler login
npx wrangler kv namespace create SUB_KV
```

Put the returned namespace ID into `[[kv_namespaces]]` in `wrangler.toml`, then run:

```bash
npm run check
npx wrangler deploy
npx wrangler secret put ADMIN_TOKEN
```

## ⚙️ Configuration

| Name | Type | Required | Description |
| :-- | :-- | :-: | :-- |
| `SUB_KV` | KV binding | ✅ | Stores subscriptions, snapshots, and history |
| `ADMIN_TOKEN` | Secret | ✅ | Admin token with full add / delete / check / export access |
| `INGEST_TOKEN` | Secret | ❌ | Only for the legacy Windows `/api/ingest` endpoint. Use a different value from `ADMIN_TOKEN` |
| Cron trigger | Trigger | ❌ | Checks all subscriptions on a schedule (UTC) |

> [!WARNING]
> Store tokens as secrets only. Never put them in `[vars]`, command-line arguments, or committed files.

Built-in limits: 30 subscriptions, 200 nodes kept per subscription, 1 MB file imports, about 1.5 MB push requests, and about 8 days of usage history.

## 🔌 API

```bash
curl -H "Authorization: Bearer $ADMIN_TOKEN" https://your-worker.example.com/api/status
```

See the [API reference](docs/api.md) for every endpoint.

## ❓ Good to know

- **Parsed nodes ≠ known quota.** Quota appears only when the upstream sends recognizable fields.
- **Latency is Cloudflare → endpoint TCP setup.** It is not your device's latency and does not verify proxy authentication.
- **The browser reads snapshots every 60 seconds but never triggers checks.** Use Cron, push ingestion, or the manual check button.
- **Imported files are static snapshots.** Re-import them to refresh.
- **Provider dashboard scraping and online code updates are not implemented.** See [limitations](docs/limitations.md).

## 🛠 Development

```bash
npm ci
npm run build
npm run check
npx playwright install chromium
npm run test:ui
```

Edit `src/worker.js` and `web/`, then rebuild. The root `worker.js` and `worker.txt` are generated by a deterministic build and shouldn't be edited directly. See the [development guide](docs/development.md).

## 🤝 Contributing

Sanitized parser samples, UI bug reports, and doc fixes are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

> [!CAUTION]
> Never share real subscription URLs, tokens, node credentials, or KV backups. Report security issues privately as described in [SECURITY.md](SECURITY.md).

## ⚠️ Disclaimer

This project is meant for checking quota and connectivity of subscriptions you legitimately own. Follow local laws and the terms of your providers and Cloudflare. You alone are responsible for how you use it.

## ⭐ Star History

<a href="https://star-history.com/#chenran71ran-oss/subscription-monitor&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=chenran71ran-oss/subscription-monitor&type=Date&theme=dark">
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=chenran71ran-oss/subscription-monitor&type=Date">
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=chenran71ran-oss/subscription-monitor&type=Date">
  </picture>
</a>

## 🙏 Credits

- [Uptime Kuma](https://github.com/louislam/uptime-kuma), [Komari](https://github.com/komari-monitor/komari), and [Sub-Store](https://github.com/sub-store-org/Sub-Store) for documentation and presentation ideas.
- [KOP-XIAO/QuantumultX](https://github.com/KOP-XIAO/QuantumultX) for quota compatibility research. Its remote parser is not bundled or executed.

## 📄 License

[MIT License](LICENSE) · [Provenance notice](NOTICE.md)
