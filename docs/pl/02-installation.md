[eTarget Camera](../../README.md) · [English](../en/02-installation.md)

# Firmware i karta microSD

Autor eTarget potwierdził działanie **v0.4.1** na kamerze **LSC 3215672.1**. Pakiet uruchamia się z karty. Skrypt nie zapisuje zmian w pamięci flash kamery.

> Ta wersja eksperymentalna jest przeznaczona do pracy w izolowanej sieci lokalnej. Fabryczne usługi FTP i Telnet pozostają aktywne. Nie udostępniaj kamery w internecie.

## Przygotuj kartę

1. Przygotuj osobną paczkę v0.4.1. W tym repozytorium znajdziesz samą instrukcję. Rozpakuj paczkę na komputerze i otwórz folder `SD`.
2. Sprawdź, czy zawiera plik `etarget-hostapd.bin` o rozmiarze większym niż zero. Jeśli go brakuje, przejdź do sekcji o kompilacji poniżej.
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

## Pierwsze uruchomienie

1. Wysuń kartę z komputera i włóż ją do kamery przy odłączonym zasilaniu.
2. Podłącz powerbank i poczekaj około dwóch minut.
3. Na telefonie sprawdź, czy widzisz sieć `eTarget-test`. Przejdź do [połączenia Wi-Fi](04-connection.md) albo [diagnostyki](06-troubleshooting.md).

Aby wrócić do zwykłego uruchamiania, odłącz zasilanie, wyjmij kartę i włącz kamerę ponownie.

### Tylko dla paczki źródłowej na macOS

Jeśli brakuje pliku binarnego, a masz pełną paczkę źródłową, uruchom Docker Desktop. W Terminalu otwórz katalog zawierający `build.command` i wykonaj `bash build.command`. Po udanej kompilacji sprawdź obecność `SD/etarget-hostapd.bin`. Jeśli kompilacja się nie powiedzie, sprawdź `build.log` przed przygotowaniem karty.

---

← [Sprzęt](01-hardware.md) · [Spis treści](README.md) · [Zasilanie](03-power.md) →
