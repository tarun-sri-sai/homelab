# Software Architecture Document — Homelab

*Status: reflects the repository as of 2026-11-30. All architecture rules stated here were confirmed with the operator.*

## 1. Overview

Homelab is a single-host, self-hosted service stack declared as a modular Docker Compose
project and run on **rootless Podman** (unprivileged user, UID 1000). It comprises 19
services across 12 directories:

- **Edge gateway** — Traefik terminates all user-facing traffic and is the only component
  that publishes host ports.
- **Application services** — Immich (photos), FreshRSS (RSS), Jellyfin (media), Forgejo
  (git hosting), Nextcloud (file sync), qBittorrent, Dozzle (container logs).
- **Data services** — one shared PostgreSQL cluster (per-application databases), one shared
  Valkey (Redis-compatible) instance, and a SeaweedFS cluster providing an S3 endpoint.
- **AI/LLM subsystem** — a llama.cpp inference server behind the Bifrost LLM gateway, in
  front of Open WebUI with its `open-terminal` code-execution sidecar; Immich's machine
  learning service shares the same NVIDIA GPU.

The architecture is defined by a small set of explicit, least-privilege rules
(Section 10) rather than by implicit conventions: every service declares exactly the
networks, volumes, and environment it needs, and nothing else.

## 2. Scope and Non-Goals

- This document describes architecture only. CI/CD, backup, and monitoring/alerting
  tooling are **intentionally absent** from the repository and are out of scope here.
- Deployment target is a single host. No cluster scheduler (Swarm/Kubernetes), no IaC
  beyond Compose files.
- The deployment flow is manual and git-based: pull the repository, provide the
  per-service environment files, then `docker compose up -d`. Image versions are pinned
  in the compose files; upgrades are performed by bumping tags.

## 3. Repository and Composition Model

The stack is assembled with the Compose `include` mechanism. Each service directory is
self-contained and owns its `compose.include.yaml` plus any auxiliary configuration
(e.g. `llama/router.ini`, `postgres/init/*.sh`, `dozzle/users.yml.example`).

```text
compose.yaml  (name: homelab)
└── traefik/compose.include.yaml
    ├── immich/…      → includes redis/…, postgres/…
    ├── freshrss/…    → (joins postgres_net; see deviation in §3.1)
    ├── dozzle/…
    ├── seaweedfs/…
    ├── open-webui/…  → includes bifrost/… → includes llama/…
    ├── jellyfin/…
    ├── forgejo/…     → includes postgres/…
    ├── nextcloud/…   → includes postgres/…, redis/…
    └── qbittorrent/…
```

Composition rules:

- **Dependency inclusion.** A service that depends on a shared backend includes that
  backend's file (immich → redis + postgres; forgejo/nextcloud → postgres;
  open-webui → bifrost → llama). Repeated includes of the same file are merged/deduped
  by Compose into a single project definition.
- **Edge inclusion.** The root `compose.yaml` includes only Traefik; Traefik's file
  includes every user-facing service. Composing from the repository root therefore
  materializes the full stack in one project named `homelab`.
- **Project name.** The project name is pinned to `homelab` via the top-level `name:`
  attribute in `compose.yaml`. This is required because Traefik router labels reference
  the concrete network name `homelab_traefik_net`; the pin keeps routing intact
  independently of the checkout directory name.
- **Ordering.** `depends_on` expresses startup ordering only; no custom healthchecks are
  defined (Immich services explicitly enable the images' built-in defaults via
  `healthcheck.disable: false`).

### 3.1 Known deviation

`freshrss/compose.include.yaml` joins `postgres_net` but does not include
`postgres/compose.include.yaml`. It currently resolves only because Immich and Nextcloud
pull Postgres into the merged project. This contradicts the dependency-inclusion rule
above (the same class of issue was fixed for Nextcloud/Redis).

## 4. Component Inventory

