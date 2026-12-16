# Changelog (Entwickler)

Automatisch gepflegt durch `tools/record_changelog.py` aus `tools/changelog_data.json`.
Spieler-Zusammenfassungen für Releases & itch.io stehen in `RELEASE_NOTES.md` und `docs/changelog.md`.

## [Unreleased] (Updates 95–101)

### Update 101 – Funktionale Sprungloecher & Universums-Editor (2026-12-16) `[Gameplay & Editor]`
- **Dev:** server/server_main.gd (Sprungloch-Transit inkl. static/temporary/cyclic/unidirectional/erratic/unstable), client/ui/client_main.gd & info_inspector.gd (Kontakte, 3D-Auswahl, Autopilot, Proximity-Prompt, Inspector), tools/system_editor_panel.gd (Ziel-Sprungloch-Dropdown), tools/universe_editor_panel.gd & tools/content_editor.gd (neuer Universums-Editor mit feinem Raster, System-Drag&Drop, Basis-Metadaten, Quick-Connect & automatischer Rand-Platzierung).
- **User:** Sprungloecher funktionieren nun vollstaendig im Spiel (inkl. Anflug, Autopilot, Kontakte und Spezialtypen wie zyklisch, instabil oder unberechenbar). Zusaetzlich steht im Creator nun ein eigener Universums-Editor zum Anlegen, Verschieben und Verbinden von Sternensystemen zur Verfuegung.

### Update 100 – In-Flight Comm-Fenster (Portrait + Funk) (2026-12-16) `[Allgemein]`
- **Dev:** comm_window.gd, comm_radio_filter.gdshader, net_sync.gd, audio_manager.gd, audio_config.json, coop_ui.gd, client_main.gd, server_main.gd, patrol_manager.gd, mission_manager.gd, side_mission_manager.gd & network_config.gd: Nicht-blockierendes HUD-Comm-Overlay mit Funk-Shader, Portrait-Aufloesung (AssetLoader + prozeduraler Fallback), Wellenform, Prioritaets-Queue, Dialog-Bus-Squelch (comm_open/comm_close/comm_alert), RPC notify_comm_message (PROTOCOL_VERSION 8), Server-Trigger und /comm-Befehl.
- **Dev:** comm_window.gd, ship_controller.gd, client_main.gd, net_sync.gd, server_main.gd & network_config.gd: Export-sicherer Portrait-Scanner fuer <m|f>_<faction>[_helm][_XX].png & robot_*.png; neuer Andock-Freigabe-RPC (request_dock_clearance/notify_dock_clearance, PROTOCOL_VERSION 9) beim Uebergang nach Phase 0 des Andock-Autopiloten inkl. Reputations-Check und Comm-Bestaetigung/-Ablehnung.
- **User:** Neues In-Flight Comm-Fenster mit Charakter-Portrait, animiertem Funk-Filter und Funk-Audio für Startfreigaben, Warnungen, Stationsalarme sowie Story- und Nebenmissions-Meldungen, ohne den Spielfluss im Multiplayer zu unterbrechen.
- **User:** Stationen senden nach dem Anflug jetzt per Funk eine Andock-Bestätigung oder -Verweigerung (inkl. Abbruch bei feindlicher Gesinnung); eigene Charakter-Portraits aus assets/images/portraits/ werden automatisch nach Fraktion und Rolle geladen.

