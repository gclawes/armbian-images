# armbian-images

**Public download site** for custom Armbian images.

Images are built by the private workflow in [`gclawes/armbian-images-build`](https://github.com/gclawes/armbian-images-build) and published here as [GitHub Releases](https://github.com/gclawes/armbian-images/releases).

## Downloads

Open **[Releases](https://github.com/gclawes/armbian-images/releases)** — assets are public and do not require authentication.

### Current targets

| Image | Board | Notes |
|-------|--------|--------|
| `turing-rk1` | [Turing RK1](https://turingpi.com/) | Debian trixie, edge kernel, cloud-init, systemd-networkd — kubespray node base |

## Flashing

1. Download the `.img.xz` (and optional `.sha`) from the latest release for your board.
2. Decompress and write to NVMe/SD with your usual tool (`dd`, balenaEtcher, `armbian-install` from the eMMC helper OS, etc.).
3. Per-node cloud-init: edit `/boot/user-data` and `/boot/meta-data` on the boot partition before first boot (hostname, etc.).

## Source / build config

Build definitions, userpatches, and CI live in the private repo  
**https://github.com/gclawes/armbian-images-build** (not public).
