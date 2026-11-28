# HTTPS Migration Report — Custom Domain + Automated ACME (DNS-01)

**Verdict up front: this migration is *easy-to-moderate*.** Your stack is well-positioned for it:

- Exactly one component (nginx) is the TLS termination point today — swapping it is a one-include change in `compose.yaml`.
- Every service already reaches the proxy through one shared network (`nginx_net`) and is addressed by container DNS name — no hostnames are baked into services except two env vars (Forgejo, Nextcloud).
- Only **two services** carry public-URL configuration today (`forgejo/.env` and `nextcloud/.env`), and only a handful of others need cosmetic post-migration fixes.
- DNS-01 means **no inbound firewall changes, no port 80/443 exposure requirements, no public IP dependency** — ideal since your ingress network is `internal: true`.

Estimated effort: **3–5 hours total**, most of it in writing the Traefik config (provided in full below) and per-service verification.

---

## 1. Current state (verified against the repo)

### 1.1 Topology

```
compose.yaml
 └── nginx/compose.include.yaml        ← the whole stack
      ├── immich, llama, seaweedfs, forgejo, nextcloud, dozzle,
      │   jellyfin, bifrost, open-webui, freshrss
      └── (bifrost pulls in llama; immich/freshrss/nextcloud pull in postgres+redis)
```

- **Proxy:** `nginx:1.30.7-alpine`, config bind-mounted from `nginx/nginx/`. Plain **HTTP only** — there is not a single TLS line anywhere.
- **Routing model:** one *published host port per service*, not name-based virtual hosting. `server_name _` everywhere.
- **`nginx_net` is `internal: true`** — no container on it can reach the internet. Published ports still work (this is how your current setup already functions), but outbound internet requires a second, non-internal network. **This is the single most important design constraint for ACME automation** (see §5.1).
- **Git history shows no prior TLS/domain work**; `.gitignore` excludes `.env*` (only `.env.example` is tracked), so live `.env` edits are part of the migration.

### 1.2 Current port → upstream map (from `nginx/nginx/nginx.conf`)

| Host port | Upstream | Notes |
|---:|---|---|
| 3000 | `forgejo:3000` | HTTP |
| 8333 | `s3:8333` (SeaweedFS S3) | HTTP; SigV4-signed requests |
| 2283 | `immich-server:2283` | HTTP; big uploads |
| 8080 | `open-webui:8080` | WebSockets |
| 80 | `nextcloud:80` | HTTP; only service on a standard port |
| 5650 | `bifrost:8080` | WebSockets |
| 8888 | `dozzle:8080` | WebSockets + SSE; auth via `users.yml` |
| 8096 | `jellyfin:8096` | WebSockets |
| 7955 | `freshrss:80` | HTTP |
| 2222 | `forgejo:22` | **TCP stream** (SSH passthrough) |

### 1.3 Services that do **not** need HTTPS (verified)

- **llama-server** (`llama/compose.include.yaml`): only on `llama_net` (internal) — it is consumed by **bifrost** over the internal network and has no nginx server block. **No public exposure → no TLS work.**
- **postgres, redis**: internal only.
- **open-terminal**: internal only (reached by open-webui).
- **SeaweedFS master/volume/filer**: internal; only the `s3` container joins `nginx_net`.
- **Immich ↔ S3:** Immich has **no S3 env vars** (`immich/.env.example` only has DB + `UPLOAD_LOCATION`), so Immich writes to local disk. The public S3 endpoint on :8333 is standalone — presumably for your own clients (rclone, etc.). No presigned-URL data migration issues.

### 1.4 All URL/hostname references in the repo (exhaustive)

Only these reference the current hostname (`myserver.local`) or a URL scheme:

| File | Setting | Current value |
|---|---|---|
| `forgejo/.env.example` (and your live `.env`) | `FORGEJO__server__ROOT_URL` | `http://myserver.local:3000/` |
| `forgejo/.env.example` | `FORGEJO__server__PROTOCOL` | `http` |
| `forgejo/.env.example` | `FORGEJO__server__SSH_PORT` | `2222` (stays) |
| `nextcloud/.env.example` (and live `.env`) | `NEXTCLOUD_TRUSTED_DOMAINS` | `myserver.local` |
| `nextcloud/.env.example` | `TRUSTED_PROXIES` | `10.89.0.0/24` (docker-assigned subnet of `nginx_net`) |
| `nextcloud/.env.example` | `APACHE_DISABLE_REWRITE_IP` | `true` (correct for proxying; stays) |

