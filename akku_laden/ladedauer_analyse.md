# Hausakku (RCT): Ladedauer beim Netzladen

Ausgewertet am 08.12.2026 als Grundlage für die Optimierung des Akku-Ladens.

## Datenbasis

- Zeitraum: 03.10.–08.12.2026 (Home-Assistant-Recorder)
- Episoden: `input_boolean.akku_netzladen_laeuft` = on (Package `akku_netzladen`, Netzladen mit RCT-Strategie 2 „External“)
- SOC: `sensor.rct_power_storage_battery_state_of_charge`, Leistung: `sensor.rct_power_storage_battery_power`
- Ausgeschlossen: Zeiten mit `sensor.easee_home_status` = charging (Auto hat Vorrang, das Netzladen pausiert dann) und der 07.12., an dem die RCT-Sensoren zwischen 12:15 und 16:46 keine Werte lieferten
- Einstellungen: `akku_netzladen_ladeleistung` 4000 W, `akku_netzladen_kapazitaet` 9,5 kWh, RCT Min-SOC 7 %, RCT Max-SOC 97 %

## Ergebnis

**Volladung von 7 % (Min-SOC) auf 97 %: im Durchschnitt 134 min (≈ 2 h 15 min).**

| Kennzahl | Wert |
|---|---|
| Volladungen ausgewertet (Start ≤ 12 % SOC) | 32 |
| 7 → 96,9 %, auf 7 % Start normiert: Ø / Median | 134 / 133 min |
| Streuung | 132–142 min (Standardabweichung 2,6 min) |
| Bis 99 % (ab ca. 7 %), nur 15 Ladungen, die 99 % erreichten | Ø 142 min (+ ca. 9 min für 96,9 → 99 %) |
| Ø Ladeleistung während des Ladens | ≈ 3,95 kW (Sollwert 4,0 kW) |

### Ladegeschwindigkeit je SOC-Bereich

Bis 95 % konstant, danach etwas langsamer:

| SOC-Bereich | Median-Dauer | Geschwindigkeit |
|---|---|---|
| je 10 % zwischen 10 und 90 % | 14,8 min | ≈ 40,6 %/h |
| 90–95 % | 7,4 min | ≈ 40,5 %/h |
| 95–96,9 % | 3,4 min | ≈ 33,6 %/h |
| 96,9–99 % | ≈ 9 min | ≈ 14 %/h |

Faustformel: **Dauer [min] ≈ (Ziel-SOC − Start-SOC) × 1,48**, bis 97 %. Für den Rest bis 99 % kommen etwa 9 min dazu.

40,6 %/h × 9,5 kWh ≈ 3,86 kWh pro Stunde im Akku bei 4,0 kW Ladeleistung. Das entspricht einem Wirkungsgrad von etwa 96 %.

## Vergleich mit dem Package `akku_netzladen` (v1.7)

Das Package schätzt die Ladedauer mit `(Ziel − SOC) / 100 × Kapazität / 0,92 / Leistung`:
- 7 → 100 %: 93 % × 9,5 / 0,92 / 4 = 2,40 h = **144 min**, gemessen bis 99 % ≈ **142 min**. Das passt gut.
- Das Fenster ist meist 150 min lang. Die Ladung endet in der Regel vorher, weil der SOC 97 % (RCT Max-SOC) bzw. 99 % erreicht.
- Der Faktor 0,92 ist etwas vorsichtig. Gemessen sind etwa 0,96 bis 97 %. Oberhalb von 97 % wird es langsamer, das gleicht sich bis 99 % ungefähr aus.

## Beobachtungen

- Weitere Episoden starten nachmittags (16–18 Uhr) bei 60–90 % SOC. Das ist die Abend-Sicherung bzw. das Nachladen. Dort zählt der flache Abschnitt oberhalb von 95 % stark.
- Geteilte Ladungen (z. B. 10.11., 16.11., 22.11.) sind in den Werten je SOC-Bereich enthalten, bei den Volladungen nicht. Den Grund für die Unterbrechung habe ich nicht einzeln geprüft.
