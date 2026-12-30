# Home Infrastructure Compose (HIC)

This branch is a proposal for a host-separated source tree. It is not the active deployment checkout.

The live Rotom tree remains at `/srv/rotom/stacks` and is governed by RS. The current manual review checkout for this PR is `/home/jared/home-infrastructure-compose`; RS recorded it as `jared`-owned, mode `0700`, and unreadable by the Ansible container UID `1100`. Preserve its staged review work. It is not HIA's runtime source.

A separate runtime source checkout is only proposed at `/home/ai/projects/home-infrastructure-compose`. It does not exist and must not be treated as active. The source ref, retrieval and refresh method, ownership, and exact read-only container mount remain for RS review.

HIA PR #3 is an open draft for staging one allowlisted HIC unit into a separate staging mount. It does not write to `/srv/rotom/stacks`, use a Docker socket, or start or recreate containers. The current CLI and Semaphore services do not mount HIC or staging paths and do not expose the proposed playbook. Its host-side install helper, ownership preservation, Compose validation, and rollback are not implemented.

Do not merge this branch into `main`, pull it into `/srv/rotom/stacks`, or use it to apply configuration until RS reviews and authorizes the complete source and destination workflow. HIC files are intended configuration only; follow RS for Rotom and the applicable support project for every other host.
