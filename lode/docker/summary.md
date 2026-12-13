# Docker Image Build

Source of truth: `Dockerfile`, `Makefile`.

## Shape of the image

```mermaid
flowchart LR
    subgraph php-base["php-base (FLAVOUR switch)"]
        PB[php:X-cli / php:X-alpine<br/>+ tool & lib deps]
    end
    subgraph builder-base["builder-base"]
        BB[php-base + PHPIZE_DEPS<br/>+ docker-php-source extract]
    end
    AST[ast-downloader<br/>nikic/php-ast source]
    PIE[pie-downloader<br/>pie.phar, sha256-verified]
    TB[toolbox / tool builders]
    FINAL[final image<br/>/tools/toolbox entrypoint]

    PB --> BB --> AST
    BB --> PIE
    BB --> TB
    AST --> TB
    PIE --> TB
    TB --> FINAL
```

## Build arguments

| Arg | Default | Purpose |
|---|---|---|
| `PHP_VERSION` | `8.5` | php:{X}-cli / -alpine base image |
| `FLAVOUR` | `alpine` | selects `-debian` / `-alpine` stage variants |
| `TOOLBOX_VERSION` | e.g. `1.114.0` | pins the toolbox build that installs tools |
| `PIE_VERSION` | e.g. `1.6.4` | pins the PIE PHAR release (extension installer, fetched in `pie-downloader`) |
| `PIE_SHA256` | release asset digest | verifies the downloaded `pie.phar` |
| `TOOLBOX_EXCLUDED_TAGS` | `exclude-php:${PHP_VERSION}` | hides incompatible tools per PHP version |
| `INSTALLATION_DATE` | set by CI | freshness stamp for daily rebuilds |
| `TARGETARCH`/`BUILDPLATFORM` | buildx | multi-arch (amd64 + arm64) support |

## Invariants

- Tools and their per-PHP-version compatibility are defined in `jakzal/toolbox`, not here. A tool that fails on 8.5 must be tagged `exclude-php:8.5` in toolbox — never patched around in this Dockerfile.
- Third-party PHP extensions install via PIE (`pie install --no-cache <vendor>/<package>` from a `builder-base`-based stage, e.g. `pcov-builder`); stable versions float on the latest compatible stable. Never reintroduce `pecl`/pear. PIE itself is pinned (`PIE_VERSION` + `PIE_SHA256`) and requires PHP ≥ 8.1.
- The toolbox lands at `/tools/toolbox` and is how the image runs tools (`docker run jakzal/phpqa <tool>`, `php /tools/toolbox test`).
- Package installs use buildkit cache mounts keyed by arch: `id=apt-${TARGETARCH}`, `id=apk-${TARGETARCH}`, etc.
- Final image ships runtime deps only (zlib, libzip, bzip2, icu, git, graphviz, jq, make, unzip, gpg, openssh-client); compile deps stay in `builder-base`.

## Local commands

```bash
make build-debian PHP_VERSION=8.5   # → jakzal/phpqa:latest
make build-alpine  PHP_VERSION=8.5   # → jakzal/phpqa:alpine
make devkit && make update-readme-tools
```

Related: `../practices.md`, `../ci-cd/summary.md`.
