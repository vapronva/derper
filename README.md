# Tailscale DERP Server Container Image

> _pretty derby, huh?_

## Original Project Attribution

This project includes components from:

- **Tailscale** ([`derper`](https://pkg.go.dev/tailscale.com/cmd/derper) — "Designated Encrypted Relay for Packets" server, part of [Tailscale](https://tailscale.com))
  - Developed by [Tailscale Inc.](https://github.com/tailscale) and [Contributors](https://github.com/tailscale/tailscale/graphs/contributors)
  - Available on [GitHub](https://github.com/tailscale/tailscale)
  - Licensed under the [BSD 3-Clause License](https://github.com/tailscale/tailscale/blob/main/LICENSE)
- **derper-docker**
  - Original Dockerfile from [derper-docker](https://github.com/kaaanata/derper-docker) by [Kanata](https://github.com/kaaanata)
  - Licensed under the [GNU General Public License v3.0](https://github.com/kaaanata/derper-docker/blob/main/LICENSE)

## Changes Made

### To the [Original `derper-docker` Dockerfile](https://github.com/kaaanata/derper-docker/blob/main/Dockerfile)

- One shared [Dockerfile](./Dockerfile) for Alpine and Fedora
- Changed runtime base image from `ubuntu` to `alpine:3` or the latest GA `fedora`, and builder from `golang:latest` to a pinned `golang` Alpine image
- Added Go module mirror support via `MIRROR_GO_URL`
- Build `derper` from a Tailscale source tree instead of `go install tailscale.com/cmd/derper@<version>`
- Cross-compile `derper` on the build host for every target architecture instead of compiling under emulation

### To `derper` Itself ([`src/patches`](./src/patches))

[`common`](./src/patches/common) patches apply to every image and [`performance`](./src/patches/performance) patches only to performance images. A `tag` or `main` subdirectory limits its patches to that source pin.

- [`10-ace-configurable-allowed-targets`](./src/patches/common/10-ace-configurable-allowed-targets.patch): makes the embedded ACE proxy's allowed `CONNECT` targets configurable via `-ace-allowed-target` and dials public addresses only
- [`20-startup-validation`](./src/patches/common/20-startup-validation.patch): rejects stray positional arguments, invalid TLS hostnames, empty mesh targets, and an unbindable STUN port at startup
- [`30-derp-correctness`](./src/patches/common/30-derp-correctness.patch): fixes reconnect notifications, mesh forwarding errors, drop attribution, and queue timing
- [`40-custom-bootstrap-dns-names`](./src/patches/common/40-custom-bootstrap-dns-names.patch): publishes any `-bootstrap-dns-names` hostname again instead of exiting on non-Tailscale ones
- [`10-derp-reader-buffer`](./src/patches/performance/10-derp-reader-buffer.patch): 4 KiB standing read buffer (up from 1 KiB)
- [`20-derp-sendqueue-deadline`](./src/patches/performance/20-derp-sendqueue-deadline.patch): 256-packet send queues that drop by age instead of only by depth

## Container Images

- Alpine: `docker.horse/oss-images/derper/derper-alpine`
- Fedora: `docker.horse/oss-images/derper/derper-fedora`

### Tags for Container Images

| Source         | Patches              | Tags                                                                                                               |
| -------------- | -------------------- | ------------------------------------------------------------------------------------------------------------------ |
| Pinned release | Common               | `latest`, `<major>`, `<major>.<minor>`, `<version>`                                                                |
| Pinned main    | Common               | `main`                                                                                                             |
| Pinned release | Common + performance | `performance`, `latest-performance`, `<major>-performance`, `<major>.<minor>-performance`, `<version>-performance` |
| Pinned main    | Common + performance | `main-performance`                                                                                                 |

`<version>` is the release pin's [`VERSION.txt`](./src/tailscale/VERSION.txt).

### Source Pins

- [`src/tailscale`](./src/tailscale) pins the latest Tailscale release tag.
- [`src/tailscale-main`](./src/tailscale-main) pins a commit on upstream `main`; its images report main's `VERSION.txt` plus `+sha.<commit>`.

### Example Usage of Container Images

```bash
docker run -d \
  -e DERP_DOMAIN=derp.example.com \
  -e DERP_CERT_MODE=letsencrypt \
  -p 443:443 -p 3478:3478/udp -p 80:80 \
  -v derper-state:/var/lib/derper \
  docker.horse/oss-images/derper/derper-alpine:latest
```

### Environment Variables in Container Images

| Variable                           | Default                      | Description                                                                |
| ---------------------------------- | ---------------------------- | -------------------------------------------------------------------------- |
| `DERP_DOMAIN`                      | _(empty)_                    | Hostname for the DERP server (required for TLS)                            |
| `DERP_CONFIG`                      | `/var/lib/derper/derper.key` | Persistent server identity file                                            |
| `DERP_CERT_MODE`                   | `letsencrypt`                | Certificate mode (`letsencrypt`, `manual`, `gcp`)                          |
| `DERP_CERT_DIR`                    | `/var/lib/derper/certs`      | Directory for TLS certificates                                             |
| `DERP_ACME_EMAIL`                  | _(empty)_                    | ACME account contact email address                                         |
| `DERP_ADDR`                        | `:443`                       | HTTPS listen address                                                       |
| `DERP_STUN`                        | `true`                       | Enable STUN server                                                         |
| `DERP_STUN_PORT`                   | `3478`                       | STUN listen port                                                           |
| `DERP_HTTP_PORT`                   | `80`                         | HTTP listen port                                                           |
| `DERP_HOME`                        | _(empty)_                    | Root path: URL, `blank`, or empty for default                              |
| `DERP_BOOTSTRAP_DNS_NAMES`         | _(empty)_                    | Comma-separated hostnames for /bootstrap-dns                               |
| `DERP_VERIFY_CLIENTS`              | `false`                      | Verify clients through a mounted tailscaled socket                         |
| `DERP_VERIFY_CLIENT_URL`           | _(empty)_                    | URL for client verification                                                |
| `DERP_VERIFY_CLIENT_URL_FAIL_OPEN` | `true`                       | Allow clients if verification URL is unreachable                           |
| `DERP_MESH_PSK_FILE`               | _(empty)_                    | Path to mounted mesh pre-shared key file                                   |
| `TAILSCALE_DERPER_MESH_KEY`        | _(empty)_                    | Mesh key written to a private runtime file; overrides `DERP_MESH_PSK_FILE` |
| `DERP_MESH_WITH`                   | _(empty)_                    | Comma-separated DERP hostnames to mesh with                                |
| `DERP_ACE`                         | `false`                      | Enable the embedded ACE `CONNECT` proxy (`-ace`)                           |
| `DERP_ACE_ALLOWED_TARGET`          | `controlplane.tailscale.com` | ACE allow-list of control-plane hostnames (`-ace-allowed-target`)          |

`DERP_VERIFY_CLIENTS` and `DERP_VERIFY_CLIENT_URL` do not apply to ACE: with `DERP_ACE=true`, anyone who can reach the TLS listener can open `CONNECT` tunnels to the allow-listed hosts.

Tailscale clients from 1.106 on only ask DERP for Tailscale's own hostnames. Other `DERP_BOOTSTRAP_DNS_NAMES` entries are still published at `/bootstrap-dns`, where only older clients look them up.

#### Tuning via Environment Variables in Container Images

| Variable                                         | Default                   | Description                                                                                                      |
| ------------------------------------------------ | ------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `TS_DEBUG_DERP_PER_CLIENT_SEND_QUEUE_DEPTH`      | `32` (performance: `256`) | Packets buffered per destination                                                                                 |
| `TS_DEBUG_DERP_PER_CLIENT_SEND_QUEUE_MAX_AGE_MS` | `3`                       | Performance images only: drop a non-disco packet queued longer than this if more wait behind it; `0` disables it |