Everything else (`llama/router.ini`, jellyfin, dozzle, bifrost, open-webui, freshrss, immich, seaweedfs) contains **no URLs or hostnames** — contrary to what a casual glance might suggest.

---

## 2. Decision: Traefik vs. keeping nginx

| | **A. Traefik + subdomains (recommended)** | B. Keep nginx + acme.sh sidecar | C. Traefik, keep legacy ports |
|---|---|---|---|
| Cert automation in-proxy, zero cron | ✅ native (lego `porkbun` provider) | ❌ cron + renewal hook outside proxy | ✅ native |
| Porkbun DNS-01 support | ✅ built into every Traefik v3 (lego ≥ 4.4) | ⚠️ via acme.sh `dns_porkbun` (works, but you maintain a second ACME client) | ✅ |
| Repo diff | one new dir + 2-line `compose.yaml` change; delete/keep nginx dir | nginx.conf rewritten (TLS on every server block) + sidecar service + cron | like A |
| URL changes for clients/apps | http:port → https://sub (one-time; apps re-login) | only scheme changes, ports stay | scheme only |
| Nextcloud on :80 | moves to `https://cloud…` (port 80 becomes redirect) | ❌ stays plaintext on 80 unless moved | ❌ same problem |
| Long-term maintenance | lowest | highest | low |
| Effort | ~3–5 h | ~3–4 h + recurring brittleness | ~3–5 h + same Nextcloud caveat |

**Recommendation: Option A.** You said you prefer automation inside the proxy and are open to Traefik — and Traefik is genuinely the least-effort path here because Porkbun DNS-01 is built in (no sidecar, no cron, no plugin builds — Caddy, by contrast, would need a custom build via xcaddy for Porkbun). Subdomains are also what a wildcard certificate naturally gives you.

Option B is documented in Appendix A if you'd rather not switch proxies.

---

## 3. Target design (Option A)

### 3.1 Subdomain map

Pick a base domain; below assumes you register/use `example.com` with homelab under `lab.example.com` (keeps `*.lab.example.com` separate from anything else on the domain — use plain `example.com` if you prefer).

| Subdomain | Service (unchanged upstream) | Old URL |
|---|---|---|
| `lab.example.com` | (apex — anything, or redirect) | — |
| `forgejo.lab.example.com` | `forgejo:3000` | `myserver.local:3000` |
| `s3.lab.example.com` | `s3:8333` | `myserver.local:8333` |
| `immich.lab.example.com` | `immich-server:2283` | `myserver.local:2283` |
| `chat.lab.example.com` | `open-webui:8080` | `myserver.local:8080` |
| `cloud.lab.example.com` | `nextcloud:80` | `myserver.local:80` |
| `bifrost.lab.example.com` | `bifrost:8080` | `myserver.local:5650` |
| `logs.lab.example.com` | `dozzle:8080` | `myserver.local:8888` |
| `media.lab.example.com` | `jellyfin:8096` | `myserver.local:8096` |
| `rss.lab.example.com` | `freshrss:80` | `myserver.local:7955` |
| `ssh.lab.example.com` (or any name) | TCP → `forgejo:22` | port 2222 (unchanged) |

### 3.2 Certificate strategy

- **One wildcard certificate** `*.lab.example.com` + SAN `lab.example.com`, issued and auto-renewed by Traefik via **DNS-01 against Porkbun**.
- One challenge, covers every current and future subdomain, no per-router certs, and it works with any extra transitional entrypoints you add (Appendix B).
- Stored in a named volume (`acme.json`, perms 0600) — survives restarts, nothing in git.

### 3.3 What stays exactly the same

- Every service's `compose.include.yaml` (networks, volumes, images) — **untouched**.
- `nginx_net` keeps its name → zero edits in the 10 service includes. Traefik simply replaces nginx as the member that publishes ports.
- The whole `nginx/` directory can stay for instant rollback.
- Forgejo SSH on host port 2222 (TCP passthrough, no TLS needed).
- All data volumes.

---

## 4. Prerequisites (one-time, ~20 min)

