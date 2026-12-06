---
title: solidweb_org_me_v3

---

# solidweb.org + solidweb.me — NSS & CSS on the solidweb.app box (v3)

###### tags: `matthias` `solid` `nss` `css` `debian` `trixie` `pm2` `nginx` `letsencrypt` `cloudflare`

| | |
|---|---|
| Host | `92.205.60.157`, IPv6 `2a00:1169:111:43e0::` (unverified, §4.5) · Debian 13 · Node 24.11.0 via nvm (per service user) |
| New | Node Solid Server **6.0.0** → `https://solidweb.org` (subdomain pods) · Community Solid Server **7.3.1** → `https://solidweb.me` (suffix pods) · mashlib **3.1.2** |
| Existing, untouched | JSS `solidweb.app` (3000), Uptime Kuma (3001), Netdata (19999), nginx, certbot, ufw — see *solidweb.app setup v7*: https://hackmd.io/mUFa-EmTTuabimRspyKtcg |
| Scope | Installation, TLS, nginx, pm2, monitoring, DNS, cutover. Data migration is a separate task; everything installed here is staging until then. |

> Placeholders `<…>` stand for secrets. Do not paste real tokens or SMTP passwords into HackMD.

**Changes vs v2**

1. All sandbox tests were repeated on **Node 24.11.0** (npm 11.6.1, pm2 7.1.4). Results in §16 and Appendix A.
2. **CSS memory:** idle RSS measured at 454–551 MB → `max_memory_restart` for CSS is **1G**, not 512M (§9.3). NSS stays at 512M (169 MB measured).
3. NSS dependency tree triggers `EBADENGINE` warnings on Node 24 (§7.2); servers still run.
4. The plain `npm install mashlib@3.1.2` works on npm 11.6.1; the `--legacy-peer-deps` fallback was only needed on npm 10.9.
5. Reset procedure must delete **hidden** files (`.internal` in the CSS data root) (§12.3).
6. pm2 ecosystem files must be named `*.config.js` (§9.1).
7. Shortened; explanatory text removed; caveats collected in §16.

## Table of Contents

[TOC]

---

## 1. Decisions

| Topic | Decision |
|---|---|
| NSS | subdomain pods, `multiuser: true`, wildcard certificate, own TLS on port 3003 (as on the old box), installed from **git tag `v6.0.0`** |
| CSS | suffix pods, plain HTTP on port 3004, nginx terminates TLS, 50 MB pod quota (enforced) |
| Process model | one pm2 daemon per user: `nss`, `css` (as `jss`, `kuma` in v7) |
| E-mail | SendPulse `smtp-pulse.com:465` for both |
| DNS | Cloudflare, DNS-only (no proxy); `solidweb.app` untouched; no DNSSEC (`dig DS` empty) |
| `www.` | 301 to the bare domain (both) |
| Certificates | Let's Encrypt, DNS-01 via Cloudflare |
| Memory limits | NSS 512M, **CSS 1G** (§9.3) |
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
nginx -T 2>/dev/null | grep -nE 'server_name|default_server|connection_upgrade|listen '
free -h; df -h /var /; nproc
getent passwd jss kuma nss css; systemctl list-units 'pm2-*' --no-pager
ip -6 addr show scope global
certbot certificates
curl -skI --resolve unknown.example:443:92.205.60.157 https://unknown.example/ | head -3   # who answers unknown hosts today
```

v7 removed the default site and sets no `default_server`; nginx then uses the first loaded server block per address:port. With v7's file names that is probably `monitor.solidweb.app` (inferred, not observed). §10.3 replaces this with an explicit catch-all.

---

## 4. DNS (Cloudflare)

`solidweb.app` is not touched. `solidweb.org` and `solidweb.me` move from Hosteurope DNS to Cloudflare zones.

### 4.1 Current state

```bash
for d in solidweb.org solidweb.me; do
  echo "## $d"; dig +short NS $d
  for t in A AAAA MX TXT CAA SRV; do echo "== $t"; dig +short $t $d; done
  dig +short DS $d       # empty = no DNSSEC (confirmed for both)