| Service | Image (pinned) | Purpose | User exposure | Storage |
|---|---|---|---|---|
| traefik | `library/traefik:v3.8.0` | Reverse proxy, TLS termination, service discovery via container labels | `traefik.<domain>` (dashboard), ports 80/443/2222 | ACME state + plugins (binds) |
| immich-server | `immich-app/immich-server:v3.1.0` | Photo library backend | `photos.<domain>` | Uploads (bind) |
| immich-machine-learning | `immich-app/immich-machine-learning:v3.1.0-cuda` | ML inference (GPU) | — | Model cache (named volume) |
| freshrss | `freshrss/freshrss:1.30.4-alpine` | RSS reader | `rss.<domain>` | Data + extensions (binds) |
| dozzle | `amir20/dozzle:v11.1.0-alpine` | Container log viewer | `logs.<domain>` | `users.yml` (bind) |
| seaweedfs-master/volume/filer/s3 | `chrislusf/seaweedfs:4.42` | S3-compatible object storage cluster | `s3.<domain>` (S3 gateway only) | Per-component data (binds) |
| open-webui | `open-webui/open-webui:0.12.4` | Chat UI for LLM backends | `chat.<domain>` | App data (bind) |
| open-terminal | `open-webui/open-terminal:0.14.0` | Sandboxed tool execution for Open WebUI (`no-new-privileges`) | — | — |
| bifrost | `maximhq/bifrost:v2.5.1-amd64` | LLM gateway in front of llama-server | `llm.<domain>` | Gateway data (bind) |
| llama-server | `ggml-org/llama.cpp:server-cuda13-b11669` | Local LLM inference (GPU) | — | Models (bind), `router.ini` (read-only bind) |
| jellyfin | `jellyfin/jellyfin:12.1.20260915-…` | Media server | `media.<domain>` | Config (bind), cache (named volume), media (read-only bind) |
| forgejo | `forgejo/forgejo:17.0.2` | Git hosting | `git.<domain>` + SSH via Traefik | Data (bind) |
| nextcloud | `library/nextcloud:35.0.2-apache` | File sync & share | `drive.<domain>` | Web root (bind) |
| qbittorrent | `linuxserver/qbittorrent:5.2.4` | Torrent client | `torrent.<domain>` (WebUI only) | Config + downloads (binds) |
| postgres | `tensorchord/vchord-postgres:pg18-v1.1.1` | Shared PostgreSQL 18 with VectorChord | — | Data (bind), init scripts (bind) |
| redis | `valkey/valkey:9.1.1` | Shared cache/queue (no persistence) | — | — |

## 5. Edge and Routing

Traefik v3.8 runs with the Docker provider pointed at the **rootless Podman socket**
(`/run/user/1000/podman/podman.sock`, mounted read-only) and discovers backends from
container labels. It publishes the stack's only host ports:

- `:80` — HTTP entrypoint `web`; everything is redirected to HTTPS.
- `:443` — HTTPS entrypoint `websecure`; TLS is enabled for all routers with the
  `letsencrypt` certificate resolver.
- `:2222` — raw TCP entrypoint `ssh`, used solely for Forgejo git SSH
  (`HostSNI(*)` TCP router → forgejo:22).

**TLS certificates** are obtained from Let's Encrypt using a **DNS-01 challenge via the
Porkbun provider** (30 s delay before check), stored in `/letsencrypt/acme.json`
(bind-mounted host path). A single **wildcard certificate** covers `*.<domain>`, so
adding a service requires no certificate changes — only a router label.

**Routing table** (all subdomains under `${DOMAIN}`):

| Host | Backend | Port |
|---|---|---|
| `traefik.` | Traefik dashboard (`api@internal`) | — |
| `photos.` | immich-server | 2283 |
| `rss.` | freshrss | 80 |
| `logs.` | dozzle | 8080 |
| `s3.` | seaweedfs-s3 | 8333 |
| `chat.` | open-webui | 8080 |
| `llm.` | bifrost | 8080 |
| `media.` | jellyfin | 8096 |
| `git.` | forgejo (HTTP) | 3000 |
| `git.` SSH | forgejo (TCP, entrypoint `ssh`) | 22 |
| `drive.` | nextcloud | 80 |
| `torrent.` | qbittorrent | 8080 |

Conventions: every user-facing service sets `traefik.enable=true` and pins
`traefik.docker.network=homelab_traefik_net` so Traefik reaches it over the edge
network; services that must never be exposed (llama-server, immich-machine-learning)
explicitly set `traefik.enable=false`. There is no central authentication middleware;
authentication is each application's own responsibility (e.g. Dozzle's simple auth from
`users.yml`, with its setup wizard disabled).

## 6. Network Architecture

Networks are the stack's access-control mechanism. They are created deliberately to
represent **which service a service needs to talk to**, and every network is
`internal: true` (no outbound internet) unless it exists to grant egress.

