# Home Infrastructure Compose (HIC)

This branch proposes a host-separated source tree. The active Rotom deployment tree remains `/srv/rotom/stacks` and is governed by RS.

HIC `main` at `a913709e938d21156cd0232d06f5b9fc8b8d1f16` added the current Caddy JSON configuration and updated its Compose definition. This branch carries both current files beneath `hosts/rotom/platform/caddy/`; the Caddy JSON is a non-secret deployment input mapped to the existing `/srv/rotom/stacks/platform/caddy/caddy.json` path. The remaining source paths map to their existing domain and stack destinations. PVE, Gateway, NAS, and Steam Deck directories are placeholders and have no deployment destinations.

The manual review checkout at `/home/jared/home-infrastructure-compose` remains separate; preserve its staged review work. Rotom's runtime source checkout exists at `/srv/rotom/hic-source`, owned by `ansible:ansible` mode `0700`, and is pinned to the earlier trial revision `5fe06b4250e09b0c029953b570f99da1c3f8d29b`. It is clean and is not automatically refreshed. That checkout is not the active CLI service mount and will not follow this draft branch's newer reconciliation commit automatically.

HIA PR #3 remains an open draft for one-unit Ansible staging and a manually invoked host installer. The stage root and root-owned helper are installed on Rotom and the Homebridge path completed one source-identical install/rollback trial. The other mapped files have not been applied. The active CLI and Semaphore Compose services still lack the persistent HIC, stage, playbook, and manifest mounts. No Docker socket, new service identity, broad permission, or service lifecycle capability is added.

Keep this PR draft. Do not merge it into `main`, pull it into `/srv/rotom/stacks`, or apply configuration from the draft without a current RS review and separate authorization for the exact unit. Follow RS for Rotom and the applicable support project for every other host.
