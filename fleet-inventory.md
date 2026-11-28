---
title: Meisdata Fleet – Asset Inventory
tags: meisdata, solid, inventory, ops
---

# Meisdata Fleet – Asset Inventory

> Snapshot: 2026-11-28. Built from the public sites, both GitHub accounts, the Zahlen_Finanzamt statements and earlier notes.
> ✅ verified on the public web · 📝 from earlier notes (Oct 2026), not re-checked · ❓ unknown – please fill in.
> Not checked from here: DNS, TLS, server internals, registrars, backups.

## 1. At a glance

- **4 Solid servers on 3 machines.** NSS and CSS share one root machine.
- **Hosting:** all in Strasbourg ✅. Costs ≈ 140 €/month (hosting, mobile, website, bank fees), paid from the private account. Open Collective donations stopped after July 2026.
- **Biggest risks:** Debian 10 (no security updates since June 2024) on the shared NSS/CSS machine, and a public repo with business bank statements (see §7).

## 2. Servers

| Server | Software | Mashlib | OS | Machine | Pod URLs | Notes |
|---|---|---|---|---|---|---|
| **solidweb.org** | NSS 6.0.0 ✅ | 3.1.2 ✅ | Debian 10.13 ✅ | 46.163.118.221 (shared) ✅ | `alice.solidweb.org` | Site says "experimental, no guarantees" |
| **solidweb.me** | CSS 7.2.0 ✅ | 2.2.2 ✅ | Debian 10.13 ✅ | 46.163.118.221 (shared) ✅ | `solidweb.me/alice/` | Path-style "for historical reasons" |
| **teamid.live** | Pivot 📝 (1.8.2) | files dated 2026-02-21 ✅, version ❓ | Debian 12.13 📝 | 92.205.21.120 ✅ | `teamid.live/alice/` | Hosts the Tafel PoC pods (herford, bielefeld, kalendar, tafel_test) |
| **solidweb.app** | JSS 0.0.230 ✅ | 3.1.0 ✅ | Debian 13.7 📝 | 92.205.60.157 ✅ | `alice.solidweb.app` | Template server; Uptime Kuma + Netdata |

Common stack ✅: PM2 + Nginx on Debian. Overview page: solidontrixie.net.

## 3. Domains and web properties

| Asset | Purpose | Registrar / expiry / DNS |
|---|---|---|
| meisdata.io ✅ | Company site (Squarespace), pages: Servers, Services, Company, Exit Strategy, Open Collective, Terms | ❓ |
| solidweb.org / solidweb.me / solidweb.app / teamid.live ✅ | The four servers | ❓ |
| solidontrixie.net ✅ | Fleet overview, test endpoints, "maturity audit" list | ❓ |
| serverproject.de ✅ | Old home; **hosts the terms files and a logo used by the server sites** | ❓ |
| serverproject.com, configedit.com ✅ | Blog and published server stats | ❓ |
| evering.eu ✅ | Contact mail address (`me@evering.eu`) | ❓ |
| status.solidweb.app, monitor.solidweb.app ✅ | Uptime Kuma, Netdata (both behind login) | – |

## 3a. Code and documentation

**GitHub org `serverproject-dev`** (12 repos) ✅

| Repo | Content | License |
|---|---|---|
| solidweb.org, solidweb.me, teamid.live | Server site/config repos | MIT |
| solidweb.app | JSS setup, `install/readme.md` how-to, 3 stars | AGPL-3.0 |
| meisdata.io | Company site source | MIT |
| **Zahlen_Finanzamt** | Business receipts and bank statements 2024–2026 | **public** |
| ai-input, ai-output-archive | AI working material | public, content ❓ |
| .github | Org profile, "brainwriting" on Solid | – |
| werbeservice-autonom.de | Small site | MIT |

**GitHub user `ewingson`** (36 repos) ✅: pinned solidweb.org, solidweb.me, `lib` (libs for Solid), `solid-tafel` (PoC), plus older personal repos. Member of the `solid` and `SolidOS` orgs.

**Other documentation** ✅: how-to gists for solidweb.org and solidweb.me, terms files on serverproject.de.

## 4. Services, accounts, vendors

| Item | Detail |
|---|---|
| Hosting | Host Europe (about 72 €/month) |
| Mobile | Vodafone (about 43 €/month) |
| Website | Squarespace (17.85 €/month) |
| Support channels ✅ | GitLab support groups for solidweb.org and solidweb.me, Matrix chat, e-mail |
| Funding ✅ | opencollective.com/meisdata |
| Social ✅ | Mastodon @ewingson@w3c.social, LinkedIn company page, Instagram, Flickr, Facebook, X, Linktree |
| Credentials vault, 2FA recovery, break-glass access | ❓ |

## 5. Data assets

- **teamid.live** ✅: roughly 110–120 top-level containers. About 50 have not changed since a bulk timestamp of 2025-02-24 (migration/test pods). About 10 changed in Oct–Nov 2026, including the Tafel PoC pods.
- **Other servers:** pod counts ❓ (see published stats at configedit.com).
- **Business ledger:** `Zahlen_Finanzamt` plus the "Sparkonto" in test19.ods.

## 6. Dependencies

- All three machines in one data centre; one machine carries two servers.
- Terms and logos for the server sites live on serverproject.de.
- Monitoring lives on the same machine as solidweb.app (a single outage takes out both).

## 7. Findings, ranked

1. **Public repo with business bank statements.** `Zahlen_Finanzamt` could be cloned without login. Make it private, review the git history, and check `ai-input` / `ai-output-archive` for sensitive material too.
2. **Debian 10 on the shared NSS/CSS machine.** Two servers are affected by one unpatched OS. Rebuild on Debian 13.
3. **Single point of failure.** NSS and CSS on one machine.
4. **teamid.live root listing is publicly readable.** It reveals all top-level pod names, some of which are personal names. Restrict the root container's ACL.
5. **Version drift.** Mashlib 2.2.2 / 3.1.0 / 3.1.2, Pivot version not visible.
6. **Duplicate repos** under two accounts (ewingson and serverproject-dev); the server sites link to different ones. Pick one canonical repo per server.
7. **Inconsistent labels.** "Production", "Test environment" and "no guarantees" appear on different pages. Define tiers and use them everywhere.
8. **No public status page.** Uptime Kuma is behind login.
9. **Two pod URL schemes** (subdomain vs. path) make WebIDs non-portable. Document it in the exit strategy.

## 8. To fill in (❓)

- [ ] Registrar, expiry date, DNS provider and TLS method for every domain
- [ ] VM specs (vCPU, RAM, disk) and the provider contract for each machine
- [ ] Backup target, schedule, retention, last tested restore
- [ ] Pod counts and disk usage per server
- [ ] Pivot version, Node version per server
- [ ] Password manager and recovery process; who can access what
- [ ] Contacts per server (admin, abuse, security)