done
```

Export the complete Hosteurope zone (A, AAAA, CNAME, MX, TXT incl. SPF/DKIM/DMARC, CAA, SRV). Cloudflare's import scan is not authoritative: compare record by record before §4.3.

### 4.2 Create the zones (records still → old server)

| Name | Type | Value | Proxy | TTL |
|---|---|---|---|---|
| `solidweb.org` | A | `46.163.118.221` | DNS only | Auto |
| `*.solidweb.org` | A | `46.163.118.221` | DNS only | Auto |
| `solidweb.me` | A | `46.163.118.221` | DNS only | Auto |

plus all other existing records unchanged. Auto TTL = 300 s (Cloudflare docs; DNS-only records may use 60 s–1 d).

DNS-only is deliberate: no Cloudflare proxy for WebSockets, upload size limits, caching of authenticated RDF. Consequence: the origin IP is public and not shielded.

### 4.3 Nameserver switch

Set the two Cloudflare nameservers of each zone at Hosteurope. Records are identical, so users see no change.

```bash
dig +short NS solidweb.org; dig +short NS solidweb.me     # *.ns.cloudflare.com
dig +short A solidweb.org; dig +short A alice.solidweb.org # still 46.163.118.221
```

The zones must be active before §6: Let's Encrypt validates DNS-01 against the authoritative nameservers.

### 4.4 API token

Cloudflare → API Tokens → custom token: **Zone → DNS → Edit**, resources: specific zones `solidweb.org` and `solidweb.me` only. Add **Zone → Zone → Read** only if certbot cannot find the zone. An IP restriction on the token must include both IPv4 and IPv6 of the box.

### 4.5 Records at cutover (§14) and IPv6

| Name | Type | Value |
|---|---|---|
| `solidweb.org`, `*.solidweb.org`, `solidweb.me` | A | `92.205.60.157` |
| same three names | AAAA | `2a00:1169:111:43e0::` (only after the check below) |
| `www.solidweb.me` | CNAME | `solidweb.me` |

`www.solidweb.org` needs no record (wildcard A, wildcard certificate, exact-match nginx block).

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

for u in nss css; do
  su - $u -c 'curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.4/install.sh | bash'
  su - $u -c "source /home/$u/.nvm/nvm.sh && nvm install 24.11.0 && nvm alias default 24.11.0 && node --version"
  su - $u -c "source /home/$u/.nvm/nvm.sh && npm install -g pm2 && pm2 install pm2-logrotate"
done
```

Never `sudo npm install -g pm2`.

---

## 6. Certificates (DNS-01 via Cloudflare)

```bash
cat > /etc/letsencrypt/cloudflare-solid-org-me.ini <<'EOF'
dns_cloudflare_api_token = <CLOUDFLARE_API_TOKEN_FOR_SOLIDWEB_ORG_AND_ME>
EOF
chmod 600 /etc/letsencrypt/cloudflare-solid-org-me.ini
```

`python3-certbot-dns-cloudflare` is already installed (v7 §10.4). Each lineage stores its own credentials path, so `/etc/letsencrypt/cloudflare.ini` (solidweb.app) is unaffected.

```bash
# dry run first (staging CA); then repeat without --dry-run
certbot certonly --dry-run --dns-cloudflare \
  --dns-cloudflare-credentials /etc/letsencrypt/cloudflare-solid-org-me.ini \
  --dns-cloudflare-propagation-seconds 30 \
  --cert-name solidweb.org -d solidweb.org -d '*.solidweb.org' \
  --agree-tos --email <you@example.com>

certbot certonly --dry-run --dns-cloudflare \
  --dns-cloudflare-credentials /etc/letsencrypt/cloudflare-solid-org-me.ini \
  --dns-cloudflare-propagation-seconds 30 \
  --cert-name solidweb.me -d solidweb.me -d www.solidweb.me \
  --agree-tos --email <you@example.com>
```

Lineages: `solidweb.org` (`solidweb.org`, `*.solidweb.org`), `solidweb.me` (`solidweb.me`, `www.solidweb.me`). A wildcard matches one label only.

