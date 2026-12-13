# tasmota-script-esp8266

Schlanke, praxisgetestete **Tasmota-Skripte für ESP8266 (1M Flash)** — optimiert auf geringen Speicher- und Skriptverbrauch (4096-Zeichen-Limit).

> **Wichtige Voraussetzung (Firmware-Images):**  
> Die Skripte setzen jeweils das passende Tasmota-ESP8266-1M-Image mit aktiviertem **Scripter** (und ggf. **SML** / **mDNS** / **UDP**) voraus.  
> Die fertigen Images können direkt bei **[ottelo9/tasmota-sml-images](https://github.com/ottelo9/tasmota-sml-images/tree/main/ota_firmware/ESP8266)** bezogen werden (die genauen Dateilinks stehen in der jeweiligen Projekt-README).

---

## Übersicht

| Bereich | Projekt | Version | Beschreibung |
| :--- | :--- | :--- | :--- |
| **IR-Lesekopf** | [`ir-lesekopf/shelly-pro3em-emu`](ir-lesekopf/shelly-pro3em-emu/) | `v1.6` | Minimalistischer **Shelly Pro 3EM Emulator** (UDP + HTTP + SML-Wächter, ohne NTP-Zwang) für Hichi V1 / ESP8266-1M |
| **IR-Lesekopf** | [`ir-lesekopf/marstek-ct002-emu`](ir-lesekopf/marstek-ct002-emu/) | `V1.3b` | **Marstek CT002 Emulator** (UDP Port 12345 / `HME-4`-Protokoll, bis zu 4 Speicher / Phasen A–D) |
| **Steckdose** | [`steckdose/ebike-ladebegrenzer`](steckdose/ebike-ladebegrenzer/) | `v2.4` | **E-Bike-Akku-Ladebegrenzer** nach dem relativen Peak-Verfahren mit manuellem Taster-Start und Sicherheitsabschaltung |

---

## Wichtige Hinweise

* **Zähler-Sektion (`>M 1`):** Die IR-Lesekopf-Skripte sind für einen **Holley DTZ541** an einem **Hichi V1 (ESP8266-1M, GPIO3/GPIO1)** vorkonfiguriert. Passende Definitionen für andere Stromzähler findest du in der **[Tasmota Smart Meter Interface Doku](https://tasmota.github.io/docs/Smart-Meter-Interface/)**. **Wichtig ist, dass die Reihenfolge der ersten 3 Einträge gleich bleibt** (`sml[1]` = Leistung, `sml[2]` = Bezug, `sml[3]` = Einspeisung).
* **Kein reguläres Web-OTA auf ESP8266-1M:** Standard-Tasmota-OTA überschreibt das Custom-SML/Script-Image.
* **Nutzung auf eigene Gefahr:** Alle Skripte wurden in der Praxis getestet, werden jedoch ohne Gewähr bereitgestellt.

---

## Credits & Mitwirkung

* **Tasmota Scripter & SML-Basis:** [gemu2015/Sonoff-Tasmota](https://github.com/gemu2015/Sonoff-Tasmota)
* **Tasmota-Images & Vorlage Shelly-Emu:** [ottelo9/tasmota-sml-images](https://github.com/ottelo9/tasmota-sml-images) & [ottelo9/tasmota-sml-script](https://github.com/ottelo9/tasmota-sml-script)
* **CT002-Protokoll-Referenz:** [tomquist/AstraMeter](https://github.com/tomquist/AstraMeter)
* **E-Bike-Ladebegrenzer-Hintergrund:** [Olaf (fahrradblog.de)](https://fahrradblog.de/wissen/e-bike-wissen/e-bike-akku-warum-er-altert-und-wie-du-die-lebensdauer-verdoppelst/)
* **KI-Unterstützung bei Entwicklung, Analyse & Optimierung:**
  * `ir-lesekopf/shelly-pro3em-emu`: **Gemini 4 Neon**
  * `ir-lesekopf/marstek-ct002-emu`: **GPT-6.1 Sol**

---

## Lizenz

Dieses Projekt steht unter der **GNU General Public License v3.0 (GPL-3.0)** – siehe [`LICENSE`](LICENSE).