1. **DNS records at Porkbun** (DNS-01 never needs them to be publicly reachable — they just need to exist):
   - A `A lab.example.com → <LAN IP>` (or a public A record to your WAN IP if you expose services outside the LAN — your choice, independent of TLS).
   - A `A *.lab.example.com → <same IP>` wildcard so every subdomain resolves.
   - Lower TTL to 300 for cutover week.
2. **Porkbun API access:**
   - Account → *Profile / API Access* → enable API, create an **API Key** and **Secret Key**.
   - ⚠️ Porkbun lets you **whitelist IPs for the API**. If your homelab's outbound public IP is dynamic, whitelisting will silently break renewals — either leave the whitelist off, or keep it updated. Renewal failures with DNS-01 surface only when certs are ~30 days from expiry, so check Traefik logs after the first auto-renewal cycle.
3. **Pin the `nginx_net` subnet** (recommended, see §8 gotchas): confirm what it currently is (`docker network inspect` → `nginx_net`, expected `10.89.0.0/24` per your `TRUSTED_PROXIES`) and pin it in compose so recreating the network can't silently invalidate Nextcloud's `TRUSTED_PROXIES`.
4. **Backup** (cheap insurance; nothing below *should* touch data):
   All the bind-path values from your live `.env`: `POSTGRES_DATA`, `NEXTCLOUD_DATA`, `FORGEJO_DATA`, `UPLOAD_LOCATION`, `SEAWEEDFS_MASTER/VOLUME/FILER`, `JELLYFIN_CONFIG`, `JELLYFIN_MEDIA`, `FRESHRSS_DATA`, `FRESHRSS_EXTENSIONS`, `BIFROST_DATA`, `OPEN_WEBUI_DATA`, plus `dozzle/users.yml`.

---

## 5. Implementation (all file changes)

### 5.1 New: `traefik/compose.include.yaml`

Replaces the `nginx` service block in the existing include chain. Keep the same `depends_on` list and the network name.

```yaml
include:
  - ../immich/compose.include.yaml
  - ../llama/compose.include.yaml
  - ../seaweedfs/compose.include.yaml
  - ../forgejo/compose.include.yaml
  - ../nextcloud/compose.include.yaml
  - ../dozzle/compose.include.yaml
  - ../jellyfin/compose.include.yaml
  - ../bifrost/compose.include.yaml
  - ../open-webui/compose.include.yaml
  - ../freshrss/compose.include.yaml

services:
  traefik:
    depends_on:
      - immich-server
      - s3
      - forgejo
      - open-webui
      - nextcloud
      - bifrost
      - dozzle
      - jellyfin
      - freshrss
    hostname: traefik
    image: docker.io/traefik:v3.5        # pin the current v3.x
    env_file:
      - .env
    networks:
      - nginx_net          # same internal network all backends are on
      - traefik_out_net    # NEW: outbound internet for ACME + Porkbun API
    ports:
      - "80:80"            # redirect-only
      - "443:443"
      - "2222:2222"        # forgejo SSH passthrough (unchanged)
    restart: always
    volumes:
      - ./traefik:/etc/traefik:ro
      - acme:/acme

networks:
  nginx_net:
    internal: true
    ipam:                  # pin the subnet Nextcloud trusts
      config:
        - subnet: 10.89.0.0/24
  traefik_out_net: {}

volumes:
  acme:
```

