# Marstek CT002 Emulator (`V1.5`)

Schlanker **Marstek CT002 Smart-Meter-Emulator** als Tasmota-Skript für **ESP8266-1M** IR-Leseköpfe (getestet auf **Hichi V1** am **Holley DTZ541**).

* **Datei:** [`ct002_emu_v1.5.tas`](ct002_emu_v1.5.tas)
* **Diskussion / Erfahrungen & Einrichtung:** [ottelo9/tasmota-sml-script – Discussion #79](https://github.com/ottelo9/tasmota-sml-script/discussions/79)

---

## Voraussetzungen & Ersteinrichtung

* Passendes Tasmota-ESP8266-1M-Image mit **Scripter**, **SML** und **CT002/UDP-Unterstützung**:  
  **[tasmota1m_ct002_ottelo_tas.bin.gz](https://github.com/ottelo9/tasmota-sml-images/blob/main/ota_firmware/ESP8266/tasmota1m_ct002_ottelo_tas.bin.gz)**
* Kompatibel mit **Marstek**-Speichersystemen, die das CT002-Protokoll unterstützen (z. B. Venus, Jupiter, B2500).

### Einmalige Registrierung im Marstek-Konto
Da der ESP8266 kein Bluetooth für die Einrichtung über die Marstek-App besitzt, erfolgt die einmalige Registrierung direkt über das Tasmota-Image:

1. **Image flashen & Skript aktivieren** (`ct002_emu_v1.5.tas` einfügen, `>M 1` ggf. an den eigenen Zähler anpassen, speichern und neu starten).
2. In der Tasmota-Weboberfläche unter **Tools** auf den Button **„Marstek CT002“** klicken.
3. Dort einmalig mit **Benutzername und Passwort der Marstek-App** anmelden, um den virtuellen CT002 im eigenen Marstek-Konto zu registrieren.
4. Danach in der **Marstek-App** beim Speicher in den CT-Einstellungen den registrierten **CT002** als Smart Meter auswählen.

> **Hinweis:** Aufgrund der fehlenden Marstek-Seriennummer werden in der **CT002-Übersicht** der Marstek-App keine Live-Daten angezeigt — das ist normal. Nach erfolgreicher Registrierung lässt sich der CT002 trotzdem ganz regulär in der Marstek-App beim Speicher unter **CT** auswählen und regelt dann lokal.

Weitere Hinweise und Praxiserfahrungen findest du in der **[CT002-Diskussion (#79)](https://github.com/ottelo9/tasmota-sml-script/discussions/79)**.

---

## Funktionsumfang

* **CT002-Protokoll (`HME-4`):** Emuliert den Marstek CT002 über **UDP Port `12345`** inkl. Framing (`0x01`/`0x02`/`0x03`), Längenprüfung, Antwort-XOR-Prüfsumme und schlankem String-Puffer (`>D 140`).
* **Multi-Speicher-Unterstützung:** Verwaltet bis zu **4 Marstek-Speicher** mit automatischem 30-s-Slot-Timeout und Phasenzuordnung (**A / B / C / D / x**).
* **SML-Wächter mit 15-s-Watchdog (`smlv[1]` + `t:wd`):** Sendet nur Antworten, solange frische SML-Telegramme eintreffen (max. 15 s alt), und stoppt bei Zähler-/Lesekopfausfall statt eingefrorene Werte weiterzusenden. Zählt den Paketindex (`ix`) bei jedem neuen Zähler-Update sauber hoch.
* **Keine 0-kWh-Startwerte an HA:** Startet mit `smlj=0` und aktiviert MQTT-SML (`smlj=9` + `=>Discover 1`) erst, sobald gültige Zählerwerte (`sml[2]>0`) vorliegen.
* **Statusanzeige im Web-UI (`>W`):** Zeigt CT-Typ, CT-MAC, aktive Speicher je Phase (`A/B/C/D/x`), Einzelleistungen der Speicher 1–4, SML-Watchdog-Restzeit (`SML:<sek>s`) und Skriptgröße.

---

## Anpassung an andere Stromzähler

Im Abschnitt `>M 1` ist ein **Holley DTZ541** am **Hichi V1** (`GPIO3` RX / `GPIO1` TX) eingetragen.  
Zähler-Definitionen für andere Modelle findest du in der offiziellen **[Tasmota Smart Meter Interface Dokumentation](https://tasmota.github.io/docs/Smart-Meter-Interface/)**.

**Wichtig ist, dass die Reihenfolge der ersten 3 Einträge gleich bleibt:**

1. `sml[1]` = Aktuelle Gesamtleistung (W)
2. `sml[2]` = Verbrauch / Bezug (kWh)
3. `sml[3]` = Einspeisung (kWh)

---

## Bekannte Grenzen / Phasen-Einstellung

* **Saldierte Gesamtleistung statt 3 Einzelphasen:** Das Skript arbeitet bewusst saldiert über `sml[1]` — die Gesamtleistung steht auf **Phase A** und in der **Summe**, während **Phase B und C immer `0 W`** sind.
* **Einstellung in der Marstek-App:** Speicher auf **Phase D (kombiniert)** oder **Phase A** einstellen (bei mehreren Speichern alle gleich). Auf Phase B oder C regelt der Speicher nicht.
* **Hinweis für 3-Phasen-Zähler:** Auch wenn dein Stromzähler L1/L2/L3 einzeln ausgibt, trage als ersten Eintrag (`sml[1]`) einfach die **saldierte Gesamtleistung** (OBIS `16.7.0` / `0100100700ff`) ein — das passt direkt zu deutschen saldierenden Zweirichtungszählern.

---

## Changelog

* **`V1.5`** – Keine 0-kWh-Nullwerte mehr beim Start (`smlj=0` in `>B`, `smlj=9` + `=>Discover 1` erst bei `sml[2]>0`); Empfangs-XOR-Schleife entfernt (halbiert grob die CPU-Last je UDP-Anfrage); RAM/Stack-Optimierung (`>D 140` + `n>=139`, spart ~160 B Heap / ~160 B Stack); Phasen-Hinweis ergänzt
* **`V1.4`** – 15-s-SML-Watchdog (`t:wd`) ergänzt, damit bei Zähler-/Lesekopfausfall keine veralteten Werte endlos weitergesendet werden; unnötige String-Kopie vor der Empfangs-XOR-Schleife entfernt; Watchdog-Anzeige in `>W`
* **`V1.3b`** – Erstveröffentlichung

---

## Credits

* **CT002-Protokoll-Referenz / Inspiration:** [tomquist/AstraMeter](https://github.com/tomquist/AstraMeter)
* **Umsetzung, Analyse & Optimierung:** mit Unterstützung von **GPT-6.1 Sol**
* **Tasmota-Images & SML-Scripter:** [ottelo9/tasmota-sml-images](https://github.com/ottelo9/tasmota-sml-images) & [gemu2015/Sonoff-Tasmota](https://github.com/gemu2015/Sonoff-Tasmota)
