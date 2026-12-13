# E-Bike-Akku-Ladebegrenzer (`v2.4`)

Intelligente **E-Bike-Ladebegrenzung** für eine Tasmota-Messsteckdose (ESP8266) nach dem **relativen Peak-Verfahren** — schont den Akku durch automatisches Abschalten vor 100 % (ca. 80–90 %, abhängig von `cut_factor`), ganz ohne Umbau am Ladegerät oder Akku.

* **Datei:** [`ebike_ladebegrenzer_v2.4.tas`](ebike_ladebegrenzer_v2.4.tas)
* **Diskussion:** [ottelo9/tasmota-sml-script – Discussion #65](https://github.com/ottelo9/tasmota-sml-script/discussions/65)

---

## Voraussetzungen

* Tasmota-Messsteckdose (ESP8266 mit Leistungsmessung, `enrg[7]` = Leistung in W, `enrg[0]` = Gesamtenergie in kWh) mit aktiviertem **Scripter**:  
  **[tasmota1m_energy_ottelo_tas.bin.gz](https://github.com/ottelo9/tasmota-sml-images/blob/main/ota_firmware/ESP8266/tasmota1m_energy_ottelo_tas.bin.gz)**
* **Einmalig in der Tasmota-Konsole ausführen (Pflicht!):**
  ```text
  PowerOnState 0
  SetOption73 1
  ```

---

## Funktionsprinzip & Sicherheitskonzept

* **Start ausschließlich manuell über Hardware-Taster (`Button1`):** Jedes Einschalten ohne Taster-Freigabe (z. B. nach Stromausfall, Reboot, Web-UI oder MQTT) wird sofort blockiert (`Power1 0`).
* **Gleitender 15-s-Mittelwert (`M:p_f=0 15`):** Glättet kurze Leistungsschwankungen des Ladegeräts.
* **Sofortiger Werte-Reset** bei jedem neuen Start über den Taster.
* **Vier Schutz- & Abschaltstufen:**
  1. **Anlauf-Timeout (`idle_sec = 180` s):** Fließt nach Tasterdruck kein Ladestrom (`>= start_w`), schaltet die Steckdose wieder ab.
  2. **Wh-Sicherheitslimit (`wh_lim = 0.50` kWh = 500 Wh):** Harte Obergrenze pro Ladevorgang.
  3. **Standby-/Ladeende-Erkennung (`low_w = 4` W für `low_conf = 20` s):** Schaltet sicher ab, wenn das Ladegerät selbst beendet.
  4. **Relative Peak-Abschaltung (`cut_factor = 0.92`, `confirm = 30` s):** Merkt sich die maximale Ladeleistung (`p_max`) ab `peak_start` (5 Wh) und schaltet ab, sobald die Leistung ab `arm_wh` (20 Wh) in der CV-Phase dauerhaft auf `<= 92 %` von `p_max` abfällt.

---

## Wichtige Parameter (oben im Skript anpassbar)

| Parameter | Standard | Bedeutung |
| :--- | :--- | :--- |
| `cut_factor` | `0.92` | Abschaltfaktor relativ zur Spitzenleistung (`p_max`) — kleiner = voller, größer = früher abschalten |
| `wh_lim` | `0.50` | Maximale Energie pro Ladevorgang in **kWh** (`0.50` = 500 Wh Sicherheitslimit) |
| `idle_sec` | `180` | Sekunden bis zur Abschaltung, wenn nach Tasterdruck kein Ladestrom fließt |
| `start_w` | `15` | Mindestleistung (W) zur Erkennung eines aktiven Ladevorgangs |
| `low_w` | `4` | Standby-Schwelle (W) für Ladeende |
| `confirm` | `30` | Nachlauf-/Bestätigungszeit (s) unter `p_lim` vor dem Abschalten |

---

## Web-UI-Anzeige (`>W`)

Zeigt live **Status**, **Leistung (15s Mittel)**, **Spitzenleistung**, **Abschaltleistung**, **Geladene Wh** und **Nachlaufzeit**.

---

## Credits

* **Tasmota Scripter & Images:** [gemu2015/Sonoff-Tasmota](https://github.com/gemu2015/Sonoff-Tasmota) & [ottelo9/tasmota-sml-images](https://github.com/ottelo9/tasmota-sml-images)