> **Why two networks:** `nginx_net` is `internal: true` (containers on it can't reach the internet). Traefik must talk to `letsencrypt.org` and Porkbun's API to solve DNS-01. It sits on **both**: backends via `nginx_net`, ACME via `traefik_out_net`. Inbound port publishing on an internal network already works in your current setup — that's exactly how nginx publishes :80/:3000/:… today.

### 5.2 New: `traefik/.env.example`

```bash
PORKBUN_API_KEY=
PORKBUN_SECRET_API_KEY=

ACME_EMAIL=you@example.com
LAB_DOMAIN=lab.example.com
```

(Copy to live `.env` with real keys — already covered by the repo's `.gitignore` pattern.)

### 5.3 New: `traefik/traefik.yml` (static config)

```yaml
log:
  level: INFO

accessLog: {}

entryPoints:
  web:
    address: ":80"
    http:
      redirections:
        entryPoint:
          to: websecure
          scheme: https
  websecure:
    address: ":443"
  forgejo-ssh:
    address: ":2222"

providers:
  file:
    directory: /etc/traefik/dynamic
    watch: true

certificatesResolvers:
  porkbun:
    acme:
      email: ${ACME_EMAIL}
      storage: /acme/acme.json
      # Start against staging to validate DNS-01, then switch to production:
      # caServer: https://acme-staging-v02.api.letsencrypt.org/directory
      keyType: EC256
      dnsChallenge:
        provider: porkbun
        resolvers:
          - "1.1.1.1:53"
          - "8.8.8.8:53"
```

### 5.4 New: `traefik/dynamic/dynamic.yml` (routing — a 1:1 translation of your nginx.conf)

```yaml
http:
  routers:
    forgejo:
      rule: "Host(`forgejo.lab.example.com`)"
      entryPoints: [websecure]
      service: forgejo
      tls: true
    s3:
      rule: "Host(`s3.lab.example.com`)"
      entryPoints: [websecure]
      service: s3
      tls: true
    immich:
      rule: "Host(`immich.lab.example.com`)"
      entryPoints: [websecure]
      service: immich
      tls: true
    open-webui:
      rule: "Host(`chat.lab.example.com`)"
      entryPoints: [websecure]
      service: open-webui
      tls: true
    nextcloud:
      rule: "Host(`cloud.lab.example.com`)"
      entryPoints: [websecure]
      service: nextcloud
      tls: true
    bifrost:
      rule: "Host(`bifrost.lab.example.com`)"
      entryPoints: [websecure]
      service: bifrost
      tls: true
    dozzle:
      rule: "Host(`logs.lab.example.com`)"
      entryPoints: [websecure]
      service: dozzle
      tls: true
    jellyfin:
      rule: "Host(`media.lab.example.com`)"
      entryPoints: [websecure]
      service: jellyfin
      tls: true
    freshrss:
      rule: "Host(`rss.lab.example.com`)"
      entryPoints: [websecure]
      service: freshrss
      tls: true

  services:
    forgejo:    { loadBalancer: { servers: [{ url: "http://forgejo:3000" }] } }
    s3:         { loadBalancer: { servers: [{ url: "http://s3:8333" }] } }
    immich:     { loadBalancer: { servers: [{ url: "http://immich-server:2283" }] } }
    open-webui: { loadBalancer: { servers: [{ url: "http://open-webui:8080" }] } }
    nextcloud:  { loadBalancer: { servers: [{ url: "http://nextcloud:80" }] } }
    bifrost:    { loadBalancer: { servers: [{ url: "http://bifrost:8080" }] } }
    dozzle:     { loadBalancer: { servers: [{ url: "http://dozzle:8080" }] } }
    jellyfin:   { loadBalancer: { servers: [{ url: "http://jellyfin:8096" }] } }
    freshrss:   { loadBalancer: { servers: [{ url: "http://freshrss:80" }] } }

tcp:
  routers:
    forgejo-ssh:
      rule: "HostSNI(`*`)"
      entryPoints: [forgejo-ssh]
      service: forgejo-ssh
  services:
    forgejo-ssh:
      loadBalancer: { servers: [{ address: "forgejo:22" }] }

tls:
  certificates:
    - certResolver: porkbun
      domains:
        - main: "lab.example.com"
          sans:
            - "*.lab.example.com"
```

Notes vs. your nginx config, for peace of mind:

- **No `map $http_upgrade` / websocket snippets** — Traefik handles WebSockets/SSE natively (dozzle, open-webui, bifrost, jellyfin just work).
- **No `client_max_body_size 0` equivalent needed** — Traefik streams request bodies by default (Immich/Nextcloud large uploads unaffected).
- `X-Forwarded-For/Proto`, keepalives to upstreams: default Traefik behavior, matches your `proxy-common.conf`.
- Use the **file provider, not Docker labels**: it works identically under rootless Podman (your Dozzle socket shows the host is rootless Podman — a label-based Docker provider is exactly the thing that gets flaky there), and it keeps all routing in this repo exactly like `nginx.conf` does today.

### 5.5 Change: `compose.yaml`

```yaml
include:
  - ./traefik/compose.include.yaml   # was: ./nginx/compose.include.yaml
```

Keep `nginx/` around for rollback; delete the directory later once happy.

### 5.6 Change: service env files (the only per-service edits)

**`forgejo/.env` (live):**
```bash
FORGEJO__server__ROOT_URL=https://forgejo.lab.example.com/
FORGEJO__server__PROTOCOL=https    # optional; ROOT_URL scheme is what matters behind a proxy
FORGEJO__server__SSH_PORT=2222     # unchanged
```
These are applied to `app.ini` on boot by Forgejo's environment-to-ini — no manual app.ini editing, no data migration.

**`nextcloud/.env` (live):** add the new domain (keep both during cutover):
```bash
NEXTCLOUD_TRUSTED_DOMAINS=myserver.local cloud.lab.example.com
TRUSTED_PROXIES=10.89.0.0/24       # unchanged thanks to pinned subnet
APACHE_DISABLE_REWRITE_IP=true     # unchanged
```

**`open-webui/.env` (live):** optional but recommended:
```bash
WEBUI_URL=https://chat.lab.example.com
```

Everything else: no changes.

---

## 6. Cutover runbook (short downtime; single-stack swap)

1. **Pre-flight:** DNS records live and resolving (`dig +short forgejo.lab.example.com`); Porkbun API keys tested; backups taken; `docker compose -f compose.yaml config` renders without errors.
2. **First issue against LE staging:** set `caServer` to staging in `traefik.yml`, then:
   ```
   docker compose -f compose.yaml up -d --remove-orphans   # tears down nginx, starts traefik
   docker logs -f traefik                                  # watch ACME challenge succeed
   ```
   Traefik pulls the wildcard cert; a `curl -k https://forgejo.lab.example.com` from the host should return Forgejo.
3. **Switch to production LE:** comment out `caServer`, `docker compose up -d traefik` (forces re-issuance against production).
4. **Per-service fixes** (see §7).
5. **After a stable week:** delete `nginx/`, restore DNS TTLs, re-enable Porkbun API IP-whitelist if you use it (with the renewal caveat in mind).

**Rollback:** `git checkout compose.yaml && docker compose -f compose.yaml up -d --remove-orphans` — nginx returns with its old config, ports and all. Service env changes (Forgejo/Nextcloud) are harmless to keep while rolling back if you kept `myserver.local` in `NEXTCLOUD_TRUSTED_DOMAINS`.

---

## 7. Post-migration checklist, per service (the "manual steps")

| Service | Action | How |
|---|---|---|
| **Nextcloud** | Trusted domain + HTTPS overwrite | `docker exec -u www-data nextcloud php occ config:system:set trusted_domains 2 --value=cloud.lab.example.com` (the image only honors `NEXTCLOUD_TRUSTED_DOMAINS` on first install — use occ). Then `overwrite.cli.url=https://cloud.lab.example.com`, `overwriteprotocol=https`, `overwritehost=cloud.lab.example.com` via `occ config:system:set`. Desktop/mobile clients re-add the account with the new URL. |
| **Forgejo** | Nothing beyond env change (applied at boot). | Re-check a repo page renders with https links; existing git remotes over SSH (`ssh://git@…:2222/…`) keep working; https remotes change to `https://forgejo.lab.example.com/...`. |
| **Immich** | No server-side config exists or is needed. | Mobile app: log out / re-enter `https://immich.lab.example.com`. |
| **Jellyfin** | Optional: Dashboard → Networking → "Published server URL" (nice for auto-discovery in clients). | Clients re-point to `https://media.lab.example.com`. Playback/websockets need no config. |
| **FreshRSS** | Update stored base URL. | `docker exec freshrss php ./cli/actualize-config.php --default_user <admin> --base_url https://rss.lab.example.com` (or edit `base_url` in `${FRESHRSS_DATA}/config.php`). |
| **Dozzle** | None. `users.yml` auth + websockets work as-is. | Just the new URL. |
| **Open-WebUI** | `WEBUI_URL` env (§5.6); otherwise nothing. | Re-login; existing API keys remain valid. |
| **Bifrost** | None internally (llama link stays plain HTTP on `llama_net` — correct). | External API consumers re-point to `https://bifrost.lab.example.com`. |
| **SeaweedFS S3** | None. SigV4 signs the *host*, so clients automatically re-sign for the new endpoint — no data or ACL migration. | `aws s3 ls --endpoint-url https://s3.lab.example.com`. If any *browser* client uses it, re-set its CORS rules. |
| **llama / postgres / redis / open-terminal** | None. | Internal-only, untouched. |

---

## 8. Risks & gotchas (ranked)

1. **`internal: true` on `nginx_net` vs. ACME** — solved by the second network (§5.1). If you ever drop `internal: true` instead, audit that no backend unexpectedly gains internet access; the two-network split is the safer keep.
2. **Docker/Podman dynamic subnets** — `TRUSTED_PROXIES=10.89.0.0/24` is a *guessed-at-runtime* value today. Recreating `nginx_net` could shift the subnet and break Nextcloud's proxy trust (symptom: CSRF/redirect loops). Pinning the subnet (§5.1) removes this class of failure.
3. **Nextcloud `NEXTCLOUD_TRUSTED_DOMAINS` env is install-time only** — updating the live `.env` alone may look like it worked but not apply to an existing instance. Always confirm with `occ config:system:get trusted_domains`.
4. **Porkbun API IP whitelist vs. dynamic outbound IP** — silent renewal breakage weeks later. Leave the whitelist off or monitor Traefik logs.
5. **Let's Encrypt rate limits** — do the first issuance against the **staging** CA; only flip `caServer` when the DNS-01 path is proven. One wildcard cert = one challenge = minimal rate-limit exposure.
6. **Rootless Podman** — you're already on it (Dozzle socket). The file provider avoids Docker-socket provider quirks entirely. Binding :80/:443 rootless already works in your setup via :80.
7. **HSTS** — deliberately not included by default. Once clients cache `Strict-Transport-Security`, reverting to HTTP (rollback!) gets painful for those clients. Add it as a Traefik middleware later, once the migration is old news.
8. **Client phones/apps hold old URLs** — nothing you can do server-side; keep `myserver.local`-style breakage in mind for household users. If you want zero breakage during transition, Appendix B lets you serve TLS on the *same* legacy ports in parallel.

---

## 9. Effort summary

| Work item | Time |
|---|---|
| Prereqs (DNS, Porkbun API, backups) | ~30 min |
| Traefik files (copy from §5, adjust domain) | ~30 min |
| Env edits (forgejo, nextcloud, open-webui) | ~10 min |
| Cutover + staging→production issuance | ~30 min |
| Per-service fixes + app re-logins | ~1 h |
| Verification pass (§7 checklist, all 9 endpoints) | ~1 h |
| **Total** | **~3–5 h** |

---

## Appendix A — Option B: keep nginx, automate certs with acme.sh

If you'd rather not change proxies: run [`acme.sh`](https://github.com/acmesh-official/acme.sh) (native Porkbun support, `--dns dns_porkbun`) as a small sidecar or host cron:

```bash
PORKBUN_API_KEY=… PORKBUN_SECRET_API_KEY=… \
acme.sh --issue --dns dns_porkbun -d lab.example.com -d '*.lab.example.com'
# install into nginx's volume, then: docker exec nginx nginx -s reload
```

Then add to every `server` block in `nginx.conf`:

```nginx
listen 3000 ssl;  # …and so on for each port
ssl_certificate     /etc/nginx/certs/fullchain.pem;
ssl_certificate_key /etc/nginx/certs/privkey.pem;
ssl_certificate     …; http2 on;
```

Downsides: two ACME clients' worth of moving parts (renewal timer, reload hook, cert volume), Nextcloud stays plaintext on :80 unless you also move it, and every future service needs the same boilerplate. Viable, but strictly more maintenance than §5.

## Appendix B — Transitional hybrid: TLS on the *same* legacy ports

Because the wildcard covers every subdomain, Traefik can additionally expose each service on its **current host port with TLS**, so existing clients only change `http→https` (same port) while you migrate them to subdomains at leisure. Add per-port entryPoints in `traefik.yml` (`address: ":3000"`, etc.) and per-port routers with `rule: "HostSNI(`*`)"` + `tls: true` + the same backend service. Retire them one by one after the household has moved to subdomains. (Nextcloud's :80 is the exception — port 80 is the redirect entrypoint; give it e.g. `:7955`-style treatment or just migrate it first.)