1. **Provider networks** — named after the backend service that owns them. Consumers
   join the provider's network to reach it: `postgres_net`, `redis_net`, `llama_net`.
2. **Cohort networks** — for services defined in the same compose file that must talk to
   each other, named after the service directory: `immich_net` (server ↔ ML),
   `seaweedfs_net` (master/volume/filer/s3), `open-terminal_net` (open-webui ↔ sandbox).
3. **Edge network** — `traefik_net` (internal). Any service that must be user-reachable
   joins it. It does not follow the "backend provider" naming policy but serves the
   semantic purpose that members *need Traefik* to serve users.
4. **Egress networks** — the only non-internal networks. If a service needs outbound
   internet, it gets its own network with that privilege (`internal` unset):
   `acme_net` (Traefik: ACME/DNS), `freshrss_net` (feed fetching),
   `immich-machine-learning_net` (model downloads), `open-webui_net` (external LLM/API
   egress). `bifrost_net` links open-webui to its LLM gateway and, being non-internal,
   also carries egress for its members.

Default posture is **deny by isolation**: services share no network beyond those they
explicitly join, and networks with no egress cannot reach the internet.

| Network | internal | Members |
|---|---|---|
| `traefik_net` | yes | traefik, immich-server, freshrss, dozzle, seaweedfs-s3, open-webui, bifrost, jellyfin, forgejo, nextcloud, qbittorrent |
| `postgres_net` | yes | postgres, immich-server, freshrss, forgejo, nextcloud |
| `redis_net` | yes | redis, immich-server, nextcloud |
| `immich_net` | yes | immich-server, immich-machine-learning |
| `immich-machine-learning_net` | **no** | immich-machine-learning |
| `seaweedfs_net` | yes | seaweedfs-master, -volume, -filer, -s3 |
| `llama_net` | yes | llama-server, bifrost |
| `bifrost_net` | **no** | bifrost, open-webui |
| `open-terminal_net` | yes | open-webui, open-terminal |
| `open-webui_net` | **no** | open-webui |
| `freshrss_net` | **no** | freshrss |
| `acme_net` | **no** | traefik |

Services with no egress network (immich-server, jellyfin, forgejo, nextcloud,
qbittorrent, redis, seaweedfs core, llama-server) are intentionally internet-isolated.

## 7. Data Architecture

**PostgreSQL (shared, multi-tenant).** A single PostgreSQL 18 cluster (VectorChord
build, 128 MB shared memory) hosts one database and role per application. Provisioning
happens through numbered init scripts bind-mounted into `/docker-entrypoint-initdb.d`
(`01-immich` … `04-freshrss`), which create users/databases from each application's
`*_DB_*` environment variables on **first initialization** of the data directory only.
The Immich database additionally enables the `vchord` and `earthdistance` extensions.
Because each service directory has its own `.env`, the credentials a container uses to
connect live in that service's `.env`, while the Postgres container's `.env` carries the
same variables so the init scripts can provision them.

**Valkey (shared, non-persistent).** A single Redis-compatible instance on `redis_net`
consumed by Immich (queues/communication) and Nextcloud (caching). It holds no volumes —
it is treated as ephemeral.

**SeaweedFS (object storage).** A four-component cluster (master, volume, filer with
`-encryptVolumeData`, S3 gateway) communicating over the internal `seaweedfs_net`, with
per-component data directories on the host. Only the S3 gateway is user-exposed, at
`s3.<domain>`. **Rule:** no in-stack service joins `seaweedfs_net`; if a service ever
needs object storage, it accesses SeaweedFS through its user-facing network (the public
S3 endpoint), not through Compose networks.

**Storage classes.**

- *Named volumes* (Compose-managed, disposable caches): `immich-model-cache`,
  `jellyfin-cache`.
- *Bind mounts via environment variables* (host paths supplied per service `.env`):
  all persistent application data — Immich uploads, FreshRSS data/extensions,
  SeaweedFS components, Open WebUI, Bifrost, Forgejo, Nextcloud, qBittorrent,
  Jellyfin config/media, Traefik ACME state/plugins, Postgres data.
- *Read-only system mounts*: `/etc/localtime` (Immich), the Podman socket (Traefik,
  Dozzle), media libraries (Jellyfin), and checked-in config templates such as
  `llama/router.ini`.

