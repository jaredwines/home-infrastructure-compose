# Home Infrastructure Compose (HIC)

HIC stores versioned, non-secret Docker Compose application configuration. HIC is the configuration source; it does not apply service lifecycle actions.

## Proposal status and deployment boundary

This branch proposes a host-separated source layout. The proposal is not active in the Rotom Ansible CLI.

The current operational checkout remains at `/srv/rotom/stacks`. Its tracked stack paths are live deployment paths and must stay in place. Do not pull this branch into that checkout or merge it into `main` until RS documents and reviews a separate source checkout, exact path mapping, authorized writer, validation, and rollback.

The current manual review checkout for this draft is `/home/jared/home-infrastructure-compose`. RS's 2026-12-29 access check recorded it as `jared`-owned, mode `0700`, and unreadable by the Ansible container UID `1100`; preserve its staged review work and do not use it as HIA's runtime source.

A separate read-only runtime source checkout exists at `/srv/rotom/hic-source`, owned by `ansible:ansible` mode `0700`. It is clean at the earlier trial revision `5fe06b4250e09b0c029953b570f99da1c3f8d29b`, has the canonical HTTPS origin, and is not automatically refreshed. The active CLI service does not mount it. A one-off network-isolated run staged Homebridge from that revision; only that unit was trial-installed and rolled back. The checkout does not automatically follow this newer draft branch head.

## Proposed source layout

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

Current HIC `main` also tracks `platform/caddy/caddy.json`, a non-secret Caddy configuration file that uses an environment placeholder for its protected DNS credential. This draft carries it at `hosts/rotom/platform/caddy/caddy.json` alongside the current Caddy Compose definition.

## Rotom source-to-destination mapping

After a separately reviewed cutover, each source file would map to its current live destination:

| Proposed HIC source | Existing Rotom destination |
| --- | --- |
| `hosts/rotom/platform/<stack>/compose.yaml` | `/srv/rotom/stacks/platform/<stack>/compose.yaml` |
| `hosts/rotom/libraries/<stack>/compose.yaml` | `/srv/rotom/stacks/libraries/<stack>/compose.yaml` |
| `hosts/rotom/hosted-websites/<stack>/compose.yaml` | `/srv/rotom/stacks/hosted-websites/<stack>/compose.yaml` |
| `hosts/rotom/game-servers/<stack>/compose.yaml` | `/srv/rotom/stacks/game-servers/<stack>/compose.yaml` |
| `hosts/rotom/smart-home/<stack>/compose.yaml` | `/srv/rotom/stacks/smart-home/<stack>/compose.yaml` |
| `hosts/rotom/platform/caddy/caddy.json` | `/srv/rotom/stacks/platform/caddy/caddy.json` |

The tracked MkDocs support files under `hosts/rotom/platform/mkdocs-rr/` map to their existing destination paths beneath `/srv/rotom/stacks/platform/mkdocs-rr/`. Repository documentation and Git metadata remain source-only. The original 27 migration paths were content- and mode-identical against the old PR base; the Caddy Compose path now carries current `main` content and the new Caddy JSON path raises the mapped source set to 28 files.

No PVE, Gateway, NAS, or Steam Deck destination path is defined here. Their owning support procedures must establish supported paths and permissions first. Steam Deck remains governed by Steam Deck Support.

## Exclusions

HIC contains intended application configuration, not application data or secrets. Keep `.env` files, credentials, `/srv/rotom/secrets`, `/srv/rotom/appdata`, Docker volumes, databases, logs, certificates, NAS data, generated output, and Git internals out of this repository.

## Validation and rollback requirements

Before any later deployment, compare every staged source file to its exact destination mapping, preserve existing file ownership and permissions, and run `docker compose -f EXACT-PATH/compose.yaml config -q` for each affected project. A configuration distribution must not restart or recreate a service.

Record the source commit and destination state before applying a reviewed change. Roll back only the exact changed files to the recorded prior configuration, then validate Compose again. Keep the current live tree and its existing Git history intact until the source-to-destination workflow is verified under RS.

## Relationship to HIA and RS

HIA's `deploy-compose.yml` on `main` remains fail-closed. HIA PR #3 is an open draft for a stage-only playbook, 28-file allowlist, and manually invoked host installer. It has no managed target, Docker socket, or container lifecycle task. The current CLI and Semaphore services still have no persistent HIC, stage, playbook, or manifest mounts. The one-unit Homebridge trial did not enable those service mounts or install the other 27 paths. This draft does not grant HIA general permission to deploy; each exact installation remains separately authorized.

Rotom Support (RS) owns Rotom operations, deployment procedures, authorization, and recovery. This proposal does not change RS authority or authorize changes to live services.
