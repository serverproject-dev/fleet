# solidweb.org + solidweb.me — NSS & CSS on the solidweb.app box (v6)

###### tags: `matthias` `solid` `nss` `css` `debian` `trixie` `pm2` `nginx` `letsencrypt` `hosteurope` `manual-dns-01`

| | |
|---|---|
| Host | `92.205.60.157`, IPv6 `2a00:1169:111:43e0::` (unverified, §4.4) · Debian 13 · Node 24.11.0 via nvm (per service user) |
| New | Node Solid Server **6.1.0** → `https://solidweb.org` (subdomain pods) · Community Solid Server **7.3.1** → `https://solidweb.me` (suffix pods) · mashlib **3.1.2** |
| Existing, untouched | JSS `solidweb.app` (3000), Uptime Kuma (3001), Netdata (19999), nginx, certbot, ufw — see *solidweb.app setup v7*: https://hackmd.io/mUFa-EmTTuabimRspyKtcg |
| Scope | Installation, TLS (manual), nginx, pm2, monitoring, DNS records, cutover. Data migration is a separate task; everything installed here is staging until then. |

> Placeholders `<…>` stand for secrets. Do not paste real tokens or SMTP passwords into HackMD.

**Changes vs v5**

1. NSS target is **6.1.0** (git tag `v6.1.0`, npm release 2026-12-24); §7 rewritten for it.
2. mashlib override: the plain `npm install` works on npm 11.6.1; the `edgesOut` abort is specific to npm 10.9 (observed with NSS 6.0.0 and 6.1.0).
3. **Banner removal** (scope: nginx `Server` header, `X-Powered-By`, NSS welcome page): §7.5, §10.1, §10.4, §10.5, §10.8, §12.2. Limits are listed in §16.
4. **Permissions:** home directories 700, service directories 750, audit command (§11.1); `ssl_session_tickets off` (§10.2).
5. The document's own configs, ecosystem files and nginx blocks were run together as the unprivileged users `nss`/`css` on Node 24.11.0 (Appendix A).

## Table of Contents

[TOC]

---

## 1. Decisions

| Topic | Decision |
|---|---|
| NSS | subdomain pods, `multiuser: true`, wildcard certificate, own TLS on port 3003 (as on the old box), installed from **git tag `v6.1.0`** |
| CSS | suffix pods, plain HTTP on port 3004, nginx terminates TLS, 50 MB pod quota (enforced) |
| Process model | one pm2 daemon per user: `nss`, `css` (as `jss`, `kuma` in v7) |
| E-mail | SendPulse `smtp-pulse.com:465` for both |
| DNS | Hosteurope zones unchanged; A/AAAA edited by hand at cutover; no DNSSEC (`dig DS` empty); `solidweb.app` (Cloudflare) untouched |
| `www.` | 301 to the bare domain (both) |
| Certificates | Let's Encrypt, **manual DNS-01** (TXT at Hosteurope), no auto-renewal, renewed by hand every 4 weeks (§6) |
| Memory limits | NSS 512M, **CSS 1G** (§9.3) |
| Banners | nginx `server_tokens off`; `X-Powered-By` hidden at nginx; NSS welcome page without version line; optional: `Server` header cleared with headers-more (§10.8). Limits: §16 |
| Permissions | home dirs 700, `/var/lib/{nss,css}` and `/etc/{nss,css}` 750, secrets 600 (§11.1) |
| Status page | `https://status.solidweb.app`, covers all three servers |
| Netdata | existing instance behind basic auth; no new public hostnames |
| Old servers | `46.163.118.221`; 2–3 days offline at cutover accepted |

---

## 2. Architecture

```
:80/:443  92.205.60.157 / [2a00:1169:111:43e0::]
 └─ nginx 1.26
     ├─ solidweb.org, *.solidweb.org ─► https://127.0.0.1:3003  NSS (own TLS)   user nss
     ├─ solidweb.me                  ─► http://127.0.0.1:3004   CSS             user css
     ├─ www.solidweb.{org,me}        ─► 301 → bare domain
     ├─ solidweb.app, *.solidweb.app ─► :3000 JSS   (existing)
     ├─ status.solidweb.app          ─► :3001 Kuma  (existing)
     ├─ monitor.solidweb.app         ─► :19999 Netdata, basic auth (existing)
     └─ any other Host               ─► rejected (§10.3)
```

NSS and CSS cannot bind to loopback only (NSS: `app.listen(port)`; CSS: only `--port`/`--socket`). Ports 3003/3004 are protected **by the firewall only** (§11).

---

## 3. Pre-flight (read-only)

```bash
ss -tlnp | grep -E ':(3003|3004)\b' || echo "3003/3004 free"
nginx -v
nginx -T 2>/dev/null | grep -nE 'server_name|default_server|connection_upgrade|server_tokens|listen '
free -h; df -h /var /; nproc
getent passwd jss kuma nss css; systemctl list-units 'pm2-*' --no-pager
ip -6 addr show scope global
certbot certificates
curl -skI --resolve unknown.example:443:92.205.60.157 https://unknown.example/ | head -3   # who answers unknown hosts today
```

v7 removed the default site and sets no `default_server`; nginx then uses the first loaded server block per address:port. With v7's file names that is probably `monitor.solidweb.app` (inferred, not observed). §10.3 replaces this with an explicit catch-all.

---

## 4. DNS (Hosteurope)

The zones stay at Hosteurope; records are edited by hand in the Hosteurope DNS editor, which accepts wildcard records and several TXT records with the same name (confirmed by the operator). No nameserver change, no DNSSEC (`dig DS` empty for both domains). `solidweb.app` (Cloudflare) is not involved. Certificates do not depend on these records (DNS-01, §6).

### 4.1 Current state

```bash
for d in solidweb.org solidweb.me; do
  echo "## $d"; dig +short NS $d
  dig +noall +answer A $d; dig +noall +answer AAAA $d      # TTL is the 2nd column
done
dig +short A zzz-wildcard-test.solidweb.org                   # NSS pods need a wildcard A record
dig +short DS solidweb.org; dig +short DS solidweb.me         # empty = no DNSSEC (confirmed)
```

Export or screenshot both zones before editing and note the current TTLs.

### 4.2 Records at cutover (§14)

| Name | Type | Value |
|---|---|---|
| `solidweb.org` | A | `92.205.60.157` |
| `*.solidweb.org` | A | `92.205.60.157` |
| `solidweb.me` | A | `92.205.60.157` |
| `www.solidweb.me` | A | `92.205.60.157` (a CNAME to `solidweb.me` also works if the editor offers it) |
| same four names | AAAA | `2a00:1169:111:43e0::` (only after §4.4) |

`www.solidweb.org` needs no record of its own (wildcard A, wildcard certificate, exact-match nginx block). Until cutover the existing records (old server `46.163.118.221`) stay unchanged.

### 4.3 TTL

