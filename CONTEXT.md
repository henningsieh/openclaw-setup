# OpenClaw Instance Context — Shelldon Native Setup

This is the full reference for the native Shelldon OpenClaw instance. `AGENTS.md`
is the short, always-loaded routing and safety guide; reach this document when a
task enters one of the branches listed there. Keep this file as the detailed
source of truth rather than duplicating it in `AGENTS.md`.

## Vault Credential Access

The credential-access context governs how OpenClaw agents obtain credentials held in the owner's self-hosted Vaultwarden password vault.

### Language

**Vault Access Broker**:
The native OpenClaw capability through which an authorized agent retrieves a narrowly defined credential response from Vaultwarden.
_Avoid_: vault integration, secret manager

**Personal Vault Identity**:
The owner's existing Vaultwarden account, whose complete password vault is available to the Vault Access Broker.
_Avoid_: service account, dedicated agent account

**Authorized Agent**:
An OpenClaw agent explicitly permitted by the owner to use the Vault Access Broker. Shelldon and Kalle Kief are currently authorized.
_Avoid_: default agent, trusted agent

**Credential Response**:
One intentionally limited username-and-password pair from a Vault Item.
_Avoid_: password-only response, full vault item, item JSON, named field

**Use-only Credential Response**:
A Credential Response supplied for an Authorized Agent to complete a downstream login, not to disclose in a chat reply.
_Avoid_: credential disclosure, password sharing

**Retrieval Approval**:
The owner's explicit approval required for each Vault Access Broker request.
_Avoid_: standing approval, automatic retrieval

**Interactive Verified-Owner Turn**:
A user-initiated Shelldon turn with a verified owner requester. It excludes scheduled, background, delegated, and unverified turns.
_Avoid_: automation, anonymous turn

**Encrypted Bootstrap Credential Set**:
The Vaultwarden API credentials and master password supplied to the Gateway as systemd encrypted credentials, not as OpenClaw configuration or environment variables.
_Avoid_: environment variables, gateway config secrets

**Vault Item**:
A named record in the Personal Vault Identity that supplies a Credential Response.
_Avoid_: secret, credential

**Lookup Fallback**:
A Vault Item search that prefers an exact name and otherwise succeeds only when the legacy search yields exactly one result.
_Avoid_: first-result selection, exact-only lookup

**Legacy Vaultwarden API Key**:
The API key and paired client secret retained from the retired Docker deployment for native-gateway Vaultwarden authentication.
_Avoid_: rotated API key, new API key

**Local Plugin Source**:
The locally tracked, credential-free source and tests for the Vault Access Broker, installed into OpenClaw as a packed local plugin artifact.
_Avoid_: Docker-era plugin, unmanaged runtime patch

**Pinned Vault Access Runtime**:
The exact tested versions of the Vault Access Broker and Bitwarden CLI dependency, updated only through deliberate maintenance.
_Avoid_: floating latest, automatic upgrade

Read the ADRs under `docs/adr/` before changing this feature.

> This is the setup hand-off document for the native Shelldon instance. It lives in
> the tracked setup repository at `/home/shelldon/.openclaw/CONTEXT.md`; the short
> always-loaded routing and safety guide is `/home/shelldon/.openclaw/AGENTS.md`.
>
> **Documentation rule for all OpenClaw documentation page URLs:** append
> `.md` to the URL to fetch clean Markdown. For example,
> `https://docs.openclaw.ai/cli/status.md`. This applies to every docs page link;
> index files such as `llms.txt` are already Markdown indexes.

Native install, September 2026, replacing the previous Docker-based deployment.
It began clean, then selectively restored the native workspace identity, channels,
automations, and wiki. The complete Docker-era state remains preserved as backup.

## Overview

| Item | Value |
|---|---|
| Host | `ubuntu-8gb-nbg` (<host-ip>, Hetzner nbg1) |
| OpenClaw version | 2026.12.23 (`f21b3e0`) |
| Runtime | Native Node.js v24 (system `/usr/bin/node`), **not** Docker |
| Service user | `shelldon` (uid 1000) — gateway never runs as root |
| Public URL | `https://<gateway-host>/` |
| Gateway bind / port | `lan` (0.0.0.0) / `18789` |
| Agent name | Shelldon |

## Official documentation

Official OpenClaw index and reference pages, ordered to match how they're used
below (onboarding → providers → gateway/secrets → channels → automation →
concepts → security). Every OpenClaw docs page link carries `.md` per the rule
above; only the `llms.txt` index is exempt.

- **Documentation index (agents):** https://docs.openclaw.ai/llms.txt
- **CLI reference:** https://docs.openclaw.ai/cli.md
- **Onboarding (CLI):** https://docs.openclaw.ai/start/wizard.md
- **CLI setup reference:** https://docs.openclaw.ai/start/wizard-cli-reference.md
- **`openclaw status`:** https://docs.openclaw.ai/cli/status.md
- **Backup:** https://docs.openclaw.ai/cli/backup.md

