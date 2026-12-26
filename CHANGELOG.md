# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **`ghcr.io/immich-app/immich-server:v3.4.3` moved to `ghcr.io/immich-app/immich-server:v4.0.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`ghcr.io/immich-app/immich-machine-learning:v3.4.3` moved to `ghcr.io/immich-app/immich-machine-learning:v4.0.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.30] - 2026-12-22

### Security

- **`valkey/valkey:9` was rebuilt upstream**; the pin moved from `sha256:1789cb9924bd…` to `sha256:4f4df4329a29…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.29] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.28] - 2026-12-17

### Changed

- **`ghcr.io/immich-app/immich-server:v3.4.2` moved to `ghcr.io/immich-app/immich-server:v3.4.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`ghcr.io/immich-app/immich-machine-learning:v3.4.2` moved to `ghcr.io/immich-app/immich-machine-learning:v3.4.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.27] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.26] - 2026-12-10

### Security

- **`valkey/valkey:9` was rebuilt upstream**; the pin moved from `sha256:1b0f8bddc9e9…` to `sha256:1789cb9924bd…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.25] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [2.1.24] - 2026-12-06

### Security

- **`valkey/valkey:9` was rebuilt upstream**; the pin moved from `sha256:169567d6288e…` to `sha256:1b0f8bddc9e9…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

## [2.1.23] - 2026-11-27

### Security

- **`valkey/valkey:9` was rebuilt upstream**; the pin moved from `sha256:1c2b25b09f35…` to `sha256:169567d6288e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.22] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.21] - 2026-11-20

### Security

- **`valkey/valkey:9` was rebuilt upstream**; the pin moved from `sha256:13010f40f062…` to `sha256:1c2b25b09f35…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.20] - 2026-11-20

### Security

- **`valkey/valkey:9` was rebuilt upstream**; the pin moved from `sha256:3add1a336a92…` to `sha256:13010f40f062…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.19] - 2026-11-19

### Changed

- **`ghcr.io/immich-app/immich-server:v3.4.1` moved to `ghcr.io/immich-app/immich-server:v3.4.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`ghcr.io/immich-app/immich-machine-learning:v3.4.1` moved to `ghcr.io/immich-app/immich-machine-learning:v3.4.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.18] - 2026-11-14

### Changed

- **`ghcr.io/immich-app/immich-server:v3.3.6` moved to `ghcr.io/immich-app/immich-server:v3.4.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`ghcr.io/immich-app/immich-machine-learning:v3.3.6` moved to `ghcr.io/immich-app/immich-machine-learning:v3.4.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Added

- **`IMMICH_ML_MODEL_REVISION`, optional.** It sets Immich's `MACHINE_LEARNING_MODEL_REVISION` in the machine-learning container. Unset, it is `main`, Immich's own default, so nothing changes until you set it.

### Upgrading

- **The v2 models are an opt-in.** Since Immich v3.3.0, `IMMICH_ML_MODEL_REVISION=v2` downloads the same models re-exported in an optimized format: faster, using less memory, with numerically equivalent outputs, so no job has to run again. The first start after switching downloads the v2 models into the model cache once, and the first load of each model takes longer while it is prepared. The v3.4.0 release candidates' notes recommend it to get the full memory and speed gains of that release; Immich itself still defaults to `main` in v3.4.1, and so does this template.

## [2.1.17] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.16] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [2.1.15] - 2026-11-06

### Changed

