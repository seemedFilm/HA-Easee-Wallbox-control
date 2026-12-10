# PV-Laden Package v2.17

Home Assistant Konfiguration für das Smarte PV-Laden System (Node-RED Flow v2.13 oder neuer).

## Dateistruktur

```
pv_laden/
├── README.md                    # Diese Datei
├── pv_laden.yaml                # HA Package (Single-File: Helper, Templates, Automationen,
│                                #   Kostenauswertung)
└── pv_laden_recorder.yaml       # Optional, nur bei eigener Recorder-Whitelist (siehe unten)
```

## Installation

### 1. Package ablegen

Kopiere `pv_laden.yaml` nach `/config/packages/pv_laden.yaml` auf Home Assistant.

### 2. configuration.yaml anpassen (einmalig)

```yaml
homeassistant:
  packages: !include_dir_named packages
```

### 3. Prüfen & Neustarten

Developer Tools → YAML → Check Configuration → Restart

## Enthaltene Entities

### Input Helpers

**Input Select (1):**
- `input_select.lade_modus` — automatik / laden / stoppen / überschuss / günstigster_strom. Nur hier per YAML definieren, nicht zusätzlich als UI-Helfer anlegen (sonst „ID lade_modus already exists“)

**Input Text (1, seit v2.14):**
- `input_text.zeitladen_modus_vorher` — intern: Modus vor dem Stopp durch abgelaufenes Zeitladen (leer = keiner), wird beim Ausstecken wiederhergestellt

**Input Datetime (3, seit v2.12):**
- `input_datetime.session_charge_until` — intern: Ende der Zeitladen-Dauer (aus Start + `session_charge_hours`)
- `input_datetime.session_window_start` / `input_datetime.session_window_end` — Zeitfenster für diesen Ladevorgang (über Mitternacht möglich)

**Input Boolean:**
- `input_boolean.battery_priority` — Batterie-Priorität (erst ab 95% SOC Auto mit PV laden). Gilt ab Flow v2.8 nur für das PV-Laden, nicht für „laden“, „günstigster_strom“ und den Automatik-Günstigstrom-Fallback.
- `input_boolean.prevent_battery_discharge` — Entladungsschutz + RCT Battery Lock
- `input_boolean.soc_override` — Auto-Ziel-SOC überbrücken. Gilt jetzt einheitlich für **alle** Modi (auch Automatik). Persistent — wird automatisch zurückgesetzt bei Ausstecken oder nach `soc_override_max_duration` (siehe Automationen).
- `input_boolean.tibber_enabled` — Günstigstrom-Fallback **innerhalb von Automatik**, wenn PV-Überschuss nicht reicht. Der eigenständige Modus "günstigster_strom" funktioniert unabhängig von diesem Schalter.
- `input_boolean.session_window_enabled` — Nur dieser Ladevorgang: im Zeitfenster mit `max_charge_current` laden, Reset beim Ausstecken (seit v2.12)
- `input_boolean.system_enabled` — nur fürs Dashboard, vom Flow nicht ausgewertet

