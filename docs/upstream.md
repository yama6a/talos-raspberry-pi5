# Why this repo exists

One upstream gap and one missing test keep this build alive. This is the audit and its evidence, so nobody has
to redo it.

## The gaps

| Gap | Talos 1.14, overlay v0.2.2 | Talos 1.15.0, overlay v0.3.1 |
|---|---|---|
| NVMe boot | no. U-Boot 2026.01 has no BCM2712 PCIe driver, so it cannot read the disk the firmware loaded it from | fix shipped, not confirmed. U-Boot 2026.10 has the driver, and the overlay patches its hang on boards with the D0 stepping of the BCM2712 |
| fan control | no. Vanilla Linux has no RP1 PWM driver, so the Active Cooler does not spin | no |

- The NVMe gap decides whether a node boots at all. The fan gap has a workaround without speed control.
- Image Factory picks the overlay version by Talos version. So a 1.14 node cannot get overlay v0.3.1 there.

## The test that showed the U-Boot gap

An HA node was upgraded to an Image Factory image with `overlay: rpi_5` plus `siderolabs/iscsi-tools` and
`siderolabs/util-linux-tools`. The upgrade itself did the right things:

```
probing bootloader on "/dev/nvme0n1"
found GRUB bootloader on "/dev/nvme0n1"
executing: grub-install --boot-directory=/boot --removable --efi-directory=/boot/EFI --target=arm64-efi /dev/nvme0n1
META: loading from /dev/nvme0n1p4
```

Then the node rebooted and never came back, with no layer-2 presence at all:

```
arp -n <node>     ->  (incomplete)
nc -vz <node> 50000 -> no route to host
```

- Recovery took a reflash of the NVMe and a rejoin.
- Before trying this on a node you care about: a replaced node needs its stale etcd member removed and its
  node-local PVCs deleted.

## Root cause on Talos 1.14

- `installers/rpi_5` in the official overlay copies `arm64/u-boot/rpi_generic/u-boot.bin` to
  `/boot/EFI/u-boot.bin`. That is the only U-Boot in the overlay, built from `rpi_arm64_defconfig`.
- In overlay v0.2.2, the `pcie_brcmstb.c` of that U-Boot matches only `brcm,bcm2711-pcie`.

| Binding | community `talos-rpi5/u-boot` | overlay v0.2.2, U-Boot 2026.01 | overlay v0.3.1, U-Boot 2026.10 |
|---|---|---|---|
| `brcm,bcm2712` | yes | yes | yes |
| `brcm,bcm2712-pm` | yes | yes | yes |
| `brcm,bcm2712-sdhci` | yes | yes | yes |
| `brcm,bcm2712-pcie` | yes | no | yes |

- `sdhci` is present in all three. That is why the official overlay boots from an SD card.

Where the boot chain stops:

1. The EEPROM bootloader reads `BOOT_ORDER` and `PCIE_PROBE`, finds the NVMe with its own PCIe support, and
   loads `u-boot.bin` from the FAT partition.
2. U-Boot starts and must load GRUB from the same NVMe with its own PCIe driver.
3. No driver claims `brcm,bcm2712-pcie`, so U-Boot cannot see the NVMe.
4. Boot halts in U-Boot. No kernel, no NIC, no ARP.

## The D0 hang on Talos 1.15

- Unpatched, U-Boot 2026.10 finds the NVMe controller, but misses the DMA address ranges in the Pi 5 device
  tree. Boot stops at the U-Boot prompt.
