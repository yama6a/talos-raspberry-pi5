# The kernel

Procedures, including resolving a kernel by hand, are in the [build runbook](runbooks/build.md).

## Why a fork kernel

- The image uses the `raspberrypi/linux` fork because it is the configuration known to boot these boards.
  Apart from fan control, nobody has proven that it is still necessary.
- Vanilla Linux drives the Pi 5 wired NIC from 6.18 on, and stock Talos turns it on.
- Vanilla and the fork bring RP1 up by different routes. RP1 is the Pi 5 south bridge that the NIC, USB and
  GPIO hang off.

| Route | Kernel side | Device tree side |
|---|---|---|
| fork, used here | `MFD_RP1` and `FIRMWARE_RP1`, which exist only in the fork | the fork's DTBs |
| vanilla, never booted here | `macb` matches `raspberrypi,rp1-gem` directly | `rp1-nexus.dtsi` describes RP1 as a PCI device |

- Both routes end at `macb` driving `end0`.
- The overlay compiles its device tree from whatever kernel image it gets. So kernel and DTB always match,
  and a swap to vanilla is cheap. The open question is whether the vanilla RP1 bring-up works on this
  hardware. [FUTURE_WORK.md](../FUTURE_WORK.md) has the test that settles it.
- The one proven reason for the fork is fan control. `PWM_RP1` exists only there. The other proven gap is
  U-Boot, not the kernel. See [upstream.md](upstream.md).
- Talos builds its kernel with hardened clang and ThinLTO and welds it into the initramfs and installer. So a
  foreign kernel cannot be dropped in. The build runs Talos's own kernel recipe with the source swapped.

## Why the kernel version is derived, never pinned

- Talos hardcodes the kernel version it expects as `DefaultKernelVersion`. The imager writes that string
  into the boot image's `.uname` field, whatever was compiled.
- A different compiled version ships a mislabeled image. `kubectl get nodes` and `talosctl version` then
  report Talos's number, not the running kernel's.
- The imager cannot be made to report the truth. So the build compiles exactly the version Talos expects,
  and the label is right by construction.
- `lib/resolve_inputs.sh` maps that version to a `raspberrypi/linux` commit. The fork has no version tags,
  so the mapping goes through `raspberrypi/firmware` first, then the fork's own branch history.
- Three independent checks guard the label: the resolver, the downloaded tarball's `Makefile`, and
  validation of the built UKI. A mislabeled image is the kind of fault nobody notices for months.
- Never pin a nearby kernel when resolution fails. That is exactly the mislabeling above.

## siderolabs/pkgs

- Not pinned either. Talos's own `Makefile` names the pkgs commit it was built against, and the build checks
  out exactly that commit.
- That checkout's `git describe` tags the kernel image and feeds the overlay and the installer. So a few
  commits of drift would reach the whole build, and the build stops on any mismatch.
- pkgs also supplies the stock arm64 kernel config and the kernel patches that `kernel/patch-skip.txt`
  gates. See [build.md](build.md).

## The config fragment

- `kernel/pi5-rpi.fragment` layers over pkgs' stock arm64 config. `make olddefconfig` fills in the rest.
- Most of its lines only restate what stock already sets. The build re-checks every `=y` and `=m` line after
  `olddefconfig`, so an upstream config change cannot drop a driver without failing the build.
- It turns off `MISC_RP1`, the mainline RP1 driver that stock builds. The driver fails against the fork's DTBs,
  and from linux 6.18.65 on that failure resets the board. The build also re-checks every `is not set` line.
- The build merges the fragment after the pkgs patches, because a patch can add a config symbol. The build log
  lists every stock setting that this kernel changes, under `stock settings this kernel changes`.

- Talos puts only the modules named in its `hack/modules-arm64.txt` into the image. `PI_MODULES` in
  `lib/build.sh` adds the modules that only this config needs, and the build fails if one was not built.
  udev loads each module when its device appears.
- The fragment's own comments give the reason for each line.

## Patches this repo carries

`kernel/patches` holds fixes for the rpi tree that neither pkgs nor `raspberrypi/linux` carries yet. How the
build applies them is in [build.md](build.md#local-kernel-patches).

| Patch | Why |
|---|---|
| `net-macb-shorten-the-TX-watchdog-on-PCIe-attached-GEM` | The rpi tree recovers a stalled TX queue from `ndo_tx_timeout`, which the netdev watchdog calls after 5 s by default. This sets it to 1 s on RP1. See [#56](https://github.com/yama6a/talos-raspberry-pi5/issues/56) |

## Known limitation

- The Pi 5 NIC can stop sending while frames wait in its TX ring
  ([sbc-raspberrypi#91](https://github.com/siderolabs/sbc-raspberrypi/issues/91)). The fork fixes the known cause
  in [raspberrypi/linux#7667](https://github.com/raspberrypi/linux/pull/7667). One user ran that fix on one node
  for 27 hours without a stall.
- If a stall still happens, the kernel recovers from it, and the patch above shortens that to about 1 s.
- The netdev watchdog checks a queue only after it stops, when the TX ring is full. A stall on a lightly
  loaded link can last longer than 1 s before the ring fills.
- Energy Efficient Ethernet (EEE) puts an idle link to sleep, and the NIC can stall when the link wakes up. The
  kernel turns it on by default, so the image turns it off with `dtparam=eee=off` in `config.txt`. The PHY then
  never offers EEE to the switch.
- The Pi firmware turns fan control on only when it sees the fan spin at boot. When it misses the fan, the fan
  runs at full speed. So `config.txt` also sets `dtparam=cooling_fan=on`. See
  [#85](https://github.com/yama6a/talos-raspberry-pi5/issues/85).
