# Home Infrastructure Compose (HIC)

HIC stores versioned, non-secret Docker Compose application configuration. HIC is the configuration source; it does not apply service lifecycle actions.

## Source layout and deployment boundary

HIC organizes configuration by host under `hosts/<host>/`. Rotom's source paths map to the existing live paths under `/srv/rotom/stacks`; do not move service directories or fast-forward that live checkout through the source-layout change. Home Infrastructure Support (HIS) owns applicable Rotom procedures, including recovery and rollback where available, and deployment authorization. RS is unverified historical context and may be consulted read-only only as a last resort.

Rotom's `platform/ansible/compose.yaml` contains an on-demand `tools` profile for one-unit staging. It runs without network access, has no managed target or Docker socket, and is excluded from default Compose startup. Only this Ansible Compose unit has been installed from the mapped source; other mapped units remain unapplied unless separately reviewed and authorized.

The active deployment destination remains `/srv/rotom/stacks`. The separate runtime source checkout is `/srv/rotom/hic-source`, clean and pinned to exact HIC candidate `1944f6277c355fb44ab61772a5fc92d86cb0d999`. It is not refreshed automatically. The installed allowlist and staged bundle use that exact revision.

The current manual review checkout for this source layout is `/home/jared/home-infrastructure-compose`. RS's 2026-12-29 access check recorded it as `jared`-owned, mode `0700`, and unreadable by the Ansible container UID `1100`; preserve its staged review work and do not use it as HIA's runtime source.

## Source layout

```text
hosts/
├── rotom/
│   ├── platform/
│   ├── libraries/
│   ├── hosted-websites/
│   ├── game-servers/
│   └── smart-home/
├── pve/
├── gateway/
├── nas/
└── steam-deck/
```

Existing Rotom configuration files are preserved under their current service-domain and stack names beneath `hosts/rotom/`. The `pve/`, `gateway/`, `nas/`, and `steam-deck/` directories are placeholders; no application deployment destinations are established for those hosts.

Current HIC tracks `platform/caddy/caddy.json`, a non-secret Caddy configuration file that uses an environment placeholder for its protected DNS credential. This source tree carries it at `hosts/rotom/platform/caddy/caddy.json` alongside the current Caddy Compose definition.

## Rotom source-to-destination mapping

The reviewed 28-file map associates each Rotom source file with its existing destination:

| HIC source | Existing Rotom destination |
| --- | --- |
| `hosts/rotom/platform/<stack>/compose.yaml` | `/srv/rotom/stacks/platform/<stack>/compose.yaml` |
| `hosts/rotom/libraries/<stack>/compose.yaml` | `/srv/rotom/stacks/libraries/<stack>/compose.yaml` |
| `hosts/rotom/hosted-websites/<stack>/compose.yaml` | `/srv/rotom/stacks/hosted-websites/<stack>/compose.yaml` |
| `hosts/rotom/game-servers/<stack>/compose.yaml` | `/srv/rotom/stacks/game-servers/<stack>/compose.yaml` |
| `hosts/rotom/smart-home/<stack>/compose.yaml` | `/srv/rotom/stacks/smart-home/<stack>/compose.yaml` |
| `hosts/rotom/platform/caddy/caddy.json` | `/srv/rotom/stacks/platform/caddy/caddy.json` |

The tracked MkDocs support files under `hosts/rotom/platform/mkdocs-rr/` map to their existing destination paths beneath `/srv/rotom/stacks/platform/mkdocs-rr/`. Repository documentation and Git metadata remain source-only. The original 27 migration paths were content- and mode-identical against the old PR base; the Caddy Compose path carries current `main` content and the Caddy JSON path raises the map to 28 files.

No PVE, Gateway, NAS, or Steam Deck destination path is defined here. Their owning support procedures must establish supported paths and permissions first. Steam Deck procedures are governed by Home Infrastructure Support; HIC does not establish deployment destinations for that device.

## Exclusions

HIC contains intended application configuration, not application data or secrets. Keep `.env` files, credentials, `/srv/rotom/secrets`, `/srv/rotom/appdata`, Docker volumes, databases, logs, certificates, NAS data, generated output, and Git internals out of this repository.

## Validation and rollback requirements

Before installing a mapped unit, compare every staged source file to its exact destination mapping, preserve existing file ownership and permissions, and run `docker compose -f EXACT-PATH/compose.yaml config -q` for each affected project. Configuration distribution must not restart or recreate a service.

Record the source commit and destination state before applying a reviewed change. Roll back only the exact changed files to the recorded prior configuration, then validate Compose again. Keep the current live tree and its existing Git history intact; do not update it by pulling the host-separated source tree.

## Relationship to HIA and RS

HIA's `deploy-compose.yml` on `main` remains fail-closed. HIA `main` at `7af7a63cdefb6779cc2326ca14728cb9a43ba072` contains the stage-only bundling workflow, exact 28-file allowlist, and manually invoked host installer. The live RC `tools` profile mounts HIC source read-only, the stage root read-write, and the HIA playbook and manifest read-only. The source and installed allowlist remain pinned to HIC candidate `1944f6277c355fb44ab61772a5fc92d86cb0d999`. The host helper installed only `platform/ansible` from that staged bundle; other mapped units were not installed through the helper and keep using their existing `/srv/rotom/stacks` paths. No Semaphore staging task, managed target, Docker socket, or container lifecycle capability was added. Each further exact installation requires current HIS procedure review and separate authorization.

Home Infrastructure Support (HIS) owns applicable Rotom procedures, including recovery and rollback where available, and deployment authorization. RS is unverified historical context and may be consulted read-only only as a last resort. This repository does not authorize changes to live services.