**Input Number:**
- `input_number.min_charge_current` — Min. Ladestrom (Standard: 7A)
- `input_number.max_charge_current` — Max. Ladestrom (Standard: 32A)
- `input_number.phases` — Phasen (Standard: 3)
- `input_number.min_battery_soc` — Min. Batterie-SOC für Priorität (Standard: 95%)
- `input_number.session_soc_limit` — Nur dieser Ladevorgang: Laden bis Auto-SOC (0 = aus, über 80 % nur mit Override), Reset beim Ausstecken
- `input_number.session_range_limit` — Nur dieser Ladevorgang: Laden bis Restreichweite in km (0 = aus), Reset beim Ausstecken (seit v2.11)
- `input_number.session_charge_hours` — Nur dieser Ladevorgang: Zeitladen-Dauer ab jetzt in h (0 = aus). Abgelaufen → Laden stoppt in jedem Modus (seit v2.14), Reset beim Ausstecken (seit v2.12)
- `input_number.session_cost_limit` — Nur dieser Ladevorgang: Kostenbudget in € für Netzladen (0 = aus), Reset beim Ausstecken
- `input_number.session_cost_start` — intern: Stand von `sensor.wallbox_grid_charge_cost_total` beim Einstecken
- `input_number.car_target_soc` — Auto-Ziel-SOC (Standard: 80 %, 50–100 %). Ohne `soc_override` höchstens 80 %. Mit Override und Ziel > 80 % wird bis zum Ziel geladen, mit Override und Ziel ≤ 80 % ohne Grenze
- `input_number.soc_override_max_duration` — Auto-Reset für `soc_override` nach X Minuten (Standard: 240 min, 0 = deaktiviert)
- `input_number.cheap_price_tolerance_ct` — Günstigstrom-Toleranz über dem Tagestief in ct/kWh (Standard: 3 ct, 0–15 ct). Ohne `initial`, der eingestellte Wert bleibt über Neustarts erhalten
- `input_number.bridge_max_minutes` — Max. Dauer der Wolken-Überbrückung in Automatik/PV-Überschuss (Standard: 10 min)
- `input_number.min_surplus_to_start`, `min_surplus_to_continue`, `hysteresis_time`, `max_grid_power_draw`, `car_soc_threshold_pure_surplus` — nur fürs Dashboard, vom Flow nicht ausgewertet

### Template Sensoren

**Sensoren:**
- `sensor.calculated_pv_surplus` — Berechneter Überschuss (W)
- `sensor.pv_leistung_gesamt` — gesamte PV-Leistung: RCT-Strings A+B + S0-Wechselrichter (W, seit v2.16)
- `sensor.pv_ueberschuss_anzeige` — Anzeigetext für Dashboard/Telegram: „… W Überschuss · PV … kW“ bzw. „kein Überschuss · PV … kW · Akku entlädt … kW / Netzbezug … kW“ (seit v2.16; Entity-ID per Registry setzen, HA bildet sonst `sensor.pv_uberschuss_anzeige`)
- `sensor.calculated_charge_current` — Berechneter Ladestrom (A)
- `sensor.wallbox_charge_power_kw` — Wallbox-Leistung (kW)
- `sensor.battery_flow_direction` — Batterie: Laden/Entladen/Ruhend
- `sensor.grid_flow_direction` — Netz: Einspeisung/Bezug/Neutral
- `sensor.tibber_cheapest_now` — Aktueller Preis / Schwelle (Tagestief + Toleranz) in ct/kWh
- `sensor.wallbox_session_cost` — Netzladekosten seit dem Einstecken (€)
- `sensor.smart_charging_status` — System-Status-Text

**Binary Sensoren:**
- `binary_sensor.tibber_is_cheapest_now` — Strom gerade günstig? (Preis ≤ Tagestief + `cheap_price_tolerance_ct`)
- `binary_sensor.battery_soc_above_minimum` — Batterie über Minimum?
- `binary_sensor.car_soc_below_target` — Auto unter Ziel-SOC?
- `binary_sensor.zeitladen_aktiv` — Zeitladen (Dauer oder Fenster) gerade aktiv? Attribute `quelle` (dauer/fenster) und `bis`

### Wallbox-Monatsauswertung (seit v2.4)

- `sensor.wallbox_grid_charge_power` — Momentane Netz-Ladeleistung der Wallbox (W), Anteil, der NICHT aus PV-Überschuss stammt
- `sensor.wallbox_grid_charge_cost_rate` — Momentane Kostenrate des Netz-Anteils (EUR/h), auf Basis Tibber-Preis
- `sensor.wallbox_grid_charge_cost_total` — Riemann-Summe der Rate → kumulierte Netzladekosten seit Bestehen des Sensors (`platform: integration`)
- `sensor.wallbox_energy_monthly` — `utility_meter`, gesamte Wallbox-Ladeenergie pro Monat (unabhängig von PV/Netz), inkl. Vormonatswert im Attribut `last_period`
- `sensor.wallbox_grid_cost_monthly` — `utility_meter`, Netzladekosten pro Monat (nur Netz-Anteil), inkl. Vormonatswert im Attribut `last_period`
- `sensor.wallbox_grid_charge_energy_total` — Riemann-Summe der Netzladeleistung → kumulierte Netz-Ladeenergie in kWh (seit v2.13)
- `sensor.wallbox_grid_energy_monthly` — `utility_meter`, Netz-Ladeenergie pro Monat, inkl. Vormonatswert im Attribut `last_period` (seit v2.13)

