# Home Infrastructure Compose (HIC)

This branch is a proposal for a host-separated source tree. It is not the active deployment checkout.

The current operational checkout remains `/srv/rotom/stacks` and is governed by the current Rotom Support (RS) procedure. Do not pull this branch into that path, merge it into `main`, or use it to apply configuration until RS documents and reviews the source checkout, path mappings, authorized writer, validation, rollback, and cutover.

HIC files are intended configuration only. This proposal does not grant Ansible write access or authorize a service lifecycle action. Continue to follow RS for Rotom and the applicable support project for every other host.
