# Telegram-Menü: Neugliederung (Konzepte A und B)

Stand: 2026-12-10. Ausgangslage ist das Menü v1.9 (siehe `telegram_menue_aufbau_v1.9.md`): eine einzige Nachricht mit 11 Statuszeilen und 12 Knopfreihen (30 Knöpfe).
Konzeptbilder (Canvas): https://claude.ai/artifact/MebY1yWK6AjUgzpx2uoz9z

**Umgesetzt ist Konzept A (Telegram-Menü v2.0).** Konzept B ist hier als Alternative festgehalten, falls später umgestellt werden soll.

---

## Konzept A – Startseite + Unterseiten (umgesetzt, v2.0)

Alles bleibt in **einer** Telegram-Nachricht. Ein Knopf mit `›` bearbeitet die Nachricht und zeigt die Unterseite. `‹ Zurück` führt zur Startseite.

| Seite | callback | Inhalt | Knöpfe |
|---|---|---|---|
| Start | `wb:v:start` | Modus, Ladestatus, Zoe (SOC/km/Ziel), Wallbox, aktive Grenzen (nur wenn gesetzt), Nachtladung (nur wenn aktiv), Energie, Strompreis | Modi (Automatik/Nur PV/Günstig, Laden/Stopp), Diese Ladung ›, Nachtladung ›, Einstellungen ›, Energie & Kosten ›, Aktualisieren |
| Diese Ladung | `wb:v:ladung` | Grenzen bis zum Ausstecken: bis SOC, bis km, Zeit, Fenster, Budget | ±5 %, ±10/+50 km, ±30 min/+1 h, Fenster ein/aus, Beginn/Ende ±1 h, ±1/+5 €, Alles zurücksetzen |
| Nachtladung | `wb:v:nacht` | Status (aus/vorgemerkt/geplant), Fenster, spätestes Ende, Auto | bis 05/06/07 Uhr, Heute Nacht günstig laden / abbrechen |
| Einstellungen | `wb:v:einst` | dauerhafte Werte: Ziel-SOC, Override, Günstig-Toleranz, Batterie-Priorität | ±5 % Ziel, Override, ±1 ct, Batterie-Prio |
| Energie & Kosten | `wb:v:energie` | nur Anzeige: PV/Überschuss, Speicher, Preis, Kosten Ladung/Monat, kWh Monat | – |

Neue callbacks in v2.0: `wb:v:<seite>`, `wb:r:<seite>`, `wb:w:s|e:±60` (Fensterzeiten), `wb:x` (alle Grenzen dieser Ladung zurück), `wb:e:05|06|07` (Nachtladung-Ende), `wb:c:±1` (Toleranz 0–15 ct), `wb:p` (Batterie-Priorität).
Solange eine Nachtladung geplant ist, gehört das Zeitfenster ihr: Fenster-Knopf und Zeitverschiebung sind dann gesperrt, stattdessen „Fenster gehört zur Nachtladung ›“.
Die Plan-Nachricht der Nachtladung (Freitext oder Knopf) hat „Abbrechen“ und „Nachtladung ›“; letzteres macht aus ihr die Nachtladung-Seite.

**Vorteile:** Startseite kurz (≈ 6 Zeilen, 5 Knopfreihen), Bedienung vorhersehbar, Einstellungen vom Alltag getrennt.
**Nachteile:** ein Tipp mehr für Grenzen/Einstellungen.

---

## Konzept B – eine Seite je nach Lage (Alternative, nicht umgesetzt)

Es gibt keine festen Unterseiten. Die eine Nachricht zeigt **nur das, was in der aktuellen Lage sinnvoll ist**. Die Lage ergibt sich aus `sensor.easee_home_status`, dem SOC und den Nachtladung-Helfern.

| Lage | Erkennung | Gezeigt | Knöpfe |
|---|---|---|---|
| Abgesteckt | Status `disconnected` | Zoe-SOC/km, Preis, ggf. Nachtladung | Modus, „Heute Nacht günstig laden“, Einstellungen |
| Wartet | angesteckt, keine Leistung | warum (kein Überschuss / nicht günstig / Fenster), nächster günstiger Zeitpunkt | Laden jetzt, Grenzen dieser Ladung, Modus |
| Lädt | Leistung > 0 | kW, Quelle (PV/Netz), Kosten bisher, voraussichtliches Ende | Stopp, +5 %/+50 km, Budget |
| Nacht geplant | `nachtladung_geplant` an | Fenster, Ende, Preis im Fenster | Ende 05/06/07, Abbrechen |
| Ziel erreicht | SOC ≥ Ziel bzw. Grenze | Ergebnis (kWh, €) | Ziel +5 %, Override |

Einstellungen (Ziel-SOC, Toleranz, Batterie-Prio) blieben über einen Knopf „Einstellungen ›“ erreichbar.

**Vorteile:** am wenigsten Knöpfe, immer passend zur Situation.
**Nachteile:** Knöpfe wandern je nach Zustand (weniger Muskelgedächtnis). Die Logik für die Lagen muss gepflegt werden. Grenzfälle wie „lädt, aber Nacht geplant“ brauchen Prioritäten.

**Hybrid-Idee:** Konzept A behalten und nur die Startseite lageabhängig machen. Beispiel: beim Laden „Stopp“ und „+5 %“ direkt auf der Startseite, beim Abstecken „Heute Nacht günstig laden“.

### Umstieg auf B (falls gewünscht)
- „Menü bauen“ (Node `8a80501109e6b620`): statt `view` aus `msg.wb.view` eine Funktion `lage()` bestimmen und die Zeilen/Knöpfe daraus bauen. Die Unterseiten `ladung`/`nacht`/`einst` lassen sich als Bausteine wiederverwenden.
- „Button auswerten“ (Node `84de9b192dd7d0d6`): Die Callbacks bleiben gleich. Nur `VIEW_OF` entfällt bzw. zeigt immer auf die Lage-Seite.