**Recorder:** Das Package setzt seit v2.7 keine `recorder`/`history`/`logbook`-Optionen mehr, weil diese global für ganz Home Assistant wirken. Ohne Filter zeichnet HA alle Entities auf, also auch die dieses Packages. Wer bereits eine Recorder-Whitelist (`recorder: include:`) nutzt, kopiert zusätzlich `pv_laden_recorder.yaml` nach `/config/packages/`. HA hängt die Entities (Package-eigene + RCT/Easee/Zoe/Tibber) dann an die bestehende Whitelist an. **Ohne eigene Whitelist diese Datei nicht installieren**, sonst wird sie selbst zur globalen Whitelist. Aufbewahrungsdauer (`purge_keep_days`) gehört in die eigene `configuration.yaml`.

### Automationen

- **notify_car_80_percent** — Benachrichtigung wenn Auto 80% SOC erreicht (nicht ausgelöst, wenn SOC-Override aktiv weiterlädt)
- **notify_car_over_80_override_active** — Warn-Benachrichtigung, wenn bei aktivem SOC-Override über 80% hinaus geladen wird
- **session_start_on_plug** / **session_reset_on_unplug** — Merkt den Kostenzähler beim Einstecken, setzt die Ladevorgang-Grenzen beim Ausstecken zurück
- **session_charge_duration_set** — Zeitladen-Dauer gesetzt: Ende = Start + Dauer (`session_charge_until`)
- **session_charge_duration_expired** — Dauer abgelaufen: `session_charge_hours` → 0; seit v2.14 zusätzlich Modus → „stoppen“, vorheriger Modus in `zeitladen_modus_vorher`
- **zeitladen_stopp_restore_on_unplug** — Stellt beim Ausstecken den Modus von vor dem Zeitladen-Stopp wieder her (v2.14)
- **zeitladen_stopp_clear_on_mode_change** — Wählt man nach dem Stopp selbst einen Modus, wird nichts wiederhergestellt (v2.14)
- **nachtladung_planen** — Plant die beauftragte Nachtladung (v2.17): günstigster zusammenhängender Block 22:00–`nachtladung_bis` (Nachttief + Toleranz), schreibt ihn ins Zeitfenster und eine Meldung in `input_text.nachtladung_meldung`; wartet, bis die Preise vollständig sind
- **nachtladung_beenden** / **nachtladung_abbruch_vorgemerkt** — Nach dem Fenster oder bei Abbruch: Zeitfenster aus, Auftrag erledigt, Meldung
- **clamp_session_soc_limit** — Ladevorgang-SOC über 80 % nur mit SOC-Override
- **notify_session_cost_limit** — Push, wenn das Kostenbudget des Ladevorgangs erreicht ist
- **clamp_car_target_soc** — Setzt ein Ziel-SOC über 80 % auf 80 % zurück, solange kein SOC-Override aktiv ist (auch beim Ausschalten des Overrides und beim HA-Start)
- **reset_soc_override_on_unplug** — Setzt SOC-Override automatisch zurück, sobald das Fahrzeug ausgesteckt wird
- **reset_soc_override_timeout** — Setzt SOC-Override automatisch zurück, wenn er länger als `soc_override_max_duration` aktiv war

## Externe Abhängigkeiten (nicht in diesem Package)

Folgende Entities müssen von anderen Integrationen bereitgestellt werden:

| Entity | Integration |
|--------|-------------|
| `sensor.sectorchan_electricity_price` | Tibber |
| `switch.rct_lock_battery` | rctpower_writesupport |
| `sensor.rct_power_storage_*` | RCT Power |
| `sensor.easee_home_*` | Easee |
| `sensor.zoe_*` | My Renault |

