# Changelog

All notable changes to this project are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
the versioning follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

| Part | Raised when |
|---|---|
| **MAJOR** | existing commands or CI jobs can break — a removed tool, a changed default path, a Node.js line a tool no longer runs on |
| **MINOR** | a tool or a default is added |
| **PATCH** | a rebuild with updated packages or a fix |

**A release is a git tag `X.Y.Z`.** CI builds `X.Y.Z`, `X.Y` and `X` from it for `linux/amd64` and `linux/arm64`, moves
`latest` and creates the GitHub release from the entry below. Each release entry names the contained versions:
Unlighthouse, Wrangler, Node.js, Chromium and Alpine. The weekly `latest` builds are not listed here.

## [1.0.1] - 2026-10-18

### Contents

- Unlighthouse `0.19.1`, Wrangler `4.151.1`
- Node.js `24.22.0`, Chromium `155.0.8059.39`, Alpine `3.24.2`

### Security

- The packages of the base image are upgraded as well (`apk upgrade`). `apk add` only installs what is missing, so
  1.0.0 kept OpenSSL `3.5.8` from `node:lts-alpine`, although Alpine `3.24` already offered `3.5.9`, a security
  release whose most severe fix is rated High. The upgrade also brings the zlib fix for CVE-2026-85091 and the
  security updates of the X11 libraries Chromium uses

## [1.0.0] - 2026-10-18

### Contents

- Unlighthouse `0.19.1`, Wrangler `4.151.1`
- Node.js `24.22.0`, Chromium `155.0.8059.39`, Alpine `3.24.2`

### Added

- Releases from git tags `X.Y.Z` with the image tags `X.Y.Z`, `X.Y` and `X`, and a GitHub release from this changelog

### Changed

- The pipeline tests the image (`unlighthouse --version`, `wrangler --version`) before it pushes it, so a broken build
  no longer reaches a registry
- Registry logins and the Docker Hub description upload take their tokens over stdin or the environment instead of the
  command line
- Image labels: the version comes from the tag, the maintainer address is `info@epicsoft.one`

### Fixed

- The Compose example passes `--desktop` (was `--dekstop`) and no longer carries the obsolete `version` key