## 8. AI / LLM Subsystem

```text
user ─▶ Traefik ─▶ chat.<domain>   open-webui ── open-terminal (sandbox)
                        │ (internal bifrost_net)
                        ▼
user ─▶ Traefik ─▶ llm.<domain>   bifrost ── llama_net ──▶ llama-server (GPU)
```

- **llama-server** (llama.cpp CUDA build) reserves NVIDIA device 0 and loads models from
  a host directory (`${MODELS_PATH}`). Its committed `router.ini` preset defines one
  model (Gemma-4-E4B-Uncensored, Q4_K_M) with a 49152-token context, 18432-token
  prediction budget, quantized KV cache (K `q8_0`, V `q4_0`), jinja chat templating, no
  multimodal projector, and an idle unload after 3600 s. It has no egress and is not
  exposed to Traefik.
- **bifrost** is the LLM gateway; open-webui reaches it over `bifrost_net`, and it is
  also user-exposed at `llm.<domain>` for direct gateway use.
- **open-webui** (chat UI) uses `open-terminal` — a hardened (`no-new-privileges`)
  sidecar on an internal network — for tool/code execution, and `open-webui_net` for
  external API egress.
- **immich-machine-learning** (CUDA build) shares the same NVIDIA device 0 with
  llama-server; GPU capacity is deliberately shared between the two AI workloads.
  It downloads models through its egress network into the `immich-model-cache` volume.

## 9. Configuration and Secrets

- **Per-service environment files.** Every service declares `env_file: .env`, resolved
  relative to its own directory (consistent with Compose `include` path semantics, as
  used for `postgres/init`). There is no root `.env`; each service directory carries the
  secrets and host paths it needs. All `.env*` files are untracked.
- **Host-agnostic compose files.** Absolute host paths appear only as `${VAR}`
  placeholders (e.g. `${UPLOAD_LOCATION}`, `${POSTGRES_DATA}`, `${TRAEFIK_ACME_DATA}`),
  so the tracked compose files contain no machine-specific values.
- **Example-file convention.** Any tracked `*.example` file is a template for a real
  file that the operator must create alongside it, following
  `${filename%.example}` (e.g. `dozzle/users.yml.example` → `dozzle/users.yml`,
  which Dozzle mounts for simple authentication).
- **Variable interpolation** (router hostnames, bind paths) is resolved from the
  environment of the compose invocation; `.env` files are the canonical source.
- `compose.rendered.yaml` (fully rendered model) is a generated local artifact and is
  git-ignored.

## 10. Architectural Rules (Summary)

1. **Edge-only ingress.** Only Traefik publishes host ports (80/443/2222). All user
   traffic is HTTPS on `<subdomain>.<domain>` under a Let's Encrypt wildcard
   certificate (Porkbun DNS-01); HTTP is redirected. Applications own their
   authentication.
2. **Least-privilege networks.** Networks exist to express required communication.
   Provider networks (`postgres_net`, `redis_net`, `llama_net`), directory cohort
   networks (`immich_net`, `seaweedfs_net`, `open-terminal_net`), the edge network
   (`traefik_net`), and nothing else. Services share only the networks they explicitly
   join.
3. **Explicit egress.** Networks are `internal` (no internet) by default; internet
   access is a per-service privilege granted via a dedicated non-internal network.
   Services without one are fully isolated from the internet by design.
4. **Dependency inclusion.** Services include the compose files of the backends they
   depend on; Traefik includes every user-facing service; the root composes the stack
   through Traefik.
5. **Single shared data services.** One PostgreSQL cluster with per-app databases
   (provisioned by numbered init scripts on first run) and one ephemeral Valkey serve
   all consumers. Object storage is centralized in SeaweedFS and consumed via its
   public endpoint, never via internal networks.
6. **Shared single GPU.** llama-server and immich-machine-learning intentionally
   reserve the same NVIDIA device 0.
7. **Configuration per service directory.** Untracked per-service `.env` files hold all
   secrets and host paths; tracked files stay host-agnostic; every tracked `*.example`
   must have its real counterpart created by the operator.
8. **Stability conventions.** All images are version-pinned; all services use
   `restart: always` and fixed hostnames; the Compose project name is pinned
   (`name: homelab`); deployment is manual (`git pull` + `compose up -d`).
