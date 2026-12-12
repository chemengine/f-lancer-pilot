# Modding & Creators Guide

## 1. JSON-Datenstruktur (`data/`)
Die Spielinhalte sind datengetrieben aufgebaut:

| Pfad | Inhalt |
| :--- | :--- |
| `data/ships/*.json` | Schiffsrümpfe, Slots (`gun_slots`, `turret_slots`, `torpedo_disruptor_slots`, `mine_slots`, `cm_slots`), Hardpoint-Offsets und Default-Loadout |
| `data/weapons/*.json` | Primärwaffen, Geschütztürme (`slot_category: "turret"`), Spezialwaffen sowie `splash_radius` und `proximity_fuse` (z. B. Flak) |
| `data/equipment.json` | Generatoren, Schilde, Triebwerke, Nachbrenner, Cruise, RCS, Scanner, Traktorstrahl, Panzerung, Turm-KI und Werfer |
| `data/commodities.json` | Handelsgüter, Basispreise und Masse |
| `data/consumables.json` | Nanobots, Schildbatterien, Raketen-/Torpedo-/Minen-/CM-Munition, Info-Cards |
| `data/systems/*.json` & `data/universe.json` | Sternensysteme, Stationen, Sprungtore, Planeten und Verknüpfungen |
| `data/audio_config.json` | Zentrale Zuordnung `sound_id -> res://...` für SFX und Musik |

!!! info "Multiplayer-Hinweis"
    Server und alle Clients müssen identische Datenstände geladen haben, damit IDs, Stats und Preise übereinstimmen.

## 2. 3D-Schiffsmodelle (Blender → `.glb`)
- **Ausrichtung:** Schiffsbug zeigt entlang `-Z`, Oberseite entlang `+Y`.
- **Hardpoint-Empties** als Kindobjekte des Schiffs-Roots anlegen:
  - Primärwaffen: `Hardpoint_Weapon_01`, `Hardpoint_Weapon_02`, ... (Editor-Vorschau: Cyan)
  - Geschütztürme: `Hardpoint_Turret_01`, `Hardpoint_Turret_02`, ... (Editor-Vorschau: Magenta)
  - Triebwerke: `Engine_01`, `Engine_L`, ... (Editor-Vorschau: Orange)
  - Flügelspitzen-Trails: `Wingtip_L`, `Wingtip_R`
  - Kameras: `Cockpit` / `Cockpit_Cam`, `ChaseCam`
- Nach dem Export das Schiff im **Content-Editor** öffnen und speichern, damit alle Hardpoint-Offsets in die Schiffs-JSON für den Headless-Server übernommen werden.

## 3. Audio-Assets
- Unterstützte Formate: `.wav` (kurze SFX / Loops) und `.ogg` (Musik).
- Neue oder geänderte Sounds zentral in `data/audio_config.json` unter `"sfx"` bzw. `"music"` eintragen und den Client neu starten.

## 4. Scripting / Lua (Ausblick)
Eine optionale Lua-Scripting-API für eigene Missionen und Events ist für eine spätere Phase nach Stabilisierung der Pilot-Version vorgesehen. Aktuell erfolgen Erweiterungen über die JSON-Definitionen.
