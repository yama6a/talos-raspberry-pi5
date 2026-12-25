# Future work

The goal of this repo is to stop existing. Two blockers keep it alive. When they close, a Talos release
plus an Image Factory schematic ID replaces everything here. The evidence is in
[docs/upstream.md](docs/upstream.md).

## The blockers

| Blocker | Closes when |
|---|---|
| Nobody has confirmed that the official image boots from NVMe. Talos 1.15.0 ships the fix for D0 boards, [#117](https://github.com/siderolabs/sbc-raspberrypi/pull/117) | a 1.15 or later Image Factory image boots from NVMe on a D0 board and on one with another stepping |
| Stock Talos has no RP1 PWM driver, so it cannot control the fan | the driver lands in Linux and Talos enables it. Or you accept a fan at full speed |

Everything else this build does is a consequence of the custom kernel, or config anyone can set.

## Why test

- A pass on your board lets you drop the custom kernel build for a schematic ID.
- The only NVMe boot reported with the fix is the one from the author of
  [#117](https://github.com/siderolabs/sbc-raspberrypi/pull/117), on a D0 board. A test report on any stepping
  is the most useful thing a reader can contribute.

## Test plan

The kernel question and the U-Boot question are separate. Test the kernel first, and do not start by fixing
U-Boot.

### Step 1: prove the vanilla kernel path on SD

Use Talos 1.15 or later. The official U-Boot has `brcm,bcm2712-sdhci`, so it can boot from SD. That tests the
vanilla kernel, the vanilla DTBs and the vanilla RP1 ethernet path without U-Boot's PCIe.

1. Build a factory image from a schematic with the official overlay, both extensions and the radios off:

   ```yaml
   overlay:
     name: rpi_5
     image: siderolabs/sbc-raspberrypi
     options:
       configTxtAppend: |
         dtoverlay=disable-wifi
         dtoverlay=disable-bt
   customization:
     systemExtensions:
       officialExtensions:
         - siderolabs/iscsi-tools
         - siderolabs/util-linux-tools
   ```

   The official `config.txt` sets `enable_uart=0` under `[pi5]`. For a serial console, replace it whole
   with `configTxt`. Appending does not work.

2. Write it to an SD card with `dd` and boot a Pi 5 from it. Attach a USB-UART if you have one.
3. Check that `end0` comes up and the node answers on the Talos API in maintenance mode:

   ```bash
   arp -n <ip>                              # not "(incomplete)"
   talosctl -n <ip> get links end0 --insecure
   talosctl -n <ip> get disks --insecure    # nvme0n1 visible to Linux, not the same as to U-Boot
   ```

If `end0` does not come up, the move off this repo is blocked, and the test cost nothing. Post the console
output on the Pi 5 ethernet issues. Nobody in those threads has a console.

### Step 2: boot from NVMe, only if step 1 passed

1. Check which U-Boot the overlay for your Talos version builds:

   ```bash
   curl -s https://factory.talos.dev/version/<talos version>/overlays/official | jq -r '.[] | select(.name == "rpi_5").ref'
   curl -s https://raw.githubusercontent.com/siderolabs/sbc-raspberrypi/<overlay version>/Pkgfile | grep uboot_version
   ```

   Expected: overlay v0.3.1 or later. Older overlays lack the fix for D0 boards.

2. Write the image from step 1 to the NVMe. Boot from it and run the checks from step 1.

### Step 3: report the result

Name the BCM2712 stepping. It separates two failures:

- **No NVMe boot at all**: `brcm,bcm2712-pcie` is missing, as in every overlay before v0.3.0. Every stepping.
- **A hang at the U-Boot splash, or a kernel panic in `brcmuart_init`**: reported only on D0, which
  [#97](https://github.com/siderolabs/sbc-raspberrypi/pull/97) identifies as board revision `e04171`.

Quote the revision code as printed, and do not map it to a stepping yourself:

```bash
talosctl -n <ip> dmesg | grep -i 'machine model'   # Raspberry Pi 5 Model B Rev <x.y>
grep Revision /proc/cpuinfo                        # the revision code, for example e04171
```

Any Talos release at or above the overlay's `MinVersion` works. Image Factory offers `rpi_5` only from there.

Post on [#117](https://github.com/siderolabs/sbc-raspberrypi/pull/117) for a good boot, or open a new issue for
a failure. Name the revision code, the U-Boot version, SD or NVMe, and the Talos version.

## What goes when this lands

- the kernel build, and with it REBASE 1, REBASE 2 and REBASE 3
- `kernel/pi5-rpi.fragment`, `kernel/patch-skip.txt` and the pkgs patch gating
- `lib/resolve_inputs.sh`
- the local registry, the standalone buildx builder and the Dockerfile frontend mirror
- `BUILD_KEY` and the `.cache` tree
- `build/Makefile.talos`

What stays: publishing, tagging, the SBOM and provenance, and `lib/validate.sh`. If an overlay fork is the
answer, this repo becomes that fork. If it all lands upstream, a consumer pins a schematic ID and a Talos
version, and this repo gets archived.

## Smaller items

- **Console arg.** The build passes `console=ttyAMA0,115200`. The Pi 5 debug UART is `ttyAMA10`, which the
  official overlay uses. Ours is probably wrong.
- **`BLK_DEV_NVME=y`.** Stock builds it as a module and boots NVMe roots that way. Building it in is a choice,
  and it is part of why REBASE 2 exists. Revisit it if REBASE 2 gets in the way.
- **No hardware test in CI.** Offline validation cannot prove the boot chain, and a boot chain fault is what
  took a node down here. A self-hosted runner on a spare board that flashes and boots each release would
  catch a U-Boot regression before a live node does.