**Models and provider auth**
  - https://docs.openclaw.ai/cli/models.md
  - https://docs.openclaw.ai/concepts/models.md
  - https://docs.openclaw.ai/concepts/model-providers.md
  - https://docs.openclaw.ai/concepts/model-providers/official-provider-plugins.md
  - https://docs.openclaw.ai/gateway/config-agents/models.md
  - https://docs.openclaw.ai/providers/openai/setup.md
  - https://docs.openclaw.ai/providers/opencode-go.md
  - https://docs.openclaw.ai/plugins/codex-harness.md

**Gateway configuration & secrets**
  - https://docs.openclaw.ai/gateway/configuration-reference.md
  - https://docs.openclaw.ai/plugins/manage-plugins.md
  - https://docs.openclaw.ai/gateway/config-secrets-env.md
  - https://docs.openclaw.ai/gateway/secrets.md
  - https://docs.openclaw.ai/gateway/secrets/secretref-contract.md
  - https://docs.openclaw.ai/cli/secrets.md

**Channels**
  - Overview: https://docs.openclaw.ai/channels.md
  - Discord — setup: https://docs.openclaw.ai/channels/discord/setup.md
  - Discord — access control: https://docs.openclaw.ai/channels/discord/access-control.md
  - Discord — troubleshooting: https://docs.openclaw.ai/channels/discord/troubleshooting.md
  - Telegram — setup: https://docs.openclaw.ai/channels/telegram/setup.md
  - Telegram — access control: https://docs.openclaw.ai/channels/telegram/access-control.md
  - Telegram — troubleshooting: https://docs.openclaw.ai/channels/telegram/troubleshooting.md
  - Pairing / access control: https://docs.openclaw.ai/channels/pairing.md

**Cron / automations**
  - https://docs.openclaw.ai/cli/cron.md
  - https://docs.openclaw.ai/automation/cron-jobs.md
  - https://docs.openclaw.ai/automation/cron-jobs/managing-jobs.md

**Concepts**
  - User/profile model: https://docs.openclaw.ai/concepts/user-model.md
  - Memory: https://docs.openclaw.ai/concepts/memory.md
  - Builtin memory engine: https://docs.openclaw.ai/concepts/memory-builtin.md

**Web tools**
  - https://docs.openclaw.ai/tools/web.md
  - https://docs.openclaw.ai/tools/duckduckgo-search.md

**Control UI**
  - https://docs.openclaw.ai/web/control-ui.md
  - https://docs.openclaw.ai/web/control-ui/sessions-and-sidebar.md

**Security**
  - https://docs.openclaw.ai/gateway/security.md
  - https://docs.openclaw.ai/gateway/security/secrets-and-storage.md

## OpenCode Go subscription documentation

OpenCode's official documentation for the Go subscription, including its model
catalog, usage limits, and privacy policies:

- https://opencode.ai/docs/en/go.md

When a local command and a remembered procedure disagree, check the docs for
OpenClaw `2026.12.23` behavior and verify with `openclaw <command> --help` as the
installed CLI is authoritative for this host.

## Layout (all owned by `shelldon`)

- `~/.openclaw/.env` — the **single** environment-secrets file (mode `600`, gitignored).
  Holds `HCLOUD_TOKEN`, `COOLIFY_API_TOKEN`, `OPENROUTER_API_KEY`, `GEMINI_API_KEY`,
  `GROCY_API_KEY`, `IMMICH_API_KEY`, `IMMICH_ADMIN_API_KEY`. The gateway loads it
  into the process environment at startup; config strings reference it as `${VAR}`.
  Never create a second plaintext location for an environment secret!
- `~/.openclaw/openclaw.json` — tracked main config (mode `600`); credential fields
  use `${VAR}` references resolved from the ignored `.env` at gateway startup.
- `~/.openclaw/workspace/` — agent workspace: restored `IDENTITY.md` + `USER.md`,
  fresh-install `SOUL.md`, compact wiki-routing `MEMORY.md`, avatar at
  `avatars/shelldon.png`; `BOOTSTRAP.md` is deleted
- `~/.openclaw/agents/shelldon/` — agent state, incl. `agent/openclaw-agent.sqlite` (provider credentials)
  and the ignored `agent/codex-home/` (Codex app-server runtime state).
- `~/.npm-global/` — npm global prefix; CLI at `~/.npm-global/bin/openclaw`
- `/etc/systemd/system/openclaw-gateway.service` — system-managed unit that runs as `shelldon`
- `~/.openclaw/.git/` — setup-history repository; GitHub remote is `origin`, with native work on branch `native-setup` and the Docker-era setup on `main`

## Service management (as `shelldon`)

```bash
systemctl status openclaw-gateway.service
curl --fail --silent --output /dev/null http://127.0.0.1:18789/
sudo journalctl -u openclaw-gateway.service --follow
```

