# Talos Linux for the Raspberry Pi 5

Current Talos on a `raspberrypi/linux` kernel, so the Pi 5's onboard networking, USB and GPIO work. Every
release ships a raw disk image for the first install and an installer image for upgrades.

## Why this exists

- Stock Talos has no driver for the Pi 5 fan header, so it cannot control the fan.
- The Pi 5 NIC can still stall for 1 to 2 s on stock Talos 1.15.0. The `raspberrypi/linux` kernel has the fix.
- The official `rpi_5` overlay cannot boot a Pi 5 from NVMe on Talos 1.14. Talos 1.15.0 ships a fix, but nobody
  has confirmed it on the final release.
- This build pairs a `raspberrypi/linux` kernel, which has the fan driver, with the community overlay, whose
  U-Boot boots from NVMe.

Booting from an SD card, and fine with a fan at full speed? The official overlay may work for you and costs far
less maintenance. Use it. The audit of what upstream has caught up on is in
[docs/upstream.md](docs/upstream.md), and the plan to retire this repo is in [FUTURE_WORK.md](FUTURE_WORK.md).

## What is in the image

- Talos on a `raspberrypi/linux` kernel, built with the same clang, ThinLTO and hardened config as stock Talos.
- RP1 and BCM2712 south-bridge drivers, so the wired NIC, USB and GPIO work.
- 4K kernel pages.
- NVMe and PCIe built in.
- PCIe Gen 3 on for the NVMe slot, with `dtparam=pciex1_gen=3`. See [PCIe Gen 3](#pcie-gen-3).
- The Pi 5 boot chain on the EFI partition: U-Boot, `config.txt`, `bcm2712-rpi-5-b.dtb` and overlays.
- Wi-Fi and Bluetooth off, with `dtoverlay=disable-wifi` and `dtoverlay=disable-bt`.
- Energy Efficient Ethernet (EEE) off, with `dtparam=eee=off`. See [Network stalls](#network-stalls).
- Fan control always on, with `dtparam=cooling_fan=on`. See [docs/kernel.md](docs/kernel.md).
- Two system extensions: `iscsi-tools`, because Longhorn needs `iscsid`, and `util-linux-tools` for `fstrim`.

## Install

1. Set the Pi 5 bootloader to try NVMe. Flash the EEPROM with `BOOT_ORDER`, and for a third-party PCIe board
   with no ID EEPROM also `PCIE_PROBE=1`.
2. Download `metal-arm64-rpi5.raw.xz` from a [release](../../releases), and write it to the boot disk:

   ```
   xz -d metal-arm64-rpi5.raw.xz
   sudo dd if=metal-arm64-rpi5.raw of=/dev/<disk> bs=4M status=progress conv=fsync
   ```

   Use the whole device, not a partition. Find it with `lsblk` on Linux or `diskutil list` on macOS.

3. Slot the NVMe drive in and power on with no SD card. The Pi boots into Talos maintenance mode.
4. Configure it as usual, with `talosctl gen config` and `talosctl apply-config`.

## Upgrade

```
talosctl upgrade --nodes <node-ip> --image ghcr.io/yama6a/talos-raspberry-pi5:vX.Y.Z-N
```

- No reflash. Talos upgrades are atomic A/B with rollback.
- Pin `vX.Y.Z@sha256:...` and let Renovate bump the digest. The tag scheme is in
  [docs/releases.md](docs/releases.md).
- Before moving to a new Talos minor, read [docs/upgrade.md](docs/upgrade.md).

## Network stalls

The Pi 5 NIC, `end0`, can stop sending or lose its link. The image already does this about it:

- Its kernel has the [fix for the known cause of send stalls](https://github.com/raspberrypi/linux/pull/7667).
- EEE is off. EEE puts an idle link to sleep to save power, and the NIC can stall when the link wakes up. With the
  image's `config.txt`, `ethtool` cannot turn it back on.

If you still see stalls, add this document to the machine config. It turns off the offloads that build large
frames, and makes the NIC's queues as long as the hardware allows. It costs some CPU at high throughput.

```yaml
apiVersion: v1alpha1
kind: EthernetConfig
name: end0
rings:
  rx: 8192
  tx: 4096
features:
  tx-tcp-segmentation: false
  tx-generic-segmentation: false
  rx-gro: false
```

For a node that must recover without help, there is
[nic-keeper](https://github.com/pontiki-ab/talos-raspberry-pi5-cluster/blob/main/lib/k8s/nic-keeper.yaml). It is
a DaemonSet that pings the gateway and restarts the link when the pings fail.

## PCIe Gen 3

The image runs the NVMe slot at PCIe Gen 3, about twice the speed of the Pi 5's default, Gen 2. The setting comes
from the [community overlay](https://github.com/talos-rpi5/sbc-raspberrypi5/pull/1), which provides `config.txt`.

- Raspberry Pi [does not certify](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
  the Pi 5 for Gen 3 and warns that it can be unstable.
- It stays on because it is stable on the boards it was tested on, Rev 1.0 and Rev 1.1. See
  [#74](https://github.com/yama6a/talos-raspberry-pi5/issues/74).
- If you see NVMe or PCIe errors in `talosctl dmesg`, please open an issue. Name your board revision, NVMe board
  and drive.

To go back to Gen 2, change `pciex1_gen=3` to `pciex1_gen=2` in `config.txt` on the EFI partition. Every Talos
upgrade writes the file again, so repeat the change after each one.

## Build it yourself

```
make preflight  # checkouts, pkg.yaml rewrites, patch replay and the overlay port, no Docker
make build      # about 40 min cold on an M2 Pro, about 8 with a kernel cache hit
make validate   # partition layout, Pi 5 boot bits, kernel label, extensions and their libraries
```

- Needs an arm64 host, Docker with about 60 GB free, GNU make 4 or later, and
  `git curl jq go python3 perl crane`. See the [build runbook](docs/runbooks/build.md).
- To build a variant, edit [`versions.env`](versions.env) or [`kernel/pi5-rpi.fragment`](kernel/pi5-rpi.fragment).
- A fork publishes to its own GHCR namespace with no further edits.

## Known gaps

- **USB boot does not work.** USB comes up only once Linux has, not in U-Boot.
- **One board tested.** Only a Raspberry Pi 5 (8 GB) with a 52Pi RS-P11 NVMe board. The CM5 and other
  carriers are plausible but unverified.
- **No hardware test in CI.** Validation is offline: layout, boot bits, kernel label, extensions. First boot
  on real hardware is on you.

## Docs

| Doc | Holds |
|---|---|
| [docs/build.md](docs/build.md) | how the build works and why: the three rebases, caches, patch gating |
| [docs/kernel.md](docs/kernel.md) | why a fork kernel, and why its version is derived, never pinned |
| [docs/releases.md](docs/releases.md) | tag scheme, build revisions, what triggers a build |
| [docs/upgrade.md](docs/upgrade.md) | what a Talos minor can move, and upgraded versus fresh nodes |
| [docs/upstream.md](docs/upstream.md) | what upstream has caught up on, what has not, and the evidence |
| [FUTURE_WORK.md](FUTURE_WORK.md) | how to retire this repo, and the test plan to get there |

Procedures live in [docs/runbooks/](docs/runbooks): building, upgrading Talos, and verifying or cutting a
release.

## Credits

This rebases work other people did first.

- [talos-rpi5/talos-builder](https://github.com/talos-rpi5/talos-builder) is the reference community build.
  `build/Makefile.talos` adapts its Makefile. For a prebuilt Pi 5 image with less machinery, start there.
- [talos-rpi5/sbc-raspberrypi5](https://github.com/talos-rpi5/sbc-raspberrypi5) is the overlay that puts the
  Pi 5 boot chain on the EFI partition. [talos-rpi5/u-boot](https://github.com/talos-rpi5/u-boot) is the
  U-Boot fork behind it. This build uses both as they are.
- [siderolabs/talos](https://github.com/siderolabs/talos), [siderolabs/pkgs](https://github.com/siderolabs/pkgs)
  and [siderolabs/extensions](https://github.com/siderolabs/extensions) are Talos, its kernel recipe and the
  system extensions.
- [siderolabs/sbc-raspberrypi](https://github.com/siderolabs/sbc-raspberrypi) is the official overlay,
  including `rpi_5`.
- [raspberrypi/linux](https://github.com/raspberrypi/linux) is the kernel fork with the RP1 and BCM2712
  drivers. [raspberrypi/firmware](https://github.com/raspberrypi/firmware) maps a kernel version to a commit.
- Two write-ups made the first build possible:
  [kcirtap.io](https://kcirtap.io/posts/talos-rpi5-custom-kernel-build/) and
  [rcwz.pl](https://rcwz.pl/2025-10-04-installing-talos-on-raspberry-pi-5/).

## License

The code here is [MIT](LICENSE). The published images combine GPL-2.0, MPL-2.0 and other works, each under its
own license. [NOTICE](NOTICE) has the breakdown and the source pointer.
