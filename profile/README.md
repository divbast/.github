<!--
SPDX-License-Identifier: BSD-2-Clause
SPDX-FileCopyrightText: 2026 Aryan Ameri <github@aryan.ameri.coffee>
-->

# divbast

Hardened container images of self-hosted open-source apps.

Each image is built to run with as little as it can: no Linux
capabilities where the app allows it, a read-only root filesystem, a
non-root user, no shell and no package manager. What an image promises is
written down in its repository as a confinement contract, and its tests
run the image under exactly that confinement, so a check never passes
under looser settings than the image ships with.

## Images

| App | Image | Repository |
|---|---|---|
| [Baikal](https://github.com/sabre-io/Baikal), CalDAV and CardDAV | `ghcr.io/divbast/baikal` | [baikal-oci-image](https://github.com/divbast/baikal-oci-image) |
| [Bazarr](https://github.com/morpheus65535/bazarr), subtitle manager for Sonarr and Radarr | `ghcr.io/divbast/bazarr` | [bazarr-oci-image](https://github.com/divbast/bazarr-oci-image) |
| [Calibre](https://github.com/kovidgoyal/calibre) and [Calibre-Web](https://github.com/janeczku/calibre-web), e-book library (Calibre's Content Server and Calibre-Web on one library; Calibre-Web from its master branch) | `ghcr.io/divbast/calibre` | [calibre-oci-image](https://github.com/divbast/calibre-oci-image) |
| [changedetection.io](https://github.com/dgtlmoon/changedetection.io), web page change detection and notification | `ghcr.io/divbast/changedetection` | [changedetection-oci-image](https://github.com/divbast/changedetection-oci-image) |
| [Chromium](https://www.chromium.org/), remote browser for Chrome DevTools Protocol clients such as Playwright and Puppeteer | `ghcr.io/divbast/chromium` | [chromium-oci-image](https://github.com/divbast/chromium-oci-image) |
| [Invidious](https://github.com/iv-org/invidious) and [its companion](https://github.com/iv-org/invidious-companion), front end for YouTube (both from their master branches) | `ghcr.io/divbast/invidious` | [invidious-oci-image](https://github.com/divbast/invidious-oci-image) |
| [LibreSpeed](https://github.com/librespeed/speedtest), speed test | `ghcr.io/divbast/librespeed` | [librespeed-oci-image](https://github.com/divbast/librespeed-oci-image) |
| [Lidarr](https://github.com/Lidarr/Lidarr), music collection manager (v4 nightly, the develop line) | `ghcr.io/divbast/lidarr` | [lidarr-oci-image](https://github.com/divbast/lidarr-oci-image) |
| [PostgreSQL](https://www.postgresql.org/), database server (PostgreSQL 19) | `ghcr.io/divbast/postgres` | [postgres-oci-image](https://github.com/divbast/postgres-oci-image) |
| [Prowlarr](https://github.com/Prowlarr/Prowlarr), indexer manager | `ghcr.io/divbast/prowlarr` | [prowlarr-oci-image](https://github.com/divbast/prowlarr-oci-image) |
| [Radarr](https://github.com/Radarr/Radarr), movie collection manager | `ghcr.io/divbast/radarr` | [radarr-oci-image](https://github.com/divbast/radarr-oci-image) |
| [SABnzbd](https://github.com/sabnzbd/sabnzbd), Usenet downloader (every release tag, pre-releases included) | `ghcr.io/divbast/sabnzbd` | [sabnzbd-oci-image](https://github.com/divbast/sabnzbd-oci-image) |
| [Seerr](https://github.com/seerr-team/seerr), media request manager for Jellyfin, Plex and Emby | `ghcr.io/divbast/seerr` | [seerr-oci-image](https://github.com/divbast/seerr-oci-image) |
| [Sonarr](https://github.com/Sonarr/Sonarr), TV series manager (v5 beta, the develop line) | `ghcr.io/divbast/sonarr` | [sonarr-oci-image](https://github.com/divbast/sonarr-oci-image) |
| [WriteFreely](https://github.com/writefreely/writefreely), federated blogging | `ghcr.io/divbast/writefreely` | [writefreely-oci-image](https://github.com/divbast/writefreely-oci-image) |

## How images change

Everything a build names is pinned by version or digest; the C libraries
compiled into the FrankenPHP binary are the exception, resolved at build
time.
Renovate proposes each update as a pull request and adds it to the merge
queue only once every test on it has passed. A merge never
publishes on its own: each image's daily run publishes when its main
branch has moved, so users see at most one new image a day.

## Reporting a security problem

Use **private vulnerability reporting** on the affected repository
(Security, then Report a vulnerability). See [SECURITY.md](https://github.com/divbast/.github/blob/main/SECURITY.md).
