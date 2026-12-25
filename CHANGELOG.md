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

## [1.0.4] - 2026-12-25

### Contents

- Unlighthouse `0.20.0`, Wrangler `4.177.0`
- Node.js `26.15.1`, Chromium `159.0.8154.58`, Alpine `3.25.1`

### Changed

- Wrangler `4.177.0` (was `4.173.1`)

### Security

- Chromium `159.0.8154.58` (was `158.0.8127.107`) with the security fixes of Chrome 159
- Node.js `26.15.1`: CVE-2026-143945
- curl `8.24.0`, a security release, and OpenEXR `3.4.19`: CVE-2026-88384 and CVE-2026-133466
- BusyBox `1.38.0-r13`: CVE-2026-38753, CVE-2025-60876, CVE-2026-124747 and CVE-2026-38755

## [1.0.3] - 2026-12-13

### Contents

- Unlighthouse `0.20.0`, Wrangler `4.173.1`
- Node.js `26.15.0`, Chromium `158.0.8127.107`, Alpine `3.25.0`

### Changed

- Unlighthouse `0.20.0` (was `0.19.1`), Wrangler `4.173.1` (was `4.157.0`)

### Security

- Chromium `158.0.8127.107` with the security fixes of Chrome 157 and 158
- Node.js `26.15.0`, a security release, OpenSSL `3.5.10`, expat `2.11.0`, zlib `1.4` and Alpine `3.25.0` (was `3.24.3`)

## [1.0.2] - 2026-11-03

### Contents

- Unlighthouse `0.19.1`, Wrangler `4.157.0`
- Node.js `26.13.0`, Chromium `156.0.8078.79`, Alpine `3.24.3`

### Changed

- Node.js `26`, the LTS line `node:lts-alpine` points to now; Unlighthouse and Wrangler run on it unchanged

### Security

- Chromium `156.0.8078.79` with the security fixes of Chrome 156, several of them rated Critical by Google
- musl `1.2.6-r3` (CVE-2026-107891), expat `2.10.0` (CVE-2026-113351, CVE-2026-115506, CVE-2026-117610,
  CVE-2026-118370), brotli `1.2.1` (CVE-2026-111497); ffmpeg `8.1.3`, ca-certificates `20261020` and Alpine `3.24.3`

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
