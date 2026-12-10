# Telegram-Menü /wallbox – Aufbau v1.9 (Stand 10.12.2026)

Quelle: Node-RED-Tab „Wallbox Telegram“ (`wallbox_telegram_flow_v1.9_2026-12-09.json`), Funktion „Menü bauen“.
Es gibt eine einzige Nachricht. Jeder Button-Klick ändert einen HA-Helfer und baut danach die ganze Nachricht neu (`editMessageText`).

## Kopf

```
Wallbox · 07:25
Modus: AUTOMATIK
<i>sensor.smart_charging_status</i>
```

## Statustabelle (11 Zeilen, Monospace)

| Zeile | Inhalt | Quelle |
|---|---|---|
| Wallbox | Status · kW · A | easee_home_status, wallbox_charge_power_kw, easee_home_dynamic_charger_limit |
| Zoe | SOC % · km → Ziel/bis % / km (Ladung) | zoe_battery, zoe_battery_autonomy, car_target_soc, session_soc_limit, session_range_limit |
| Stecker | eingesteckt / abgesteckt | easee_home_status |
| PV | Überschuss-Text | pv_ueberschuss_anzeige |
| Speicher | Hausakku % | rct_power_storage_battery_state_of_charge |
| Strom | Preis / Schwelle · günstig | tibber_cheapest_now, tibber_is_cheapest_now |
| Zeit | Dauer bis … · Fenster von–bis an/aus · lädt | session_charge_hours/_until, session_window_*, zeitladen_aktiv |
| Nacht | günstig von–bis / vorgemerkt / aus | nachtladung_auftrag/_geplant/_start/_ende |
| Ladung | € seit Einstecken (von max €) | wallbox_session_cost, session_cost_limit |
| Kosten | € (Monat) | wallbox_grid_cost_monthly |
| Override | aus / AN – lädt bis Ziel / ohne Grenze | soc_override, car_target_soc |

## Tastatur (13 Reihen, 30 Buttons)

| # | Buttons | callback_data | Art |
|---|---|---|---|
| 1 | Automatik · Nur PV | wb:m:automatik / überschuss | Modus (dauerhaft) |
| 2 | Günstigster Strom | wb:m:günstigster_strom | Modus |
| 3 | Laden · Stopp | wb:m:laden / stoppen | Modus |
| 4 | SOC-Override ein/aus | wb:o | dauerhaft (Auto-Reset beim Ausstecken/Timeout) |
| 5 | −5 % · Ziel 80 % · +5 % | wb:t:±5 (Mitte = wb:r) | dauerhaft: car_target_soc |
| 6 | Ladung −5 % · bis SOC ✕ · Ladung +5 % | wb:s | nur dieser Ladevorgang |
| 7 | −10 km · bis km ✕ · +10 km · +50 km | wb:k | nur dieser Ladevorgang |
| 8 | −30 min · bis … ✕ · +30 min · +1 h | wb:d | nur dieser Ladevorgang (Dauer) |
| 9 | Fenster von–bis ein/aus | wb:f | nur dieser Ladevorgang (Zeiten nur im Dashboard) |
| 10 | −1 € · max € ✕ · +1 € · +5 € | wb:b | nur dieser Ladevorgang |
| 11 | Heute Nacht günstig laden / Nachtladung abbrechen | wb:n:1 / 0 | einmalig (Package v2.17) |
| 12 | Aktualisieren | wb:r | – |

Zusätzlich: Freitext „lade heute Nacht günstig …“ (Knoten „Nachtladung erkennen“), Meldungen aus `input_text.nachtladung_meldung` („Nachtladung melden“, Button wb:n:x).

## Auffälligkeiten

- Dauerhafte Einstellungen (Modus, Ziel-SOC, Override), Grenzen nur für diesen Ladevorgang und einmalige Aktionen (Nachtladung) stehen gemischt untereinander.
- 13 Reihen: Auf dem Handy muss man scrollen, der Modus steht oben, die Ladevorgang-Grenzen unten.
- Mittel-Buttons („Ziel 80 %“, „bis SOC: aus“) sehen aus wie Aktionen, aktualisieren aber nur (wb:r).
- Die Statustabelle mischt Auto und Ladevorgang mit Hausenergie (PV, Speicher, Strompreis, Monatskosten).
- „Stecker“ doppelt die Information aus der Zeile „Wallbox“ (Status disconnected).
- Nachtladung und Zeitfenster überlappen: Die Nachtladung schreibt ihr Fenster in session_window_*. Das Fenster zeigt dann „01:45–06:15 an“, die Nachtladung zeigt dasselbe noch einmal.
- Die Zeiten des Zeitfensters lassen sich in Telegram nicht einstellen.