- **`ghcr.io/immich-app/immich-server:v3.3.5` moved to `ghcr.io/immich-app/immich-server:v3.3.6`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`ghcr.io/immich-app/immich-machine-learning:v3.3.5` moved to `ghcr.io/immich-app/immich-machine-learning:v3.3.6`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.14] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.13] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.12] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`valkey/valkey:9` was rebuilt upstream**; the pin moved from `sha256:418652cfb58e…` to `sha256:3add1a336a92…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.11] - 2026-10-23

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.10] - 2026-10-22

### Changed

- **`ghcr.io/immich-app/immich-server:v3.3.4` moved to `ghcr.io/immich-app/immich-server:v3.3.5`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`ghcr.io/immich-app/immich-machine-learning:v3.3.4` moved to `ghcr.io/immich-app/immich-machine-learning:v3.3.5`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.9] - 2026-10-20

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.8] - 2026-10-20

### Changed

- **`ghcr.io/immich-app/immich-server:v3.3.3` moved to `ghcr.io/immich-app/immich-server:v3.3.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`ghcr.io/immich-app/immich-machine-learning:v3.3.3` moved to `ghcr.io/immich-app/immich-machine-learning:v3.3.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.7] - 2026-10-17

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1daf7eb7aa88…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.6] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:1daf7eb7aa88…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.5] - 2026-10-15

### Changed

- **`ghcr.io/immich-app/immich-server:v3.3.1` moved to `ghcr.io/immich-app/immich-server:v3.3.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`ghcr.io/immich-app/immich-machine-learning:v3.3.1` moved to `ghcr.io/immich-app/immich-machine-learning:v3.3.3`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [2.1.4] - 2026-10-09

### Changed

- **`ghcr.io/immich-app/immich-server:v3.3.0` moved to `ghcr.io/immich-app/immich-server:v3.3.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`ghcr.io/immich-app/immich-machine-learning:v3.3.0` moved to `ghcr.io/immich-app/immich-machine-learning:v3.3.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.1.3] - 2026-10-08

### Changed

- **`ghcr.io/immich-app/immich-server:v3.2.4` moved to `ghcr.io/immich-app/immich-server:v3.3.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`ghcr.io/immich-app/immich-machine-learning:v3.2.4` moved to `ghcr.io/immich-app/immich-machine-learning:v3.3.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.2] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [2.1.1] - 2026-09-29

### Changed

- **`ghcr.io/immich-app/immich-server:v3.2.2` moved to `ghcr.io/immich-app/immich-server:v3.2.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`ghcr.io/immich-app/immich-machine-learning:v3.2.2` moved to `ghcr.io/immich-app/immich-machine-learning:v3.2.4`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.1.0] - 2026-09-26

### Added

- **Traefik's timeouts also answer to the fleet-wide names.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT` now
  set the HTTPS entry point's timeouts here as in every other Traefik template
  in the fleet. When set they win; `IMMICH_UPLOAD_TIMEOUT` keep working exactly as before,
  and a deployment that sets neither gets the same defaults.

## [2.0.7] - 2026-09-23

### Fixed

