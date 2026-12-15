[eTarget Camera](../../README.md) · [Polski](../pl/02-installation.md)

# Firmware and microSD card

The eTarget developer verified **v0.4.1** on the **LSC 3215672.1** camera. The package runs from the card. The script does not write to the camera’s flash memory.

> This experimental build is for isolated local use. The camera’s factory FTP and Telnet services remain active. Keep the camera off the internet.

## Prepare the card

1. [Download the v0.4.1 ZIP](../../firmware/v0.4.1/eTarget-Camera-v0.4.1-LSC3215672.1.zip) and extract it on your computer. The package includes the compiled binary.
2. Open the `SD` folder. If you already have the full repository, use [firmware/v0.4.1/SD](../../firmware/v0.4.1/SD/) directly.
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

**Wi-Fi network** `eTarget-test` · **Default password** `tojesttest`

All copies of the package share this password. To set your own, edit `wpa_passphrase` in `etarget-ap.conf` on your card before powering on the camera. Use 8 to 63 ASCII characters. Reconnect your phone using the new password.

## First start

1. Eject the card from your computer and insert it into the camera with the power disconnected.
2. Connect the power bank and wait about two minutes.
3. Look for `eTarget-test` on your phone. Continue to [Wi-Fi setup](04-connection.md) or [troubleshooting](06-troubleshooting.md).

To return to normal startup, disconnect power, remove the card and power the camera back on.

---

← [Hardware](01-hardware.md) · [Contents](README.md) · [Power](03-power.md) →