### NSS certificate copy and renewal hook

NSS reads its certificate only at start and cannot read `/etc/letsencrypt/live`.

```bash
mkdir -p /etc/nss/tls
install -o nss -g nss -m 0600 /etc/letsencrypt/live/solidweb.org/privkey.pem   /etc/nss/tls/privkey.pem
install -o nss -g nss -m 0644 /etc/letsencrypt/live/solidweb.org/fullchain.pem /etc/nss/tls/fullchain.pem
chown nss:nss /etc/nss/tls && chmod 700 /etc/nss/tls
```

`/etc/letsencrypt/renewal-hooks/deploy/nss-solidweb-org.sh`:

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
certbot renew --dry-run                                            # deploy hooks are skipped here
certbot renew --cert-name solidweb.org --dry-run --run-deploy-hooks # runs the hook (copies certs, restarts nss)
```

The existing `post/reload-nginx.sh` hook (v7 §10.5) reloads nginx for the new lineages.

---

## 7. NSS 6.0.0 (solidweb.org)

### 7.1 Install from the git tag

The npm tarball `solid-server@6.0.0` contains no dotfiles (no `.acl` templates); start fails with `ENOENT … default-templates/server/.acl`. The git tag has them.

```bash
mkdir -p /var/lib/nss/data /var/lib/nss/config /var/lib/nss/.db /etc/nss
chown -R nss:nss /var/lib/nss /etc/nss
sudo -u nss bash -c '
  source /home/nss/.nvm/nvm.sh
  git clone --branch v6.0.0 --depth 1 https://github.com/nodeSolidServer/node-solid-server.git /var/lib/nss/app
  cd /var/lib/nss/app && npm ci --omit=dev
'
```

### 7.2 mashlib 3.1.2 override

NSS pins `mashlib ^2.0.0` and resolves it from its own directory (data-browser page and `/mashlib.min.js`), so the override must be installed inside the checkout:

```bash
sudo -u nss bash -c '
  source /home/nss/.nvm/nvm.sh && cd /var/lib/nss/app
  npm install mashlib@3.1.2 --omit=dev --prefer-online
  node -p "require(\"./node_modules/mashlib/package.json\").version"     # 3.1.2
'
# fallback if npm aborts with "Cannot read properties of null (reading 'edgesOut')" (seen on npm 10.9):
#   npm install mashlib@3.1.2 --omit=dev --legacy-peer-deps
```

Observed on Node 24.11.0 / npm 11.6.1: both commands exit 0 (override re-resolves part of the tree: "added 155, removed 30, changed 40"). `package.json`/`package-lock.json` of the checkout become modified.

**EBADENGINE warnings** on Node 24 (warnings, not errors): `@inrupt/solid-client-authn-core@3.1.1` declares `node ^20 || ^22`; `kvplus-files@0.0.4` declares `^6.0`. NSS logs `DEP0169` (`url.parse()`) deprecation warnings. NSS started and served correctly on Node 24.11.0 (§16); upstream does not declare Node 24 support.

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

Behaviour (code reading unless noted):

- TLS only with `sslKey`/`sslCert`; `Secure` session cookies only then. No trust-proxy handling; listens on all interfaces.
- At start NSS registers a client against its own `serverUri` over HTTPS (observed). The name must resolve to something that answers → §12.1.
- Session cookie domain is the parent domain (one login for all pods).
- `Updates-Via` is derived from `serverUri` (observed: `wss://alice.solidweb.org`, no trailing slash).
- Username blacklist (525 names, tested): `status www mail admin api login account` blocked; `monitor kuma netdata solid idp relay inbox` not blocked.
- Port 465 with `"secure": true`; nodemailer 7.0.12 (bundled) also defaults to implicit TLS on 465.

### 7.4 Data layout (observed, fresh install)

```
/var/lib/nss/data/solidweb.org/        server root
/var/lib/nss/data/alice.solidweb.org/  pod per hostname
/var/lib/nss/.db/                      accounts, OIDC keys (migrate together with data)
```

