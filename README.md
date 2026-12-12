# Projekty-YT-spaw9801
Oficjalne repozytorium kanału YouTube spaw.9801 — oprogramowanie MicroPython, schematy i płytki KiCad oraz symulacje LTspice.

# 🔧 Projekty elektroniczne z kanału YouTube **spaw.9801**

Witaj w oficjalnym repozytorium kanału **spaw.9801**! Znajdziesz tutaj kompletne materiały do projektów budowanych w odcinkach: oprogramowanie w **MicroPythonie**, schematy i płytki drukowane z **KiCada**, symulacje z **LTspice** oraz listy części (**BOM**).

---

## 📂 Aktualne projekty

### 1. 6-kanałowa Stacja Testująca Ogniwa 18650
* **Mikrokontroler:** ESP32-WROVER (MicroPython + 8 MB PSRAM)
* **Pomiary:** 2× INA3221 (napięcie i prąd 6 kanałów), 2× ADS1115 (7× termistor NTC 10 kΩ + kontrola zasilania 12 V)
* **Sterowanie:** 2× ekspander MCP23017, driver ULN2803A, 3-stopniowa regulacja prądu ładowania `TP4056` (`255 / 735 / 1024 mA`)
* **Interfejs:** Ekran dotykowy 3.5" IPS (`ST7796` + `FT6336U`), lokalny panel WWW (`WebSocket`), zapis logów `.csv` na kartę microSD oraz obsługa audio.

---

## 📥 Jak pobrać wszystkie pliki na swój komputer?
1. Kliknij zielony przycisk **`<> Code`** w prawym górnym rogu tej strony.
2. Wybierz **`Download ZIP`** — pobierzesz całą paczkę plików bez potrzeby instalowania dodatkowych programów.