## Changelog

### v2.17.1 (2026-12-10)
- Fix: Beim regulären Ende der Nachtladung kam zusätzlich die Meldung „abgebrochen“ (Auftrag wurde vor „geplant“ ausgeschaltet)

### v2.17 (2026-12-09)
- Neu: Nachtladung im günstigen Fenster — `input_boolean.nachtladung_auftrag` (setzt Telegram v1.9), `input_boolean.nachtladung_geplant`, `input_datetime.nachtladung_bis` (Standard 07:00), `input_datetime.nachtladung_start`/`_ende`, `input_text.nachtladung_meldung`, Automationen `nachtladung_planen`, `nachtladung_beenden`, `nachtladung_abbruch_vorgemerkt`
- `session_reset_on_unplug` lässt das Zeitfenster an, solange eine Nachtladung geplant ist

### v2.16 (2026-12-09)
- Neu: `sensor.pv_leistung_gesamt` und `sensor.pv_ueberschuss_anzeige`. Ohne Überschuss steht dort „kein Überschuss“ und die Quelle (Akku entlädt / Netzbezug) statt eines negativen „Überschusses“. Lade-Logik unverändert

### v2.15 (2026-12-09)
- `input_select.lade_modus` ohne `initial`: Der gewählte Modus bleibt über HA-Neustarts erhalten (vorher immer „automatik“, was z. B. einen Zeitladen-Stopp aufhob)

### v2.14 (2026-12-07)
- Zeitladen-Dauer abgelaufen → Laden stoppt, auch im Modus „laden“: Modus wird auf „stoppen“ gesetzt, der vorherige in `input_text.zeitladen_modus_vorher` gemerkt und beim Ausstecken wiederhergestellt (`zeitladen_stopp_restore_on_unplug`). Ein eigener Moduswechsel hebt das auf (`zeitladen_stopp_clear_on_mode_change`)
- `sensor.smart_charging_status`: „Zeitladen beendet – gestoppt bis Ausstecken“
- `pv_laden_recorder.yaml`: `input_text.zeitladen_modus_vorher` ergänzt

### v2.13 (2026-12-04)
- Neu: `sensor.wallbox_grid_charge_energy_total` und `utility_meter` `sensor.wallbox_grid_energy_monthly` (Netz-Ladeenergie pro Monat, Basis für PV-Anteil und Ø-Preis im Dashboard v1.12)

### v2.12 (2026-11-14)
- Neu: Zeitladen für diesen Ladevorgang — Dauer (`session_charge_hours`, `session_charge_until`) und Zeitfenster (`session_window_enabled`, `session_window_start`/`_end`), `binary_sensor.zeitladen_aktiv`, Automationen `session_charge_duration_set`/`_expired`, Reset beim Ausstecken
- Benötigt Node-RED Flow v2.13

### v2.11 (2026-11-05)
- Neu: `input_number.session_range_limit` — Laden bis Restreichweite (km) für diesen Ladevorgang, Reset beim Ausstecken
- Benötigt Node-RED Flow v2.11

### v2.10 (2026-10-13)
- Fix: Ein-/Abstecken über `sensor.easee_home_status` (`disconnected`) statt `sensor.zoe_plug_state` (Renault-Cloud, bleibt nach dem Abstecken hängen) — in `sensor.smart_charging_status`, `session_start_on_plug`, `session_reset_on_unplug`, `reset_soc_override_on_unplug`
- Fix: Günstigstrom-Schwelle in `binary_sensor.tibber_is_cheapest_now` / `sensor.tibber_cheapest_now` gerundet (Preis genau auf der Schwelle galt wegen Gleitkomma als zu teuer)
- Benötigt Node-RED Flow v2.10