- The system manager owns the gateway unit, but `User=shelldon` keeps the
  gateway process unprivileged. This is required for systemd 255 to decrypt the
  Encrypted Bootstrap Credential Set; see ADR 0004.
- Self-restart and temp lifecycle are governed by ADR 0005. The rules:
  - Agent turns must NEVER run `sudo systemctl stop/restart` directly: the
    blocking client deadlocks against the gateway's shutdown drain (which
    waits on the requesting run) until the 330s timeout SIGKILLs everything,
    and explicit `stop` disables auto-restart by design. `openclaw gateway
    restart` refuses system-scope units and is not an alternative.
  - The only agent self-restart command is the detached wrapper
    `~/.local/bin/openclaw-gateway-restart-detached` (returns in ms; the
    requesting session drops by design and recovery is verified in a new
    turn).
  - `openclaw-gateway-watchdog.timer` (user scope, every 3 min) restarts an
    `inactive`/`failed` gateway, skips transitions in flight, and respects
    the `~/.openclaw/.maintenance` guard for intentional downtime.
  - `/etc/systemd/system/openclaw-gateway.service.d/30-tmp-clean.conf`
    wipes `~/.openclaw/tmp` via `ExecStartPre` on every boot (root-owned,
    installed once by the owner); no sweeper scripts or timers.
  - ⚠️ HIGH PRIORITY (outages 2026-10-08, twice): `~/.openclaw/tmp/openclaw-<uid>/`
    holds the live gateway state-ownership locks (`state.*.lock`,
    `gateway.state.lock`). Deleting it under a running gateway orphans its
    lock FDs (`(deleted)`), and EVERY state read/write fails with
    "state ownership ... could not be verified" until restart — Discord,
    Telegram, Control UI and all automations go dark. Disk cleanups must
    NEVER touch `tmp/openclaw-*/`; only `playwright-transform-cache-*`,
    `tsx-*`, stale `plugin-captures/` and `/tmp/openclaw-plugin-build-*`
    are safe targets. Never approve an agent-proposed `rm -rf` of tmp
    without this exclusion.
- Implementation components (all shelldon-owned except the drop-in above):
  - `~/.local/bin/openclaw-gateway-restart-detached` — the agent
    self-restart command.
  - `~/.local/bin/openclaw-gateway-watchdog` + user units
    `~/.config/systemd/user/openclaw-gateway-watchdog.{service,timer}` —
    checks every 3 min, restarts an `inactive`/`failed` gateway, skips
    transitions in flight. Timer active; verify with
    `systemctl --user list-timers | grep openclaw`.
  - Operations: pause the watchdog for intentional downtime with
    `touch ~/.openclaw/.maintenance` (the alias `.maintainance` is honored
    too). Full removal, if ever wanted: `systemctl --user disable --now
    openclaw-gateway-watchdog.timer` plus deleting the files above.
- Updates: use the tracked `scripts/gateway-update.sh` lifecycle (`plan`,
  `start`, `status`, `finish`), governed by `docs/runbooks/gateway-update.md`
  and ADR 0005. The system-scope unit still requires explicit service control;
  the script performs it in one detached session, including the Vault Access
  Broker rebuild and stopped-gateway final Doctor. Private run receipts live
  under ignored `logs/gateway-updates/`. Automatic verification leaves the run
  awaiting owner UI confirmation; `finish` removes only its own guard and
  confirms watchdog recovery. External Pi monitors through startup; no ETA
  is guaranteed. Never query OpenClaw databases or perform inline agent
  stop/restart. Upstream: `install/updating.md`.
- Persistence across logouts: `loginctl enable-linger shelldon` remains enabled
  for user-owned OpenClaw state, though the gateway itself no longer depends on
  the user manager.

## Identity

- `IDENTITY.md` — Shelldon crab persona.
- `USER.md`, except `## Professional Background` was replaced with a pointer to
  `https://henningsieh.de` — keeps the file at ~3.2 KB, under the 4,000-char
  session budget.
- `SOUL.md`: kept from the fresh install (untouched).
- `BOOTSTRAP.md`: deleted.
- Avatar: `workspace/avatars/shelldon.png` (restored from backup, renamed),
  wired as `agents.entries.shelldon.identity.avatar`.

## Config notes

- Gateway auth: `gateway.auth.mode: token`, with `${OPENCLAW_GATEWAY_TOKEN}` in
  `openclaw.json`. The gateway resolves the reference from the ignored mode-`600`
  `.env` at startup; its value must never enter Git. Telegram, Discord, and
  llama.cpp credential fields likewise use `${VAR}` references. The tracked config
  and retained snapshots contain references only, never credential values.