### Update 99 – Missions-Persistenz nach Reconnect, JSON-Quest-Reihen & Chase-Kamera-Zoom (2026-12-16) `[Missionen, Quests & Kamera]`
- **Dev:** quest_def.gd, quest_manager.gd, data_registry.gd, save_manager.gd, side_mission_manager.gd, server_main.gd, ship_camera.gd, options_panel.gd, coop_ui.gd & client_main.gd: Persistenz für active_side_mission, active_quests, completed_quests und quest_flags in PlayerSave; QuestManager State-Machine (Stages, Trigger, Auto-Start, Prerequisites); HUD-Sync via _sync_peer_mission_ui(); angepasster Chase-Abstand (_default_zoom_mult = 0.85, KEY_HOME) und default_camera_zoom in OptionsPanel.
- **User:** Offene Nebenmissionen und Quests bleiben nach dem Ausloggen erhalten und werden beim erneuten Login inklusive HUD-Wegpunkt fortgesetzt; neues modbares System für mehrstufige Quest-Reihen über data/quests/*.json; die Verfolgerkamera sitzt näher hinter dem Schiff (skaliert mit der Schiffsgröße) und bietet [Pos1] zum Zurücksetzen sowie einen Default-Zoom-Regler in den Visuals-Optionen (bei aktiven Dev-Options).

### Update 98 – Kamera-Zoom (Bild auf/ab), Turmansicht-Fadenkreuz, Map-Sichtbarkeit & einheitliche Feindlichkeit (2026-12-16) `[Kamera, Kampf & UI]`
- **Dev:** ship.gd, ship_camera.gd, flight_hud.gd, options_panel.gd, coop_ui.gd, net_sync.gd, server_main.gd, combat_manager.gd, client_main.gd & star_map.gd: visual_radius, PageUp/PageDown-Zoom & Velocity-Kompensation in Tradelanes, normaler Gimbal-Cursor im Turmmodus, _reputation_loss_mult sowie einheitlicher Hostility-Resolver in _step_ai_specials().
- **User:** Mobile Stationen erscheinen in der Kontaktliste nur in Sensorreichweite, bleiben auf der Karte nach Entdeckung aber dauerhaft sichtbar; neuer Kamera-Zoom mit Bild auf/ab in Flug- und Turmansicht [H] inkl. schiffsgrößenabhängigem Abstand und normalem Zielkreuz; globaler Rufverlust-Faktor in den Dev-Optionen; verbündete Stationen feuern keine Raketen/Minen mehr auf Spieler.

### Update 97 – Tradelane-Scan-Aufdeckung, Mobile-Station-Spawnpoints, Turmansicht [H] & Danger-Musik (2026-12-16) `[Gameplay, UI & Audio]`
- **Dev:** system_data.gd, patrol_manager.gd, server_main.gd, combat_manager.gd, ship_camera.gd, ship_controller.gd, audio_manager.gd, flight_hud.gd, client_main.gd, coop_ui.gd, star_map.gd & update_project_index.sh: Tradelane-Discovery, fighter_spawn_count auf MobileStationDef, CameraMode.TURRET [H], weiches Audio-Crossfade und kompakter Funktions-Index.
- **User:** Handelsrouten werden erst in Sensorreichweite eines Tores auf der Karte aufgedeckt und docken präziser an; Mobile Stationen erscheinen nur in Sensorreichweite und können eigene Jäger starten; neue 360°-Turmansicht mit [H]; sanfterer Reputationsverlust sowie weiches Ein-/Ausfaden der Danger-Musik.

### Update 96 – HUD-Gesinnungsfarben für Stationen, Gefechts-Aktivierung für Auto-Türme & Verbündeten-Alarm (2026-12-16) `[Kampf, KI & HUD]`
- **Dev:** server/combat_manager.gd, server/server_main.gd, client/ui/flight_hud.gd & client/ui/client_main.gd: _combat_active_timers & _hostility_resolver für Auto-Türme, get_faction_disposition() für statische Fraktions-Objekte sowie Gefechtsmusik bei Beschuss verbündeter Einheiten.
- **User:** Stationen und Fraktions-Objekte zeigen im HUD jetzt ihre echte Gesinnungsfarbe (grün/weiß/rot); Auto-Türme schießen nicht mehr auf verbündete Piraten, werden erst im aktiven Gefecht aktiv und unterstützen angegriffene Verbündete inkl. Gefechtsmusik.

### Update 95 – Developer-Options Toggle, Reputation-Slider & /set reputation Befehl (2026-12-16) `[Dev-Tools & UI]`
- **Dev:** client/ui/options_panel.gd, client/ui/coop_ui.gd, client/ui/client_main.gd, shared/net_sync.gd & server/server_main.gd: Developer-Options-Bool (client_settings.cfg), Live-Reputation-Slider im Profil, NetSync.request_set_reputation RPC sowie /set reputation <fraktion> <-1..1> Chat-Befehl.
- **User:** Optionale Developer Options im Einstellungsmenü schalten Reputation-Slider im Piloten-Profil und Test-Befehle frei.

## [v0.2.1] – 2026-12-16 (Updates 82–94)
Protokoll-Version: `6`

### Update 94 – Automatisches Dev- & Spieler-Changelog-System (2026-12-16) `[Tooling & Release]`
- **Dev:** `tools/record_changelog.py` + `tools/changelog_data.json`: Idempotentes Upsert-System (`add`, `add --append`, `release`, `render`) erzeugt automatisch `CHANGELOG.md` (Dev), `RELEASE_NOTES.md` (Spieler/Release/itch.io) und `docs/changelog.md` (GitHub Pages).
- **Dev:** `tools/publish_pilot.sh`: Rendert vor dem Veröffentlichen automatisch alle Changelog-Dateien, unterstützt optional `CUT_RELEASE=1` zum Abschließen offener Updates für `TAG` und synchronisiert `CHANGELOG.md` ins Pilot-Repo.
- **User:** **Aktuelle Release-Notes & Changelog-Seite:** Änderungen werden jetzt automatisch pro Update erfasst und für GitHub Releases, GitHub Pages (`docs/changelog.md`) und itch.io aufbereitet.

### Update 93 – Mobile Station als echtes Schiff, SubViewport-Hangar, weiche Kurven & Co-op-Eskalation (2026-12-16) `[Mobile Stationen, Hangar & KI-Kampf]`
- **Dev:** `client/ui/client_main.gd`: Isolierter `CanvasLayer` + `SubViewport` (`own_world_3d = true`) für Hangar-Ansicht; Mobile Stations verbleiben in Gruppe `ships` und werden als echtes `Ship`-Target im `FlightHUD` geführt; angedockte Schiffe `visible = false`.
- **Dev:** `server/server_main.gd`, `server/patrol_manager.gd`, `server/combat_manager.gd`, `shared/net_sync.gd`, `client/ui/flight_hud.gd`: `sync_provoked_factions` RPC, Friendly-Fire-Puffer (`FF_MAX_WARNINGS = 2`), Notruf-Radius (`4500 m`), `call_mobile_station_defenders()`, Kurven-Vorhalte-Radius (`14 °/s`) und Modell-A Co-op-Eskalation.
- **Dev:** `client/flight/ship_controller.gd`: `bind_dock_target_node()` für dynamische Verfolgung bewegter mobiler Stationen beim Andock-Autopilot.
- **User:** **Flüssiges HUD & echte Fraktionsfarbe:** Mobile Stationen werden im HUD wie echte Schiffe verfolgt (kein Ruckeln des Zielkastens mehr), färben sich bei Feindschaft rot und verweigern feindlichen Spielern das Andocken.
- **User:** **Weiche Kurven & sicheres Abdocken:** Mobile Stationen fliegen weite, natürliche Kurvenbögen an Wegpunkten; beim Abdocken startet das Schiff an der aktuellen Position seitlich neben der Station.
- **User:** **Kein Hangar-Kasten im Weltraum:** Der 3D-Hangar läuft jetzt in einem vollständig isolierten Vorschaufenster, und angedockte Spieler sind im 3D-Weltraum unsichtbar.
- **User:** **Taktischeres Fraktionsverhalten:** 1–2 Streifschüsse auf Neutrale/Verbündete lösen zunächst eine Funk-Warnung aus; ab dem 3. Treffer schalten Einheiten im HUD sofort auf rot, rufen Verstärkung im 4,5-km-Umkreis und mobile Stationen starten Begleitjäger.
- **User:** **Faires Co-op-Reputationsmodell:** Nur Mitspieler im 4-km-Kampfumkreis werden lokal miteskaliert und erhalten 50 % Assist-Reputation, statt die gesamte Gruppe systemweit zu bestrafen.

### Update 91 – Fraktionsmitgliedschaft, Rausschmiss/Ban & Freelancer-Toleranz (2026-12-15) `[KI, Fraktionen & Co-op]`
- **Dev:** `shared/net_sync.gd`, `server/save_manager.gd`, `server/server_main.gd`, `server/patrol_manager.gd`: Persistente Felder `joined_faction_id`, `faction_strikes`, `faction_bans`, `/setrep`-Befehl, `_patrol_heat`-Decay und Fraktions-Verstoßprüfung.
- **User:** **Fraktionsbeitritt:** Spieler können NPC-Fraktionen beitreten (`/joinfaction <fraktion>`) und sie wieder verlassen (`/leavefaction`). Angriffe auf nicht-verfeindete Fraktionen führen zu Verwarnung, Rausschmiss, Reputationsverlust und temporärem bzw. dauerhaftem Ban.
- **User:** **Freelancer-ähnliche Patrouillen-Reputation:** Einzelne Abschüsse kippen eine Fraktion nicht mehr sofort auf feindlich, sondern senken die Reputation moderat und bauen über Zeit abklingenden Heat auf.

### Update 90 – Bewegliche Mobile Stations, Interaktion & Geheimnis-Routen (2026-12-15) `[Mobile Stationen]`
- **Dev:** Updates 90 & 92: Serverseitige kinematische Bewegung (`_spawn_system_mobile_stations`, `_step_mobile_stations`), Dock-/Undock-/Discovery-/Secret-Support in `server_main.gd`, Live-Positions-Sync an `star_map.gd` und Bereinigung von `system_builder.gd` (kein statisches Duplikat / keine 3D-Route im Gameplay).
- **User:** **Aktive Mobile Stations:** Mobile Stationen patrouillieren nun tatsächlich entlang ihrer Routen durch das System und lassen sich anwählen, anfliegen und andocken.
- **User:** **Geheimdaten auf der Systemkarte:** Mobile Stationen erscheinen mit Live-Position auf der 2D-Systemkarte; ihre Wegpunkt-Route wird erst nach Geheimnis-Aufdeckung (Stufe 3) sichtbar und im 3D-Raum nicht mehr eingeblendet.

### Update 86 – GDScript-Warnungen & Typ-Bereinigung (Updates 86–89) (2026-12-15) `[Engine & Stabilität]`
- **Dev:** Updates 86–89: Einheitliche `@warning_ignore_start(...)`-Header, konkrete Typisierungen (`_weapons_hud: WeaponsHudPanel`, `_info_inspector: InfoInspector`, `_icon_glyph: UiIcons.IconGlyph`), Fix für `INTEGER_DIVISION` in `audio_manager.gd`, `tr`/`size`-Shadowing, Enum-Casts in `options_panel.gd`, `UNUSED_SIGNAL` in `slot_card.gd` und Entfernung ungenutzter Variablen in `coop_ui.gd`/`star_map.gd`.
- **User:** **Stabilere Client- & Server-Skripte:** Interne Skript-Warnungen und verwaiste UI-Variablen wurden vollständig bereinigt.

### Update 85 – Modul-Sounds im Equipment führend & Editor-Vorschau (2026-12-15) `[Audio & Content-Editor]`
- **Dev:** `shared/defs/equipment_def.gd`, `data/equipment.json`, `shared/defs/ship_def.gd`: 9 Sound-Felder pro passendem Modul-Slot ergänzt; `engine_sound_path` aus `ShipDef` und `data/ships/*.json` entfernt.
- **Dev:** `client/audio/audio_manager.gd` & `shared/ship/ship.gd`: Prioritäts-Helfer `get_looping_stream_or_event()` / `play_path_or_event_3d()` (Modul-Sound > `audio_config.json`) und `_refresh_loadout_audio()` in `apply_loadout()`.
- **Dev:** `tools/content_editor.gd`: Audio-Picker mit Vorhör-Player ergänzt und `rcs_force`-Lade-/Speicherbug behoben.
- **User:** **Individuelle Modul-Sounds:** Triebwerks-, Boost-, Reiseflug-, Schild- und Traktorstrahl-Sounds gehören nun direkt zu den jeweiligen Ausrüstungsmodulen und wechseln live beim Umbau.
- **User:** **Content-Editor:** Sound-Auswahl mit direktem Vorhör-Button (`>`) im Equipment-Tab; veraltete Schiffs-Sound-Option entfernt.

### Update 84 – Nahtlose Triebwerks- & Reiseflug-Loops ohne Aussetzer (2026-12-15) `[Handelsrouten & Audio]`
- **Dev:** `client/audio/audio_manager.gd`: Automatisches Stille-Trimming (`< 2.5%` Peak) + phasenabgeglichenes 35-ms-Crossfade in `_trim_and_crossfade_pcm16()`; direktes PCM-WAV-Laden von Platte im Dev-/Mod-Betrieb umgeht veralteten `.godot/imported`-Cache.
- **Dev:** `shared/ship/ship.gd`: 3D-Attenuation/Panning für lokale Loop-Player auf `CLIENT_LOCAL` deaktiviert; `_sfx_engine` während Cruise/Tradelane auf `-32 dB` geduckt.
- **User:** **Keine Audio-Aussetzer mehr:** Triebwerks- und Reiseflug-Loops laufen nahtlos ohne Pausen oder Knackser am Loop-Übergang.
- **User:** **Klarerer Reiseflug-Sound:** Im Reiseflug und in Handelsrouten wird das normale Triebwerksgeräusch sanft abgesenkt.

### Update 83 – 950 m/s Handelsrouten, weicher Übergang & eigene Tradelane-Sounds (2026-12-15) `[Handelsrouten & Audio]`
- **Dev:** `project.godot`: `jolt_physics_3d/limits/max_linear_velocity=2500.0` gesetzt.
- **Dev:** `shared/ship/ship.gd`: Weiches Zentrieren, kurvenförmiges Vor-Abbremsen vor End-Toren, `_tradelane_exit_decel` und separater `_sfx_tradelane`-Player.
- **Dev:** `client/audio/audio_manager.gd` & `data/audio_config.json`: `make_stream_looping()`, `get_looping_event_stream()` und prozedurale WAV-Fallbacks für `tradelane_loop`, `tradelane_ramp_up`, `tradelane_ramp_down`.
- **User:** **Volle Handelsrouten-Geschwindigkeit:** Schiffe erreichen in Handelsrouten nun volle `950 m/s` (vorher durch das Physik-Limit bei ~509 m/s gedeckelt).
- **User:** **Sanftes Ein- und Ausgleiten:** Kein Zucken mehr beim Eintritt in die Handelsroute sowie sanfteres Hochbeschleunigen und Ausbremsen am Ende bzw. beim Verlassen.
- **User:** **Eigene Tradelane-Sounds:** Handelsrouten nutzen eigene Ramp-Up-, Loop- und Ramp-Down-Sounds statt des normalen Reiseflug-Sounds.

### Update 82 – Distanzabhängige Klick-Hitbox & Primärwaffen-Vorhaltepunkt (2026-12-15) `[HUD & Zielerfassung]`
- **Dev:** `client/ui/client_main.gd`: Projektions- und distanzabhängige Klick-Hitbox in `_pick_target_at_screen_pos()` sowie lokale Synchronisation von `equipped_weapons` und `disabled_weapon_slots`.
- **Dev:** `client/ui/flight_hud.gd`: `_get_max_range_primary_weapon()` ermittelt die maximale Primärwaffen-Reichweite; Lead-Indikator und Aim-Assist daran gekoppelt.
- **User:** **Präzisere Zielauswahl:** Weit entfernte Schiffe und Objekte haben nun eine distanzabhängig schrumpfende Klick-Hitbox statt einer pauschalen 48-px-Fläche.
- **User:** **Vorhaltepunkt nur in Waffenreichweite:** Der Lead-Indikator (Zielkreuz) und Aim-Assist werden nur noch innerhalb der Feuerreichweite der aktiven Primärwaffe mit der größten Reichweite angezeigt.

## [v0.2.0] – 2026-12-14 (Updates 68–75)
Protokoll-Version: `5`

### Welt, KI & Fraktionen
- **Fraktions-Patrouillen & Respawn:** Patrouillen fliegen ihre Routen dauerhaft in Endlosschleife, greifen verfeindete Fraktionen sowie feindliche/provozierende Spieler an, brechen die Verfolgung außerhalb ihrer Verteidigungszone bzw. ihres Leash-Radius ab und starten nach Zerstörung von der Heimat- oder nächstgelegenen Fraktionsstation neu.
- **Automatische Stations-Verteidigung:** Fraktionsstationen besitzen eine konfigurierbare Schutzzone (`defense_radius`), alarmieren nahe Patrouillen und starten Verteidigungsjäger bei Eindringlingen.
- **3D-Sichtbarkeit & Geheimdaten:** Patrouillen- und Mobil-Stations-Linien sind im 3D-Spiel ausgeblendet (nur noch in der Editor-Vorschau sichtbar) und werden per Basis-Geheimnis (Stufe 3) zusammen mit Schutzzonen auf der 2D-Systemkarte aufgedeckt.

### Sensorreichweite & optische Sichtweite
- **Klare Trennung:** Objekte im 3D-Raum lassen sich optisch bis 150 km anwählen, erscheinen außerhalb der Sensorreichweite bzw. vor Entdeckung aber neutral als „Unbekanntes Objekt“ (ohne Hüllen-/Schildbalken und ohne Vorhaltepunkt).
- **Kontaktliste, Karte & Entdeckung:** Kontakte und Schiffe auf der `StarMap` richten sich nach `scanner_contact_range` (Ausnahme: aktiv angewählte oder als wichtig markierte Objekte). Automatische Entdeckung vergibt Stufe 1 ab Kontakt-Reichweite und Stufe 2 ab Detail-Scan-Reichweite.

### Systemkarte, Wegpunkte, Beacons & Pings
- **Stabiles `M12`-Sektor-Raster & dynamischer Zoom:** Feste 5-km-Sektoren ab Ursprung `M12`, Zoom zum Cursor, Pan, Randleisten, Maßstabsbalken sowie „Einpassen“- und „Spieler“-Buttons.
- **Wegpunkte & Auto-Route:** Einheitliche violette Raute für Missions- und manuelle Wegpunkte im HUD (auch abgewählt sichtbar), Drag & Drop auf der Karte, automatische Abwahl beim Löschen und optionales durchgängiges Abfliegen im Reiseflug (inkl. nachträglich ergänzter Wegpunkte).
- **Beacons & Pings:** Temporäre Pings (Gruppe / Alle) und Beacons auf Karte und 3D-HUD; Beacons per Drag & Drop verschiebbar, per Rechtsklick umbenenn-/löschbar, in der Kontaktliste sichtbar und für Gruppe (Violett) oder Alle (Gold) teilbar.
- **Kontaktliste:** 6 prozedurale Vektor-Icons als Filter (`!`, Schiff, Station, Sci-Fi-Container für Loot, Beacon, `∞`), roter Warn-Indikator bei feindlichen Schiffen, Mini-Icons pro Zeile, Rechtsklick-Kontextmenü und Drag & Drop auf Filter-Icons.

### Hauptmenü, Optionen & Steuerung
- **Haupt- & Pause-Menü:** Neues Hauptmenü (*Continue / Host Game*, *Join Game*, *Mods*, *Options*, *Editor*, *Credits*, *Beenden*) und aufgeräumtes Pause-Menü über dem HUD.
- **Gemeinsames Options-Panel:** Vier Tabs (*Sound*, *Visuals*, *Gameplay*, *Key Bindings* für alle 27 Aktionen) mit Speicherung in `user://client_settings.cfg`.
- **Maussteuerung:** Kurze Halte-Verzögerung (`0.18 s`, konfigurierbar) für LMB-Maussteuerung verhindert versehentliches Verziehen bei kurzen Zielklicks.