### v2.9 (2026-10-08)
- Neu: Grenzen nur für den aktuellen Ladevorgang — `input_number.session_soc_limit`, `input_number.session_cost_limit`, `sensor.wallbox_session_cost` (Entity-ID per Registry von `sensor.wallbox_kosten_ladevorgang` umbenannt) und vier Automationen (siehe oben)
- `sensor.smart_charging_status` / `binary_sensor.car_soc_below_target` berücksichtigen das Ladevorgang-Ziel und das Kostenbudget
- Benötigt Node-RED Flow v2.9

### v2.8 (2026-10-02)
- Geändert: `input_number.car_target_soc` bis 100 % einstellbar. Über 80 % nur mit SOC-Override, sonst setzt die neue Automation `clamp_car_target_soc` auf 80 % zurück
- `sensor.smart_charging_status`: neuer Text „Ziel X% erreicht (Override)“
- Benötigt Node-RED Flow v2.7 (lädt mit Override bis zum Ziel, falls > 80 %)

### v2.7 (2026-10-01)
- Geändert: Package setzt den Recorder nicht mehr global — `recorder`-, `history`- und `logbook`-Abschnitte entfernt
- Neu: optionales Zusatz-Package `pv_laden_recorder.yaml` für Installationen mit eigener Recorder-Whitelist (wird angehängt statt global überschrieben)

### v2.6.1 (2026-10-01)
- Fix: Seit v2.4 enthielt die `recorder`-/`history`-Whitelist nur noch paketeigene Entities. Da `include` global wirkt, wurden RCT-, Easee-, Zoe- und Tibber-Sensoren nach dem nächsten HA-Neustart (27.09.2026) nicht mehr aufgezeichnet → Dashboard-Verläufe zeigten nur konstante Werte. Externe Sensoren wieder aufgenommen

### v2.6 (2026-10-01)
- Geändert: Günstigstrom-Schwelle = Tagestief + `input_number.cheap_price_tolerance_ct` (ct/kWh, Standard 3 ct) statt Tagestief × 1,15 — in `binary_sensor.tibber_is_cheapest_now`, `sensor.tibber_cheapest_now` und im Node-RED-Flow v2.6
- Neu: `input_number.cheap_price_tolerance_ct` (auch im Recorder)
- `sensor.smart_charging_status` zeigt im Modus „günstigster_strom“ die Toleranz an

### v2.5.2 (2026-09-26)
- Fix: Benachrichtigungen nutzten `notify.mobile_app` (existiert nicht) → jetzt `notify.mobile_app_sm_s938b`. **Für andere Installationen auf den eigenen Dienst anpassen** (Entwicklerwerkzeuge → Aktionen → `notify.`)

### v2.5.1 (2026-09-26)
- Fix: `sensor.easee_home_power` liefert kW → Templates für Netzladeleistung, Kostenrate und Wallbox-kW rechnen jetzt einheitenabhängig in W um (vorher Faktor 1000 zu klein)
- Fix: `calculated_pv_surplus` und `smart_charging_status` nutzen `sensor.easee_home_status` statt des entfernten `binary_sensor.easee_home_charging`

### v2.5 (2026-09-24)
- Wieder aufgenommen (nur fürs Dashboard, vom Node-RED-Flow v2.4 NICHT ausgewertet): `input_boolean.system_enabled`, `input_number.min_surplus_to_start`, `min_surplus_to_continue`, `hysteresis_time`, `max_grid_power_draw`, `car_soc_threshold_pure_surplus` — das Live-Dashboard referenziert sie noch
- Neu: `unique_id` für beide `utility_meter` (`wallbox_energy_monthly`, `wallbox_grid_cost_monthly`), damit die Entity-IDs in der Registry festgelegt werden können
- Hinweis: Entity-IDs der Kosten-Sensoren in HA per Registry auf die `unique_id` umbenannt (HA hatte sie aus dem deutschen `name` gebildet, z. B. `sensor.wallbox_netzladekosten_rate`)
- `home-assistant-configuration.yaml` (v1.7) nach `archive/home-assistant-configuration_v1.7.yaml` verschoben — nicht mehr einspielen, dieses Package ist die einzige gültige HA-Config

