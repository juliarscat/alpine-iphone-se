# Alpine per a iPhone SE 2020 · Alpine for iPhone SE 2020

Un escriptori Linux (Alpine) que arrenca **des de la RAM** a l'iPhone SE 2020,
sense tocar iOS ni el disc. En reiniciar, tot s'esborra.

A Linux (Alpine) desktop that boots **from RAM** on the iPhone SE 2020, without
touching iOS or the disk. On reboot, everything is wiped.

![release](release/linux.bin) · **Baixa la imatge / Download the image:**
[Releases](https://github.com/juliarscat/alpine-iphone-se/releases/latest)
(o `release/linux.bin` dins d'aquest repo).

---

## Català

- **Alpine per a iPhone SE 2020** (iPhone12,8 / A13 / T8030), tot a la RAM. El bin ocupa uns 78 megabytes.
- Aprofita la vulnerabilitat **usbliter8**, un exploit de la **SecureROM (bootrom)
  del processador A13** (famílies A12/A13). És impegable per programari.
- Cal una placa **Waveshare RP2350-USB-A** (o compatible amb usbliter8) per fer el
  *pwn* del DFU:
  - Placa: https://www.waveshare.com/rp2350-usb-a.htm
  - Firmware i plaques compatibles: https://github.com/JoshAtticus/usbliter8
- **Cal posar el telèfon en mode DFU** (mètode iPhone 8):
  1. Connecta'l a l'ordinador.
  2. Prem i deixa anar ràpid **Apujar volum**.
  3. Prem i deixa anar ràpid **Abaixar volum**.
  4. Mantén premut el **botó lateral** fins que la pantalla es posi negra (~10 s).
  5. Sense deixar el lateral, mantén també **Abaixar volum** (~5 s).
  6. Deixa el lateral però segueix amb **Abaixar volum** (~10 s). Pantalla negra = DFU.
- **Inclou:** navegador, terminal, WiFi, Bluetooth, gestió de bateria, teclat en
  pantalla, pantalla tàctil i gestor de fitxers.
- **Arrenca en uns 32 segons.**

## English

- **Alpine for iPhone SE 2020** (iPhone12,8 / A13 / T8030), entirely in RAM. The bin is like 78 megabytes.
- It exploits the **usbliter8** vulnerability, an exploit of the **A13 processor's
  SecureROM (bootrom)** (A12/A13 families). It cannot be patched in software.
- You need a **Waveshare RP2350-USB-A** board (or a usbliter8-compatible one) to
  *pwn* DFU:
  - Board: https://www.waveshare.com/rp2350-usb-a.htm
  - Firmware and compatible boards: https://github.com/JoshAtticus/usbliter8
- **Put the phone in DFU mode** (iPhone 8 method):
  1. Connect it to the computer.
  2. Press and quickly release **Volume Up**.
  3. Press and quickly release **Volume Down**.
  4. Hold the **Side button** until the screen turns black (~10 s).
  5. Keeping Side held, also hold **Volume Down** (~5 s).
  6. Release Side but keep **Volume Down** (~10 s). Black screen = DFU.
- **Includes:** browser, terminal, WiFi, Bluetooth, battery management, on-screen
  keyboard, touchscreen and file manager.
- **Boots in about 32 seconds.**

---

## Com arrencar-ho · How to boot it

Fes servir **[Orchard Linux](https://github.com/OrchardLinux/orchard)** (`orchard`):

```
# 1) atura el servei que roba el DFU / stop the service that grabs DFU
sudo systemctl stop fwupd
# 2) posa el telèfon en DFU i fes el pwn amb la placa usbliter8
#    put the phone in DFU and pwn it with the usbliter8 board
# 3) arrenca la imatge / boot the image
orchard run payload --device d79 --no-build
```

> L'exploit és *tethered*: cada arrencada en fred repeteix DFU + pwn.
> The exploit is *tethered*: every cold boot repeats DFU + pwn.

## Contingut del repo · Repo layout

- `payload/init` — el PID 1 (arrencada) · the PID 1 (boot).
- `payload/orchard.toml` — configuració del payload · payload config.
- `rootfs-overlay/` — configuració de l'escriptori i scripts · desktop config and scripts.
- `release/linux.bin` — la imatge que s'envia al telèfon · the image uploaded to the phone.

## Crèdits · Credits

Vegeu [CREDITS.md](CREDITS.md). Res d'això seria possible sense **Orchard Linux**,
**Asahi Linux** i qui va escriure els drivers de Linux. · See [CREDITS.md](CREDITS.md).

## Llicència · License

AGPL-3.0 — vegeu [LICENSE](LICENSE) · see [LICENSE](LICENSE).

## Galeria de proves / Hardware demonstration

Alpine Linux running natively on an iPhone SE (2020),
with tethered boot and a RAM-based live system.

Tested on real hardware — December 23, 2026.

### Boot and graphical interface

| Linux kernel boot | Initial GUI test | On-screen keyboard |
| :---: | :---: | :---: |
| <img src="captures/1%20kernel.webp" width="230"> | <img src="captures/2%20test%20UI.webp" width="230"> | <img src="captures/3%20teclat%20pantalla%20i%20UI.webp" width="230"> |

### Desktop environment and applications

| Application launcher | Catalan desktop menu | Multitasking |
| :---: | :---: | :---: |
| <img src="captures/4%20apps.webp" width="230"> | <img src="captures/5%20menu.webp" width="230"> | <img src="captures/6%20navegador%20files%20i%20text.webp" width="230"> |

### Working Internet connectivity

<p align="center">
  <img src="captures/7%20navegador%20funcionant.webp" width="320">
</p>

<p align="center">
  <i>NetSurf browsing Wikipedia on Alpine Linux,
  running natively on the Apple A13 Bionic.</i>
</p>

**Successfully tested:** touchscreen, on-screen keyboard,
graphical applications, Wi-Fi, Bluetooth, battery monitoring
and Internet connectivity.
