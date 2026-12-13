# Marstek CT002 Emulator (`V1.3b`)

Schlanker **Marstek CT002 Smart-Meter-Emulator** als Tasmota-Skript für **ESP8266-1M** IR-Leseköpfe (getestet auf **Hichi V1** am **Holley DTZ541**).

* **Datei:** [`ct002_emu_v1.3b.tas`](ct002_emu_v1.3b.tas)
* **Diskussion / Erfahrungen & Einrichtung:** [ottelo9/tasmota-sml-script – Discussion #79](https://github.com/ottelo9/tasmota-sml-script/discussions/79)

---

## Voraussetzungen & Ersteinrichtung

* Passendes Tasmota-ESP8266-1M-Image mit **Scripter**, **SML** und **CT002/UDP-Unterstützung**:  
  **[tasmota1m_ct002_ottelo_tas.bin.gz](https://github.com/ottelo9/tasmota-sml-images/blob/main/ota_firmware/ESP8266/tasmota1m_ct002_ottelo_tas.bin.gz)**
* **Einmalige Anmeldung erforderlich:** Vor der ersten Nutzung muss der Emulator einmalig angemeldet/gekoppelt werden — im Image gibt es dafür einen **Extra-Button** in der Weboberfläche. Alle Details zum Ablauf findest du in der **[CT002-Diskussion (#79)](https://github.com/ottelo9/tasmota-sml-script/discussions/79)**.
* Kompatibel mit **Marstek**-Speichersystemen, die das CT002-Protokoll unterstützen (z. B. Venus, Jupiter, B2500).

---

## Funktionsumfang

* **CT002-Protokoll (`HME-4`):** Emuliert den Marstek CT002 über **UDP Port `12345`** inkl. Framing (`0x01`/`0x02`/`0x03`), Längenprüfung und XOR-Prüfsumme.
* **Multi-Speicher-Unterstützung:** Verwaltet bis zu **4 Marstek-Speicher** mit automatischem 30-s-Slot-Timeout und Phasenzuordnung (**A / B / C / D / x**).
* **SML-Wächter (`smlv[1]`):** Sendet erst Antworten, sobald gültige SML-Daten vorliegen, und zählt den Paketindex (`ix`) bei jedem neuen Zähler-Update sauber hoch.
* **Statusanzeige im Web-UI (`>W`):** Zeigt CT-Typ, CT-MAC, aktive Speicher je Phase (`A/B/C/D/x`), Einzelleistungen der Speicher 1–4 und Skriptgröße.

---

## Anpassung an andere Stromzähler

Im Abschnitt `>M 1` ist ein **Holley DTZ541** am **Hichi V1** (`GPIO3` RX / `GPIO1` TX) eingetragen.  
Zähler-Definitionen für andere Modelle findest du in der offiziellen **[Tasmota Smart Meter Interface Dokumentation](https://tasmota.github.io/docs/Smart-Meter-Interface/)**.

**Wichtig ist, dass die Reihenfolge der ersten 3 Einträge gleich bleibt:**

1. `sml[1]` = Aktuelle Gesamtleistung (W)
2. `sml[2]` = Verbrauch / Bezug (kWh)
3. `sml[3]` = Einspeisung (kWh)

---

## Credits

* **CT002-Protokoll-Referenz / Inspiration:** [tomquist/AstraMeter](https://github.com/tomquist/AstraMeter)
* **Umsetzung, Analyse & Optimierung:** mit Unterstützung von **GPT-6.1 Sol**
* **Tasmota-Images & SML-Scripter:** [ottelo9/tasmota-sml-images](https://github.com/ottelo9/tasmota-sml-images) & [gemu2015/Sonoff-Tasmota](https://github.com/gemu2015/Sonoff-Tasmota)(https://github.com/gemu2015/Sonoff-Tasmota)
