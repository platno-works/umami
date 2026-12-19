# platno's fork of Umami

This fork builds the Umami that runs on platno-analytics, the server behind analytics.platno.ai.
The server itself is set up from platno-ai/hetzner-ops (the `umami` role, `ansible/group_vars/analytics.yml`).
The fork is public and holds no secrets.

## Branches and tags

- `master` is upstream's master as it was when the fork was made. Upgrades don't need it, because they
  merge upstream's release tags directly, so leave it alone. If you do click **Sync fork**, upstream's
  workflows on `master` register and wait forever for Blacksmith runners we do not have. Disable them
  under Actions: select the workflow, then ••• → Disable workflow.
- `platno`, the default branch, is an upstream release plus platno's changes. Today those changes are
  this file and the two `platno-*` workflows. Upstream's own workflows are removed here, because they run
  on runners we do not have.
- Tags are `v<upstream>-platno.<n>`. For example, `v3.5.1-platno.1` is upstream v3.5.1 with platno's
  change set 1. A new change on the same upstream release gets the next `<n>`.

## The image

Pushing a tag runs `.github/workflows/platno-image.yml`. It builds `ghcr.io/platno-works/umami:<tag>`
for linux/amd64 on a GitHub-hosted runner, which is free for a public repository. The run's summary
gives the image with its digest. hetzner-ops pins that digest, so a re-pushed tag changes nothing on
the server until the digest there changes too.

To rebuild an existing tag, run the workflow by hand: Actions → platno image → Run workflow.

## Upgrading to a new Umami release

`.github/workflows/platno-upstream.yml` runs every Monday. It fails when upstream has a release newer
than our newest tag.

1. In a clone of this fork, add upstream:
   `git remote add upstream https://github.com/umami-software/umami.git`. Then run
   `git fetch upstream --tags`, `git switch platno` and `git merge v<new>`. Keep upstream's
   workflows deleted. Push `platno`.
2. Tag `v<new>-platno.1` and push the tag. The image builds.
3. In hetzner-ops: take a platno-db backup first. Umami migrates its database when it starts, and the
   migration cannot be undone without that backup. Then put the new tag and digest in
   `ansible/group_vars/analytics.yml`, and run `./run site.yml -l analytics`.

## No calls home

hetzner-ops runs the container with `PRIVATE_MODE=1`, `DISABLE_TELEMETRY=1` and `DISABLE_UPDATES=1`.
These turn off the dashboard's telemetry pixel (i.umami.is) and its update check (api.umami.is).
The image build sends no telemetry: only `pnpm build`'s postbuild step does, and the Dockerfile runs
`build:docker`.