- U-Boot commit [`3f37989a`](https://github.com/u-boot/u-boot/commit/3f37989add093d03869b143249f7c4268e87c75c)
  fixes that. [sbc-raspberrypi#117](https://github.com/siderolabs/sbc-raspberrypi/pull/117) adds it to the
  overlay as a patch. Overlay v0.3.1 ships it, and Image Factory uses v0.3.1 for Talos 1.15.0.
- The author of #117 booted a D0 board from NVMe with the patch. The stock 1.15.0-beta.1 image hung on the
  same board.
- That is the only known test. Nobody has reported an NVMe boot of the final 1.15.0 image, on any stepping.

## The fan

- This build gets fan control from `PWM_RP1`, a driver that only the fork has. The vanilla driver is still a
  patch series on the kernel mailing list.
- The Talos maintainers said in [pkgs#1655](https://github.com/siderolabs/pkgs/pull/1655) that they take no
  out-of-tree driver. They could backport it once it lands in linux-next or a release candidate.
- Without the driver, a privileged pod can hold the fan pin low. The fan then runs at full speed, with no speed
  control and no rpm reading. See [sbc-raspberrypi#90](https://github.com/siderolabs/sbc-raspberrypi/issues/90).

## Kernel and DTB move together

On this image, RP1 comes up through the fork's own drivers:

```
rp1 0002:01:00.0: chip_id 0x20001927
rp1-firmware rp1_firmware: RP1 Firmware version ...
macb 1f00100000.ethernet eth0: Cadence GEM rev 0x00070109
macb 1f00100000.ethernet end0: Link is Up - 1Gbps/Full
```

- So `MFD_RP1` and `FIRMWARE_RP1` are in use here.
- The fork also carries the mainline `rp1_pci` driver (`MISC_RP1`). The fragment turns it off. It fails
  against the fork's DTBs, and from linux 6.18.65 its failure path resets the board. See
  [#74](https://github.com/yama6a/talos-raspberry-pi5/issues/74).
- The overlay's `internal/base/pkg.yaml` takes `/dtb` from the kernel image it gets. So the device tree
  always follows the kernel, and a stock Talos kernel gets vanilla DTBs.
- Whether the vanilla RP1 bring-up works on this hardware is unknown, because the U-Boot failure stopped the
  test first. [FUTURE_WORK.md](../FUTURE_WORK.md) step 1 answers it.

## What each part of the build is still for

| Part | Status | Why |
|---|---|---|
| community U-Boot, through the community overlay | in use, maybe not necessary | it boots from NVMe on real boards. The official overlay v0.3.1 has the fix for D0, but nobody has confirmed the 1.15.0 image |
| fork kernel with `PWM_RP1` | required for fan control | vanilla has no RP1 PWM driver |
| fork kernel with `MFD_RP1`, `FIRMWARE_RP1`, `MBOX_RP1`, `COMMON_CLK_RP1_SDIO`, `BCM2712_IOMMU` | in use, not proven necessary | vanilla has its own RP1 path, untested here |
| REBASE 1, kernel source and config | required | follows from the fork kernel |
| REBASE 2, module list filter | a consequence | exists only because the kernel differs |
| REBASE 3, overlay machinery port | a consequence | the community overlay pins an older machinery version |
| 4K pages | an assertion | stock Talos is already 4K. The Pi tree's own defconfig is 16K |
| the two system extensions | required either way | Longhorn needs them on any image |
| most fragment symbols | assertions | stock already sets them |

- The kernel side of iSCSI, device-mapper and NFS is stock and built in. So REBASE 2 finds no iSCSI modules
  to filter, which is correct.
- The extensions are userspace (`iscsid`, `iscsiadm`, `fstrim`), and Talos has no package manager, so they
  must be baked in. Image Factory bakes nothing by default, so a schematic must name both.

## Upstream state

| Where | State |
|---|---|
| [sbc-raspberrypi#117](https://github.com/siderolabs/sbc-raspberrypi/pull/117) | merged, in overlay v0.3.1 and Talos 1.15.0. The one-patch fix for the D0 hang |
| [sbc-raspberrypi#96](https://github.com/siderolabs/sbc-raspberrypi/issues/96) | closed by #117. The report of the D0 hang |
| [sbc-raspberrypi#88](https://github.com/siderolabs/sbc-raspberrypi/pull/88), [#97](https://github.com/siderolabs/sbc-raspberrypi/pull/97) | open. Sets of 14 and 23 out-of-tree U-Boot patches. The maintainers want such patches in upstream U-Boot first |
| [sbc-raspberrypi#93](https://github.com/siderolabs/sbc-raspberrypi/pull/93) | open. Unifies the Pi 5 into `rpi_generic` |
| [sbc-raspberrypi#90](https://github.com/siderolabs/sbc-raspberrypi/issues/90) | open. The fan |
| [#82](https://github.com/siderolabs/sbc-raspberrypi/issues/82), [#91](https://github.com/siderolabs/sbc-raspberrypi/issues/91) | open. Pi 5 ethernet. Stock Talos 1.15.0 recovers from a TX stall after 1 to 2 s, but does not prevent it. One user logged 7 stalls on 21 nodes in the first hours |
| [pkgs#1803](https://github.com/siderolabs/pkgs/pull/1803) | merged to main, not in Talos 1.15.0. It fixes the cause of those stalls. The fork has the same patches, so this image already carries them |

The path out: someone boots an Image Factory `rpi_5` image from NVMe on both steppings. See
[FUTURE_WORK.md](../FUTURE_WORK.md).

## Left to do once NVMe boot is confirmed

- Boot the vanilla RP1 ethernet path here, on a Talos release with pkgs#1803. The two open ethernet issues are
  about it.
- Choose between a fan at full speed and this repo, until the PWM driver lands.
- Turn Wi-Fi and Bluetooth off with `dtoverlay=disable-wifi` and `dtoverlay=disable-bt` through the overlay's
  `configTxtAppend`. The `.dtbo` files ship, but the official `config.txt` does not enable them.
- The official `config.txt` sets `enable_uart=0` under `[pi5]`. Replace `configTxt` to get a debug console.
  The missing console is a likely reason those ethernet issues stay open.
