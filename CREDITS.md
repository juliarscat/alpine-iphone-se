# Credits

This project is only a thin configuration layer on top of other people's work.
All the hard parts — booting Linux on an Apple device and the hardware drivers —
belong to the projects and authors below. Thank you.

## Boot & distribution

- **Orchard Linux** — the build/boot toolchain and distribution framework that
  boots Linux on Apple devices. This project uses it to build and upload the
  image. https://github.com/OrchardLinux/orchard
- **usbliter8** — the A12/A13 SecureROM (bootrom) exploit used to pwn DFU so the
  patched boot chain can run. https://github.com/JoshAtticus/usbliter8
- **m1n1** — Asahi Linux's bootloader / second-stage loader for Apple SoCs.

## Kernel & hardware drivers

- **Asahi Linux** and the Linux kernel contributors who wrote and ported the
  drivers for Apple A-series / Apple Silicon hardware. https://asahilinux.org
  - `simpledrm` + Apple display — screen / framebuffer
  - `macsmc` — battery, charging and SMC
  - `apple_z2` / Apple SPI touchscreen — touch
  - `brcmfmac` — Wi-Fi (Broadcom FullMAC)
  - `hci_bcm4377` — Bluetooth
  - Apple PCIe host + `pci-pwrctrl-apple-baseband`

## Userland & desktop

- **Alpine Linux** — the aarch64 userland. https://alpinelinux.org
- **labwc** (Wayland compositor), **waybar**, **foot**, **wvkbd**, **swaybg**,
  **seatd**, **eudev**, **NetSurf**, **PCManFM**, **Mousepad**, **BlueZ**,
  **wpa_supplicant**, and the **Faenza** icon theme.

This repository's own contribution is limited to the `init`, the small helper
scripts and the desktop configuration. It is licensed under AGPL-3.0 (see LICENSE);
the components above keep their own respective licenses.
