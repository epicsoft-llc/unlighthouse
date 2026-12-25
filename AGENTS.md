# AGENTS.md

Guidance for AI coding agents and contributors working in this repository.

## What this repository is

There is no application source here. The repo produces the `epicsoft/unlighthouse` Docker
image: [Unlighthouse](https://unlighthouse.dev/) and [Wrangler](https://developers.cloudflare.com/workers/wrangler/)
with Chromium on Alpine, based on the official `node` LTS image. Everything is one
Dockerfile, a default `unlighthouse.config.ts` and a GitLab CI pipeline; `README.md` is the
published Docker Hub description and is uploaded by the pipeline, so it is part of the
release artifact, not just documentation.

| | |
|---|---|
| **Repository** | developed on `gitlab.com/epicsoft-networks/unlighthouse` (branch `main`), mirrored to `github.com/epicsoft-llc/unlighthouse` |
| **Registries** | `registry.gitlab.com/epicsoft-networks/unlighthouse` and Docker Hub `epicsoft/unlighthouse` |
| **Platforms** | `linux/amd64` and `linux/arm64` |

The base image and the npm packages are not pinned on purpose: the weekly build always
takes the newest Node LTS, Unlighthouse and Wrangler.

## Tags

| Tags | Built from | Content |
|---|---|---|
| `latest` | branch `main`, rebuilt weekly by a scheduled pipeline | always the newest packages |
| `X.Y.Z`, `X.Y`, `X` | a git tag `X.Y.Z` | frozen at release time — the only tags a deployment should pin; a release also moves `latest` |

Versioning follows Semantic Versioning, the rules are at the top of `CHANGELOG.md`.

## Pipeline structure (`.gitlab-ci.yml`)

| Job | Trigger | Action |
|---|---|---|
| `latest` | branch `main` (push, weekly schedule) | build and test the runner's platform, then build both platforms and push `latest` to both registries |
| `release` | tag `X.Y.Z` | fails unless `CHANGELOG.md` has `## [X.Y.Z] - <date>`; same build, pushes `X.Y.Z`, `X.Y`, `X` and `latest` to both registries |
| `uploadReadme` | branch `main` | README as Docker Hub description, at most 25,000 characters |
| `github-release` | tag `X.Y.Z`, after `release` | waits for the tag on GitHub, creates the release from the `CHANGELOG.md` entry |
| `DEP:image`, `SEC:image` | default branch | warn about updates and known vulnerabilities in the published images, see [image-check](https://gitlab.com/epicsoft-networks/ci/-/blob/main/image-check/README.md) |

The test (`unlighthouse --version`, `wrangler --version`) runs **before** the push — a
broken image never reaches a registry. A multi-platform build cannot be loaded locally,
so the runner's own platform is built and tested first; the push build reuses those
layers from the builder cache. The `docker:dind` service runs with TLS, which buildx
only takes from a Docker context — hence `docker context create dind` before
`docker buildx create`. Building `linux/arm64` on an `amd64` runner needs QEMU
(`binfmt_misc`) on the runner host.

CI variables: `DOCKER_HUB_USER`, `DOCKER_HUB_TOKEN`, `GITHUB_TOKEN` (masked, protected —
so the tags must be protected (`*.*.*`) or the jobs see no token).

**GitHub mirror:** a push mirror in the GitLab project settings (Repository → Mirroring
repositories) with its own token — not part of the pipeline. `GITHUB_TOKEN` is only for
`github-release`, which waits until the mirror has pushed the tag. Changes are never
pushed to GitHub directly; the mirror would overwrite them.

## Release checklist

- `CHANGELOG.md`: `## [X.Y.Z] - <date>` — the tag jobs fail without it, `github-release`
  takes the notes from exactly that heading
- The entry names the contained versions under `### Contents` — Unlighthouse, Wrangler,
  Node.js, Chromium and Alpine. The tag build installs the newest packages, so read them
  from the current weekly image right before tagging:
  `docker run --rm epicsoft/unlighthouse:latest sh -c 'cat /etc/alpine-release; node --version; unlighthouse --version; wrangler --version; chromium-browser --version'`
- `README.md`: the `## Versions` section, if versions changed
- Tag on `main`, **without `v`**: `X.Y.Z`

## Local build / test commands

```bash
docker build --pull --no-cache -t unlighthouse:local . \
  --build-arg BUILD_DATE=$(date -u +'%Y-%m-%dT%H:%M:%SZ')
docker run --rm unlighthouse:local unlighthouse --version
docker run --rm unlighthouse:local wrangler --version
```

## Conventions

- `.editorconfig`: 2-space indent, LF, UTF-8, final newline, trailing whitespace
  trimmed (except Markdown), 120 cols (180 for YAML, off for Markdown);
  `.gitattributes` keeps LF in the repository.
- Commit messages use `feat:` / `fix:` / `ci:` / `chore:` prefixes.
- Dockerfile style: one `RUN` per concern, packages one per line with `\`
  continuations, upstream reference URLs as `####` comments above the block.
- `apk --no-cache upgrade` comes before `apk add`: `apk add` never upgrades the packages
  of the base image, so their security fixes would only arrive with the next base image.
- `CHANGELOG.md`: an entry goes under the version of its release tag; as long as the
  tag does not exist, the heading is only the date (`## YYYY-MM-DD`), never `[Unreleased]`.
