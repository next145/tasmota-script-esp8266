# E-Bike-Akku-Ladebegrenzer (`v2.6`)

Dieses Tasmota-Script schaltet ein E-Bike-Ladegerät ab, sobald dessen Leistung deutlich unter die vorher gemessene Spitzenleistung fällt (relatives Peak-Verfahren). Es ist für Tasmota-Steckdosen mit Relais und Leistungsmessung gedacht.

* **Datei:** [`ebike_ladebegrenzer_v2.6.tas`](ebike_ladebegrenzer_v2.6.tas)

---

## Hintergrund & Voraussetzungen

* **Inspiration / Hintergrund:** [„E-Bike-Akku: Warum er altert und wie du die Lebensdauer verdoppelst“ von Olaf (fahrradblog.de)](https://fahrradblog.de/wissen/e-bike-wissen/e-bike-akku-warum-er-altert-und-wie-du-die-lebensdauer-verdoppelst/)
* **Hardware:** Tasmota-Messsteckdose (ESP8266) mit Relais und möglichst kalibrierter Leistungsmessung (`enrg[7]` = Leistung in W, `enrg[0]` = Gesamtenergie in kWh)
* **Tasmota-Image:** ESP8266-1M-Image mit Script- und Energy-Unterstützung — getestet mit **[tasmota1m_energy_ottelo_tas.bin.gz](https://github.com/ottelo9/tasmota-sml-images/blob/main/ota_firmware/ESP8266/tasmota1m_energy_ottelo_tas.bin.gz)**
* **Automatische Boot-Einstellungen (`>B`):** Werden ab `v2.6` bei jedem Start automatisch vom Skript gesetzt (keine manuelle Konsoleneingabe mehr nötig; bei unveränderten Werten ohne Flash-Schreibvorgang):
  ```text
  PowerOnState 0
  SetOption73 1
  PulseTime1 28900
  SetOption0 0
  ```
  * `PowerOnState 0` sorgt dafür, dass das Relais nach einem Stromausfall sicher aus bleibt.
  * `SetOption73 1` entkoppelt den Hardware-Taster (`Button1`), damit das Script den Start ausschließlich per Tastendruck freigeben kann.
  * `PulseTime1 28900` setzt eine skriptunabhängige Firmware-Notabschaltung nach **8 Stunden** (`28900 - 100 = 28800 s`).
  * `SetOption0 0` verhindert, dass Tasmota den Relaiszustand beim Schalten im Flash speichert (**0 Flash-Schreibvorgänge je Ladung**).
* **Hinweis beim Update von `v2.4`:** Nach dem Einfügen und Speichern des Skripts einmal neu starten (`Restart 1`), damit ein ggf. alter Filter-Akkumulator sicher zurückgesetzt ist.

---

## Wichtig

Das Script kennt nicht den wirklichen Ladestand des Akkus. Es sieht nur, wie viel Leistung das Ladegerät aus der Steckdose zieht. Der Verlauf kann je nach Akku, Ladegerät, BMS, Temperatur und Alter unterschiedlich sein. Deshalb bedeutet ein bestimmter `cut_factor` nicht automatisch einen bestimmten Ladestand.

`cut_factor=0.92` ist nur ein Startwert und muss selbst ausprobiert werden:
* **höherer Wert:** schaltet früher ab
* **niedrigerer Wert:** schaltet später ab

---

## So funktioniert es (`v2.6`)

* **Start nur über Hardware-Taster (`Button1`):** Nach der Boot-Wartezeit (`boot=15` s) startet ein Ladevorgang ausschließlich per kurzem Tastendruck (`SINGLE`) am Gerät. Alle Werte werden sofort zurückgesetzt. Jedes Einschalten ohne Taster-Freigabe (z. B. per Web-UI, MQTT oder nach Stromausfall) wird blockiert.
* **Ladebeginn & Mittelung:** Die Rohleistung wird über **15 Sekunden gleitend gemittelt** (`M:p_f=0 15`). Ein Ladevorgang wird erkannt, sobald Rohleistung und Mittelwert mindestens **`start_w=15` W** erreichen. Fließt nach Tasterdruck **`idle_sec=180` s** lang kein ausreichender Ladestrom, schaltet die Steckdose wieder ab.
* **Relative Peak-Abschaltung:** Nach den ersten **`peak_start=0.005` kWh (5 Wh)** sucht das Script die maximale Ladeleistung `p_max` (spätere höhere Werte werden laufend übernommen) und berechnet daraus die Abschaltschwelle:
  ```text
  p_lim = p_max * cut_factor
  ```
  Ab **`arm_wh=0.02` kWh (20 Wh)** aufgenommener Netzenergie ist die Abschaltung scharf. Bleibt die gemittelte Leistung danach **`confirm=30` s** ohne Unterbrechung kleiner oder gleich `p_lim`, schaltet das Relais ab.
* **Zusätzliche Abschaltbedingungen:**
  * das Sicherheitslimit **`wh_lim`** wird erreicht oder überschritten
  * die gemittelte Leistung liegt mindestens **`low_conf=20` s** unter **`low_w=4` W** (Ladeende / Standby)
  * Tasmota startet während eines laufenden Ladevorgangs neu (**Reboot-Failsafe** über `PowerOnState 0` + `allow=0`, ohne Flash-Schreibvorgänge)
  * die skriptunabhängige **8-h-Notabschaltung** (`PulseTime1 28900`) greift
  * erneuter Druck auf den Hardware-Taster oder manuelles Ausschalten über Web-UI/MQTT

---

## Sicherheitslimit `wh_lim`

`wh_lim` ist die maximale Netzenergie für einen Ladevorgang in **kWh**. Als einfache Vorgabe kann die Akku-Nennkapazität durch 1000 geteilt werden:

* `500 Wh` → `wh_lim=0.50`
* `625 Wh` → `wh_lim=0.625`
* `750 Wh` → `wh_lim=0.75`

Das Limit ist nur eine Notbremse, falls die normale Abschaltung über `cut_factor` nicht greift. Die Steckdose misst die Energie **vor** dem Ladegerät — wegen der Ladeverluste kommt etwas weniger davon im Akku an. Einen bestimmten Ladestand gibt `wh_lim` daher nicht vor.

---

## Wichtige Parameter (oben im Script anpassbar)

| Parameter | Standard | Bedeutung |
| :--- | :--- | :--- |
| `cut_factor` | `0.92` | Abschaltfaktor relativ zu `p_max` (höher = früher, niedriger = später) |
| `wh_lim` | `0.50` | Maximale Netzenergie pro Ladevorgang in **kWh** (Notbremse) |
| `idle_sec` | `180` | Wartezeit (s) nach Tasterdruck ohne Ladestrom bis zur Abschaltung |
| `start_w` | `15` | Mindestleistung (W) zur Erkennung des Ladebeginns |
| `low_w` | `4` | Standby-/Ladeende-Schwelle (W) |
| `low_conf` | `20` | Bestätigungszeit (s) unter `low_w` |
| `confirm` | `30` | Bestätigungszeit (s) unter `p_lim` (Peak-Abschaltung) |

---

## Web-UI-Anzeige (`>W`)

Zeigt live **Status**, **Leistung (15s Mittel)**, **Spitzenleistung**, **Abschaltleistung**, **Geladen (Wh)** und **Nachlaufzeit**.

---

## Changelog

* **`v2.6`** – Flash-Schonung optimiert (**0 Flash-Schreibvorgänge je Ladung**): `p:aktiv`/`svars`/`rstop` entfernt (Reboot-Schutz läuft über `PowerOnState 0` + `allow=0`); `>B`-Block setzt `PowerOnState 0`, `SetOption73 1`, `PulseTime1 28900` und `SetOption0 0` automatisch beim Boot
* **`v2.5`** – Kritischer Bugfix beim Zurücksetzen des 15-s-Gleitmittel-Filters (`p_f=0` statt `p_f[i]=0`, damit auch die interne Summe `maccu` geleert wird, plus `p=p_f[-2]` gegen Float-Drift); `PulseTime1 28900` (8-h-Notabschaltung) ergänzt
* **`v2.4`** – Erstveröffentlichung mit manuellem Taster-Start, relativem Peak-Verfahren und Reboot-Failsafe

---

## Haftungsausschluss

Die Nutzung erfolgt auf eigene Gefahr. Das Script ersetzt weder das BMS noch ein geeignetes Original-Ladegerät. Eine einwandfreie oder genaue Funktion kann nicht garantiert werden. Für Schäden an Akku, Ladegerät, Steckdose oder anderen Geräten sowie für Brand- und Folgeschäden wird keine Haftung übernommen, soweit dies gesetzlich zulässig ist.

Vor allem beim Testen den Ladevorgang bitte beobachten. Nur eine geeignete und möglichst kalibrierte Messsteckdose verwenden. Die Sicherheits- und Ladehinweise des Herstellers haben immer Vorrang.

---

## Credits

* **Hintergrund / Inspiration:** [Olaf (fahrradblog.de)](https://fahrradblog.de/wissen/e-bike-wissen/e-bike-akku-warum-er-altert-und-wie-du-die-lebensdauer-verdoppelst/)
* **Tasmota Scripter & Images:** [gemu2015/Sonoff-Tasmota](https://github.com/gemu2015/Sonoff-Tasmota) & [ottelo9/tasmota-sml-images](https://github.com/ottelo9/tasmota-sml-images)