- `gateway.trustedProxies`: `["127.0.0.1", "::1", "172.25.0.20"]` (history: dynamic `.3` → `.4` on 2026-10-09 → `.2` on 2026-10-10; static `.20` since 2026-10-10 root-agent network fix) — the new gateway
  requires the reverse-proxy IP listed narrowly (a `/24` range is rejected with
  `403 proxy_attribution_required`).
- `gateway.controlUi.allowedOrigins`: `["https://<gateway-host>"]`.
- Shared and per-agent model defaults, thinking levels and fallbacks have one
  source of truth in `openclaw.json`: `agents.defaults.model`,
  `agents.defaults.thinkingDefault` and `agents.entries.<id>`. A missing
  per-agent setting inherits its shared default. Existing session selections
  may override those defaults.
- The Control UI's `+` New Session flow independently remembers the latest model
  choice per Gateway user/agent. It may preselect a previously selected model;
  select `opencode-go/deepseek-v4.1-flash` explicitly if needed.

## Memory and wiki migration

- The bundled `memory-wiki` plugin is enabled in bridge mode with its native vault
  at `~/.openclaw/wiki/main`. The legacy wiki has been restored there, excluding
  its old compiled cache and `log.jsonl`; native compilation rebuilt the current
  derived state.
- QMD was the Docker-era memory backend. It was removed from current OpenClaw and
  must not be restored: no `memory.backend: "qmd"` configuration, QMD CLI/indexes,
  GGUF model cache, session exports, or periodic QMD embedding cron were migrated.
- Dreaming was removed after stable `2026.12.15` and beta `2026.12.18-beta.1`.
  The 2026.12.23 startup migration removed its config key, managed automation,
  and machine state. `DREAMS.md` and `memory/dreaming/` reports remain as
  historical files; do not recreate a Dreaming automation or expect new runs.
- Native `memory-core` is the supported memory engine. Keep keyword/wiki retrieval
  as the baseline; choose a supported embedding provider separately if semantic
  recall is wanted later. Do not treat the retired QMD configuration as a migration
  template.

## Repository tracking

The local repository is `/home/shelldon/.openclaw/`. It tracks setup/configuration
artifacts only — not runtime state or credentials.

Tracked setup artifacts:

