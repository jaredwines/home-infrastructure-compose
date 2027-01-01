# Home Infrastructure Compose (HIC)

HIC stores versioned, non-secret deployment configuration. Its Rotom sources are organized under `hosts/rotom/` and map to the existing live paths under `/srv/rotom/stacks`. Do not move service directories or fast-forward the live deployment checkout through the host-separated source layout. Home Infrastructure Support (HIS) owns applicable Rotom procedures, including recovery and rollback where available, and deployment authorization. RS is unverified historical context and may be consulted read-only only as a last resort.

The on-demand `tools` profile in `hosts/rotom/platform/ansible/compose.yaml` stages one mapped unit. It mounts HIC source read-only at `/work/hic`, the stage root read-write at `/work/stage`, and HIA playbook and manifest inputs read-only under `/work/hia`. It runs without network access as the non-root `ansible` identity, with a read-only root filesystem, dropped capabilities, and no Docker socket. It does not target managed hosts or perform container lifecycle actions.

Only `platform/ansible/compose.yaml` has been installed from the mapped source. Other mapped units require current HIS procedure review and separate authorization for each exact unit or action. Use applicable HIS procedures for recovery and rollback; stop if verified guidance is unavailable.

The manual review checkout at `/home/jared/home-infrastructure-compose` remains separate; preserve its staged review work. Rotom's runtime source checkout at `/srv/rotom/hic-source` is owned by `ansible:ansible` mode `0700`, clean, detached, and pinned to `1944f6277c355fb44ab61772a5fc92d86cb0d999`. It is not automatically refreshed.

HIA `main` at `7af7a63cdefb6779cc2326ca14728cb9a43ba072` contains the stage-only workflow. Its exact stage playbook and 28-file manifest are mounted read-only from the HIA project checkout. The root-owned host helper is invoked separately under existing HIS authorization; it validates exact source revision, unit, staged bytes, destination mapping, metadata, and Compose. The `platform/ansible` installation retained a rollback transaction recorded in RS.

Follow HIS for applicable Rotom operations, recovery, and rollback, and the applicable support project for every other host. RS is unverified historical context only; do not treat it as current operating guidance.
