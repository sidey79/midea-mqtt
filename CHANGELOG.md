# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Entries below 0.4.0 were reconstructed from the commit history after the fact.

## [Unreleased]

## [0.4.21] - 2026-12-23

### Dependencies

- Update the python image to digest 8ecf205.
- Update python from 3.13 to 3.15.
- Update python from 3.13-slim to 3.15-slim.

## [0.4.20] - 2026-12-19

### Dependencies

- Update the python image to digest 608ead8.

## [0.4.19] - 2026-12-14

### Dependencies

- Update msmart-ng from ==2026.9.0 to ==2026.11.1.

## [0.4.18] - 2026-12-10

### Dependencies

- Update the gcr.io/distroless/python3-debian13 image to digest d8a7b1a.

## [0.4.17] - 2026-12-05

### Dependencies

- Update the gcr.io/distroless/python3-debian13 image to digest 60f4334.

## [0.4.16] - 2026-11-28

### Dependencies

- Update the python image to digest 168d3a5.

## [0.4.15] - 2026-11-27

### Dependencies

- Update the python image to digest 7249d55.

## [0.4.14] - 2026-11-26

### Dependencies

- Update the gcr.io/distroless/python3-debian13 image to digest 7fa0d47.

## [0.4.13] - 2026-11-25

### Dependencies

- Update the gcr.io/distroless/python3-debian13 image to digest 4d4b3e4.

## [0.4.12] - 2026-11-24

### Dependencies

- Update the gcr.io/distroless/python3-debian13 image to digest 3f3fd24.

## [0.4.11] - 2026-11-13

### Dependencies

- Update the gcr.io/distroless/python3-debian13 image to digest 60faad2.

## [0.4.10] - 2026-11-10

### Dependencies

- Update the gcr.io/distroless/python3-debian13 image to digest 5bac3c3.

## [0.4.9] - 2026-11-08

### Dependencies

- Update the python image to digest e48f59c.

## [0.4.8] - 2026-11-05

### Dependencies

- Update the python image to digest 09a17ca.
- Update paho-mqtt from ==2.1.0 to ==2.2.0.

## [0.4.7] - 2026-11-03

### Dependencies

- Update the python image to digest ae14d4c.

## [0.4.6] - 2026-11-01

### Dependencies

- Update the gcr.io/distroless/python3-debian13 image to digest 9a1ed29.

## [0.4.5] - 2026-10-28

### Dependencies

- Update the python image to digest 2d44738.

## [0.4.4] - 2026-10-27

### Dependencies

- Update the python image to digest b3575dc.

## [0.4.3] - 2026-10-24

### Dependencies

- Update the gcr.io/distroless/python3-debian13 image to digest 0db804f.

## [0.4.2] - 2026-10-24

### Dependencies

- Update the python image to digest d98cc29.

## [0.4.1] - 2026-10-22

### Dependencies

- Update the python image to digest 57b29a7.

### Changed

- Every merge to `main` that touches a file shipped in the image
  (`Dockerfile`, `requirements.txt`, `midea_mqtt_bridge.py`) and leaves
  `VERSION` untouched now cuts its own patch release automatically: the
  pipeline raises the patch version, turns the pending `Unreleased` entries
  into a dated section, and publishes, no separate release pull request
  needed. A change that needs more than a patch still gets its version raised
  deliberately in the same pull request. An image-relevant merge without a
  pending changelog entry now fails the pipeline instead of merging silently.

## [0.4.0] - 2026-09-22

### Dependencies

- Update msmart-ng from ==2026.8.0 to ==2026.9.0.
- Update the python image to digest 8d9d0b8.

### Added

- Dependency updates that end up inside the image — base image digests in the
  `Dockerfile` as well as the Python packages in `requirements.txt` — now raise
  the patch version and bring their own changelog section, so they ship as a
  regular patch release instead of waiting for one. When other entries are
  already pending, the version is left alone and the update is only recorded
  under `[Unreleased]`, so it ships with the next release that is cut
  deliberately — picking that version stays a human decision, but the update is
  never merged silently. These entries live under their own `### Dependencies`
  heading at the top of the section and name the package and both versions, so
  a bot entry never mixes into the hand-written notes of a pending release.
- Releasing a version now creates an annotated git tag `vMAJOR.MINOR.PATCH` and
  a GitHub release. The release notes are the changelog section for that
  version; pre-releases are marked as such.
- A release aborts before anything is published if `CHANGELOG.md` has no section
  for the version being released.
- State payloads now include `sound` and `supports_sound`, matching the
  `sound` property `msmart-ng` 2026.9.0 added to replace the undecoded
  `buzzer` capability. Commands accept `sound` and keep `beep` as an alias so
  older `msmart-ng` versions that only expose `beep` keep working.

### Changed

- Container images are published only when a release is cut, that is when
  `VERSION` changes on `main`. Merging a change without a version bump no longer
  produces a published image.

### Removed

- The `sha-<commit>` image tag. Every published image now belongs to exactly one
  release. Pin `x.y.z` instead; for tracing an image back to its commit, the
  image carries the `org.opencontainers.image.revision` label.

## [0.3.0] - 2026-09-07

### Changed

- The runtime image is built on a distroless base. pip is no longer part of the
  shipped image, and the interpreter moved from Python 3.14 to 3.13. The image
  shrank from roughly 140 MB to 74 MB.
- Base image digest updates from Renovate.

### Added

- Trivy vulnerability scan in the image pipeline. Findings are printed to the job
  log and uploaded to the GitHub Security tab; they do not fail the build.

### Security

- Dropping pip from the image resolved two HIGH advisories that came from pip's
  vendored dependencies: msgpack 1.1.2 (GHSA-6v7p-g79w-8964) and setuptools
  70.3.0 (CVE-2025-47273). Neither was used at runtime.

## [0.2.0] - 2026-08-23

Version bump only. The content is identical to 0.1.2.

## [0.1.2] - 2026-08-23

### Added

- Diagnostic telemetry from msmart-ng in the state payload: compressor
  frequency, current and voltage, indoor and outdoor coil temperatures,
  discharge pipe temperature, target and actual indoor fan speed, water pump
  state, outdoor unit power, and horizontal and vertical louver angles. The
  bridge enables the corresponding msmart-ng data request groups.

### Fixed

- Discovery no longer requires a token and key pair.
- Discovery output includes the discovered port.
- Discovery output is flushed before exit, so nothing is lost in one-shot runs.

### Changed

- msmart-ng updated to 2026.8.0.
- `actions/setup-python` updated to v7, base image digests updated.

## [0.1.1] - 2026-07-04

### Added

- One-shot discovery workflow with `docker-compose.discovery.yml`.
- Flash and fresh air controls exposed over MQTT: `flash`, `supports_flash`,
  `fresh_air_fan_speed` and `supports_fresh_air`. `flash_cool` remains available
  as a compatibility alias for the upstream rename of Jet Cool to Flash.

### Fixed

- Eco and turbo use the public msmart-ng attributes.
- No fallback to private flash commands.

### Changed

- Version tags are published only when `VERSION` actually changes.
- The compose example uses the published GHCR image.
- msmart-ng updated to 2026.7.0, python base image pinned by digest.

## [0.1.0] - 2026-07-01

### Added

- Standalone Midea and PortaSplit MQTT bridge, usable with any MQTT consumer,
  including FHEM MQTT2 examples.
- Discovery override for a one-shot device lookup.
- Docker image pipeline publishing multi-arch images for `linux/amd64` and
  `linux/arm64` to GHCR, with `VERSION` as the single source of the version.