- `.gitignore`
- `openclaw.json`, `openclaw.json.last-good`, and `openclaw.json.pre-update`
  (credential fields use `${VAR}` references only; the routing identifiers
  stay real because these are the running instance's configuration)
- `docs/`, `scripts/`, `tests/`, maintained plugin source and Git tooling
- agent definitions (`AGENTS.md`, `IDENTITY.md`, `SOUL.md`, avatars), explicitly
  selected setup/automation source under `workspace/`, and skill source under
  `skills/`, `workspace*/skills/`, `workspace*/.agents/skills/`, and
  `agents/*/agent/workshop-skills/`

Ignored deliberately:

- automatic `openclaw.json.bak*` backups, which may retain pre-migration plaintext
  credentials
- agent SQLite stores, sessions, browser data, runtime state, logs, caches, locks,
  temporary files, media, migration data, the Codex app-server home under
  `/agents/*/codex-home/`, the regenerable `/npm/` plugin sandbox, and generated
  absolute symlinks under `/plugin-skills/`
- `config-journal-fingerprint.key`
- workspace content by default, including every agent's `USER.md`, `MEMORY.md`,
  daily notes, dreams, personal projects, task lists, reports, media and databases;
  only the source exceptions above are tracked, including for future workspaces
- generated shell completions, update reports, backup archives, sandboxes,
  credentials and `.env` backup variants
- `workspace-mail-reader/`, which is a separate local repository and must not
  become an embedded gitlink in this setup repository
- `agents/*/agent/workshop-skills/.archive/` — per-skill undo snapshots of
  earlier versions, not skill source

The root `.gitignore` is an allowlist: new top-level paths stay private until
explicitly admitted as setup source. When a tracked path becomes private, remove
only its index entry (`git rm --cached`), preserving the working file. This does
not erase that file from older commits.

Current maintenance stays local: commit reviewed setup changes, but do not push
without a separate owner request. Keep live credentials and runtime state out of
Git; inspect `git status` and the staged diff before each commit.

### Public-repository identifier policy

The repository is public, so the tracked documentation uses role placeholders
instead of live identifiers: `<host-ip>`, `<gateway-host>`, `<immich-host>`,
`<coolify-host>`, `<apps-host>`, `<grow-app-host>`, `<discord-guild-id>`,
`<discord-channel-id>`, `<discord-user-id>`, `<telegram-chat-id>`,
`<owner-email>`, `<contact-email>`. Tracked scripts take their endpoint from the
environment (`IMMICH_API_BASE`, `COOLIFY_API_BASE`, `GATEWAY_PUBLIC_URL`), whose
values live in the gitignored `~/.openclaw/.env`. The live configuration keeps
the real routing values because the gateway reads it from disk.

The history was rewritten on 2026-10-20 (`git filter-repo`) to purge the
memory corpus, `workspace/USER.md`, and every historical identifier; **every
branch** was force-pushed afterwards (`main` and the Docker-era branches
included). A pre-rewrite backup bundle lives outside the repository at
`/home/shelldon/openclaw-setup-pre-purge-2026-10-20.bundle`. The only
identifiers that remain in the public repository are the routing values inside
`openclaw.json` and its snapshots, because that file is the running
instance's configuration and the Discord guild and channel ids are structural
object keys that cannot be templated.

## Deferred re-setup: Clawfred

The Discord and Telegram channels are fully restored, validated, and connected.
Discord is restricted to the configured allowlist of four channels and the owner;
Telegram uses its restored allowlist. The current default agent is `shelldon`.

### Completed cultivation agent

The `kalle-kief` agent is implemented and working. It uses an isolated
workspace/session store and `opencode-go/qwen3.8-flash`; its auth check passes
with no missing providers. Its per-agent memory search enables session indexing
(`experimental.sessionMemory: true`, sources `memory` and `sessions`); `memory`,
`wiki`, `all`, and `sessions` corpus searches were verified for Kalle. A real
cultivation turn respected the 1.3–1.4 mS/cm
no-runoff EC ceiling. A Discord round-trip succeeded for channel
`<discord-channel-id>`, routing to `kalle-kief` and returning
`CULTIVATION_DISCORD_OK`. Existing Shelldon Discord/Telegram routing remains
intact.

When Clawfred is deliberately restored, recreate the complete agent as a native
agent rather than copying Docker runtime state wholesale:

1. Create agent ID `clawfred` (display/identity name `Clawfred`) with a native
   workspace at `~/.openclaw/workspace-clawfred`. Restore the legacy workspace
   from the Docker-era `workspace-clawfred/` (in the since-removed backup),
   including its agent instructions,
   identity, soul, user model, memory, skills, scripts, entities, exports, and
   avatar (`avatars/Cooking-Crab_as_Nutri-Consultant.png`). Review the nested Git
   repository deliberately rather than carrying its old runtime state implicitly.
2. Recreate its current-compatible model and provider authentication deliberately.
   The legacy agent used `opencode-go/deepseek-v4-flash` with NVIDIA fallbacks;
   do not copy its old agent SQLite, session store, credentials, QMD cache, or
   Docker paths into the native agent.
3. Apply its identity theme: “A meticulous digital butler — part crab, part
   database steward, part sysadmin. Sharp-pincered, precise, and impeccably
   organized.”
4. Add the specific Discord binding for `#🍴-nutriclaw`
   (`<discord-channel-id>`) without removing any existing bindings. Other Discord
   traffic must remain routed to `shelldon`:

   ```json5
   {
     bindings: [
       {
         agentId: "clawfred",
         match: {
           channel: "discord",
           peer: { kind: "channel", id: "<discord-channel-id>" }
         }
       }
     ]
   }
   ```

5. Validate the configuration, restart the gateway if required, and verify the
   channel binding with a controlled message in `#🍴-nutriclaw`.

## Providers

- Model picker restrictions are defined by `agents.defaults.modelPolicy.allow`
  in `openclaw.json`. `opencode-go/gemini-4-argon-contributor` was removed on
  2026-10-20: despite the "contributor" label it costs $4/$20 per 1M tokens
  (vs. $0.10/$0.20 for the Muse Spark contributor models) and consumed the
  whole monthly Go allowance in one afternoon.
- OpenAI (OAuth), NVIDIA, OpenCode Zen/Go, and llama.cpp credential profiles
  have one shared owner in `state/openclaw.sqlite`. All configured agents read
  through to that store; there are no agent-local credential overrides.
  `agents.defaults.authInheritance.agentId` is upgrade-only provenance after
  this shared-state migration, not a live selector for Shelldon's local store.
  Keep `auth.profiles` modes consistent with stored types (`api_key` for Go);
  local copies override shared profiles and can reintroduce type conflicts.
  See the installed `docs/auth-credential-semantics.md` (Agent copy portability)
  and `docs/concepts/oauth.md` (Storage). Auth changes can be applied through
  `models.authRefresh` without a gateway restart; verify every affected agent
  with `models.list` and a real `infer model run` request.
- OpenCode Go is a separate paid subscription from OpenCode Zen; sharing the
  OpenCode API key does not itself grant Go entitlement. A successful model
  catalog listing is not an entitlement check. See the dedicated [OpenCode Go
  subscription documentation](#opencode-go-subscription-documentation) and the
  [OpenClaw OpenCode Go provider documentation](https://docs.openclaw.ai/providers/opencode-go.md).
- The `codex` plugin is enabled and loaded. Use `openclaw models status` before
  changing provider or runtime configuration; it is the live authority for model
  routes and credential usability.
- OpenCode Go usage is queryable with the stored Go API key (agent auth store,
  profile `opencode-go:default`):
  - `GET https://opencode.ai/zen/go/v1/usage` — aggregate gauges only
    (`rolling` 5 h, `weekly`, `monthly` percent plus reset timestamps).
  - `GET https://console.opencode.ai/api/v2/usage/export?range=30d` — CSV with
    one row per day, member/service account, provider, and model, including
    `cost_micro_cents` (1 USD = 100,000,000 micro-cents). This is the only
    per-model source; `GET /api/v1/budgets/members` needs console admin and
    answers 403 for an inference key.
  - The console gauges are per model: each model's own monthly dollar limit
    (Go plan), with the weekly limit at 50 % and the 5-hour rolling window at
    20 % of it. A model at 12 % monthly can still sit at 61 % in the rolling
    window.
- `web_search` and `web_fetch` are enabled. Web search runs through the bundled
  Google plugin with Google Search grounding: `tools.web.search.provider: "gemini"`,
  authenticated by `${GEMINI_API_KEY}` from the ignored `.env`.
- `plugins.entries.google.config.webSearch.model` is pinned to `gemini-2.5-flash`.
  OpenClaw's Gemini search default is `gemini-3.6-flash`, which is quota-exhausted
  (HTTP 429) on this key, so the pin is load-bearing, not cosmetic. Do not remove it
  without first confirming quota on the replacement model.
- DuckDuckGo is no longer the search provider. It was retired because DuckDuckGo's
  HTML endpoint served anti-bot challenges to this host, so `web_search` failed
  intermittently. The `@openclaw/duckduckgo-plugin` entry remains enabled but unselected.
- Legacy provider configuration was not copied wholesale from Docker; restore
  additional providers only through the current native setup flow.

## Reverse proxy (Nginx Proxy Manager)

- NPM container `nginx_proxy_manager` terminates TLS and forwards
  `<gateway-host> → 172.25.0.1:18789` (host gateway).
- Proxy host id **34**. Both the NPM database (`/opt/nginx-proxy-manager/data/database.sqlite`)
  and the generated file (`/opt/nginx-proxy-manager/data/nginx/proxy_host/34.conf`,
  backup: `34.conf.bak`) point at `172.25.0.1`.
- ⚠️ The generated `.conf` was edited directly + `nginx -s reload` because a plain
  container restart does not regenerate it from the DB. Editing host 34 in the NPM
  UI later regenerates from the DB — same value, harmless.
- NPM runs **2.17.0**; the Node runtime *inside the container* is v26.13.1 (the host's
  own `node` is separate and stays v24.x). Image pinned in
  `/var/lib/docker/volumes/portainer_data/_data/compose/1/docker-compose.yml` since
  2026-11-13. The former daily Node-security watch automation, its script and state
  file were removed after this release shipped the patched runtime.
- ⚠️ NPM's peer IP is now static (`172.25.0.20`, pinned 2026-10-10) — dynamic churn (`.3`→`.4`→`.2`) ended with the root-agent static-IP rollout. `trustedProxies` hot-reloads on `config set` (verified 2026-10-10, no restart needed). If the NPM
  container is recreated with a different IP, update `gateway.trustedProxies`
  (`openclaw config set gateway.trustedProxies '["127.0.0.1", "::1", "<new-ip>"]'`)
  and restart the gateway.

## Official OpenClaw backups

Native OpenClaw offsite archives use the configured filesystem storage location
`backup`, rooted at the `shelldon`-owned mount:

```text
/mnt/openclaw-backup
```

It maps directly to the OpenClaw folder in the Nextcloud files tree:

```text
Nextcloud/Backup/OpenClaw
```

The StorageBox CIFS mount must use `serverino`, not `noserverino`: the official
archiver verifies hard-link file identity during atomic publication. This was
fixed and the mount plus the native scheduled archive were verified.

The enabled Gateway-owned `openclaw-backup-offsite-scheduled` automation runs
daily at 00:01 Europe/Berlin. It invokes the native archive command with `TMPDIR=/tmp` and a
`1200`-second scheduler timeout, then independently runs the native
`openclaw backup verify --from backup --namespace ubuntu-8gb-nbg1-1 latest`
check. It announces `✅ OpenClaw backup verified` to Discord `#system-status`
only if both commands succeed; a failed or timed-out archive never emits a
success notification. The archive needs roughly 15 minutes. Its stable
namespace is `ubuntu-8gb-nbg1-1`, so archives live under
`Nextcloud/Backup/OpenClaw/backups/ubuntu-8gb-nbg1-1/` rather than as loose
files at the mount root. Native retention keeps the union of **7 daily, 4
weekly, and 12 monthly** UTC buckets.

On 2026-11-04, an initial manually triggered production run completed in
915,564 ms, uploaded 1,436,065,539 bytes, and passed archive verification.
The confirmation workflow was then tested end to end: its native archive plus
explicit native verification completed in 1,026,414 ms and delivered the
success notice to Discord. The old
`🦀 OpenClaw Nightly Backup` wrapper is disabled and must remain retired.

The 162 loose legacy archives (203.25 GiB) were moved on 2026-11-04 to
`Nextcloud/Backup/OpenClaw/old_backups_archive/`. They are historical data;
native retention applies only to its managed namespace and must not be expected
to prune them.

```bash
# Inspect the native schedule and its runs.
openclaw cron get 7d118072-5212-4ba8-a8e4-71319609a118
openclaw cron runs 7d118072-5212-4ba8-a8e4-71319609a118

# Inspect or verify a managed remote archive.
openclaw backup list --from backup --namespace ubuntu-8gb-nbg1-1
openclaw backup verify --from backup --namespace ubuntu-8gb-nbg1-1 latest
```

Archives contain sensitive state and credentials. Keep the destination restricted
to `shelldon`; never add archives to Git. Do not create new loose root archives
or replace this with a wrapper script. `openclaw backup enable --to backup`
owns the managed offsite schedule; Git backup mode is separate.

## Immich

The [Immich operating runbook](docs/runbooks/immich-operations.md) owns this
host's storage paths, credential mapping and operation boundaries. Use the
`immich-operations` skill for procedure and `entities/immich.md` for wiki
discovery. The Google Photos migration is closed; its export is a backup, not a
standing import queue.

## Current automations

All schedules use `Europe/Berlin`; the native managed jobs without an explicit
timezone use the Gateway host's local timezone, which is Europe/Berlin.

| Automation | Schedule | Model | Purpose | Delivery |
|---|---|---|---|---|
| `openclaw-backup-offsite-scheduled` | Daily 00:01 Europe/Berlin | — command job | Native OpenClaw offsite archive to `backup/backups/ubuntu-8gb-nbg1-1/`; explicitly verifies the latest native archive after creation; 7 daily / 4 weekly / 12 monthly retention; `TMPDIR=/tmp`, 1,200-second timeout. | Discord `#system-status` — `✅ OpenClaw backup verified` only after both steps succeed |
| `📧 MailCow Nightly Update` | Daily 02:00 | — command job | Checks MailCow via the native `host-server` SSH alias; applies an available update, then reports container status. The private key is at `~/.ssh/host-server`, outside the workspace and Git. | Discord `#system-status` |
| `📸 Immich Nightly Update` | Daily 02:30 | — command job | Checks and applies the newest Immich release via `sudo -n /usr/local/bin/immich-update`, after the 02:00 DB backup. | Discord `#system-status` |
| `🌱 Keimungs-Check (täglich)` | Daily 05:30 | `opencode-go/muse-spark-1.3-contributor` (thinking `low`); fallback `opencode-go/muse-spark-1.2-contributor` | Agent `kalle-kief`: germination status and selection request for the five seeds. | Discord `#grow-log` (`<discord-channel-id>`) |
| `📺 Markus Lanz Guest Lookup` | Every 30 min, Tue–Thu 11:00–19:30 | `opencode-go/deepseek-v4.1-flash` | Runs `workspace/lanz_cron/lanz-guests.js`; the agent forwards stdout to Discord `#system-status`. **Intentionally paused 2026-12-28 for the show's winter break**; last script run exited 0 with no output and the guest DB's latest show is 2026-12-17. Re-enable when episodes resume. | Discord `#system-status` (the agent's own `message` call) |
| `skill-collection-review-shelldon` | Every 7 days | Native managed; agent default and global fallback | Native managed review of the local Skill Workshop collection. | None |
| `skill-collection-review-kalle-kief` | Every 7 days | as above, agent `kalle-kief` | Native managed review of the kalle-kief Skill Workshop collection. | None |

Paused intentionally (not failure-disabled) as of 2026-12-30:
`📺 Markus Lanz Guest Lookup`, paused on 2026-12-28 for the show's winter break.
A disabled one-off `Fix Greendex issue #506` job from 2026-12-18 remains; its
last run ended in `error`.

One-shot `⏰ Re-enable Markus Lanz` (`fb45078f-4f06-463f-b3e7-10b2d6b19d17`) is
scheduled for 2027-01-05 08:00 Europe/Berlin. It runs
`openclaw automations enable 4dbc748a-e3aa-4aa3-9d8f-a7bf039b5cf8` and deletes
itself after a successful run.

Deleted on 2026-12-30: `🧹 Session Cleanup (Trajectory & Orphans)`; native
`session.maintenance` (`enforce`, `pruneAfter: 7d`, `maxEntries: 200`) runs
session-store cleanup automatically instead. `📋 Weekly AI Wiki Curation
(Entities & Concepts)` was also deleted; the memory-wiki bridge auto-imports
memory artifacts and daily notes and auto-compiles them, but there is no
automatic semantic curation. Its old prompt was partly stale (removed Telegram,
old domain list) and its manual compile step is redundant with
`ingest.autoCompile: true`.

### OpenCode Go protocol requirement (muse-spark contributor)

`muse-spark-1.2-contributor` and `muse-spark-1.3-contributor` are served over
the OpenAI **Responses** protocol. Without an explicit
`"api": "openai-responses"` on their entries in
`models.providers["opencode-go"].models`, OpenClaw sends them to
`/chat/completions` and every run fails with
`400 Model does not support this protocol. (format)`. The upstream metadata
(`https://models.opencode.ai/api.json`) lists the plain `openai/v1` path for
these two models, so the protocol cannot be inferred and must be configured.
Other OpenCode Go models use different protocols per the OpenCode docs
endpoint table (`anthropic-messages` for Qwen 3.8 Flash and MiniMax M3,
`openai-responses` for Grok and the GPT Luna models).

### Memory-wiki CLI needs an explicit agent

`openclaw.json` sets `agents.ownership: "explicit"` — a `const` in the config
schema meaning that ambient channels, heartbeat, system-agent consults, Talk,
cron, and **bare CLI operations must resolve a surface-specific owner or fail
closed**. Consequences for the memory-wiki CLI:

- `openclaw wiki compile` (without `--agent`) fails with *"No default
  memory-wiki agent is configured. Pass --agent <id>…"*.
- The legacy single-agent marker `agents.entries.<id>.default: true` is
  **rejected by the config validator** in explicit mode ("Legacy
  agents.entries default markers need explicit surface owners"), so no config
  key can make the bare command work.
- The supported owner knob for ambient system-agent surfaces is
  `agents.defaults.systemAgent.agentId` (set to `shelldon`); it covers
  `models.list`, `models.authStatus`, `skills.status`,
  `doctor.memory.status`, `infer` without `--agent`, Custodian consults,
  Talk, heartbeat, and cron. The wiki CLI resolves its own agent and wants
  `--agent` explicitly.
- Convenience wrapper: `~/.local/bin/openclaw-wiki <subcommand>` injects
  `--agent shelldon` (override with `OPENCLAW_WIKI_AGENT`). The vault is
  global (`plugins.entries.memory-wiki.config.vault.scope: "global"`, path
  `~/.openclaw/wiki/main`), so the agent id selects the owning agent context,
  not a different vault.
- The weekly wiki-curation job therefore calls
  `openclaw wiki compile --agent shelldon`.

### Markus Lanz delivery failure mode

`lanz-guests.js` writes the show to `lanz-guests.db` *before* the agent sends
the message. If the send fails (for example `Cron receipt authority is
unavailable` after a Gateway restart), every later run of the same day stays
silent because the database entry already exists. Recovery: delete the
`shows` row for that date (guests cascade) and trigger the job again, e.g.
`sqlite3 lanz-guests.db "DELETE FROM shows WHERE date='YYYY-MM-DD';"` followed
by `openclaw cron run 4dbc748a-e3aa-4aa3-9d8f-a7bf039b5cf8 --wait`.

Inspect jobs and their outcomes with `openclaw cron list --json`, `openclaw cron
get <job-id>`, and `openclaw cron runs <job-id>`. Do not restore the retired QMD
embedding cron or the disabled one-off PR76 notification.

## Backup / history

- The current backup is the native tarball
  `/home/shelldon/openclaw-backup-local-test/2026-09-19T18-06-24.731+02-00-openclaw-backup.tar.gz`,
  written by the OpenClaw backup command, payload rooted at
  `.../payload/posix/home/shelldon/.openclaw/`. Inspect it selectively; never
  restore it wholesale over fresh state.
- This doc's install log: fresh `openclaw onboard` (non-interactive, auth skipped
  initially), then `opencode-go` auth + daemon install + `config set` hardening.

## Install recipe (how this was built)

```bash
loginctl enable-linger shelldon && systemctl start user@1000.service

# as shelldon (cwd MUST be /home/shelldon, never /root — npm subprocesses
# inherit cwd and shelldon cannot read /root, causing EACCES failures):
curl -fsSL --proto '=https' --tlsv1.2 https://openclaw.ai/install.sh \
  | bash -s -- --version 2026.9.5 --no-onboard --verify
openclaw onboard --non-interactive --accept-risk --flow quickstart \
  --auth-choice skip --gateway-auth token --gateway-token <TOKEN> \
  --gateway-bind lan --gateway-port 18789 --agent-name Shelldon \
  --skip-channels --skip-hooks --skip-search --skip-skills --skip-ui \
  --no-install-daemon
# then: opencode-go onboard/auth, gateway install, literal token + narrow
# trustedProxies via `openclaw config set`, gateway restart, NPM repoint.
```

## Outstanding work

`workspace/backlog_todos.md` is the canonical list of unfinished work. The
Clawfred section above remains the detailed restoration procedure.
