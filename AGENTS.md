# Home Infrastructure Compose (HIC)

This branch proposes a host-separated source tree. The active Rotom deployment tree remains `/srv/rotom/stacks` and is governed by RS.

HIC `main` at `afae761a5c77ecf773f16d75834e612009bc2a31` includes the reviewed on-demand Ansible `tools` profile. The profile mounts the HIC source read-only at `/work/hic`, the stage root read-write at `/work/stage`, and the HIA playbook and manifest read-only under `/work/hia`. It runs without network access, as the non-root `ansible` identity, with a read-only root filesystem, dropped capabilities, and no Docker socket. It does not target managed hosts or perform container lifecycle actions.

The PR's host-separated source layout remains a draft. The live RC file `platform/ansible/compose.yaml` matches `hosts/rotom/platform/ansible/compose.yaml`; only that exact unit has been installed from the draft. Other mapped units remain unapplied. HIC PR #1 is open/draft and includes current `main` as a parent.

The manual review checkout at `/home/jared/home-infrastructure-compose` remains separate; preserve its staged review work. Rotom's runtime source checkout at `/srv/rotom/hic-source` is owned by `ansible:ansible` mode `0700`, clean, detached, and pinned to `1944f6277c355fb44ab61772a5fc92d86cb0d999`. It is not automatically refreshed.

HIA PR #3 remains an open draft. Its exact stage playbook and 28-file manifest are mounted read-only from the HIA project checkout. The root-owned host helper is invoked separately under existing RS authorization; it validates exact source revision, unit, staged bytes, destination mapping, metadata, and Compose. The `platform/ansible` installation retained a rollback transaction recorded in RS.

Keep HIC PR #1 draft. Do not merge it into `main`, apply another mapped unit, or take a container lifecycle action without current RS review and separate authorization for the exact unit or action. Follow RS for Rotom and the applicable support project for every other host.
