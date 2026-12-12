# Anleitung & Steuerung

## 1. Login & Charakter
1. Account-Name (min. 3 Zeichen) und Passwort (min. 4 Zeichen) eingeben. Beim ersten Login wird der Account automatisch auf dem Server angelegt.
2. **Host Co-op** startet einen lokalen Headless-Server und verbindet direkt. **Beitreten** verbindet mit einer bestehenden Server-IP (Standardport `7777`).
3. Charakter erstellen oder auswählen und starten.

## 2. Tastenbelegung

### Menüs & Navigation (`F1–F10`)
| Taste | Funktion |
| :--- | :--- |
| `F1` / `ESC` | Menü, Audio-Regler & UI-Skalierung (`75 % – 150 %`) |
| `F3` | Andocken / Sprungtor aktivieren (oder Andock-Autopilot auf gewählte Station) |
| `F5` | Logbuch (Missionen & Ereignisse) |
| `F6` / `M` | Sternenkarte (Universum & System) |
| `F7` | Inventar (im Flug) |
| `F8` | Spieler-Übersicht |
| `F9` | Info-Inspektor für das aktuell gewählte Objekt/Item (Fallback: eigenes Schiff) |
| `F10` | Debug-Tuning-Panel |

### Flug & Kampf
| Taste | Funktion |
| :--- | :--- |
| `W` / `S` | Schub erhöhen / verringern |
| `A` / `D` | Strafen links / rechts |
| `Shift + W` oder `Y` | Reiseflug (Cruise Engine) umschalten |
| `Tab` | Nachbrenner (Boost-Pool) |
| `Z` | Engine-Kill (Trägheitsflug) |
| `Leertaste` | Maussteuerung umschalten |
| `F` / `G` | Schildbatterie / Nanobots einsetzen (oder Klick oben im Waffen-HUD) |
| `B` | Traktorstrahl (Container einsammeln) |
| `R` / `T` | Nächster Feind / nächstes Ziel |
| `1–9` | Waffengruppen umschalten (`Strg+1–9+Klick` weist zu, `Shift+1–9+Klick` fügt hinzu) |

## 3. Ausrüstung, Energiehaushalt & Handel
- **Pflichtmodule:** Generator, Triebwerk und RCS/Gyros sind zum Abdocken erforderlich. Fehlt ein Pflichtmodul, wird der Slot rot markiert (`...: Pflicht`) und das Abdocken blockiert.
- **Energie-Ampel:** Jede Kachel zeigt vor Kauf/Einbau den resultierenden Energiehaushalt (**Grün** = stabil, **Gelb** = unter Volllast knapp, **Rot** = Überlast oder inkompatibel).
- **Ein-/Ausbauen vs. Handel:** Eigene Items lassen sich per Drag & Drop oder Pfeil-Button (`<` / `>`) direkt und ohne Bestätigung zwischen Schiffs-Slots und Frachtraum verschieben. Käufe und Verkäufe beim Händler werden sichtbar vorgemerkt und erst über **Bestätigen** im geteilten Warenkorb abgeschlossen.
- **Detailvergleich (`F9`):** Ein Klick wählt ein Item aus; `F9` (oder das `i`-Symbol oben rechts) zeigt alle Werte inklusive `+/-`-Differenz zum aktuell verbauten Modul.
