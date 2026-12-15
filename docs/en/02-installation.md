[eTarget Camera](../../README.md) · [Polski](../pl/02-installation.md)

# Firmware and microSD card

The eTarget developer verified **v0.4.1** on the **LSC 3215672.1** camera. The package runs from the card. The script does not write to the camera’s flash memory.

> This experimental build is for isolated local use. The camera’s factory FTP and Telnet services remain active. Keep the camera off the internet.

## Prepare the card

1. Obtain the separate v0.4.1 package. This repository contains only the guide. Extract the package on your computer and open the `SD` folder.
2. Check that `etarget-hostapd.bin` is present and larger than zero bytes. If it is missing, see the build section below.
3. Back up the card. Use an empty **FAT32** microSD card. Formatting erases existing data.
4. Copy the **contents** of the `SD` folder directly to the card. Opening the card should show all nine files, including both names starting with `_`.

```text
microSD/
├── HOSTAPD-LICENSE.txt
├── LIBNL-LICENSE.txt
├── _ak39_factory.ini
├── _ht_ap_mode.conf
├── etarget-ap.conf
├── etarget-dhcp.conf
├── etarget-hostapd.bin
├── etarget-v04.txt
└── hostapd
```

## First start

1. Eject the card from your computer and insert it into the camera with the power disconnected.
2. Connect the power bank and wait about two minutes.
3. Look for `eTarget-test` on your phone. Continue to [Wi-Fi setup](04-connection.md) or [troubleshooting](06-troubleshooting.md).

To return to normal startup, disconnect power, remove the card and power the camera back on.

### Source package only, on macOS

If the binary is missing and you have the full source package, start Docker Desktop. In Terminal, open the directory containing `build.command` and run `bash build.command`. After a successful build, check for `SD/etarget-hostapd.bin`. If the build fails, check `build.log` before preparing the card.

---

← [Hardware](01-hardware.md) · [Contents](README.md) · [Power](03-power.md) →
