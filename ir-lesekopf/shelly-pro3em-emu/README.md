# Shelly Pro 3EM Emulator (`v1.8`)

Schlanker, abgespeckter **Shelly Pro 3EM Emulator** als Tasmota-Skript speziell für ressourcenarme **ESP8266-1M** IR-Leseköpfe (getestet auf **Hichi V1** am **Holley DTZ541** mit **Marstek**-Speicher).

* **Datei:** [`shelly_emu_v1.8.tas`](shelly_emu_v1.8.tas)
* **Skriptgröße:** ~2.937 / 4.096 Zeichen (~72 % Limit)
* **Flash-Schonung:** `0` persistente `p:`-Variablen, keine zyklischen Flash-Schreibvorgänge (`svars`)

---

## Voraussetzungen

* Passendes Tasmota-ESP8266-1M-Image mit **Scripter**, **SML**, **mDNS** und **UDP**:  
  **[tasmota1m_shelly_ottelo_tas.bin.gz](https://github.com/ottelo9/tasmota-sml-images/blob/main/ota_firmware/ESP8266/tasmota1m_shelly_ottelo_tas.bin.gz)** (oder ein entsprechendes Image aus `ottelo9/tasmota-sml-images`).
* Nach dem Einfügen und Speichern des Skripts den ESP einmal **neu starten** (`Restart 1`), damit der HTTP-Handler (`>ah`) registriert wird.

---

## Funktionsumfang

* **mDNS-Discovery:** Meldet sich als `shellypro3em-<mac>` (`_shelly._tcp` + `_http._tcp`).
* **UDP-RPC (Port `1010`) im 100-ms-Takt (`>F`):** Beantwortet `EM.GetStatus` (vollständige 3-Phasen-Struktur, saldierte Leistung auf Phase A mit Nachkommastelle, `230 V`, Strom und Scheinleistung stets `>= 0` wie beim echten Shelly Pro 3EM) und `Shelly.GetStatus` (sauber in **einem** UDP-Datagramm) und spiegelt die Request-ID der Anfrage.
* **HTTP-RPC (Port `80`):**
  * `http://<ip>/rpc/EM.GetStatus?id=0`
  * `http://<ip>/rpc/Shelly.GetStatus`
* **Kein unnötiges Dauer-Feuern:** Antwortet ausschließlich auf echte Anfragen (kein blinder 1-s-Push, sofortiger `break` bei leerem UDP-Puffer) und ohne künstliche Dämpfung.
* **Offline-tauglich (ohne NTP-Zwang) & saubere HA-Discovery:** Startet nach Stromausfall lokal, sobald WLAN (`wifis>0`), 15 s Uptime und erste Zählerdaten (`sml[2]>0`) vorliegen — auch ohne Internetverbindung. Schaltet SML-MQTT (`smlj=9`) erst mit gültigen Zählerwerten ein und triggert anschließend `=>Discover 1` für eine zuverlässige Home-Assistant-Erkennung ohne 0-kWh-Geisterwerte.
* **SML-Wächter (`smlv` + `t:sw`):** Prüft sekündlich auf neue SML-Telegramme und schaltet nach **10 s** ohne Update auf Ausfall:
  * Bei Ausfall (`SML:0`, z. B. Lesekopf abgezogen/verrutscht): keine UDP-Antworten mehr (statt eingefrorener Leistungswerte) und `HTTP 503 Service Unavailable`.
  * Nach Wiederaufsetzen automatische Erholung innerhalb ~1–2 s (`SML:1`).
* **Statuszeile im Web-UI (`>W`):** Zeigt Version, SML-Wächter (`SML:1`/`0`), UDP-Client-Status (`Off`/`Sync`, 30-s-Timeout) und Skriptgröße.

---

## Anpassung an andere Stromzähler

Im Abschnitt `>M 1` ist ein **Holley DTZ541** an einem **Hichi V1** (`GPIO3` RX / `GPIO1` TX) eingetragen.  
Zähler-Definitionen für andere Modelle findest du in der offiziellen **[Tasmota Smart Meter Interface Dokumentation](https://tasmota.github.io/docs/Smart-Meter-Interface/)**.

**Wichtig ist, dass die Reihenfolge der ersten 3 Einträge gleich bleibt:**

1. `sml[1]` = Aktuelle Gesamtleistung (W)
2. `sml[2]` = Bezug / Import (kWh)
3. `sml[3]` = Einspeisung / Export (kWh)

*(Hinweis: Medianfilter-Flag auf `0` lassen — `+1,3,s,0,...` — da ein Medianfilter den Regelkreis des Speichers verzögert.)*

---

## Bekannte Grenzen (bewusst schlank gehalten)

* **1-Phasen-Summe:** Saldierte Gesamtleistung liegt auf Phase A (`b/c = 0`), Spannung fest `230 V`, Frequenz `50 Hz`, `pf = 1`.
* **UDP-Port `1010`** (für Marstek B2500 ab v226 ggf. `udp(0 2220)` anpassen).
* Keine WebSockets, kein Modbus TCP, kein `Shelly.GetDeviceInfo` / `EM1.GetStatus`.

---

## Changelog

* **`v1.8`** – RAM/Stack optimiert (`>D 210` + `res<195`, spart ~200 B Heap / ~160 B Stack); Effektivstrom (`a_current`/`total_current`) per `abs()` stets `>= 0` (Shelly-Pro-3EM-konform); `smlj=9` + `=>Discover 1` im `once`-Block für zuverlässige MQTT-/HA-Sensor-Discovery nach Neustart
* **`v1.7`** – UDP-Empfang in `>F` (100 ms) verschoben; SML-Wächter auf echte 10 s korrigiert; Leistungswerte mit Nachkommastelle (`s(1...)` / `0.0`); Scheinleistung (`a_aprt_power`/`total_aprt_power`) per `abs()` stets nicht-negativ; UDP-Request-ID wird gespiegelt; SML-MQTT-Fix (`smlj=9`)
* **`v1.6`** – Fester 10-s-Timer (`t:sw`) für den SML-Wächter, kompakte `>W`-Anzeige (`Off|Sync`), Nennspannung für die Veröffentlichung auf `230 V` vereinheitlicht
* **`v1.5`** – SML-Wächter (`smlv[1]`/`smlv[0]`) inkl. HTTP `503` bei Ausfall und `smlok=0` als sicherer Startwert
* **`v1.4`** – Client-Aktivitätsanzeige (30-s-Timer `t:ct` + zero-RAM `is(0 ...)`)
* **`v1.3`** – NTP-Abhängigkeit (`year<2020`) entfernt (`wifis` + `upsecs<15`), erfolgreich offline getestet
* **`v1.2`** – Nennspannung auf realistische `233 V` angepasst (`a/b/c_voltage` & Stromberechnung)
* **`v1.1`** – HTTP-RPC (`/rpc/*`), `Shelly.GetStatus` (UDP-1-Paket-Fix), `smlj=0`, `dp(0 2)`
* **`v1.0`** – Bereinigte Minimal-Basis (`18.9.25` ohne Statistik-Ballast, ohne Dauer-Push, ohne Peak-Dämpfung)

---

## Credits

* **Basis & Vorlagen:** [gemu2015/Sonoff-Tasmota](https://github.com/gemu2015/Sonoff-Tasmota) (`shelly_emu_script.tas`) und [ottelo9/tasmota-sml-script](https://github.com/ottelo9/tasmota-sml-script)
* **Anpassung, Analyse, Optimierung & Tests:** mit Unterstützung von **Gemini 4 Neon**
