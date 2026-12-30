# Home Infrastructure Compose (HIC)

HIC stores versioned, non-secret Docker Compose application configuration. HIC is the configuration source; it does not apply service lifecycle actions.

## Proposal status and deployment boundary

This branch proposes a host-separated source layout. The proposal is not active and has not changed Rotom's deployed files.

The current operational checkout remains at `/srv/rotom/stacks`. Its tracked stack paths are live deployment paths and must stay in place. Do not pull this branch into that checkout or merge it into `main` until RS documents and reviews a separate source checkout, exact path mapping, authorized writer, validation, and rollback.

The isolated source checkout for this proposal is `/home/jared/home-infrastructure-compose`. It is separate from the live tree. That local path is a candidate source location and still needs to be recorded in the reviewed RS workflow before operational use.

## Proposed source layout

`text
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
`

Existing Rotom configuration files are preserved under their current service-domain and stack names beneath `hosts/rotom/`. The `pve/`, `gateway/`, `nas/`, and `steam-deck/` directories are placeholders; no application deployment destinations are established for those hosts.

## Rotom source-to-destination mapping

After a separately reviewed cutover, each source file would map to its current live destination:

| Proposed HIC source | Existing Rotom destination |
| --- | --- |
| `hosts/rotom/platform/<stack>/compose.yaml` | `/srv/rotom/stacks/platform/<stack>/compose.yaml` |
| `hosts/rotom/libraries/<stack>/compose.yaml` | `/srv/rotom/stacks/libraries/<stack>/compose.yaml` |
| `hosts/rotom/hosted-websites/<stack>/compose.yaml` | `/srv/rotom/stacks/hosted-websites/<stack>/compose.yaml` |
| `hosts/rotom/game-servers/<stack>/compose.yaml` | `/srv/rotom/stacks/game-servers/<stack>/compose.yaml` |
| `hosts/rotom/smart-home/<stack>/compose.yaml` | `/srv/rotom/stacks/smart-home/<stack>/compose.yaml` |

The tracked MkDocs support files under `hosts/rotom/platform/mkdocs-rr/` would map to the same existing destination paths beneath `/srv/rotom/stacks/platform/mkdocs-rr/`. Repository documentation and Git metadata remain source-only.

No PVE, Gateway, NAS, or Steam Deck destination path is defined here. Their owning support procedures must establish supported paths and permissions first. Steam Deck remains governed by Steam Deck Support.

## Exclusions

HIC contains intended application configuration, not application data or secrets. Keep `.env` files, credentials, `/srv/rotom/secrets`, `/srv/rotom/appdata`, Docker volumes, databases, logs, certificates, NAS data, generated output, and Git internals out of this repository.

## Validation and rollback requirements

Before any later deployment, compare every staged source file to its exact destination mapping, preserve existing file ownership and permissions, and run `docker compose -f EXACT-PATH/compose.yaml config -q` for each affected project. A configuration distribution must not restart or recreate a service.

Record the source commit and destination state before applying a reviewed change. Roll back only the exact changed files to the recorded prior configuration, then validate Compose again. Keep the current live tree and its existing Git history intact until the source-to-destination workflow is verified under RS.

## Relationship to HIA and RS

HIA's Compose deployment scaffold remains fail-closed. The current Ansible accounts have no documented write path to the root-owned Rotom deployment tree. HIA does not gain permission to deploy by the presence of this proposed layout.

Rotom Support (RS) owns Rotom operations, deployment procedures, authorization, and recovery. This proposal does not change RS authority or authorize changes to live services.