### v2.4 (2026-09-22)
- Neu: Wallbox-Monatsauswertung — `sensor.wallbox_grid_charge_power`, `sensor.wallbox_grid_charge_cost_rate`, `sensor.wallbox_grid_charge_cost_total` (Template- bzw. Integration-Sensoren)
- Neu: `utility_meter.wallbox_energy_monthly` und `utility_meter.wallbox_grid_cost_monthly` für monatliche Auswertung mit Vormonats-Vergleich
- Neu: `recorder`/`history`/`logbook`-Abschnitte für die paketeigenen Entities (bisher nicht Teil dieses Packages)
- Konsolidiert aus der zuvor separat gepflegten `home-assistant-configuration.yaml` (Alt-Version v1.6) — dabei bewusst NICHT übernommen: `system_enabled`, `bridge_*`-Helper, alte MQTT-Sync-Automation und veraltete Schwellenwert-Parameter, da diese bereits in v2.0/v2.1 aus dem Package entfernt wurden

### v2.3 (2026-08-11)
- Neu: Modus `günstigster_strom` — lädt ausschließlich preisgetrieben (Tagestief + 15%), unabhängig von PV-Überschuss
- Geändert: Automatik lädt PV-Überschuss zuerst, fällt bei Mangel (wenn `tibber_enabled = on`) auf Günstigstrom-Laden zurück
- Geändert: `input_boolean.soc_override` überbrückt das 80%-Ziel jetzt in **allen** Modi, auch Automatik (bisher Hard-Limit)
- Geändert: Günstigstrom-Schwelle von Tagestief + 20% auf Tagestief + 15% gesenkt
- Neu: `input_number.bridge_max_minutes` — Wolken-Überbrückung (kurzzeitiges Weiterladen mit Minimalstrom statt sofortigem Stopp) für Automatik + PV-Überschuss reaktiviert
- Umbenannt (nur Beschreibung, Entity-ID unverändert): `input_boolean.tibber_enabled` heißt jetzt sinngemäß "Günstigstrom-Fallback in Automatik"
- Vereinfacht: Benachrichtigungs-Automationen prüfen jetzt einheitlich nur noch `soc_override` statt modusspezifischer Bedingungen

### v2.2 (2026-08-04)
- Fix: `soc_override` konnte unbemerkt dauerhaft aktiv bleiben (führte zu ungewollter 100%-Ladung) — jetzt automatischer Reset bei Ausstecken und per Timeout
- Neu: `input_number.soc_override_max_duration`
- Neu: Automationen `reset_soc_override_on_unplug`, `reset_soc_override_timeout`, `notify_car_over_80_override_active`
- Fix: `notify_car_80_percent` behauptete fälschlich "wird gestoppt", obwohl bei aktivem Override weitergeladen wird
- Fix: `sensor.smart_charging_status` zeigte im Modus "laden" immer "Laden erzwungen" an, auch wenn die SOC-Prüfung eigentlich gerade gestoppt hat oder das Limit über Override überschritten wird — jetzt unterscheidbare Statustexte

### v2.1 (2026-07-22)
- Bereinigt auf tatsächlich vom Flow genutzte Helpers
- Entfernt: system_enabled, bridge_*, hysteresis_time, max_grid_power_draw, car_soc_threshold_pure_surplus, tibber_price_threshold, tibber_charge_current, min_surplus_to_start, min_surplus_to_continue, override_charge_current
- Entfernt: MQTT-Sync Automation (v2.0+ liest direkt via enableGlobalContextStore)
- Entfernt: Überbrückungs-Automation (in v2.0 entfernt)
- Neu: binary_sensor.tibber_is_cheapest_now
- Neu: sensor.tibber_cheapest_now
- Template-Fix: Stromberechnung P/(230*phases) statt P/(230*1.732*phases)

### v1.6 (2026-07-11)
- Erstversion des Packages (für Node-RED Flow v1.6/v1.7)

---

**Version:** 2.17
**Kompatibilität:** Node-RED Flow v2.13, Home Assistant 2024.x+
