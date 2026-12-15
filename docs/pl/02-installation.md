[eTarget Camera](../../README.md) · [English](../en/02-installation.md)

# Firmware i karta microSD

Autor eTarget potwierdził działanie **v0.4.1** na kamerze **LSC 3215672.1**. Pakiet uruchamia się z karty. Skrypt nie zapisuje zmian w pamięci flash kamery.

> Ta wersja eksperymentalna jest przeznaczona do pracy w izolowanej sieci lokalnej. Fabryczne usługi FTP i Telnet pozostają aktywne. Nie udostępniaj kamery w internecie.

## Przygotuj kartę

1. [Pobierz ZIP v0.4.1](../../firmware/v0.4.1/eTarget-Camera-v0.4.1-LSC3215672.1.zip) i rozpakuj go na komputerze. Pakiet zawiera skompilowany plik binarny.
2. Otwórz folder `SD`. Jeśli masz już całe repozytorium, użyj bezpośrednio [firmware/v0.4.1/SD](../../firmware/v0.4.1/SD/).
3. Zrób kopię danych z karty. Użyj pustej karty microSD **FAT32**. Formatowanie usuwa dotychczasowe dane.
4. Skopiuj **zawartość** folderu `SD` bezpośrednio na kartę. Po otwarciu karty powinno być widać wszystkie dziewięć plików, w tym oba pliki z nazwami zaczynającymi się od `_`.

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

**Sieć Wi-Fi** `eTarget-test` · **Hasło domyślne** `tojesttest`

Hasło jest wspólne dla wszystkich kopii pakietu. Aby ustawić własne, przed włączeniem kamery zmień wartość `wpa_passphrase` w pliku `etarget-ap.conf` na swojej karcie. Użyj od 8 do 63 znaków ASCII. Po zmianie połącz telefon z siecią przy użyciu nowego hasła.

## Pierwsze uruchomienie

1. Wysuń kartę z komputera i włóż ją do kamery przy odłączonym zasilaniu.
2. Podłącz powerbank i poczekaj około dwóch minut.
3. Na telefonie sprawdź, czy widzisz sieć `eTarget-test`. Przejdź do [połączenia Wi-Fi](04-connection.md) albo [diagnostyki](06-troubleshooting.md).

Aby wrócić do zwykłego uruchamiania, odłącz zasilanie, wyjmij kartę i włącz kamerę ponownie.

---

← [Sprzęt](01-hardware.md) · [Spis treści](README.md) · [Zasilanie](03-power.md) →