Read the current TTL of the A records (§4.1). At least one old TTL **before** cutover lower it to 300 s (or the editor's minimum); restore a longer value once the new setup is stable. With the accepted 2–3 day outage of the old servers the TTL is a convenience, not a requirement. The minimum TTL the Hosteurope editor accepts is unknown.

### 4.4 IPv6 (AAAA): verify first, publish at cutover

An address ending in `::` is valid but unusual for a host. Verify before publishing any AAAA:

```bash
ip -6 addr show scope global | grep -F '2a00:1169:111:43e0:'   # exact address present?
ip -6 route show default
ping -6 -c 2 2606:4700:4700::1111
grep ^IPV6 /etc/default/ufw                                     # IPV6=yes
# from an IPv6-capable client, hosts file entry "2a00:1169:111:43e0::  solidweb.me", then:
curl -6 -sI https://solidweb.me/ | head -3
```

If `ip` shows another address, use that one. Publish AAAA only if the test passes; a broken AAAA breaks IPv6-preferring clients. Not testable in the sandbox (§16).

---

## 5. Users, Node.js, pm2 (as v7 §4–§5)

```bash
useradd --system --create-home --shell /bin/bash --home-dir /home/nss nss
useradd --system --create-home --shell /bin/bash --home-dir /home/css css
chmod 700 /home/nss /home/css

for u in nss css; do
  su - $u -c 'curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.4/install.sh | bash'
  su - $u -c "source /home/$u/.nvm/nvm.sh && nvm install 24.11.0 && nvm alias default 24.11.0 && node --version"
  su - $u -c "source /home/$u/.nvm/nvm.sh && npm install -g pm2 && pm2 install pm2-logrotate"
done
```

Never `sudo npm install -g pm2`.

---

## 6. Certificates (Let's Encrypt, manual DNS-01)

Two lineages, issued and renewed by hand:

| Lineage | Names |
|---|---|
| `solidweb.org` | `solidweb.org`, `*.solidweb.org` (a wildcard matches one label only; it covers `www.` and all pods) |
| `solidweb.me` | `solidweb.me`, `www.solidweb.me` |

DNS-01 proves control of the zone by a TXT record `_acme-challenge.<name>`; it works before the names point to this server and is the only challenge type that issues wildcards.

### 6.0 Files and paths

| What | Path |
|---|---|
| Certificate lineage (stable names) | `/etc/letsencrypt/live/<cert-name>/{fullchain,privkey,cert,chain}.pem` — **symlinks** to the newest files |
| Actual files, one set per issuance | `/etc/letsencrypt/archive/<cert-name>/{fullchain,privkey,cert,chain}N.pem`, N = 1, 2, 3, … |
| Renewal settings (incl. `autorenew`) | `/etc/letsencrypt/renewal/<cert-name>.conf` |
| Hook scripts | `/etc/letsencrypt/renewal-hooks/{pre,deploy,post}/` |

- `<cert-name>` is what `--cert-name` sets. Always pass it; without it certbot derives the name from the first `-d` and appends `-0001` on a clash.
- `live/` and `archive/` are readable by root only. nginx (root master process) uses the `live/` paths and re-reads them on reload. NSS runs as user `nss` and uses copies in `/etc/nss/tls/` (§6.4).
- **Do not point a service at `archive/…/privkeyN.pem`.** The old solidweb.org NSS config did (`archive/solidweb.org/privkey15.pem`, `fullchain15.pem`); the number changes with every issuance, so the config breaks at each renewal. Use `live/` (nginx) or a copy at a fixed path (NSS).
- Verified in the sandbox: after the first issuance `live/solidweb.org/cert.pem -> ../../archive/solidweb.org/cert1.pem`; after the re-issue the links pointed to `…2.pem`, the `live/` paths stayed the same.
- Inspect: `certbot certificates`, and
  `openssl x509 -in /etc/letsencrypt/live/solidweb.org/fullchain.pem -noout -subject -dates -ext subjectAltName`.
- The certificates of the old servers stay on the old machine; no key material has to be copied to the new box.

### 6.1 Lifetime and cadence

| Period | Default Let's Encrypt lifetime |
|---|---|
| until 2027-02-09 | 90 days |
| from 2027-02-10 | **64 days** (last 90-day certificate expires 2027-05-11) |
| from 2028-02-16 | **45 days** |

(Let's Encrypt announcements of 2025-12-02 and 2026-10-07, both re-read for this version; later changes are possible.)

An interval of three months does not work: a 90-day certificate renewed at day 90 has no margin, and certificates issued from 2027-02-10 are valid for 64 days. Let's Encrypt advises renewing at about two thirds of the lifetime and states that manual renewal is not recommended; it also advises alerting on missed renewals (§6.6). A fixed **4-week cadence** (28 days) stays within two thirds of 45 days and therefore works through 2028. Per cycle: 2 lineages, up to 2 TXT values for `solidweb.org`.

Not implemented, but available if the manual effort becomes a problem: HTTP-01 for `solidweb.me` (no wildcard needed; works with the normal `certbot.timer`), and a one-time CNAME `_acme-challenge.solidweb.org` to a zone with an API for automated TXT updates.

### 6.2 Commands

```bash
# first issuance (and every later renewal, see below)
certbot certonly --manual --preferred-challenges dns --no-autorenew \
  --cert-name solidweb.org -d solidweb.org -d '*.solidweb.org' \
  --agree-tos --email <you@example.com>

certbot certonly --manual --preferred-challenges dns --no-autorenew \
  --cert-name solidweb.me -d solidweb.me -d www.solidweb.me \
  --agree-tos --email <you@example.com>
```

- **Rehearsal (optional):** add `--dry-run` once per lineage (staging CA, no certificate saved) to exercise the TXT workflow at Hosteurope. Failed validations are rate-limited by Let's Encrypt.
- **Renewal:** the same command plus `--force-renewal`. Without it certbot asks interactively whether to keep or replace the existing certificate (not tested); `--force-renewal` avoids the prompt (tested).
- **`--no-autorenew` on every run.** Tested: a re-issue without it removed `autorenew = False` from the renewal file (§6.5).
- Never run `certbot renew --force-renewal` for these lineages: it starts the manual flow and blocks waiting for input (tested).

### 6.3 TXT procedure

Observed output for `solidweb.org` + `*.solidweb.org` (certbot 4.0.0): two prompts for the **same name** `_acme-challenge.solidweb.org.` with **two different values**; the second prompt states that the first record must stay. Validation starts only after the last "Press Enter to Continue".

1. For each prompt add a TXT record at Hosteurope: name `_acme-challenge` (zone-relative; some editors want the full name), value exactly as printed, TTL ≤ 300 s. Do not remove earlier values.
2. Before the last Enter, verify on **every** authoritative nameserver:

```bash
for ns in $(dig +short NS solidweb.org); do echo "== $ns"; dig +short TXT _acme-challenge.solidweb.org @$ns; done
```

   All values must be present on all nameservers (Let's Encrypt may query any of them).
3. Press Enter. Afterwards the TXT values may be deleted (stale values are harmless).

If a recent validation is still reused, certbot may ask for fewer values (observed in the rehearsal: the re-issue asked once). The authorization reuse period is 30 days now, 10 days from 2027-02-10 and 7 hours from 2028-02-16 (from then on every renewal needs all TXT values).

Failure text (observed): `Certbot failed to authenticate some domains (authenticator: manual) … Detail: No TXT records found for DNS challenge`.

### 6.4 NSS certificate copy and deploy script

NSS reads its certificate only at start and cannot read `/etc/letsencrypt/live`.

```bash
mkdir -p /etc/nss/tls
install -o nss -g nss -m 0600 /etc/letsencrypt/live/solidweb.org/privkey.pem   /etc/nss/tls/privkey.pem
install -o nss -g nss -m 0644 /etc/letsencrypt/live/solidweb.org/fullchain.pem /etc/nss/tls/fullchain.pem
chown nss:nss /etc/nss/tls && chmod 700 /etc/nss/tls
```

`/etc/letsencrypt/renewal-hooks/deploy/nss-solidweb-org.sh` (same copy, then restarts NSS):

```bash
#!/bin/bash
set -euo pipefail
[ "${RENEWED_LINEAGE:-}" = "/etc/letsencrypt/live/solidweb.org" ] || exit 0
install -o nss -g nss -m 0600 "$RENEWED_LINEAGE/privkey.pem"   /etc/nss/tls/privkey.pem
install -o nss -g nss -m 0644 "$RENEWED_LINEAGE/fullchain.pem" /etc/nss/tls/fullchain.pem
sudo -u nss bash -c 'source /home/nss/.nvm/nvm.sh && pm2 restart nss'
```

```bash
chmod +x /etc/letsencrypt/renewal-hooks/deploy/nss-solidweb-org.sh
```

Tested (sandbox, certbot 4.0.0): a directory deploy hook runs on the **re-issue** with `--force-renewal` (`RENEWED_LINEAGE` and `RENEWED_DOMAINS` set) and **not** on the first issuance; directory post hooks run on both. So the first issuance needs the manual copy above; afterwards the hook covers it. The existing `post/reload-nginx.sh` from v7 reloads nginx; confirm that the new certificate is served (§12.2). Manual run of the hook: `RENEWED_LINEAGE=/etc/letsencrypt/live/solidweb.org /etc/letsencrypt/renewal-hooks/deploy/nss-solidweb-org.sh`.

### 6.5 Interaction with the existing `certbot.timer` (v7)

The timer runs `certbot renew` for all lineages. Tested behaviour for a manual lineage that is due:

| State of the renewal file | `certbot renew` |
|---|---|
| `autorenew = False` (set by `--no-autorenew`) | skipped; message "Certificate not yet due for renewal … (skipped)" (wording misleading) |
| `autorenew` missing/True | starts the manual flow and **blocks** (no return within 30 s, stdin closed) |

A re-issue without `--no-autorenew` drops `autorenew = False` (tested). After every manual run:

```bash
grep -H autorenew /etc/letsencrypt/renewal/solidweb.org.conf /etc/letsencrypt/renewal/solidweb.me.conf   # both: autorenew = False
```

If a line is missing, add `autorenew = False` under `[renewalparams]` or re-run with `--no-autorenew`. Check that the timer stays clean: `timeout 120 certbot renew --dry-run < /dev/null`.

### 6.6 Expiry alerts

Without auto-renewal an expiry alert is the only safety net: Kuma certificate-expiry notification at 21, 14 and 7 days, plus a recurring calendar entry every 4 weeks (§13).

### 6.7 Boundary to the separate automation task

Certificate automation is handled outside this document. What an automation has to know:

- Lineages `solidweb.org` and `solidweb.me`; paths of §6.0; names and SANs of §6 header table.
- Both renewal files carry `autorenew = False` (§6.5). Automation must replace the manual authenticator by re-issuing the lineage with a different authenticator and without `--no-autorenew` (certbot rewrites the renewal file on issuance, §6.5).
- `certbot certonly --manual` also accepts `--manual-auth-hook` / `--manual-cleanup-hook` for scripted TXT handling (flags present in certbot 4.0.0; not exercised here).
- The deploy script of §6.4 (`renewal-hooks/deploy/`) runs on automated renewals as well and needs no change; `post/reload-nginx.sh` (v7) reloads nginx.
- From 2028-02-16 the authorization reuse period is 7 hours: every renewal needs fresh TXT values.
- Let's Encrypt announced a new challenge type `DNS-PERSIST-01` (TXT record that does not change per renewal); availability was not checked here.

---

## 7. NSS 6.1.0 (solidweb.org)

### 7.1 Install from the git tag

Tag `v6.1.0` (npm release 2026-12-24). The 6.0.0 npm tarball lacked all dotfiles (start failed with `ENOENT … default-templates/server/.acl`); the 6.1.0 changelog says the package contains them again, and the 6.1.0 tarball does hold `.acl` files (11 counted). The git tag is still used because `npm ci` installs exactly the committed lock file.

```bash
mkdir -p /var/lib/nss/data /var/lib/nss/config /var/lib/nss/.db /etc/nss
chown -R nss:nss /var/lib/nss /etc/nss
chmod 750 /var/lib/nss /etc/nss
sudo -u nss bash -c '
  source /home/nss/.nvm/nvm.sh
  git clone --branch v6.1.0 --depth 1 https://github.com/nodeSolidServer/node-solid-server.git /var/lib/nss/app
  cd /var/lib/nss/app && npm ci --omit=dev
'
```

### 7.2 mashlib 3.1.2 override

NSS 6.1.0 depends on `mashlib ^2.2.2` and resolves it from its own directory (data-browser page and `/mashlib.min.js`), so the override must be installed inside the checkout:

```bash
sudo -u nss bash -c '
  source /home/nss/.nvm/nvm.sh && cd /var/lib/nss/app
  npm install mashlib@3.1.2 --omit=dev --prefer-online
  node -p "require(\"./node_modules/mashlib/package.json\").version"     # 3.1.2
'
# npm 10.x aborts here with "Cannot read properties of null (reading 'edgesOut')" (observed with npm 10.9.9);
# in that case:  npm install mashlib@3.1.2 --omit=dev --prefer-online --legacy-peer-deps
```

Observed on Node 24.11.0 / npm 11.6.1: `npm ci` exit 0; the override exit 0 ("added 141, removed 84, changed 41"); `package.json` and `package-lock.json` of the checkout become modified. On npm 10.9.9 the plain command failed and `--legacy-peer-deps` succeeded ("added 124, removed 566, changed 32").

**Engine warnings:** on Node 24.11.0 npm prints one `EBADENGINE` block, for `kvplus-files@0.0.4` (declares `^6.0`). NSS itself requires Node ≥ 22.14.0; its Docker image targets Node 22 (6.1.0 changelog). Node 24.11.0 is what was tested here.

### 7.3 `/etc/nss/config.json`

```json
{
  "root": "/var/lib/nss/data",
  "port": "3003",
  "serverUri": "https://solidweb.org",
  "webid": true,
  "mount": "/",
  "configPath": "/var/lib/nss/config",
  "configFile": "/etc/nss/config.json",
  "dbPath": "/var/lib/nss/.db",
  "sslKey": "/etc/nss/tls/privkey.pem",
  "sslCert": "/etc/nss/tls/fullchain.pem",
  "multiuser": true,
  "useEmail": true,
  "corsProxy": false,
  "email": {
    "host": "smtp-pulse.com",
    "port": "465",
    "sender": "info@meisdata.io",
    "secure": true,
    "auth": { "user": "meisdata@gmail.com", "pass": "<SMTP_PASSWORD>" }
  },
  "enforceToc": false,
  "disablePasswordChecks": false,
  "supportEmail": "meisdata@gmail.com",
  "server": { "name": "solidweb.org", "description": "", "logo": "" }
}
```

```bash
chown nss:nss /etc/nss/config.json && chmod 600 /etc/nss/config.json
sudo -u nss bash -c 'source /home/nss/.nvm/nvm.sh && cd /var/lib/nss/app && node bin/solid start --config-file /etc/nss/config.json'   # sanity start, Ctrl+C
```

Behaviour (code reading, re-checked against 6.1.0 unless noted):

- TLS only with `sslKey`/`sslCert`; `Secure` session cookies only then. No trust-proxy handling; listens on all interfaces.
- At start NSS registers a client against its own `serverUri` over HTTPS (observed). The name must resolve to something that answers → §12.1.
- Session cookie domain is the parent domain (one login for all pods).
- `Updates-Via` is derived from `serverUri` (observed: `wss://alice.solidweb.org`, no trailing slash).
- Username blacklist (525 names, tested with the 6.0.0 install; `config/usernames-blacklist.json` is the same in 6.1.0): `status www mail admin api login account` blocked; `monitor kuma netdata solid idp relay inbox` not blocked.
- 6.1.0: `ETag`/`Last-Modified` are sent and conditional requests are answered (`304`, §12.2). Request bodies for PATCH and for PUT of `.acl`/`.meta` are limited to 1 MB by default (changelog: `413`); the option `--max-request-body <size>` exists (`options.mjs`) and would go into the pm2 `args`.
- Port 465 with `"secure": true`; nodemailer 7.0.12 (bundled) also defaults to implicit TLS on 465.

### 7.4 Data layout (observed, fresh install)

```
/var/lib/nss/data/solidweb.org/        server root
/var/lib/nss/data/alice.solidweb.org/  pod per hostname
/var/lib/nss/.db/                      accounts, OIDC keys (migrate together with data)
```

### 7.5 Welcome page banner

`default-templates/server/index.html` renders the line `Running on Node Solid Server <version>` (with a link to the GitHub release) into `<root>/<hostname>/index.html`. `ensureWelcomePage` creates that file only if it does not exist, so an edit survives restarts (source code). Remove the two lines after the first start and again after the data migration, because a migrated file carries the old server's version:

```bash
sed -i -e '/<dt>Details<\/dt>/d' -e '/Running on <a href=/d' /var/lib/nss/data/solidweb.org/index.html
grep -ciE 'node solid server|solid-server|6\.[01]\.[0-9]' /var/lib/nss/data/solidweb.org/index.html    # expected: 0
```

---

## 8. CSS 7.3.1 (solidweb.me)

### 8.1 Install

```bash
mkdir -p /var/lib/css/app /var/lib/css/data /etc/css
chown -R css:css /var/lib/css /etc/css
chmod 750 /var/lib/css /etc/css
sudo -u css bash -c '
  source /home/css/.nvm/nvm.sh && cd /var/lib/css/app
  npm init -y
  npm install --save-exact @solid/community-server@7.3.1
  npm install --save-exact mashlib@3.1.2 || npm install --save-exact --legacy-peer-deps mashlib@3.1.2
  npm ls @solid/community-server mashlib
'
```

### 8.2 `/etc/css/config-mashlib.json`

Differences from the old config (each tested):

1. mashlib paths `./mashlib/dist/…` → `./node_modules/mashlib/dist/…`; relative to the process `cwd`.
2. `storage/backend/file.json` → `storage/backend/pod-quota-file.json` (only import that wires `QuotaStrategy`).
3. `identity/email/default.json` import removed (with a custom `EmailSender`: *"Detected more than one component types for config EmailSender"*).
4. `SizeReporter` override removed (*"ignoreFolders.map is not a function"*).

```json
{
  "@context": "https://linkedsoftwaredependencies.org/bundles/npm/@solid/community-server/^7.0.0/components/context.jsonld",
  "import": [
    "css:config/app/init/default.json",
    "css:config/app/main/default.json",
    "css:config/app/variables/default.json",
    "css:config/http/handler/default.json",
    "css:config/http/middleware/default.json",
    "css:config/http/notifications/all.json",
    "css:config/http/server-factory/http.json",
    "css:config/http/static/default.json",
    "css:config/identity/access/public.json",
    "css:config/identity/handler/default.json",
    "css:config/identity/oidc/default.json",
    "css:config/identity/ownership/token.json",
    "css:config/identity/pod/static.json",
    "css:config/ldp/authentication/dpop-bearer.json",
    "css:config/ldp/authorization/webacl.json",
    "css:config/ldp/handler/default.json",
    "css:config/ldp/metadata-parser/default.json",
    "css:config/ldp/metadata-writer/default.json",
    "css:config/ldp/modes/default.json",
    "css:config/storage/backend/pod-quota-file.json",
    "css:config/storage/key-value/resource-store.json",
    "css:config/storage/location/pod.json",
    "css:config/storage/middleware/default.json",
    "css:config/util/auxiliary/acl.json",
    "css:config/util/identifiers/suffix.json",
    "css:config/util/logging/winston.json",
    "css:config/util/representation-conversion/default.json",
    "css:config/util/resource-locker/file.json",
    "css:config/util/variables/default.json"
  ],
  "@graph": [
    { "comment": "Filesystem server with Databrowser UI and 50 MB pod quota." },
    {
      "@id": "urn:solid-server:default:DefaultUiConverter",
      "@type": "ConstantConverter",
      "contentType": "text/html",
      "filePath": "./node_modules/mashlib/dist/databrowser.html",
      "options_container": true,
      "options_document": true,
      "options_minQuality": 1,
      "options_disabledMediaRanges": ["image/*", "application/pdf"]
    },
    {
      "@type": "Override",
      "overrideInstance": { "@id": "urn:solid-server:default:ChainedConverter" },
      "overrideSteps": [{
        "@type": "OverrideListRemove",
        "overrideParameter": { "@id": "ChainedConverter:_converters" },
        "overrideTarget": { "@id": "urn:solid-server:default:MarkdownToHtmlConverter" }
      }]
    },
    {
      "@id": "urn:solid-server:default:StaticAssetHandler",
      "@type": "StaticAssetHandler",
      "assets": [ { "@type": "StaticAssetEntry", "relativeUrl": "/", "filePath": "./node_modules/mashlib/dist/" } ]
    },
    {
      "@id": "urn:solid-server:default:QuotaStrategy",
      "PodQuotaStrategy:_limit_amount": 50000000,
      "PodQuotaStrategy:_limit_unit": "bytes"
    }
  ]
}
```

Quota: the old config imported `file.json`, so its quota blocks configured objects that nothing referenced; by reading the config, the old solidweb.me most probably enforced no quota (old server not inspected). The new config wires it; whether the limit triggers at 50 MB was **not tested**. Existing pods > 50 MB cannot write after migration.

### 8.3 `/etc/css/email.json`

```json
{
  "@context": "https://linkedsoftwaredependencies.org/bundles/npm/@solid/community-server/^7.0.0/components/context.jsonld",
  "@graph": [
    {
      "@id": "urn:solid-server:default:EmailSender",
      "@type": "BaseEmailSender",
      "args_senderName": "info@meisdata.io",
      "args_emailConfig_host": "smtp-pulse.com",
      "args_emailConfig_port": 465,
      "args_emailConfig_auth_user": "meisdata@gmail.com",
      "args_emailConfig_auth_pass": "<SMTP_PASSWORD>"
    }
  ]
}
```

The component accepts only host, port, auth user/pass (no `secure` key); TLS mode follows from port 465 as in the old config.

```bash
chown css:css /etc/css/config-mashlib.json /etc/css/email.json && chmod 600 /etc/css/email.json
sudo -u css bash -c '
  source /home/css/.nvm/nvm.sh && cd /var/lib/css/app
  node node_modules/@solid/community-server/bin/server.js \
    -c /etc/css/config-mashlib.json /etc/css/email.json \
    -f /var/lib/css/data -p 3004 -b https://solidweb.me/ -l info
'   # sanity start, expect "Listening to server at …", Ctrl+C
```

---

## 9. pm2

### 9.1 Ecosystem files

pm2 treats a file as an ecosystem file only if it matches `*.config.js`; otherwise it runs the file as a script (observed with `nss.eco.js`).

`/etc/nss/ecosystem.config.js`:

```js
module.exports = { apps: [{
  name: 'nss',
  script: '/var/lib/nss/app/bin/solid',
  interpreter: '/home/nss/.nvm/versions/node/v24.11.0/bin/node',
  args: 'start --config-file /etc/nss/config.json',
  cwd: '/var/lib/nss/app',
  exec_mode: 'fork', instances: 1, autorestart: true, watch: false,
  max_restarts: 10, min_uptime: '5s', restart_delay: 4000,
  max_memory_restart: '512M',
  out_file: '/home/nss/.pm2/logs/nss-out.log',
  error_file: '/home/nss/.pm2/logs/nss-error.log',
  merge_logs: true, log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
  env_production: {
    NODE_ENV: 'production',
    PATH: '/home/nss/.nvm/versions/node/v24.11.0/bin:' + process.env.PATH,
  },
}] };
```

`/etc/css/ecosystem.config.js`:

```js
module.exports = { apps: [{
  name: 'css',
  script: '/var/lib/css/app/node_modules/@solid/community-server/bin/server.js',
  interpreter: '/home/css/.nvm/versions/node/v24.11.0/bin/node',
  args: '-c /etc/css/config-mashlib.json /etc/css/email.json -f /var/lib/css/data -p 3004 -b https://solidweb.me/ -l info',
  cwd: '/var/lib/css/app',               // mashlib paths in the config are relative to this
  exec_mode: 'fork', instances: 1, autorestart: true, watch: false,
  max_restarts: 10, min_uptime: '5s', restart_delay: 4000,
  max_memory_restart: '1G',              // not 512M, see 9.3
  out_file: '/home/css/.pm2/logs/css-out.log',
  error_file: '/home/css/.pm2/logs/css-error.log',
  merge_logs: true, log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
  env_production: {
    NODE_ENV: 'production',
    PATH: '/home/css/.nvm/versions/node/v24.11.0/bin:' + process.env.PATH,
  },
}] };
```

```bash
chown nss:nss /etc/nss/ecosystem.config.js; chown css:css /etc/css/ecosystem.config.js
```

Verified under pm2 7.1.4 / Node 24.11.0: `interpreter`, `cwd`, the space-separated `args` (split into the expected argv), `--env production`; both apps online with 0 restarts; `pm2 startOrReload <file> --env production` re-reads the file (`reloadProcessId`).

### 9.2 Start, boot hooks, save (v7 §8.3–§8.5)

```bash
sudo -u nss bash -c 'source /home/nss/.nvm/nvm.sh && pm2 start /etc/nss/ecosystem.config.js --env production && pm2 status'
sudo -u css bash -c 'source /home/css/.nvm/nvm.sh && pm2 start /etc/css/ecosystem.config.js --env production && pm2 status'

# step 1 (as service user) prints a "sudo env PATH=… pm2 startup …" command; step 2: run that exact command as root
sudo -u nss bash -c 'source /home/nss/.nvm/nvm.sh && pm2 startup systemd -u nss --hp /home/nss --service-name pm2-nss'
sudo -u css bash -c 'source /home/css/.nvm/nvm.sh && pm2 startup systemd -u css --hp /home/css --service-name pm2-css'

sudo -u nss bash -c 'source /home/nss/.nvm/nvm.sh && pm2 save'
sudo -u css bash -c 'source /home/css/.nvm/nvm.sh && pm2 save'
systemctl status pm2-nss.service pm2-css.service
```

The systemd path (boot start) was not testable in the sandbox. Test the deploy script after this step (§6.4).

### 9.3 Memory

Measured on Node 24.11.0 with empty data, quota config, mashlib 3.1.2:

| Process | RSS |
|---|---|
| NSS 6.1.0 (TLS, multiuser; pm2, user `nss`) | 160–171 MB (NSS 6.0.0: 169 MB) |
| CSS 7.3.1 (document config; pm2, user `css`) | 440–478 MB |
| CSS, idle after start | 478–504 MB; 551 MB after 60 requests |
| CSS with `--max-old-space-size=256` | 454 MB idle, 463 MB after 60 requests |

CSS memory is dominated by loaded code/native allocations rather than JS heap, so a heap limit barely helps. With `max_memory_restart: '512M'` CSS sits at the limit immediately; expect restarts. The ecosystem file therefore uses **1G for CSS** — a deviation from your 512M. NSS keeps 512M.

Upper bound of all limits: JSS 512 + NSS 512 + CSS 1024 + Kuma 256 = 2.3 GB, plus OS/nginx/Netdata. Steady-state is much lower. Compare with `free -h` (§3). Watch the `↺` column of `pm2 status` and Netdata's per-user memory chart; unexplained restart counts usually mean the limit is hit. Sandbox numbers may differ from the box.

---

## 10. nginx

New files only; existing vhosts and `snippets/ssl-params.conf` are not modified. Obtain certificates (§6) before enabling the HTTPS blocks. `http2 on;` needs nginx ≥ 1.25.1 (Trixie: 1.26.3 per v7); otherwise use `listen 443 ssl http2;`. `ssl_reject_handshake` needs ≥ 1.19.4.

### 10.1 `/etc/nginx/conf.d/00-solid-http.conf`

```nginx
map $http_upgrade $connection_upgrade { default upgrade; '' close; }
server_tokens off;      # http level: no nginx version in the Server header or error pages (also for the existing vhosts)
```

NSS announces notifications as `wss://<host>` on `/`, so upgrades must work on the root path. A second `server_tokens` in the same (http) context makes `nginx -t` fail with `"server_tokens" directive is duplicate`; the check in §3 shows whether one exists. `server_tokens off` leaves the header `Server: nginx` (§10.8).

### 10.2 `/etc/nginx/snippets/ssl-params-solid.conf`

No OCSP stapling (Let's Encrypt ended OCSP; `ssl_stapling` only warns). HSTS without `includeSubDomains; preload` (preload is hard to undo). `ssl_session_tickets off` (resumption uses the shared session cache only).

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers on;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256;
ssl_session_timeout 1d;
ssl_session_cache shared:SSL:10m;
ssl_session_tickets off;
add_header Strict-Transport-Security "max-age=31536000" always;
add_header X-Frame-Options SAMEORIGIN;
add_header X-Content-Type-Options nosniff;
```

### 10.3 `/etc/nginx/sites-available/000-default-catchall`

```nginx
server { listen 80 default_server;  listen [::]:80 default_server;  server_name _; return 444; }
server { listen 443 ssl default_server; listen [::]:443 ssl default_server; http2 on; server_name _; ssl_reject_handshake on; }
```

Changes behaviour for every hostname that currently works only by fall-through (including bare-IP requests). Review the §3 output first. Observed: unknown name over HTTPS → TLS handshake failure (curl exit 35); over HTTP → empty reply (exit 52).

### 10.4 `/etc/nginx/sites-available/solidweb.org`

```nginx
server { listen 80; listen [::]:80; server_name www.solidweb.org; return 301 https://solidweb.org$request_uri; }
server { listen 80; listen [::]:80; server_name solidweb.org *.solidweb.org; return 301 https://$host$request_uri; }

server {
    listen 443 ssl; listen [::]:443 ssl; http2 on;
    server_name www.solidweb.org;
    ssl_certificate     /etc/letsencrypt/live/solidweb.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/solidweb.org/privkey.pem;
    include snippets/ssl-params-solid.conf;
    return 301 https://solidweb.org$request_uri;
}

server {
    listen 443 ssl; listen [::]:443 ssl; http2 on;
    server_name solidweb.org *.solidweb.org;
    ssl_certificate     /etc/letsencrypt/live/solidweb.org/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/solidweb.org/privkey.pem;
    include snippets/ssl-params-solid.conf;

    client_max_body_size 512m;
    access_log /var/log/nginx/solidweb.org.access.log;
    error_log  /var/log/nginx/solidweb.org.error.log;

    location / {
        proxy_pass https://127.0.0.1:3003;      # NSS terminates its own TLS
        proxy_http_version 1.1;
        proxy_hide_header X-Powered-By;          # hides "solid-server/<version>"
        proxy_ssl_server_name on;
        proxy_ssl_name $host;
        proxy_ssl_verify off;                    # peer is the local NSS process

        proxy_set_header Host $host;             # NSS selects the pod from the Host header
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_read_timeout 3600s;
        proxy_send_timeout 300s;
    }
}
```

No CORS headers in nginx (NSS sets its own). Exact `server_name` takes precedence over the wildcard, so the `www` blocks win.

### 10.5 `/etc/nginx/sites-available/solidweb.me`

```nginx
server { listen 80; listen [::]:80; server_name solidweb.me www.solidweb.me; return 301 https://solidweb.me$request_uri; }

server {
    listen 443 ssl; listen [::]:443 ssl; http2 on;
    server_name www.solidweb.me;
    ssl_certificate     /etc/letsencrypt/live/solidweb.me/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/solidweb.me/privkey.pem;
    include snippets/ssl-params-solid.conf;
    return 301 https://solidweb.me$request_uri;
}

server {
    listen 443 ssl; listen [::]:443 ssl; http2 on;
    server_name solidweb.me;
    ssl_certificate     /etc/letsencrypt/live/solidweb.me/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/solidweb.me/privkey.pem;
    include snippets/ssl-params-solid.conf;

    client_max_body_size 512m;
    access_log /var/log/nginx/solidweb.me.access.log;
    error_log  /var/log/nginx/solidweb.me.error.log;

    location / {
        proxy_pass http://127.0.0.1:3004;
        proxy_http_version 1.1;
        proxy_hide_header X-Powered-By;          # hides "Community Solid Server"
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;   # required: CSS rebuilds the URL from Forwarded/X-Forwarded-*
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_read_timeout 3600s;
        proxy_send_timeout 300s;
    }
}
```

### 10.6 `/etc/nginx/sites-available/nginx-status-local` (Netdata)

```nginx
server {
    listen 127.0.0.1:8081;
    server_name localhost;
    location = /nginx_status { stub_status; allow 127.0.0.1; deny all; }
}
```

### 10.7 Enable

```bash
for s in 000-default-catchall solidweb.org solidweb.me nginx-status-local; do
  ln -s /etc/nginx/sites-available/$s /etc/nginx/sites-enabled/$s
done
nginx -t && systemctl reload nginx
```

### 10.8 Optional: remove the `Server` header completely

`server_tokens off` leaves `Server: nginx`. The module headers-more can clear it. Debian trixie has the package `libnginx-mod-http-headers-more-filter` (1:0.38-2, built for nginx ABI 1.26.3; Debian package pages). Tested in the sandbox with the Ubuntu package for nginx 1.24, not with the Debian package:

```bash
apt install libnginx-mod-http-headers-more-filter
nginx -t
```

```text
# add to /etc/nginx/conf.d/00-solid-http.conf (http context)
more_clear_headers Server;
```

Result in the sandbox: no `Server` header on 200 and 404 responses (the package added its load line under `/etc/nginx/modules-enabled/`). Pages generated by nginx itself (e.g. 502) still print `nginx` in the body. The directive applies to all vhosts.

---

## 11. Firewall

ufw from v7 (`OpenSSH`, `Nginx Full`, default deny) already covers the new ports.

```bash
ufw status verbose
grep ^IPV6 /etc/default/ufw                 # IPV6=yes
ss -tlnp | grep -E ':(3003|3004)\b'         # listening on all interfaces
# from another host: both must fail/time out (and with nc -6 once AAAA is live)
nc -vz -w 3 92.205.60.157 3003; nc -vz -w 3 92.205.60.157 3004
```

A provider-side firewall at Hosteurope may exist in addition; not checked.

### 11.1 Permission audit

```bash
stat -c '%U:%G %a %n' /home/nss /home/css /var/lib/nss /var/lib/css /etc/nss /etc/css /etc/nss/tls \
  /etc/nss/config.json /etc/nss/tls/privkey.pem /etc/css/email.json
# expected: nss:nss 700 /home/nss | css:css 700 /home/css | nss:nss 750 /var/lib/nss | css:css 750 /var/lib/css
#           nss:nss 750 /etc/nss | css:css 750 /etc/css | nss:nss 700 /etc/nss/tls
#           nss:nss 600 /etc/nss/config.json | nss:nss 600 /etc/nss/tls/privkey.pem | css:css 600 /etc/css/email.json
```

---

## 12. Staging tests (before DNS change)

### 12.1 Name resolution

Until cutover the names resolve to the old server, and NSS requests its own `serverUri`. On the box (IPv4 only, no wildcards in `/etc/hosts`):

```bash
echo '92.205.60.157 solidweb.org alice.solidweb.org solidweb.me www.solidweb.me   # STAGING' >> /etc/hosts
```

From another machine use `curl --resolve …` or the same hosts-file line. Remove all staging lines at cutover.

### 12.2 Checks

```bash
IP=92.205.60.157
# redirects (expect 301; www -> bare domain in one hop)
for h in solidweb.org alice.solidweb.org www.solidweb.org solidweb.me www.solidweb.me; do
  curl -sI --resolve $h:80:$IP http://$h/x | grep -iE '^HTTP|^location'; done
for h in www.solidweb.org www.solidweb.me; do
  curl -sI --resolve $h:443:$IP https://$h/x | grep -iE '^HTTP|^location'; done
# servers
curl -s --resolve solidweb.org:443:$IP https://solidweb.org/.well-known/openid-configuration | head -c 200; echo
curl -s --resolve solidweb.me:443:$IP  https://solidweb.me/.well-known/openid-configuration  | head -c 200; echo
# certificates
for h in solidweb.org solidweb.me; do
  echo | openssl s_client -connect $IP:443 -servername $h 2>/dev/null | openssl x509 -noout -ext subjectAltName; done
# catch-all (both must fail)
curl -skI --resolve unknown.example:443:$IP https://unknown.example/; echo "exit $? (35)"
curl -sI -H 'Host: unknown.example' http://$IP/;                     echo "exit $? (52)"
# NSS pod (after registering alice at https://solidweb.org/register)
curl -sI --resolve alice.solidweb.org:443:$IP https://alice.solidweb.org/ | grep -iE '^HTTP|updates-via'   # Updates-Via: wss://alice.solidweb.org
curl -s -i --max-time 4 --resolve alice.solidweb.org:443:$IP \
  -H "Connection: Upgrade" -H "Upgrade: websocket" -H "Sec-WebSocket-Version: 13" \
  -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" https://alice.solidweb.org/ | head -1                  # 101
curl -s --resolve alice.solidweb.org:443:$IP https://alice.solidweb.org/mashlib.min.js | md5sum
md5sum /var/lib/nss/app/node_modules/mashlib/dist/mashlib.min.js                                           # identical
# banners: expected no X-Powered-By; Server without version (absent with §10.8)
for h in solidweb.org alice.solidweb.org solidweb.me; do
  echo "== $h"; curl -sI --resolve $h:443:$IP https://$h/ | grep -iE '^(server|x-powered-by):' || echo "(none)"; done
# NSS 6.1.0 conditional request: ETag, then 304
E=$(curl -sI --resolve alice.solidweb.org:443:$IP https://alice.solidweb.org/mashlib.min.js | tr -d '\r' | awk -F': ' 'tolower($1)=="etag"{print $2}')
curl -s -o /dev/null -w "%{http_code}\n" --resolve alice.solidweb.org:443:$IP -H "If-None-Match: $E" https://alice.solidweb.org/mashlib.min.js   # 304
```

CSS root answers `401` while no root pod exists; monitor the discovery URL instead.

Manual: register an NSS account (e-mail is sent with `useEmail: true`) and a CSS account + pod (`https://solidweb.me/.account/`); open both in the data browser; confirm `Secure` flag on the `nssidp.sid` cookie after login; `pm2 restart`; reboot the VM once and confirm `pm2-nss`/`pm2-css` return. Optional: upload > 50 MB into a CSS pod (expected: refused).

### 12.3 Reset before migration

Hidden files must be removed too (`.internal` holds CSS accounts; a seeded account survived `rm -rf data/*` in testing):

```bash
find /var/lib/nss/data -mindepth 1 -delete
find /var/lib/nss/.db  -mindepth 1 -delete
find /var/lib/css/data -mindepth 1 -delete
```

Keep `/var/lib/nss/config`.

---

## 13. Monitoring

### 13.1 Uptime Kuma

| Monitor | Type | Target / check |
|---|---|---|
| NSS OIDC | HTTP keyword | `https://solidweb.org/.well-known/openid-configuration`, keyword `issuer`, certificate-expiry alerts at 21, 14, 7 days (§6.6) |
| NSS pod | HTTP | `https://<test-pod>.solidweb.org/` (200, or 401 if private) |
| CSS OIDC | HTTP keyword | `https://solidweb.me/.well-known/openid-configuration`, keyword `issuer`, certificate-expiry alerts at 21, 14, 7 days (§6.6) |
| NSS / CSS port | TCP | `127.0.0.1:3003`, `127.0.0.1:3004` |
| `www` redirects | HTTP | accepted codes 300–399, max redirects 0 |
| Backups (later) | Push | called by the backup job |

Add the three servers to the existing public status page. Certificate-expiry alerts are the safety net for the manual renewal (§6.6). The page runs on the monitored host (accepted single point of failure).

### 13.2 Netdata

Per-user charts (`nss`, `css`, `jss`, `kuma`) come from `apps.plugin`. Add collectors with `sudo ./edit-config go.d/<name>.conf` in `/etc/netdata`, then `systemctl restart netdata`. Option names below were checked against Netdata's master config schemas; the installed stable version may differ.

```yaml
# nginx.conf
jobs: [ { name: local, url: "http://127.0.0.1:8081/nginx_status" } ]

# web_log.conf
jobs:
  - { name: solidweb_org, path: /var/log/nginx/solidweb.org.access.log, log_type: auto }
  - { name: solidweb_me,  path: /var/log/nginx/solidweb.me.access.log,  log_type: auto }

# x509check.conf   (file:// sources under /etc/letsencrypt are root-only; use https://)
jobs:
  - { name: solidweb_org, source: "https://solidweb.org:443" }
  - { name: solidweb_me,  source: "https://solidweb.me:443" }

# httpcheck.conf   (url and status_accepted required)
jobs:
  - { name: nss_oidc, url: "https://solidweb.org/.well-known/openid-configuration", status_accepted: [200] }
  - { name: css_oidc, url: "https://solidweb.me/.well-known/openid-configuration",  status_accepted: [200] }

# systemdunits.conf
jobs:
  - name: solid-units
    include: ['pm2-*.service', 'nginx.service', 'netdata.service', 'certbot.timer']

# dns_query.conf   (domains and network required; drop AAAA until the records exist)
jobs:
  - { name: solid-domains, network: udp, record_types: [A, AAAA], domains: [solidweb.org, alice.solidweb.org, solidweb.me], servers: [1.1.1.1, 8.8.8.8] }
```

`web_log` needs read access to `/var/log/nginx` (`www-data:adm`): `usermod -aG adm netdata` if the chart stays empty. Built-in alarms to review: disk space/inodes, RAM, swap, OOM kills.

---

## 14. Cutover and rollback

Preconditions: certificates issued (§6), §5–§13 done, §12 passed, TTL lowered (§4.3), data migration rehearsed. WebIDs and OIDC keys/accounts live in the data (`.db` for NSS; the CSS data root incl. `.internal`), so data copy and DNS change are done together.

1. Stop the old NSS and CSS.
2. Final data import (separate task); ownership `nss:nss`, `css:css`.
3. Remove staging lines from `/etc/hosts` (box and client).
4. At Hosteurope set the A records of §4.2 to `92.205.60.157` and add `www.solidweb.me`; AAAA only if §4.4 passed.
5. Restart NSS/CSS; repeat §12.2 without `--resolve`.
6. Watch Kuma/Netdata; keep the old machine untouched. Restore the TTL when stable.

**Rollback:** set the A records back to `46.163.118.221`; delete the new AAAA records and `www.solidweb.me`; start the old NSS/CSS. Data written on the new box meanwhile is not on the old one. Before cutover nothing needs rollback.

---

## 15. Maintenance and backups

```bash
# NSS update (pinned tag)
sudo -u nss bash -c '
  source /home/nss/.nvm/nvm.sh && cd /var/lib/nss/app
  git checkout -- package.json package-lock.json            # drop the mashlib override
  git fetch --depth 1 origin tag <NEW_TAG> && git checkout <NEW_TAG>
  npm ci --omit=dev
  npm install mashlib@3.1.2 --omit=dev --prefer-online     # npm 10.x: add --legacy-peer-deps (§7.2)
'
sudo -u nss bash -c 'source /home/nss/.nvm/nvm.sh && pm2 restart nss'

# CSS update (pinned); re-run the sanity start of §8.3 afterwards (config import paths can change between majors)
sudo -u css bash -c 'source /home/css/.nvm/nvm.sh && cd /var/lib/css/app && npm install --save-exact @solid/community-server@<NEW_VERSION>'
sudo -u css bash -c 'source /home/css/.nvm/nvm.sh && pm2 restart css'
```

- Certificates: every 4 weeks, §6.2–§6.5.
- mashlib only: install the exact version inside the application directory, `pm2 restart`.
- Ecosystem change: `pm2 startOrReload <file> --env production` then `pm2 save` (`pm2 reload <name>` does not re-read the file).
- Node upgrade: v7 §16 for users `nss` and `css`; update `interpreter`/`PATH` in both ecosystem files; re-run `pm2 startup`.
- Further server (`teamid.live`, port 3005): own user, nvm, pm2, certificate lineage, vhost, Kuma/Netdata entries; DNS records at the registrar/DNS host of that domain.

Backups (before the migration): `/var/lib/nss/{data,.db,config}`, `/var/lib/css/data`, `/etc/nss`, `/etc/css`, `/etc/nginx`, `/etc/letsencrypt`. Test one restore; add a Kuma push monitor for the job.

---

## 16. Caveats

Environment of all tests: sandbox (the integration run of the document's own files used the unprivileged users `nss` and `css` with a symlink for the nvm Node path; other tests ran as root), **Node 24.11.0 / npm 11.6.1** (npm version assumed to match the Node 24.11.0 bundle; not verified), pm2 7.1.4, nginx **1.24.0**, self-signed certificates, no IPv6, no systemd. The manual certificate flow ran with **certbot 4.0.0 (acme 4.0.0) against Pebble 2.10.3** (local test ACME server with a mock DNS), driven by a script that plays the operator. No Let's Encrypt, Hosteurope DNS or SMTP access.

**Not verified / limits**

- Hosteurope DNS editor: wildcard A records and several TXT values with the same name are confirmed by the operator (not exercised here); AAAA support, minimum TTL and propagation time to all nameservers are unknown.
- Real issuance at Let's Encrypt; the interactive keep/replace prompt without `--force-renewal`; behaviour of Trixie's packaged certbot beyond the flags and flows tested.
- IPv6: nginx `[::]` listeners, AAAA end-to-end, ufw v6, and whether the VM owns `2a00:1169:111:43e0::`.
- `http2 on;` needs nginx ≥ 1.25.1; Trixie ships 1.26.3 (Debian package tracker), so it is supported, but the sandbox (nginx 1.24) could not exercise it. Debian's tracker lists open nginx security issues for trixie (e.g. CVE-2026-60005 in `ngx_http_slice_module`, which these configs do not use); apply updates.
- nvm itself and the boot start via systemd (the integration run used a symlink `/home/<user>/.nvm/versions/node/v24.11.0/bin/node` to the Node 24.11.0 binary and started pm2 by hand); reboot behaviour; e-mail delivery (SendPulse); `Secure` flag of the NSS session cookie after login (code reading only).
- CSS account creation/login and CSS notification WebSockets through nginx (discovery, static assets and the `401` root were tested through nginx; pod creation was tested on the server via a seed config).
- Quota enforcement at 50 MB; the claim that the old solidweb.me had no quota is derived from its config, not from the old server.
- Long-run stability and real-load memory; CSS memory measured with empty data.
- Netdata option names: master schemas, not the installed version.
- Let's Encrypt lifetimes are as announced (Oct 2026); the schedule can change.

**Known deviations / risks**

- **Manual renewal is a recurring operational risk:** a missed cycle means an expired certificate on both domains. With 64-day (from 2027-02-10) and 45-day (from 2028-02-16) certificates the cadence is 4 weeks, not 3 months (§6.1).
- `--no-autorenew` must be passed on every manual run; omitting it re-enables auto-renewal and a due lineage then blocks `certbot renew` (§6.5).
- CSS memory limit 1G instead of the requested 512M (§9.3).
- NSS 6.1.0 installs on Node 24.11.0 with one npm `EBADENGINE` warning (`kvplus-files@0.0.4`, `^6.0`). NSS requires Node ≥ 22.14.0 and its Docker image targets Node 22 (changelog), so Node 24 is outside what upstream documents as targeted. NSS logs one `DEP0169` (`url.parse()`) deprecation warning at start (observed). The mashlib 3.1.2 override is outside NSS's declared range (`^2.2.2`) and is lost on every NSS update (§15).
- `npm install` of the override re-resolves part of the dependency tree (observed on npm 11.6.1: added 141 / removed 84 / changed 41).
- NSS/CSS listen on all interfaces; protection is ufw only. `proxy_ssl_verify off` on the loopback hop.
- The catch-all changes behaviour of the existing nginx (§10.3); the claim about the current implicit default is inferred.
- Old data may exceed the new quota; WebIDs depend on identical hostnames, so staging cannot use temporary domains.
- Sandbox pm2 memory numbers (NSS 160–171 MB, CSS 440–551 MB) will differ on the box.

**Banner removal (scope: nginx `Server` header, `X-Powered-By`, NSS welcome page): limits**

- Obscurity only; it is not an access control and does not stop fingerprinting by behaviour.
- `server_tokens off` leaves `Server: nginx`. Complete removal needs the headers-more module (§10.8); it was tested with the Ubuntu package on nginx 1.24, the Debian package (1:0.38-2, ABI 1.26.3) was not installed here. Pages generated by nginx itself (e.g. 502) still print `nginx`.
- `X-Powered-By` is present on both backends (`solid-server/6.1.0`, `Community Solid Server`) and absent through nginx (observed). NSS still names the header in `Access-Control-Expose-Headers`. mashlib 3.1.2 contains no reference to `x-powered-by` (0 occurrences in `mashlib.min.js` and `databrowser.html`); other Solid apps were not checked.
- The CSS account UI (`/.account/`) still contains the product name "Community Solid Server" (observed, 1 match); not changed.
- NSS 401 page, `/login` page and the welcome page (after §7.5) contain no version string (checked for `solid-server`, `node solid server`, `6.1.0`); other pages were not checked.
- Protocol responses identify a Solid server regardless (e.g. `Updates-Via`, `/.well-known/openid-configuration`); clients need them and they are not touched.
- A migrated NSS `index.html` carries the old server's version line: repeat §7.5 after the migration.

---

## 17. Troubleshooting

| Symptom | Cause / action |
|---|---|
| 502 on solidweb.org / .me | App down or not yet listening: `pm2 status`, `pm2 logs`, `ss -tlnp`; nginx log `connect() failed (111)` (observed) |
| NSS: `ENOENT … .acl` | Installed from npm tarball → git tag (§7.1) |
| NSS start log: `ENOTFOUND` / `ECONNREFUSED` / `DEPTH_ZERO_SELF_SIGNED_CERT` for own URL | `serverUri` resolves elsewhere or untrusted cert → §12.1, check `/etc/nss/tls` |
| pm2 shows `nss.config` / `<file>` as app name and runs the wrong thing | File not named `*.config.js` (§9.1) |
| CSS restarts repeatedly | `max_memory_restart` below RSS (§9.3) |
| CSS `Detected more than one component types for config EmailSender` | Default e-mail import still present (§8.2) |
| CSS `ignoreFolders.map is not a function` | Old `SizeReporter` override present (§8.2) |
| CSS blank data browser / 404 `mashlib.min.js` | Wrong path or `cwd` (§8.2, §9.1) |
| CSS URLs `http://…` | `X-Forwarded-Proto` missing (§10.5) |
| certbot: `No TXT records found for DNS challenge` | TXT not on all authoritative nameservers yet, wrong name (zone-relative vs full), value typo; verify with `dig … @ns` (§6.3) |
| `certbot renew` / `certbot.service` hangs or fails | A manual lineage lacks `autorenew = False` (§6.5) |
| NSS serves the old certificate after a renewal | Deploy script missing, not executable or not run; copy files, `pm2 restart nss` (§6.4) |
| nginx serves the old certificate | nginx not reloaded: `systemctl reload nginx` (§6.4) |
| Failures for some clients after AAAA | IPv6 path broken → remove AAAA at Hosteurope (§4.4) |
| Seeded/old CSS account survives a reset | Hidden `.internal` not deleted (§12.3) |
| `nginx -t`: `"ssl_stapling" ignored` | Harmless; remove stapling lines |
| `nginx -t`: `"server_tokens" directive is duplicate` | `server_tokens` already set in the http context; keep one (§3, §10.1); message observed |
| `nginx -t`: `unknown directive "more_clear_headers"` | headers-more module not installed or not loaded (§10.8); message observed |
| `X-Powered-By` visible in responses | `proxy_hide_header X-Powered-By;` missing in the proxied location (§10.4, §10.5) |
| NSS welcome page shows the version again | `index.html` was replaced or migrated; repeat §7.5 |

---

## Appendix A — Verification matrix

| Item | Result | Basis |
|---|---|---|
| CSS 7.3.1 + final config + e-mail file + quota import on Node 24.11.0 | starts; seeded account + pod created; discovery `https://solidweb.me/…`; root 401; `mashlib.min.js` 200 | run |
| CSS under pm2 | online, 0 restarts; discovery and mashlib via nginx OK | run |
| CSS RSS | 478–551 MB (default heap), 454–463 MB (`--max-old-space-size=256`) | measured |
| All 30 imports of old CSS config exist in 7.3.1 | confirmed | package files |
| CSS `BaseEmailSender` accepts host/port/auth only; CSS uses `Forwarded`/`X-Forwarded-*`; no host-bind option | confirmed | component definition, source, `--help` |
| nginx redirects (http/https, apex/wildcard/www, both domains), catch-all, `stub_status` | as specified | run (nginx 1.24, IPv4 copy) |
| certbot 4.0.0 manual DNS-01, `solidweb.org` + `*.solidweb.org`, against Pebble 2.10.3 | two prompts at the same name `_acme-challenge.solidweb.org.`, the second with the "do not remove previous" note; certificate issued with both SANs; renewal file: `authenticator = manual`, `pref_challs = dns-01`, `autorenew = False` | run |
| `certbot renew` on a due lineage | `autorenew = False`: skipped ("not yet due … skipped"); `autorenew` absent: manual flow starts and blocks (no return in 30 s, stdin closed) | run |
| `certbot renew --force-renewal` on a manual lineage with `autorenew = False` | starts the manual flow and blocks | run |
| Re-issue `certonly --manual … --force-renewal` for an existing lineage | same live paths, symlinks → `*2.pem`, new serial, 1 TXT value requested (authorization reuse); **`autorenew = False` removed** when `--no-autorenew` was omitted | run |
| Directory hooks with `certonly` | deploy hook: not on first issuance, runs on re-issue with `RENEWED_LINEAGE` and `RENEWED_DOMAINS`; post hook: runs on both | run |
| certbot 4.0.0 flags `--manual`, `--preferred-challenges`, `--no-autorenew`, `--force-renewal`, `--cert-name`, `--dry-run`, `--deploy-hook` | present and working | `--help`, runs |
| Let's Encrypt: 64-day default lifetime and 10-day authorization reuse from 2027-02-10 (last 90-day certificate expires 2027-05-11); 45-day lifetime and 7-hour reuse from 2028-02-16; renew at about 2/3 of lifetime; manual renewal not recommended | confirmed | both announcements (2025-12-02, 2026-10-07) re-read |
| CSS 7.3.1 engines Node ≥ 18; the dependency lists of NSS 6.0.0 and CSS 7.3.1 contain no native modules (npm metadata; the NSS 6.1.0 list was not re-checked) | confirmed | npm metadata |
| NSS 6.1.0: git tag `v6.1.0` and npm release (2026-12-24) exist; engines Node ≥ 22.14.0; depends on `mashlib ^2.2.2` | confirmed | `git ls-remote`, npm metadata |
| NSS 6.0.0 npm tarball lacks `.acl` dotfiles (start fails); 6.1.0 tarball holds 11 `.acl` files and the changelog states the fix; git tag has them | confirmed | tarball listings, changelog |
| NSS 6.1.0 from the git tag on Node 24.11.0 / npm 11.6.1: `npm ci --omit=dev` exit 0 with one `EBADENGINE` block (`kvplus-files@0.0.4`); plain mashlib override exit 0 (added 141, removed 84, changed 41), version 3.1.2 | observed | run |
| NSS 6.1.0 on npm 10.9.9 (Node 22.24.0): plain override aborts with `Cannot read properties of null (reading 'edgesOut')`; with `--legacy-peer-deps` it succeeds (added 124, removed 566, changed 32) | observed | run |
| Source claims of §7.3 re-read on 6.1.0: TLS and `Secure` cookies only with `sslKey`; no trust-proxy handling; `app.listen(port)` without host; cookie domain; `Updates-Via` from `resolveUrl(req.hostname)`; `ensureWelcomePage` creates `index.html` only if absent; blacklist file. 6.0.0 → 6.1.0 differences are in `create-server`, the GET/PATCH/POST/PUT handlers, `header`, `ldp*`, `utils`, `options`, plus new `etag.mjs` and `preconditions.mjs` | confirmed | diff, grep |
| **Integration run of the document's own files on Node 24.11.0** (pm2 7.1.4 as the unprivileged users `nss` and `css`, users and directories created with the document's commands, nginx 1.24 with the 6 nginx blocks, IPv4 copy, `http2 on;` removed; NSS config with `useEmail: false`; self-signed certificates; nvm path replaced by a symlink): NSS 6.1.0 and CSS 7.3.1 online | observed | run |
| §12.2 block executed unchanged (`IP=127.0.0.1`): 301s incl. `www` one-hop, discovery documents, SANs, catch-all exits 35/52, pod 200 with `Updates-Via: wss://alice.solidweb.org`, WebSocket upgrade 101, mashlib hash identical, banners (no `X-Powered-By`; `Server: nginx` without version), ETag then `If-None-Match` → 304 | observed | run |
| `X-Powered-By` on the backends (`solid-server/6.1.0`; `Community Solid Server`) and absent through nginx; NSS 401/login/welcome pages free of version strings; CSS `/.account/` page contains the product name | observed | run |
| `"server_tokens" directive is duplicate` and `unknown directive "more_clear_headers"` messages | observed | `nginx -t` |
| headers-more: `more_clear_headers Server;` removes `Server` on 200 and 404 (error-page body keeps `nginx`); Debian trixie package `libnginx-mod-http-headers-more-filter` 1:0.38-2 for nginx ABI 1.26.3 | tested with Ubuntu package; Debian package page | run, package pages |
| §7.5 block executed: matching lines 1 → 0, welcome page still served (200 `text/html`) | observed | run |
| §11.1 permission audit executed: output equals the expected list | observed | run |
| NSS 6.1.0 under pm2: RSS 160–171 MB; one `DEP0169` warning logged | observed | run |
| nginx `http2` directive since 1.25.1 (`listen … http2` deprecated); `ssl_reject_handshake` since 1.19.4 | confirmed | nginx.org docs, release notes |
| Let's Encrypt ended OCSP; stapling only warns | confirmed | Let's Encrypt announcement, community reports |
| Netdata option names (`url`; `path`+`log_type`; `source`; `url`+`status_accepted`; `domains`+`network`; `include`) | confirmed | master config schemas |
| Debian 13 (trixie, stable) ships nginx 1.26.3 | confirmed | Debian package tracker; supports `http2 on;` (≥ 1.25.1) |
| Config files of this document vs the configs that were run: CSS config (imports and graph), CSS e-mail config identical; NSS config identical except paths and the e-mail block (`useEmail: true`, SMTP not exercised) | compared | script |
| Cross-check of this file: 41 fenced blocks (3 JSON parsed; 2 JS `node --check` on Node 24.11.0; 1 YAML parsed; 26 bash `bash -n` with placeholders substituted; 6 nginx blocks assembled and tested with `nginx -t` on 1.24 with `http2 on;` and IPv6 listeners removed); 91 section references all resolve; tables well-formed; the JSON, JS, nginx and several bash blocks were additionally executed in the integration run | no errors | script, run |

*v6 — solidweb.org + solidweb.me on 92.205.60.157 · Debian 13 · Node 24.11.0 · NSS 6.1.0 · CSS 7.3.1 · pm2 · manual DNS-01 · December 2026*
