
# 🔧 Projekty elektroniczne z kanału YouTube **spaw.9801**

Witaj w oficjalnym repozytorium kanału **spaw.9801**! Znajdziesz tutaj kompletne materiały do projektów budowanych w odcinkach: oprogramowanie w **MicroPythonie**, schematy i płytki drukowane z **KiCada**, symulacje z **LTspice** oraz listy części (**BOM**).

---

## 📂 Aktualne projekty

  ### 1. 6-kanałowa Stacja Testująca Ogniwa 18650
* **Mikrokontroler i środowisko:** ESP32-WROVER-CAM (MicroPython + 8 MB PSRAM — **wymagane odpięcie modułu kamery**, co zwalnia piny GPIO pod magistrale peryferiów i audio), rozwijane w **Thonny IDE** w środowisku **Nobara Linux**.
* **Pomiary:** 2× INA3221 (napięcie i prąd 6 kanałów), 2× ADS1015 (12-bitowy) lub 2× ADS1115 (16-bitowy) (7× termistor NTC 10 kΩ + kontrola zasilania 12 V).
* **Sterowanie i obciążenie:** 2× ekspander MCP23017, driver ULN2803A, 3-stopniowa regulacja prądu ładowania TP4056 ( 255 / 735 / 1024 mA ) na modułach bez zabezpieczeń (pełna kontrola programowa), sekcja rozładowania na rezystorach drutowych `AHP10W-4R7J` (4.7 Ω / 10 W) chłodzonych boxowym radiatorem z wentylatorem PWM od procesora **Intel**.
* **Sieć, sygnalizacja i interfejs:** Tryb mieszany Wi-Fi (STA + własny Access Point), autonomiczny lokalny panel WWW podglądu stanu na żywo (`WebSocket`), ekran dotykowy 3.5" IPS **MSP3526** (`ST7796S` + dotyk pojemnościowy `FT6336U`), sygnalizacja dwukolorowymi diodami LED RG (PWM 200 Hz z efektem oddechu) oraz komunikaty głosowe przez interfejs **I2S** (wzmacniacz `MAX98357A` + głośnik **Visaton**).
* **Raportowanie i druk:** Zapis logów `.csv` na kartę microSD, generowanie raportów `.pdf`, automatyczne wykrywanie dowolnej drukarki sieciowej po identyfikatorze w sieci (mDNS/DNS-SD, pełna obsługa dynamicznego DHCP bez stałego IP) i bezpośredni wydruk raportów po Wi-Fi (przetestowane na Brother DCP-1610WE).


---

## 📥 Jak pobrać wszystkie pliki na swój komputer?
1. Kliknij zielony przycisk **`<> Code`** w prawym górnym rogu tej strony.
2. Wybierz **`Download ZIP`** — pobierzesz całą paczkę plików bez potrzeby instalowania dodatkowych programów.