---

## 8. CSS 7.3.1 (solidweb.me)

### 8.1 Install

```bash
mkdir -p /var/lib/css/app /var/lib/css/data /etc/css
chown -R css:css /var/lib/css /etc/css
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

The systemd path (boot start) was not testable in the sandbox. Test the NSS renewal hook after this step (§6).

### 9.3 Memory

Measured on Node 24.11.0 with empty data, quota config, mashlib 3.1.2:

| Process | RSS |
|---|---|
| NSS (TLS, multiuser) | 169 MB (pm2) |
| CSS, idle after start | 478–504 MB; 551 MB after 60 requests |
| CSS with `--max-old-space-size=256` | 454 MB idle, 463 MB after 60 requests |

CSS memory is dominated by loaded code/native allocations rather than JS heap, so a heap limit barely helps. With `max_memory_restart: '512M'` CSS sits at the limit immediately; expect restarts. The ecosystem file therefore uses **1G for CSS** — a deviation from your 512M. NSS keeps 512M.

Upper bound of all limits: JSS 512 + NSS 512 + CSS 1024 + Kuma 256 = 2.3 GB, plus OS/nginx/Netdata. Steady-state is much lower. Compare with `free -h` (§3). Watch the `↺` column of `pm2 status` and Netdata's per-user memory chart; unexplained restart counts usually mean the limit is hit. Sandbox numbers may differ from the box.

---

## 10. nginx

New files only; existing vhosts and `snippets/ssl-params.conf` are not modified. Obtain certificates (§6) before enabling the HTTPS blocks. `http2 on;` needs nginx ≥ 1.25.1 (Trixie: 1.26.3 per v7); otherwise use `listen 443 ssl http2;`. `ssl_reject_handshake` needs ≥ 1.19.4.

### 10.1 `/etc/nginx/conf.d/00-connection-upgrade.conf`

```nginx
map $http_upgrade $connection_upgrade { default upgrade; '' close; }
```

NSS announces notifications as `wss://<host>` on `/`, so upgrades must work on the root path.

### 10.2 `/etc/nginx/snippets/ssl-params-solid.conf`