- **CI had never run the restore scripts.** The test restored with its own
  copy of the commands. The scripts read their database name, user, backup
  directory and data paths from the shell that ran them rather than from
  `.env` or the stack, so a value set in `.env` was not the one they used, they
  could only be run by hand, and a failed step left the stopped services
  stopped. They now take every value from the running backups container,
  accept the backup file name as an argument, start the services again
  whatever happens, and CI runs both.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [2.0.6] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`valkey/valkey:9` was rebuilt upstream**; the pin moved from `sha256:c123e3715db6…` to `sha256:418652cfb58e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.5] - 2026-09-18

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [2.0.4] - 2026-09-16

### Changed

- **`ghcr.io/immich-app/immich-server:v3.2.1` moved to `ghcr.io/immich-app/immich-server:v3.2.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`ghcr.io/immich-app/immich-machine-learning:v3.2.1` moved to `ghcr.io/immich-app/immich-machine-learning:v3.2.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.3] - 2026-09-15

### Changed

- **`ghcr.io/immich-app/immich-server:v3.2.0` moved to `ghcr.io/immich-app/immich-server:v3.2.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`ghcr.io/immich-app/immich-machine-learning:v3.2.0` moved to `ghcr.io/immich-app/immich-machine-learning:v3.2.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.2] - 2026-09-11

### Changed

- **`ghcr.io/immich-app/immich-server:v3.1.0` moved to `ghcr.io/immich-app/immich-server:v3.2.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`ghcr.io/immich-app/immich-machine-learning:v3.1.0` moved to `ghcr.io/immich-app/immich-machine-learning:v3.2.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [2.0.1] - 2026-09-10

### Fixed

- **The archive is read back before it is called a backup.** The library
  tarball was renamed into place on tar's exit code alone. That code has never
  been a statement about whether the file it produced opens, and the gap is not
  theoretical: an archive truncated after tar had already exited still carries
  exit status 0, and the old condition promoted it, logged `Data backup OK`, and
  pruned older archives around it. Measured on a bench in the image this sidecar
  actually runs — a good archive passes, a blocked destination is refused by
  either condition, and a truncated one is caught only by the read-back.

  One `tar -tzf` between the write and the rename now decides it. The database
  dump is untouched: it is written as `pg_dump | gzip` under `set -o pipefail`,
  where a failure at either end of the pipe already fails the pipeline and
  nothing is renamed.

  Found by a new rule in [fleet-ops](https://github.com/heyvaldemar/fleet-ops)
  that asserts this property across every repository, written after one loop
  turned out to be missing it. Eighteen were.

## [2.0.0] - 2026-09-09

### Changed

- **PostgreSQL 14 → 17, which is a migration and not a restart.** Immich's own
  compose file pins PostgreSQL 14, and PostgreSQL 14 goes out of support on 12
  November 2026. Immich publishes the same VectorChord image on 15, 16 and 17,
  and its documentation supports anything from 14 up to 20, so this template
  pins 17: supported until November 2029, and no deployment started from here
  ever has to cross a major it did not choose.

  A data directory belongs to one major, so `docker compose up -d` is not the
  upgrade path. `./immich-upgrade-postgres.sh` dumps the database with the old
  server's own `pg_dump`, refuses to continue unless that dump reads back as a
  valid archive, removes only the PostgreSQL data volume, starts 17 alone,
  loads the dump, and brings the stack back up. VectorChord and pgvector come
  across in the dump as `CREATE EXTENSION` statements and the new image
  supplies them. `./update.sh` calls it when a release moves the major;
  `--dry-run` on either says what would happen. **Take your own copy of the
  dump it leaves behind**: once the old volume is removed it is the only one.
  The library volume is not touched.

### Added

- **The upgrade drill runs the migration.** Where a release changes the
  PostgreSQL major, CI no longer restarts the stack on the previous release's
  volumes — it writes a row into the previous release's database, runs
  `./immich-upgrade-postgres.sh`, and fails the build unless that row reads
  back from the new server. A migration nobody has run is a migration nobody
  should ship.

### Notes

- Verified before release: Immich 3.1.0 on PostgreSQL 17.6 with VectorChord
  0.4.3 and pgvector 0.8.0, sixty-six tables migrated, the eight backup and
  restore scenarios passing, and a marker row written on 14 readable on 17
  with the server healthy and no errors in its log.

## [1.0.0] - 2026-09-09

First release. A production deployment of Immich behind Traefik, built to the
fleet standard established in
[keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose).

### Added

- **Immich v3.1.0 behind Traefik with Let's Encrypt TLS.** Five images pinned
  by `tag@sha256:<digest>` in the compose `x-images` block: the server, the
  machine-learning service, Immich's own PostgreSQL 14 build carrying
  VectorChord 0.4.3 and pgvector 0.8.1, Valkey 9, and Traefik 3.7. The server
  and machine-learning pins carry the same version and CI fails the run if they
  ever disagree, because Immich ships them as one release.
- **Backups of both halves of the state.** A `pg_dump --clean --if-exists` of
  the database and a `tar.gz` of the library, each written to a `.partial` name
  and renamed only on success, with a `.failed` rename that keeps the evidence
  when a cycle fails. The library archive leaves out `thumbs`,
  `encoded-video` and Immich's own `backups` directory: the first two are
  rebuilt from the originals by a job in the web UI and together are usually
  larger than the originals, and the third holds dumps this loop already takes
  properly. `IMMICH_BACKUP_EXCLUDES=` archives everything.
- **Two restore scripts, database and library**, each of which validates the
  archive it was handed before it stops anything or deletes anything. The
  library script clears only the directories the archive carries, so a restore
  does not throw away thumbnails and transcodes that still belong to assets the
  archive holds.
- **Deployment Verification workflow.** shellcheck and actionlint, Trivy scans
  of all five pinned images, a daily freshness check, and a deploy job that
  requires the API to answer `{"res":"pong"}` through Traefik, the
  machine-learning container to answer the server over the internal network,
  both vector extensions to be present in the running database, a dump and an
  archive to be produced and readable, the eight backup and restore scenarios
  to pass, and Immich to come back up on the database the restore test replaced
  underneath it.
- **`update.sh`** moves between release tags, refuses to cross a major
  unattended, refuses to run over local changes, and names any variable that
  became required since the deployed version before anything moves.
- **Container hardening**: `no-new-privileges` on every service, `cap_drop:
  [ALL]` with a named add-back list on the reverse proxy, the database, the
  cache and the backups sidecar, resource limits and reservations on all six
  services, and a sixty-second `stop_grace_period` on the database and the
  cache so a checkpoint or a save is not cut short by SIGKILL.

### Notes for anyone adapting this from Immich's own compose file

- **No `command:` on the database.** Older instructions pass
  `shared_preload_libraries` and tuning arguments to the PostgreSQL container.
  Those settings live inside Immich's image now, selected between an SSD and an
  HDD profile by `DB_STORAGE_TYPE`, and passing them by hand is how a stack
  ends up with a database that will not start.
- **The cache is Valkey, not Redis**, following upstream. The service is still
  called `redis` because that is the hostname Immich defaults to.
- **The backups sidecar disables the healthcheck it inherits.** It runs the
  database image, whose built-in probe asks a PostgreSQL server that is not
  running in that container whether it is ready. Left inherited, the container
  is unhealthy forever and the upgrade drill waits for it.

[Unreleased]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.30...HEAD
[2.1.30]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.29...v2.1.30
[2.1.29]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.28...v2.1.29
[2.1.28]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.27...v2.1.28
[2.1.27]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.26...v2.1.27
[2.1.26]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.25...v2.1.26
[2.1.25]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.24...v2.1.25
[2.1.24]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.23...v2.1.24
[2.1.23]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.22...v2.1.23
[2.1.22]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.21...v2.1.22
[2.1.21]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.20...v2.1.21
[2.1.20]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.19...v2.1.20
[2.1.19]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.18...v2.1.19
[2.1.18]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.17...v2.1.18
[2.1.17]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.16...v2.1.17
[2.1.16]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.15...v2.1.16
[2.1.15]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.14...v2.1.15
[2.1.14]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.13...v2.1.14
[2.1.13]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.12...v2.1.13
[2.1.12]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.11...v2.1.12
[2.1.11]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.10...v2.1.11
[2.1.10]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.9...v2.1.10
[2.1.9]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.8...v2.1.9
[2.1.8]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.7...v2.1.8
[2.1.7]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.6...v2.1.7
[2.1.6]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.5...v2.1.6
[2.1.5]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.4...v2.1.5
[2.1.4]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.3...v2.1.4
[2.1.3]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.2...v2.1.3
[2.1.2]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.1...v2.1.2
[2.1.1]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.0.7...v2.1.0
[2.0.6]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.0.5...v2.0.6
[2.0.5]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.0.4...v2.0.5
[2.0.4]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.0.3...v2.0.4
[2.0.3]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.0.2...v2.0.3
[2.0.2]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v2.0.1...v2.0.2
[2.0.0]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/compare/v1.0.0...v2.0.0
[1.0.0]: https://github.com/heyvaldemar/immich-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0