No OCSP stapling (Let's Encrypt ended OCSP; `ssl_stapling` only warns). HSTS without `includeSubDomains; preload` (preload is hard to undo).

```nginx
ssl_protocols TLSv1.2 TLSv1.3;
ssl_prefer_server_ciphers on;
ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256;
ssl_session_timeout 1d;
ssl_session_cache shared:SSL:10m;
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
| NSS OIDC | HTTP keyword | `https://solidweb.org/.well-known/openid-configuration`, keyword `issuer`, cert expiry 14 d |
| NSS pod | HTTP | `https://<test-pod>.solidweb.org/` (200, or 401 if private) |
| CSS OIDC | HTTP keyword | `https://solidweb.me/.well-known/openid-configuration`, keyword `issuer`, cert expiry 14 d |
| NSS / CSS port | TCP | `127.0.0.1:3003`, `127.0.0.1:3004` |
| `www` redirects | HTTP | accepted codes 300–399, max redirects 0 |
| Backups (later) | Push | called by the backup job |

Add the three servers to the existing public status page. The page runs on the monitored host (accepted single point of failure).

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

Preconditions: nameservers switched (§4.3), §5–§13 done, §12 passed, data migration rehearsed. WebIDs and OIDC keys/accounts live in the data (`.db` for NSS; the CSS data root incl. `.internal`), so data copy and DNS change are done together.

1. Stop the old NSS and CSS.
2. Final data import (separate task); ownership `nss:nss`, `css:css`.
3. Remove staging lines from `/etc/hosts` (box and client).
4. Cloudflare: A records → `92.205.60.157`; AAAA only if §4.5 passed; `www.solidweb.me` CNAME.
5. Restart NSS/CSS; repeat §12.2 without `--resolve`.
6. Watch Kuma/Netdata; keep the old machine untouched.

**Rollback:** A records back to `46.163.118.221`; delete the new AAAA records and the `www.solidweb.me` CNAME; start the old NSS/CSS. Data written on the new box meanwhile is not on the old one. Before cutover nothing needs rollback.

---

## 15. Maintenance and backups

```bash
# NSS update (pinned tag)
sudo -u nss bash -c '
  source /home/nss/.nvm/nvm.sh && cd /var/lib/nss/app
  git checkout -- package.json package-lock.json            # drop the mashlib override
  git fetch --depth 1 origin tag <NEW_TAG> && git checkout <NEW_TAG>
  npm ci --omit=dev
  npm install mashlib@3.1.2 --omit=dev --prefer-online
'
sudo -u nss bash -c 'source /home/nss/.nvm/nvm.sh && pm2 restart nss'

# CSS update (pinned); re-run the sanity start of §8.3 afterwards (config import paths can change between majors)
sudo -u css bash -c 'source /home/css/.nvm/nvm.sh && cd /var/lib/css/app && npm install --save-exact @solid/community-server@<NEW_VERSION>'
sudo -u css bash -c 'source /home/css/.nvm/nvm.sh && pm2 restart css'
```

- mashlib only: install the exact version inside the application directory, `pm2 restart`.
- Ecosystem change: `pm2 startOrReload <file> --env production` then `pm2 save` (`pm2 reload <name>` does not re-read the file).
- Node upgrade: v7 §16 for users `nss` and `css`; update `interpreter`/`PATH` in both ecosystem files; re-run `pm2 startup`.
- Further server (`teamid.live`, port 3005): own user, nvm, pm2, certificate lineage, vhost, Kuma/Netdata entries; Cloudflare zone and token scope first.

Backups (before the migration): `/var/lib/nss/{data,.db,config}`, `/var/lib/css/data`, `/etc/nss`, `/etc/css`, `/etc/nginx`, `/etc/letsencrypt`. Test one restore; add a Kuma push monitor for the job.

---

## 16. Caveats

Environment of all tests: sandbox, root user, **Node 24.11.0 / npm 11.6.1** (npm version assumed to match the Node 24.11.0 bundle; not verified), pm2 7.1.4, nginx **1.24.0**, self-signed certificates, no IPv6, no systemd, no Cloudflare/Let's Encrypt/SMTP access.

**Not verified / limits**

- IPv6: nginx `[::]` listeners, AAAA end-to-end, ufw v6, and whether the VM owns `2a00:1169:111:43e0::`.
- `http2 on;` (needs nginx ≥ 1.25.1; sandbox had 1.24, the sandbox test config omitted `http2 on;`). Per v7, Trixie ships 1.26.3.
- Real certificate issuance, token scope, renewal and the NSS deploy hook; boot start via systemd; reboot behaviour.
- E-mail delivery (SendPulse) for both servers; `Secure` flag of the NSS session cookie after login (code reading only).
- CSS account creation/login and CSS notification WebSockets through nginx (only discovery, static assets, `401` root tested through nginx; pod creation tested on the server directly via a seed config).
- Quota enforcement at 50 MB; the claim that the old solidweb.me had no quota is derived from its config, not from the old server.
- Long-run stability and real-load memory of both servers; CSS memory measured with empty data.
- Netdata option names: master schemas, not the installed version.

**Known deviations / risks**

- CSS memory limit 1G instead of the requested 512M (§9.3).
- NSS 6.0.0 dependency `@inrupt/solid-client-authn-core@3.1.1` declares Node `^20 || ^22`; Node 24 works in tests but is outside upstream's declared range. The mashlib 3.1.2 override is outside NSS's declared range (`^2.0.0`) and is lost on every NSS update (§15).
- `npm install` of the override re-resolves part of the dependency tree (observed counts: added 155 / removed 30 / changed 40).
- NSS/CSS listen on all interfaces; protection is ufw only. `proxy_ssl_verify off` on the loopback hop.
- DNS-only exposes the origin IP; no DDoS shielding.
- The catch-all changes behaviour of the existing nginx (§10.3); the claim about the current implicit default is inferred.
- Old data may exceed the new quota; WebIDs depend on identical hostnames, so staging cannot use temporary domains.
- Sandbox pm2 memory numbers (169/478–551 MB) will differ on the box.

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
| Seeded/old CSS account survives a reset | Hidden `.internal` not deleted (§12.3) |
| `nginx -t`: `"ssl_stapling" ignored` | Harmless; remove stapling lines |
| certbot: zone not found | Token scope / add Zone → Read (§4.4) |
| certbot: DNS-01 fails | Nameservers not switched (§4.3) or raise `--dns-cloudflare-propagation-seconds` |
| NSS serves old certificate after renewal | Deploy hook missing/not executable (§6) |
| Failures for some clients after AAAA | IPv6 path broken → remove AAAA (§4.5) |

---

## Appendix A — Verification matrix

| Item | Result | Basis |
|---|---|---|
| NSS 6.0.0 engines ≥ 22.14.0; CSS 7.3.1 ≥ 18; no native modules | confirmed | npm metadata |
| NSS npm tarball lacks `.acl` dotfiles; git tag has them | confirmed | tarball listing, start failure |
| NSS (git tag, `npm ci`, mashlib override) on Node 24.11.0 | starts with TLS; discovery 200; `mashlib.min.js` md5 identical to 3.1.2 | run |
| NSS via nginx (TLS on loopback), Node 24.11.0 | root 200; issuer = `https://solidweb.org`; account creation (`useEmail:false`) → 302 `https://alice.solidweb.org`; pod via wildcard Host 200 `text/turtle`; `Updates-Via: wss://alice.solidweb.org`; WebSocket upgrade 101 | run |
| NSS under pm2 7.1.4 (ecosystem file, `interpreter`, `args`) | online, 0 restarts, root 200 via nginx | run |
| CSS 7.3.1 + final config + e-mail file + quota import on Node 24.11.0 | starts; seeded account + pod created; discovery `https://solidweb.me/…`; root 401; `mashlib.min.js` 200 | run |
| CSS under pm2 | online, 0 restarts; discovery and mashlib via nginx OK | run |
| CSS RSS | 478–551 MB (default heap), 454–463 MB (`--max-old-space-size=256`) | measured |
| All 30 imports of old CSS config exist in 7.3.1 | confirmed | package files |
| CSS `BaseEmailSender` accepts host/port/auth only; CSS uses `Forwarded`/`X-Forwarded-*`; no host-bind option | confirmed | component definition, source, `--help` |
| nginx redirects (http/https, apex/wildcard/www, both domains), catch-all, `stub_status` | as specified | run (nginx 1.24, IPv4 copy) |
| certbot 4.0.0 (Trixie version) flags `--dns-cloudflare-credentials`, `--dns-cloudflare-propagation-seconds`, `--cert-name`, `--expand`, `--dry-run`, `--deploy-hook`, `--run-deploy-hooks`; `RENEWED_LINEAGE`; deploy hooks skipped in dry run unless `--run-deploy-hooks`; token needs Zone:DNS:Edit | confirmed | installed package |
| nginx `http2` directive since 1.25.1 (`listen … http2` deprecated); `ssl_reject_handshake` since 1.19.4 | confirmed | nginx.org docs, release notes |
| Let's Encrypt ended OCSP; stapling only warns | confirmed | Let's Encrypt announcement, community reports |
| Cloudflare Auto TTL = 300 s; DNS-only TTL 60 s–1 d | confirmed | Cloudflare docs |
| Netdata option names (`url`; `path`+`log_type`; `source`; `url`+`status_accepted`; `domains`+`network`; `include`) | confirmed | master config schemas |
| `EBADENGINE` on Node 24: inrupt authn-core `^20 \|\| ^22`, kvplus-files `^6.0` | observed | npm output |
| Plain `npm install mashlib@3.1.2` | fails on npm 10.9 (`edgesOut`), succeeds on npm 11.6.1 | run |

*v3 — solidweb.org + solidweb.me on 92.205.60.157 · Debian 13 · Node 24.11.0 · pm2 · December 2026*