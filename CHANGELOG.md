# Changelog (Entwickler)

Automatisch gepflegt durch `tools/record_changelog.py` aus `tools/changelog_data.json`.
Spieler-Zusammenfassungen für Releases & itch.io stehen in `RELEASE_NOTES.md` und `docs/changelog.md`.

## [v0.6.2] – 2026-12-30 (Update 179)
Protokoll-Version: `36`

### Update 179 – Audio-Pruning fuer gebuendelte Mods & .gdignore-Schutz gegen WAV-Reimport-Fehler (2026-12-30) `[Build & Mod-Distribution]`
- **Dev:** Neu: tools/stage_bundled_mod.py (analysiert data/**/*.json & mod.json rekursiv und packt im Standardmodus used-audio nur referenzierte Audio-Dateien statt ungenutzter Audio-Archive; optional --prune-mode=all-assets|none), builds/.gdignore, dist/.gdignore. Geaendert: tools/build_release.sh (erstellt .gdignore in builds/ & dist/, delegiert Mod-Staging an tools/stage_bundled_mod.py), shared/bundled_mod_sync.gd (.no_bundled_overwrite-Schutz fuer lokale Dev-Mod-Ordner).
- **User:** Release-Archive sind deutlich kleiner, da nur tatsaechlich im Mod genutzte Audio-Dateien mitgepackt werden, und fehlerhafte WAV-Reimports waehrend des Exports sind behoben.

## [v0.6.1] – 2026-12-30 (Updates 168–178)
Protokoll-Version: `36`

### Update 178 – NPC-Loadouts fuer Missionen, Patrouillen, Stationsverteidiger & /spawn (2026-12-30) `[KI, Missionen & System-Editor]`
- **Dev:** Neu: server/npc_loadout_helper.gd (Aufloesung & Anwendung von NPC-Loadouts auf KI-Schiffe inkl. Waffen, Tuerme, Module, Munition & anteiligem Fracht-Drop von 35-80% bei Zerstoerung). Geaendert: shared/system_data.gd (PatrolRouteDef.loadout_id, StationDef.defense_loadout_id), server/patrol_manager.gd, server/mission_runtime.gd, server/mission_handler.gd, server/server_main.gd, server/combat_manager.gd, server/console_spawn_helper.gd (/spawn <loadout_id>), tools/mission_cue_inspector.gd, tools/system_editor_panel.gd, tools/narrative_validator.gd.
- **User:** NPCs in Missionen, Patrouillen, Stations-Verteidigungen und per /spawn koennen nun feste NPC-Loadouts (Schiff, Bewaffnung, Module, Munition und Fracht) nutzen; mitgefuehrte Loadout-Fracht wird bei Zerstoerung anteilig als zusaetzlicher Loot gedroppt.

### Update 177 – Loadout-System (Start & NPC), Editor-Tab & Starting Loadouts (2026-12-29) `[Content-Editor & Spielstart]`
- **Dev:** Neu: shared/defs/loadout_def.gd (gemeinsames Datenmodell fuer Starting- und NPC-Loadouts unter data/loadouts/), server/starting_loadout_helper.gd (Anwendung von Starting Loadouts auf neue Spielstaende & Start-Spawn), tools/loadout_editor_panel.gd (eigener Editor-Tab fuer Starting- und NPC-Loadouts). Geaendert: shared/data_registry.gd (Loadout-Overlay-Loader, CRUD, get_starting_loadouts/get_default_starting_loadout, deleted_entries), shared/net_sync.gd & shared/network_config.gd (request_create_character um loadout_id erweitert, PROTOCOL_VERSION 35->36), server/account_manager.gd, server/save_manager.gd, server/server_main.gd (Standard-Starting-Loadout im Schnellstart & gewaehltes Loadout bei Charaktererstellung), client/ui/coop_ui.gd, client/ui/client_main.gd (Start-Loadout-Auswahl & Vorschau im Charakter-Panel), tools/content_editor.gd (Tab 'Loadouts').
- **Dev:** Fix: tools/content_editor.gd (Strg+S im Loadout-Tab an LoadoutEditorPanel._on_save_clicked() weitergeleitet und _on_save_clicked() gegen Nicht-Standard-Modi abgesichert).
- **Dev:** Fix: tools/loadout_editor_panel.gd (_get_weapon_pairs filtert nun nach WeaponDef.slot_category statt slot_type, sodass Primaerwaffen und Geschuetztuerme im Loadout-Editor auswaehlbar sind).
- **User:** Mods koennen nun komplette Start-Loadouts (Schiff, Waffen, Module, Fracht, Verbrauchsgueter, Credits, Ruf und Start-Station/-Position) definieren. Das als Standard markierte Start-Loadout wird im Schnellstart automatisch angewendet; bei der Charaktererstellung koennen Spieler aus allen definierten Start-Loadouts waehlen.
- **User:** Speichern per Strg+S im neuen Loadout-Editor funktioniert nun fehlerfrei.
- **User:** Primaerwaffen und Geschuetztuerme sind im Loadout-Editor nun wieder vollstaendig auswaehlbar.

### Update 176 – Temporaeres Mod-Bundling fuer Release-Builds & automatische Playthrough-Vorauswahl (2026-12-29) `[Build & Mod-Distribution]`
- **Dev:** Neu: shared/bundled_mod_sync.gd (hash-basierter Abgleich von bundled_mods/ neben der Executable nach user://mods/ inkl. bundled_defaults.json). Geaendert: boot/boot.gd (Aufruf BundledModSync.sync_bundled_mods() beim Start), client/ui/coop_ui.gd (automatische Nutzung gebuendelter Standard-Mods bei '+ Neues Spiel', Vorauswahl unter 'Mit Mods...' und [Mitgeliefert]-Kennzeichnung), tools/build_release.sh (temporaeres Bundling von mod_temp_nomad_war bzw. --bundle-mod/--no-bundle-mods fuer Windows-, Linux- und Server-Builds inkl. Dedicated-Server-Startskripten).
- **User:** Mitgelieferte Test-Mods werden beim Spielstart nun automatisch installiert bzw. aktualisiert und fuer neue Spielstaende direkt vorausgewaehlt, sodass Koop-Tester ohne manuelles Entpacken sofort starten koennen.

### Update 175 – Mausflug im Autopilot, Reiseflug-Steuerung & Docking-sichere Missions-Reputation (2026-12-29) `[Flugsteuerung & Missionen]`
- **Dev:** Neu: server/mission_reputation_helper.gd. Geaendert: client/flight/ship_controller.gd (Mausflug waehrend Anflug/Andocken ohne Autopilot-Abbruch; Shift+W Reiseflug-Toggle & S Reiseflug-Abbruch ohne Aenderung des Anflugmodus; Erhalt bei Wegpunkt-Chaining), client/ui/flight_hud.gd (HUD-Hinweis bei Maussteuerung im Autopilot), server/patrol_manager.gd (clear_player_provocation), server/server_main.gd, server/mission_runtime.gd, server/mission_handler.gd (Reputations-Cue-Modi exact/at_least/at_most, Koop-Scope all/group/local, Stations-Fraktions-Fallback & Provokations-Reset), tools/mission_cue_inspector.gd, tools/mission_node_cue_box.gd, tools/mission_dry_run_panel.gd, tools/narrative_validator.gd.
- **User:** Waehrend des Anflugs oder Andockens laesst sich nun jederzeit der Mausflug zum manuellen Ausweichen/Steuern aktivieren, ohne den Autopiloten abzubrechen; beim Deaktivieren uebernimmt der Autopilot wieder. Shift+W schaltet den Reiseflug und S beendet ihn, ohne den Anflugmodus zu verlassen (F1 beendet weiterhin den Autopiloten). Missionen koennen Rufwerte nun gezielt als Mindestwert fuer die gesamte Koop-Gruppe absichern und Stations-Provokationen fuer sicheres Docking zuruecksetzen.

### Update 174 – Einheitliche Schiffsanzeige im HUD & Kontaktliste (Freelancer-Format) sowie zentriertere Richtungspfeile (2026-12-29) `[HUD & UI]`
- **Dev:** Neues Hilfsmodul client/ui/hud_display_helper.gd fuer einheitliche Schiffs-Namensformatierung, Dispositionsfarben, Sensor-Sichtbarkeit und Off-Screen-Pfeilgeometrie (Ring-Radius 30% statt 44% + HUD-Panel-Sicherheitsabstand). Integration in client/ui/flight_hud.gd und client/ui/client_main.gd sowie Entfernung von Namenslabels ueber nicht ausgewahlten Schiffen.
- **Dev:** client/ui/hud_display_helper.gd nachgeschaerft: benannte Missions-NPCs behalten ihren vergebenen Namen und erhalten eine gesetzte Fraktion ohne Doppel-Praefix vorangestellt (ohne Fraktion keine Anzeige), generische Piloten nutzen Fraktion - Schiffstyp bzw. Schiffstyp und erhalten als Einzige optionale Freelancer-Callsigns.
- **User:** Schiffsnamen, Gruppentags und Farben stimmen nun zwischen Flug-HUD und Kontaktliste ueberein. Nicht ausgewaehlte Schiffe zeigen im HUD keine stoerenden Namenslabels mehr, und Off-Screen-Richtungspfeile sitzen naeher an der Bildschirmmitte statt hinter HUD-Panels.
- **User:** Benannte Missions-NPCs werden in HUD und Kontaktliste nun einheitlich im Freelancer-Format mit ihrem Namen und optionaler Fraktion (z. B. RGS - Fischer, Dragons - Hakkera oder nur Sinclair ohne Fraktion) angezeigt, ohne von der Option fuer Freelancer-Pilotennamen verfremdet zu werden.

### Update 173 – Mod-Musik-Overrides und Audio-Config-Sync-Tool (2026-12-29) `[Audio & Editor]`
- **Dev:** Neu: tools/sync_audio_config.py (scannt Mod-/Basis-Musikordner, erzeugt regionale space/danger/battle-Overrides und korrigiert Pfade in data/audio_config.json) und shared/audio_config_helper.gd. Gepatcht: shared/data_registry.gd (get_active_mod_dirs + AudioManager.reload_config bei Reload), client/audio/region_music_resolver.gd (Existenzpruefung bei Direkt-Tags), tools/mission_cue_inspector.gd, tools/mission_editor_panel.gd und tools/narrative_validator.gd (Mod-Overlay-Audio-Keys).
- **User:** Mod-Musiktracks koennen jetzt automatisiert als benannte Musik-Overrides (inkl. einzelner regionaler Space-, Danger- und Battle-Tracks) registriert, direkt im Missionseditor ausgewaehlt und im Spiel ueber aktive Mods abgespielt werden.

### Update 172 – FL-Salvenprotokoll, Server-Treffer-Fastpath & MultiMesh-Bolt-Rendering fuer Grossgefechte (2026-12-29) `[Kampf & Netzwerk]`
- **Dev:** server/combat_net_batcher.gd (neu), shared/net_sync.gd (ENet-Kanaele 1-3 & Batch-RPCs), shared/network_config.gd (PROTOCOL_VERSION 32->33), server/combat_manager.gd (O(1)-Ordnance-Check, Vorhalte-Raketenlenkung, Ziel-Fallback, Hit-Assist-Skalierung), server/system_instance.gd (Ship-State-Batching), server/server_main.gd & client/ui/client_main.gd (8 ENet-Kanaele, Target-Sync, Batch-Empfang, exakte Muendungsaufloesung), client/flight/projectile_visuals.gd (Strafe-Muendungs-Blending & sanfte Lenk-Updates), server/ai_pilot.gd & server/mission_handler.gd (Break-Off-, Rueckwaerts-Wende- & Zielwechsel-Hysterese)
- **Dev:** server/ship_hit_resolver.gd (neu: orientierte 3D-OBB-Hitbox, prozentuale Breiten-/Hoehen-Skalierung, Pose-History-Lag-Compensation), shared/ship/ship.gd (gecachte 3D-Modell-Bounds fuer Server-/Client-CollisionShape3D), server/combat_net_batcher.gd & server/system_instance.gd (MTU-sichere Chunk-Groessen 4/8/16/22 & distanzgestufte Update-Raten), server/combat_manager.gd (In-Flight-Raketen-Seeker, Naeherungszuender, Distanz-Culling 3600 m), shared/net_sync.gd & shared/network_config.gd (sync_ship_aux_state Kanal 1, request_set_hitbox_scale_pct, PROTOCOL_VERSION 33->34), server/server_main.gd (Aux-Sync 10 Hz, kein synchrones save_player pro Spezialschuss, globaler Hitbox-Scale), client/ui/options_panel.gd, client/ui/coop_ui.gd & client/ui/client_main.gd (Dev-Slider Schiffs-Hitbox 50%-250%, 30-Hz-Upstream mit Edge-Trigger)
- **Dev:** client/flight/bolt_multimesh_renderer.gd (neu: MultiMeshInstance3D-Bolt-Renderer mit O(1)-Swap-Remove), server/ship_hit_resolver.gd (Per-Tick-OBB/Lag-Comp-Cache, Hostility-Cache pro Schuetze & StaticBody3D-Broadphase gegen 60k Raycasts/s), server/combat_net_batcher.gd & shared/net_sync.gd & shared/network_config.gd (FL-Salven-Batch notify_weapon_salvo_batch, Hit-Sichtweiten-Culling, PROTOCOL_VERSION 34->35), server/combat_manager.gd & server/turret_ai_controller.gd (Fastpath & Salven-Versand), server/ai_pilot.gd (gestaffelte KI-Feuerstoesse), client/flight/projectile_visuals.gd (MultiMesh-Delegation, geteilte Hit-Meshes, Licht-/Partikel-/Audio-Deckelung), client/ui/client_main.gd (Salven-Aufloesung direkt an interpolierten Hardpoints)
- **User:** Raketen lenken wieder zuverlaessig ins gewaehlte Ziel, Schuesse spawnen beim Strafen direkt an den Waffenmuendungen, groessere Missionsgefechte blockieren das Feuer nicht mehr und Gegner fliegen deutlich ruhiger.
- **User:** Netzwerk-Staus in grossen Gefechten weiter reduziert, Raketen erfassen und verfolgen Ziele nun auch dynamisch im Flug mit Naeherungszuender, Treffer nutzen echte Schiffsabmessungen inkl. Latenz-Ausgleich und in den Developer Options gibt es einen prozentualen Hitbox-Slider.
- **User:** Grossgefechte mit 12-20 Schiffen und Dutzenden Schnellfeuerwaffen laufen nun ohne Feuerraten-Einbrueche oder Netzwerkstaus; Projektile werden als kompakte Salven uebertragen, per MultiMesh gerendert und starten beim Strafen exakt an den Waffenmuendungen.

### Update 171 – Schadensbasierter Feindstatus bei Friendly Fire & Story-Comm-Filter (2026-12-29) `[Gameplay & Balance]`
- **Dev:** Neu: server/friendly_fire_tracker.gd (prozentuale Schild+Huellen-Schadensakkumulation, Warn-Cooldown, Story-Mission-Kontext-Erkennung). Angepasst: server/combat_manager.gd (damage_ratio im npc_hit_by_player-Signal fuer Direkt- und Splash-Treffer), server/patrol_manager.gd (Delegation an FriendlyFireTracker), server/server_main.gd (Unterdrueckung von Missfire-Comms in Story-Missionen & globaler Schwellwert-Empfang), shared/net_sync.gd (request_set_ff_damage_threshold_pct), shared/network_config.gd (PROTOCOL_VERSION 31 -> 32), client/ui/options_panel.gd, client/ui/coop_ui.gd, client/ui/client_main.gd (Dev-Slider 0-100%, Persistenz & Login-Sync).
- **User:** Versehentliche Treffer auf neutrale oder verbuendete Schiffe loesen den Feindstatus nun erst ab einem konfigurierbaren Schadensanteil (Schild + Huelle, Standard 25%) aus statt nach wenigen Streifschuessen; in Story-Missionen erscheinen keine stoerenden Open-World-Funkwarnungen mehr bei Querschlaegern, und in den Developer Options steht ein globaler Slider fuer die Schadensschwelle bereit.

### Update 170 – Missions-Debug-Teleport & fehlertolerantes dynamisches /spawn-Matching (2026-12-29) `[Debug & Testing]`
- **Dev:** server/server_main.gd, server/mission_runtime.gd, server/mission_handler.gd, shared/defs/mission_graph_def.gd, tools/mission_cue_inspector.gd, tools/mission_editor_panel.gd, neu: server/console_spawn_helper.gd, server/mission_debug_helper.gd: /spawn loest nun flexibel Schiffs-IDs, Fraktionen, Mengen sowie system-/regionsansaessige feindliche Fraktionen samt Fallback auf (/spawn list); optionales debug_entry_node_id in MissionGraphDef und Missions-Editor ergaenzt; direkter In-Game-Missions-Einstieg und Node-Spruenge (/mission nodes, debug, goto, tp) inkl. In-System-Teleport hinzugefuegt.
- **Dev:** shared/ship/ship.gd, server/movement_validator.gd, server/server_main.gd, server/mission_handler.gd, server/mission_debug_helper.gd, server/console_spawn_helper.gd: Missions-Teleport fuehrt nun Auto-Undock, Systemwechsel, PhysicsServer3D-Pose-Sync sowie Stale-Pose-Schutz aus und loest zusaetzlich Waypoints, String-Koordinaten, Nachbar-Nodes und Live-NPCs auf; /spawn matcht dynamisch gegen alle geladenen Basis-/Mod-Schiffe und Fraktionen inkl. mehrwortiger Namen, Trennzeichen-Normalisierung, Modell-Dateinamen, Klassenfilter (fighter/capital) und gefiltertem /spawn list.
- **User:** Das /spawn-Kommando spawnt ohne Parameter automatisch passende feindliche Schiffe des aktuellen Systems und akzeptiert beliebige Schiffs-IDs, Fraktionen oder Mengen (/spawn list). Missionen koennen im Editor mit einem Debug-Start-Node versehen und im Spiel per /mission debug oder /mission goto direkt an beliebigen Stellen getestet werden.
- **User:** Missions-Debug-Spruenge teleportieren den Spieler nun zuverlaessig direkt zum Zielort (inkl. automatischem Abdocken und Systemwechsel). /spawn erkennt alle geladenen Basis- und Mod-Schiffe flexibel ueber ID, Anzeigenamen, Modellnamen oder Klasse.

### Update 169 – Schiffsklassen-Dropdown, Capital-Ship-Kampfverhalten & ueberarbeitete Turret-AI (2026-12-29) `[KI & Kampf]`
- **Dev:** shared/defs/ship_def.gd, tools/content_editor.gd, client/flight/ship_destruction_fx.gd, client/ui/ui_icons.gd, server/ai_pilot.gd, server/combat_manager.gd, neu: server/capital_combat_ai.gd, server/turret_ai_controller.gd: Schiffsklasse auf feste Klassen (Fighter, Capital Ship) inkl. Editor-Dropdown und Zerstorungs-/KI-Kopplung umgestellt; ruhiges Breitseiten-/Stand-Off-Kampfverhalten fuer Capital Ships ausgelagert; Auto-Turret-KI auf gestaffeltes Einzelfeuer mit Sektor-/Zielverteilung bei Umzingelung sowie bedingte Salven gegen anfliegende Schiffe und Schiffsformationen umgestellt.
- **User:** Schiffe nutzen nun feste Klassen (Fighter / Capital Ship), die Kampf- und Zerstoerungsverhalten steuern. Grosskampfschiffe kaempfen ruhig auf Breitseiten-Distanz, und Geschuetztuerme verteilen ihr Feuer bei Umzingelung gestaffelt auf mehrere Angreifer, waehrend koordinierte Salven gezielt gegen anfliegende Schiffe und Formationen abgefeuert werden.

### Update 168 – Grossschiff-Stats ohne Caps, skalierte Triebwerks-VFX & mehrstufige Zerstoerung mit Truemmern (2026-12-29) `[Schiffe & VFX]`
- **Dev:** shared/defs/ship_def.gd, shared/ship/ship.gd, tools/content_editor.gd, server/server_main.gd, client/flight/projectile_visuals.gd, neu: client/flight/ship_destruction_fx.gd: Stat-Caps fuer Rumpf-Panzerung, Gewicht, Frachtraum, Nanobots, Batterien und Preise aufgehoben; engine_effect_scale, destruction_style und debris_models in ShipDef/Editor ergaenzt; Triebwerks-Flammen, Trails und Partikel automatisch + per Faktor skaliert; rotationsfreie mehrstufige Grossschiff-Zerstoerung mit Platzhalter- und Custom-Debris ausgelagert.
- **User:** Grosskampfschiffe (z. B. Rheinland Cruiser) unterliegen keinen knappen Stat-Obergrenzen mehr, besitzen proportional skalierte Triebwerkseffekte und zerbrechen bei Zerstoerung ohne unnatuerliches Taumeln in einer mehrstufigen Explosionskette samt driftenden Truemmerteilen.

## [v0.6.0] – 2026-12-28 (Updates 162–167)
Protokoll-Version: `31`

### Update 167 – Mod-Hash-Cache & robuster Embedded-Server-Start fuer grosse Mods (2026-12-28) `[Fix]`
- **Dev:** shared/mod_hash_cache.gd (neu): persistenter mtime-basierter SHA-256- und Groessen-Cache mit 1-MiB-Streaming und atomarem Speichern; client/embedded_server_connector.gd (neu): Prozess-Ueberwachung und Retry-Schleife fuer lokale Serverstarts; shared/mod_manager.gd & shared/data_registry.gd: Ein-Pass-Fingerprint + Ladezeit-Logging; client/ui/client_main.gd: Fast-Path in _on_server_mods_received bei identischem Mod-Hash, Anbindung EmbeddedServerConnector und durchgaengige Menu-Status-Rueckmeldungen.
- **User:** Ladezeiten bei grossen Mods drastisch verkuerzt und Haenger beim Starten neuer lokaler Spielstaende behoben; Verbindungsstatus und eventuelle Startfehler werden nun zuverlaessig im Hauptmenue angezeigt.

### Update 166 – Freelancer Audio-Extraktor: Global-Index, Ordnerstruktur & Hash-Resolver (2026-12-28) `[Tools]`
- **Dev:** tools/fl_audio_extractor.py angelegt: BINI-Decoder, INI-Parser, UTF-Archiv-Reader, Freelancer-CreateID-Hash-Mapping und CLI-Befehle (scan, search, inspect-utf, extract).
- **Dev:** tools/fl_audio_extractor.py: --raw-Flag in extract ergaenzt (entpackt alle Eintraege aller .utf-Archive inkl. ungemappter Clips mit Kollisionsschutz und mapped/type-Feldern im Manifest), Standard fuer --limit auf 0 (unbegrenzt) gesetzt.
- **Dev:** tools/fl_audio_extractor.py: Globaler Hash-Index ueber DATA/AUDIO, DATA/MISSIONS und DATA/SCRIPTS inkl. Szenen-zu-Mission-Mapping, standardmaessiges --layout structured (mXX/flight, mXX/scene_sXXX, chatter/, unmapped/), vorberechnete CreateID-Tabelle sowie Muster-Resolver (--resolve-unknown und Subcommand resolve-hash).
- **User:** Neues Entwickler-Tool zum Durchsuchen und Extrahieren von Freelancer-Raumfunk- und Voice-Audio-Dateien.
- **User:** Der Audio-Extraktor kann nun im Raw-Modus saemtliche Clips aus Freelancer-UTF-Archiven ohne Limit und ohne INI-Zuordnung entpacken.
- **User:** Der Audio-Extraktor sortiert Film- und Flugdialoge nun automatisch in eine einheitliche Missions-Ordnerstruktur und kann bisher unbekannte Hash-Dateien aufloesen.

### Update 165 – NavMap-Briefing beim Abdocken & 3-Spalten-Systemkarte (2026-12-28) `[UI & Navigation]`
- **Dev:** client/ui/star_map_sidebars.gd (neu), client/ui/star_map.gd (3-Spalten-Layout: Wegpunkte/Beacons links, Mission/Objekt rechts ohne System-Info in System-Ansicht, Continue-Leiste), client/ui/coop_ui.gd (Abdock-Weiche bei aktiver Mission)
- **User:** Beim Abdocken waehrend einer aktiven Mission oeffnet sich nun die System-NavMap mit Missions-Briefing und Continue-Button zum eigentlichen Abdocken; Wegpunkte & Beacons stehen links, die System-Info bleibt der Universumskarte vorbehalten.

### Update 164 – Asset-Auswahl im Editor korrigiert (2026-12-28) `[Editor]`
- **Dev:** shared/mod_manager.gd (import_asset_to_mod behaelt bestehende Unterordner-Pfade innerhalb des aktiven Mods ohne Kopie bei), tools/content_editor.gd (_on_file_picked erkennt res://-Pfade aus ACCESS_FILESYSTEM, prueft is_instance_valid und emittiert text_changed bei fehlendem Callback)
- **User:** Die Asset-Auswahl im Editor uebernimmt nun den gewaehlten Pfad zuverlaessig und kopiert bereits im Mod liegende Assets nicht mehr versehentlich in Ueberordner.

### Update 163 – Formationsflug: Leader-Speed-Sync & Ruckelfreiheit (2026-12-28) `[Fix]`
- **Dev:** shared/ship/ship.gd (formation_speed_cap in _step_flight_physics), server/formation_manager.gd (kontinuierlicher Formationsregler, Leader-Geschwindigkeitsanpassung im Normal- und Cruise-Flug, Deadzone-Lenkung, max_forward_speed-Fix), server/mission_handler.gd (Speed-Cap-Reset & FormationManager fuer escort_group)
- **User:** Begleit- und Eskortschiffe im Formationsflug passen ihre Geschwindigkeit nun exakt an den Gruppenfuehrer an (auch im Reiseflug), ueberholen nicht mehr in Schleifen und fliegen ruhig ohne hochfrequentes Ruckeln.

### Update 162 – Musik-Tracks pro Region (Normal, Danger, Battle) (2026-12-28) `[Audio & Editor]`
- **Dev:** RegionMusicResolver (client/audio/region_music_resolver.gd) und RegionMusicEditorSection (tools/region_music_editor_section.gd) angelegt; DataRegistry um music_normal/music_danger/music_battle pro Region erweitert; AudioManager um Regions-/System-Kontext und Pfad-Wechsel-Crossfade ergaenzt; ClientMain und UniverseEditorPanel verdrahtet.
- **User:** Fuer jede Region lassen sich im Universums-Editor nun eigene Musik-Tracks fuer Normal, Danger und Battle (inkl. Vorschau und Standard-Fallback) festlegen, die beim Systemwechsel automatisch ueberblenden.

## [v0.5.9] – 2026-12-28 (Updates 153–161)
Protokoll-Version: `31`

### Update 161 – Entscheidungs-Panel ueberdeckt 2D-Briefing mit vollem Beschreibungstext (2026-12-28) `[Missionen & UI]`
- **Dev:** Angepasst: client/ui/mission_overlay_layout.gd (grosszuegiges Stations-/Modal-Overlay ohne kuenstliche Prompt-Hoehengrenze, Scroll nur noch als Bildschirm-Fallback), client/ui/mission_media_overlay.gd (Decision-Panel ueberlagert 2D-Modal nach Dialogende statt gequetschter Box darunter, set_docked_mode), client/ui/coop_ui.gd (Weiterleitung Dock-Status).
- **User:** Auf Stationen und nach 2D-Briefings erscheint das Entscheidungs-Fenster nun mittig ueber dem 2D-Bild mit vollstaendig lesbarem Beschreibungstext und Auswahl-Buttons ohne kleinen Scrollbereich.

### Update 160 – Chronologisches Dialog-Protokoll im Missions-Logbuch (neueste Eintraege oben) (2026-12-28) `[Missionen & UI]`
- **Dev:** Angepasst: server/mission_dialog_log_helper.gd (gemeinsame Journal-Sequenznummer seq), server/mission_runtime.gd (_record_node_task_entered mit seq/timestamp-Update), client/ui/logbook_panel.gd (Integration von Dialog-Protokollen in chronologischen Verlauf & neueste Eintraege oben).
- **User:** Dialog-Protokolle im Missions-Logbuch sind nun chronologisch an den jeweiligen Missionsschritten einsortiert und zeigen die neuesten Eintraege oben.

### Update 159 – Viewport-sicheres Layout fuer Koop-Entscheidungen und eingebettete 2D-Modal-Entscheidungen (2026-12-28) `[Missionen & UI]`
- **Dev:** Neu: client/ui/mission_overlay_layout.gd (dynamisches Viewport-Fitting, proportionale Bildhoehe bei sichtbarer Entscheidung, Scroll-Begrenzung fuer Prompt & Optionen). Angepasst: client/ui/mission_media_overlay.gd (RichTextLabel-Prompts, Options-ScrollContainer, zentriertes Decision-Panel mit clip_contents).
- **User:** Entscheidungs-Fenster und eingebettete Auswahl-Buttons in 2D-Briefings bleiben nun bei jeder Bildschirmgroesse und UI-Skalierung vollstaendig sichtbar und scrollbar.

### Update 158 – Einheitliche 2D-Bildskalierung, Viewport-sichere Fenster & Voiceline-Dialogprotokoll im Logbuch (2026-12-28) `[Missionen & UI]`
- **Dev:** Neu: server/mission_dialog_log_helper.gd. Angepasst: client/ui/image_motion_controller.gd (Cover-UV-Skalierung im Shader), client/ui/mission_media_overlay.gd (_fit_modal_to_viewport & einheitlicher 16:9-Bildrahmen), client/ui/coop_ui.gd (_fit_panel_to_viewport clamping), client/ui/logbook_panel.gd (HFlowContainer-Filterleiste gegen Clipping & Dialog-Protokoll statt Briefing-Oeffnen-Buttons), server/mission_runtime.gd (Voiceline-Dialoge in dialog_log & Journal-Snapshot).
- **User:** Logbuch- und Briefing-Fenster werden nicht mehr abgeschnitten, 2D-Missionsbilder erscheinen verzerrungsfrei in einheitlicher Groesse und das Missions-Logbuch zeigt abgespielte Voiceline-Dialoge als lesbares Protokoll statt Bild-Buttons an.

### Update 157 – Decision-Gating waehrend Dialogen, 2D-Modal Auto-Close & Auto-Edge-Umbenennung (2026-12-28) `[Missionen & Editor]`
- **Dev:** Erweitert: client/ui/briefing_sequence_queue.gd (Decision-Gating bei laufenden Voicelines/Slides & Auto-Close-Timer). Angepasst: mission_media_overlay.gd (duenne Delegation, Mission-weites Schliessen nach Decision-Aufloesung), mission_runtime.gd & mission_cue_inspector.gd (auto_close_after_voice & auto_close_delay_sec), mission_editor_panel.gd (automatische Umbenennung von edge_*-IDs inkl. Decision-Option-Referenzen bei Node-Rename).
- **User:** Entscheidungs-Buttons erscheinen in 2D-Briefings erst nach Ende des Dialogs, 2D-Briefings koennen sich danach automatisch zurueck in die Bar schliessen und umbenannte Nodes ziehen ihre Edge-IDs im Editor automatisch nach.

### Update 156 – Synchronisierte Multi-Bild-Briefings, komplettes Briefing-Skip & Banner-Unterdrueckung in Szenen (2026-12-28) `[Missionen & Briefing]`
- **Dev:** Neu: client/ui/briefing_sequence_queue.gd (Koppelung mehrerer image_2d-Cues an VoiceQueuePlayer-Sequenznummern). Angepasst: voice_queue_player.gd (seq-IDs), mission_media_overlay.gd (sequenzieller Bildwechsel auf voice_finished, vollstaendiger Skip inkl. Missions-Voice-Stopp), mission_update_notifier.gd & coop_ui.gd (Unterdrueckung/Verzoegerung von Update-Bannern in 2D-/3D-Szenen), mission_runtime.gd (has_modal_scene/suppress_update_banner), mission_cue_inspector.gd.
- **User:** Mehrere 2D-Briefing-Bilder wechseln nun synchron zu den Sprachzeilen statt durchzurauschen, 'Briefing ueberspringen' ueberspringt komplette Szenen sauber und Missions-Update-Banner stoeren waehrend aktiver Briefings nicht mehr.

### Update 155 – Fokus-/Auswahlerhalt beim Speichern & fixierter +Cue-Button mit eigener Cue-Scroll-Liste (2026-12-28) `[Mission-Editor]`
- **Dev:** Neu: tools/mission_cue_list_widget.gd (fixierter Cue-Header mit On-Enter/On-Exit-Tabs, Cue-Typ-Auswahl, +Cue-Button und eigenem ScrollContainer). Angepasst: tools/mission_cue_inspector.gd (VSplitContainer + capture_view_state/restore_view_state), tools/mission_editor_panel.gd (preserve_selection beim Speichern inkl. Graph-Zoom/Scroll und Node-Selektion).
- **User:** Im Missions-Editor bleiben der ausgewaehlte Node, der Inspektor-Status und die Kamera-Position nach dem Speichern erhalten; der '+ Cue'-Button bleibt dank eigenem Cue-Scrollbereich immer sichtbar.

### Update 154 – 2D-Modal Musik-Override, Dialog-Ducking, Entscheidungs-Buttons unter 2D-Bildern & Stationsraum-Trigger (2026-12-28) `[Missionen & Audio]`
- **Dev:** Teil 1: Neu client/audio/music_ducking_controller.gd (AudioEffectAmplify-Ducking auf Music-Bus). Angepasst: audio_manager.gd (priorisierte Music-Overrides modal_2d > mission & Ducking-Step), comm_window.gd (Ducking bei Funk-Sprachausgabe), mission_media_overlay.gd (2D-Modal Music-Override, eingebettete Decision-Buttons unter 2D-Bildern, Timeout=0).
- **Dev:** Teil 2: Neu server/mission_room_trigger_helper.gd. PROTOCOL_VERSION 30 -> 31 (network_config.gd) & RPC report_station_room_entered (net_sync.gd). Angepasst: coop_ui.gd, client_main.gd, server_main.gd, mission_runtime.gd (enter_station_room, timeout_sec=0, auto_loop_on_decline, image_2d music_override), mission_cue_inspector.gd, mission_editor_panel.gd, narrative_validator.gd, mission_dry_run_panel.gd.
- **User:** Musik wird bei Dialogen und Voicelines automatisch sanft gedaempft, 2D-Briefings unterstuetzen eigene Hintergrundmusik sowie direkte Entscheidungs-Buttons ohne Zeitlimit.
- **User:** Missionen koennen nun beim Oeffnen bestimmter Stationsraeume (Bar, Hangar, Ausruestungs-, Schiffs-, Fracht- oder Fraktionshaendler) ausgeloest werden; Koop-Entscheidungen unterstuetzen unendliche Bedenkzeit (Timeout 0) und optionales Zurueckspringen bei Ablehnung.

### Update 153 – 2D-Bild-Animation (Ken Burns), Node-Update-Banner mit Sound & saubere Flug-HUD-Wegpunkte (2026-12-28) `[Missionen & HUD]`
- **Dev:** Neu: client/ui/image_motion_controller.gd (Shader-Ken-Burns), client/ui/mission_update_notifier.gd (Node-Wechsel-Erkennung). Angepasst: mission_media_overlay.gd, notice_banner.gd, coop_ui.gd, client_main.gd, flight_hud.gd (Multi-Line-Wrapping & Objektname ohne Node-Titel), mission_runtime.gd, server_main.gd, mission_cue_inspector.gd.
- **Dev:** Fix in client/ui/coop_ui.gd::set_mission_runtime_state(): has_meta("_mission_update_notifier") vor get_meta() geprueft, um Godot-4-C++-Fehlermeldung bei fehlendem Meta-Key zu vermeiden.
- **User:** 2D-Missionsbilder bewegen sich nun sanft per Zoom/Pan, neue Missions-Phasen melden sich mit Sound und Beschreibung im Banner und Wegpunkt-Texte im Flug-HUD werden nicht mehr abgeschnitten oder mit dem Node-Titel ueberladen.
- **User:** Fehlerlog-Meldung beim ersten Empfang von Missions-Updates behoben.

## [v0.5.8] – 2026-12-27 (Updates 148–152)
Protokoll-Version: `30`

### Update 152 – Voicelines fuer Bar-Briefings, In-Flight-Comms und erweitertes WAV/OGG/MP3-Laden (2026-12-27) `[Missionen & Audio]`
- **Dev:** Neue Module client/audio/audio_stream_loader.gd (WAV 8/16/24/32-Bit PCM, 32/64-Bit IEEE-Float, WAVE_FORMAT_EXTENSIBLE, Mehrkanal-Downmix, OGG, MP3 + mod://-Cache-Aufloesung) und client/audio/voice_queue_player.gd; ModManager um .mp3 erweitert; PROTOCOL_VERSION 29->30; NetSync/MissionRuntime/MissionHandler/ServerMain/ClientMain/CoopUI fuer voice_line (speaker/subtitle), comm (audio_path) und image_2d (reveal_after_voice) erweitert; MissionMediaOverlay um sequenzielle Briefing-Voicelines, Untertitel, Skip-Buttons, Summary-Reveal und Standalone-Untertitel erweitert; CommWindow spielt gekoppelte Sprachdateien inkl. Auto-Dauer; MissionCueInspector/MissionNodeCueBox/NarrativeValidator aktualisiert.
- **Dev:** Fix in client/audio/audio_stream_loader.gd: _try_godot_wav_fallback ruft load_from_file nun ueber eine AudioStreamWAV-Instanz statt AudioStreamWAV.call() auf.
- **Dev:** Fix 2 in client/audio/audio_stream_loader.gd: load_wav_stream unterstuetzt nun zusaetzlich MP3-in-WAV (0x0055/0x0050 via AudioStreamMP3), IMA ADPCM (0x0011), MS ADPCM (0x0002), A-law (0x0006) und mu-law (0x0007) direkt zur Laufzeit.
- **User:** Missions-Voicelines (WAV, OGG, MP3 aus Basisspiel und Mods) werden nun zuverlaessig und nacheinander abgespielt. Bar-Briefings zeigen Hintergrundbild, Sprachausgabe mit optionalen Untertiteln und Fortschritt sowie den abschliessenden Zusammenfassungstext. Funknachrichten im Flug koennen nun Text und Sprachausgabe kombiniert abspielen.
- **User:** Parse-Fehler beim Laden externer WAV-Dateien behoben.
- **User:** Komprimierte WAV-Voicelines (z. B. MP3-in-WAV oder ADPCM) werden nun direkt ohne vorherige Konvertierung abgespielt.

### Update 151 – Mission-Editor: Verbindungen loeschen & Cue-Anzeige mit Drag&Drop (2026-12-26) `[Editor]`
- **Dev:** tools/mission_node_cue_box.gd (neu), tools/mission_editor_panel.gd: On-Enter-/On-Exit-Cues direkt in GraphNodes mit Drag&Drop (Umsortieren & Verschieben zwischen Nodes) angezeigt; direkte X-Buttons zum Loeschen von Verbindungen sowie StringName-Fix in _on_disconnection_request.
- **User:** Im Missions-Editor lassen sich Verbindungen nun direkt am Node loeschen und Cues per Drag & Drop sortieren oder zwischen Nodes verschieben.

### Update 150 – Formationsflug, Tradelane-/Sprung-Begleitung, NPC-Namen, Dock-Comms & Editor-Trigger (2026-12-25) `[Missionen & KI]`
- **Dev:** server/formation_manager.gd (neu), server/mission_handler.gd, server/server_main.gd: Formationsflug inkl. Tradelane- und System-Sprung-Mitnahme fuer follow_player-NPCs; client/ui/client_main.gd & flight_hud.gd: Missions-NPC-Namen erhalten und im HUD anzeigen; client/ui/comm_window.gd: Missions-Comms auch im Dock abspielen; tools/mission_editor_panel.gd: Trigger-Box unten in GraphNodes; data/missions/mission_find_von_claussen.json: Blutdrachen starten ab Kyoto.
- **User:** Begleit-NPCs fliegen nun in Formation, folgen durch Handelsrouten und Sprungtore/-loecher und zeigen ihre echten Namen; Missions-Funksprueche funktionieren auch angedockt.

### Update 149 – Fix: Doppelte on_player_entered_bar-Deklaration bereinigt (2026-12-25) `[Bugfix]`
- **Dev:** server/mission_runtime.gd, server/mission_handler.gd: Event/Trigger enter_bar ueber bestehenden Bar-Aufruf verdrahtet; docs/STORY_PROMPT.md an aktuelles MissionGraphDef-/NarrativeValidator-Schema angepasst.
- **Dev:** data/missions/mission_find_von_claussen.json & _texts.json: Vollstaendige Story-Mission (Kyoto -> Sigma 13 -> Neu Berlin -> Frankfurt -> Hamburg/Osiris) inkl. Eskorte, Bar-Trigger, Gefechten und Holdout-Timer angelegt.
- **Dev:** server/mission_runtime.gd, server/mission_handler.gd: Doppelte Funktionsdeklaration und ggf. doppelte enter_bar-Zweige/Aufrufe entfernt.
- **User:** Story-Missionen koennen nun direkt auf das Betreten einer Stations-Bar reagieren.
- **User:** Erste Story-Mission 'Extraktion: Von Claussen' spielbar hinzugefuegt.
- **User:** Fehler beim Laden des Missions-Editors behoben.

### Update 148 – Namenskollision mit RigidBody3D.get_angular_velocity behoben (2026-12-25) `[Netzwerk & Kampf]`
- **Dev:** Neu: shared/ship/remote_ship_interpolator.gd (Snapshot-Puffer, PLL-Uhr, Hermite-Interpolation, Slerp, gedaempfte Extrapolation). Geaendert: shared/network_config.gd (PROTOCOL_VERSION 27->28), shared/net_sync.gd & server/system_instance.gd & client/ui/client_main.gd (srv_time im State-Broadcast), shared/ship/ship.gd (PHYSICS_INTERPOLATION_MODE_OFF fuer CLIENT_REMOTE & Anbindung).
- **Dev:** Geaendert: shared/network_config.gd (PROTOCOL_VERSION 28->29), shared/ship_input.gd & shared/net_sync.gd & shared/ship/ship.gd & server/server_main.gd (aim_dist in ShipInput/send_input), client/ui/flight_hud.gd (Lead-Lock vs. Rumpf-Lock getrennt, Behind-Camera-Guard), client/flight/ship_controller.gd (Cursor-Raycast fuer exakte Konvergenzdistanz), server/combat_manager.gd (Client-aim_dist nutzen & Konvergenzkegel auf ~7.2 Grad verschaerft), client/ui/client_main.gd (send_client_pose vor send_input mit 60 Hz beim Feuern, bewegungskompensierter Muzzle-Resolver), client/flight/projectile_visuals.gd (Laengsprojektion entlang Strahl).
- **Dev:** Geaendert: shared/ship/ship.gd (_client_auth_lin_vel/_client_auth_ang_vel Cache + get_velocity/get_angular_velocity gegen Godot-Kinematic-Freeze-Overwrite), server/combat_manager.gd (get_velocity() fuer Primaerwaffen/Tuerme/Konvergenz sowie aim_dist fuer manuelles Turmfeuer), server/system_instance.gd & server/movement_validator.gd & server/ai_pilot.gd (Umstellung auf get_velocity/get_angular_velocity).
- **Dev:** Geaendert: shared/ship/ship.gd, server/system_instance.gd, server/movement_validator.gd (Umbenennung get_angular_velocity -> get_effective_angular_velocity).
- **User:** KI- und Mitspieler-Schiffe fliegen wieder fluessig ohne Vor- und Zurueck-Ruckeln in der Flugbahn.
- **User:** Eigene Schuesse fliegen zuverlaessig direkt Richtung Mauscursor und Vorhaltepunkt ohne Ausreisser.
- **User:** Salven von Primaerwaffen und Geschuetztuermen konvergieren nun auch bei voller Fahrt und Manoevern exakt im Mauscursor.
- **User:** Keine spielerrelevante Aenderung (Parser-Korrektur).

## [v0.5.7] – 2026-12-24 (Updates 140–147)
Protokoll-Version: `27`

### Update 147 – Typkonvertierung fuer ship_dealer_ships in SystemData._parse_station (2026-12-24) `[Bugfix]`
- **Dev:** shared/station_dealer_resolver.gd, client/ui/ship_dealer_panel.gd, shared/defs/ship_def.gd, shared/defs/equipment_def.gd, shared/defs/weapon_def.gd, shared/system_data.gd, shared/data_registry.gd, server/server_main.gd, server/patrol_manager.gd, server/infocard_service.gd, client/ui/ui_icons.gd, client/ui/coop_ui.gd, tools/system_editor_panel.gd, tools/content_editor.gd, tools/faction_editor_panel.gd, tools/universe_editor_panel.gd: Ziviler Schiffsverkauf (Standard aus, Regions-Pool + Techlevel + Stations-Overrides), Fraktionshändler (Standard aus, Freischaltung ab Verbündet mit exklusiven Schiffen/Equipment/Waffen & Handelsgut-Rabatten), Schiffs-Icon-Vorschau sowie Editor-Steuerelemente.
- **Dev:** shared/system_data.gd (_parse_station): Konvertiert Rueckgabe von _to_str_array (PackedStringArray) sauber in Array[String] fuer StationDef.ship_dealer_ships.
- **User:** Stationen verkaufen Schiffe jetzt gezielt je nach Ausstattung, Region und Tech-Level. Freigeschaltete Fraktionshändler (ab Status Verbündet) bieten exklusive Fraktionsschiffe, Ausrüstung und bessere Handelspreise. In der Schiffsliste werden nun Vorschau-Icons angezeigt.
- **User:** Behebt einen Ladefehler beim Oeffnen von Sternensystemen mit konfigurierten Stations-Schiffshaendlern.

### Update 146 – Editor UI-Zoom bis 250%, persistente FileDialog-Favoriten & Mod-Scope-Loeschen fuer Fraktionen (2026-12-24) `[Creator & Modding]`
- **Dev:** tools/editor_file_dialog_prefs.gd (neu): Persistenz fuer FileDialog-Favoriten und Verlauf in user://editor_settings.cfg. tools/content_editor.gd: UI-Zoom-Presets bis 250% (Clamp 3.0) und Anbindung von EditorFileDialogPrefs an _file_dialog und _mod_io_dialog. shared/data_registry.gd: save_factions_data() markiert entfernte Basis-/Dependency-Fraktionen im Mod-Scope in deleted_entries.json (inkl. Reaktivierung bei Neuanlage) und _apply_deleted_entries_file() bereinigt zusaetzlich faction_graph. tools/faction_editor_panel.gd: _refresh_lists() nach dem Speichern und praeziser Ausblend-Hinweis.
- **User:** Der Content-Editor bietet jetzt hoehere UI-Zoom-Stufen bis 250%, merkt sich Favoriten-Ordner im Dateidialog ueber Neustarts hinweg und erlaubt das Ausblenden/Loeschen von Basisspiel-Fraktionen innerhalb eigener Mods.

### Update 145 – Unsaved-Changes-Schutz fuer alle Standard-JSON-Formulare im ContentEditor (2026-12-24) `[Editor]`
- **Dev:** tools/content_editor.gd: Generisches Dirty-Tracking (_std_dirty, _std_dirty_lbl, _bind_std_dirty_signals) fuer Schiffe, Waffen, Equipment, Handelsgueter, Stationen und Sprungtore inkl. Datei-Picker, Multiplikator-Zeilen und Stations-Info-Links ergaenzt; _save_standard_form() liefert Erfolgsstatus; Listenwechsel (_on_item_selected via Key-Lookup), + Neu, Tab-/Mod-Wechsel und Fenster-Schliessen nutzen einheitlich den Speichern/Verwerfen/Abbrechen-Dialog.
- **User:** Alle Standard-Editoren (Schiffe, Waffen, Equipment, Handelsgueter, Stationen und Sprungtore) zeigen jetzt ungespeicherte Aenderungen an und fragen vor dem Wechseln, Neuanlegen oder Schliessen nach.

### Update 144 – Auswahl beim Speichern erhalten, Strg+S-Shortcut & Fenster-Schliessen-Schutz (2026-12-24) `[Editor]`
- **Dev:** tools/system_editor_panel.gd: _load_system_into_editor behaelt bei preserve_view validierte Einzel-/Mehrfachauswahl inkl. Sub-Index bei; _sync_object_list_selection scrollt Auswahl sichtbar. tools/content_editor.gd: Globaler Strg+S-Shortcut (inkl. SpinBox.apply) fuer alle Editor-Tabs, Auswahl-Erhalt in _refresh_list/_on_save_clicked sowie NOTIFICATION_WM_CLOSE_REQUEST-Schutz ueber set_auto_accept_quit(false).
- **User:** Beim Speichern bleibt das ausgewaehlte Objekt im System-Editor und in den JSON-Tabs ausgewaehlt; Strg+S speichert jetzt in allen Editor-Ansichten und das Schliessen des Fensters warnt bei ungespeicherten Aenderungen.

### Update 143 – System-Editor Zoom-Erhalt beim Speichern & Schutz vor ungespeicherten Aenderungen (2026-12-24) `[Editor]`
- **Dev:** tools/system_editor_panel.gd: preserve_view-Parameter fuer reload_systems/_load_system_into_editor eingefuehrt, damit Zoom/Pan beim Speichern erhalten bleiben; Dirty-Tracking (_dirty, _dirty_lbl, has_unsaved_changes, save_current_changes) sowie Speichern/Verwerfen/Abbrechen-Dialog bei Systemwechsel, Neu und Duplizieren ergaenzt. tools/content_editor.gd: Tab- und Mod-Wechsel pruefen vor dem Verlassen ungespeicherte Aenderungen (System-, Missions-, Fraktions-, Info-Object-Editor) mit 3-Wege-Dialog; erneuter Klick auf den aktiven Tab verwirft keine Daten mehr.
- **User:** Im System-Editor bleiben Zoom und Kartenposition beim Speichern erhalten; beim Verlassen einer Seite oder beim System-/Mod-Wechsel warnt der Editor nun vor ungespeicherten Aenderungen (Speichern, Verwerfen oder Abbrechen).

### Update 142 – System-Editor Drag&Drop-Ansicht stabilisiert & Universe-Editor Verbindungsfokus erhalten (2026-12-24) `[Editor]`
- **Dev:** tools/system_editor_panel.gd: Inspector-ScrollContainer auf SCROLL_MODE_AUTO umgestellt, Dropdowns/Labels beschnitten, remove_child vor queue_free beim Inspector-Rebuild, redundanten Rebuild bei identischer Einzelauswahl vermieden und Pan-Flag-Guard ergaenzt. tools/universe_editor_panel.gd: _create_jump_connection sucht die neu erzeugte/konvertierte Verbindung bidirektional in _connections statt pauschal den letzten Index zu waehlen; _conn_list scrollt Auswahl sichtbar.
- **User:** Im System-Editor bleibt die 2D-Kartenansicht beim Verschieben von Objekten per Drag&Drop stabil; im Universums-Editor bleibt beim Aendern eines Verbindungstyps die bearbeitete Verbindung ausgewaehlt.

### Update 141 – Missions-Handler-Auslagerung & Koop-Kampagnen-Werkzeuge (2026-12-24) `[Kampagne & Architektur]`
- **Dev:** server/mission_handler.gd & server/mission_campaign_helpers.gd angelegt; Missions-RPCs, Spawns und Kampagnen-KI (guard_anchor, follow_player, move_to, escort_group, attack_group, NPC-vs-NPC) aus server/server_main.gd ausgelagert; shared/ship/ship.gd um is_invulnerable/min_hull_ratio erweitert; shared/net_sync.gd (notify_ship_hostility_changed) & PROTOCOL_VERSION=27; server/mission_runtime.gd um group_in_zone, health_below, undock_station, order_group und set_group_invulnerable erweitert; tools/mission_cue_inspector.gd, tools/narrative_validator.gd und tools/mission_dry_run_panel.gd angepasst.
- **User:** Koop-Kampagnen unterstuetzen jetzt verbuendete Fluegelmaenner, Eskort-Konvois, NPC-gegen-NPC-Gefechte, Seitenwechsel mitten im Kampf, Hüllen-Schwellen-Events und Abdock-Trigger fuer zusammenhaengende Story-Missionen.

### Update 140 – Jumpgate-Ausrichtung, Hitbox-Erkennung, dynamische Offsets und Regions-Standardmodell (2026-12-23) `[Fixes]`
- **Dev:** shared/data_registry.gd, shared/system_data.gd, shared/world/system_builder.gd, shared/ship/ship.gd, server/system_instance.gd, server/server_main.gd, client/flight/ship_controller.gd, client/ui/client_main.gd, tools/universe_editor_panel.gd, tools/system_editor_panel.gd, tools/content_editor.gd
- **User:** Neue Sprungtore zeigen mit der Anflugseite ins System und spawnen Schiffe seitlich in Ausflugrichtung; Tor-Hitboxen und dynamische Sicherheitsabstaende verhindern Kollisionen; Regionen koennen ein eigenes Standard-Jumpgate-Modell definieren.

## [v0.5.6] – 2026-12-23 (Updates 124–139)
Protokoll-Version: `26`

### Update 139 – Nachrichten-Banner auf kompakten 3-Zeilen-Stack umgestellt (2026-12-23) `[Fixes]`
- **Dev:** client/ui/notice_banner.gd, client/ui/coop_ui.gd, client/ui/group_hud_panel.gd
- **User:** Bis zu 3 kurze Meldungen erscheinen nun gestapelt (neueste unten, automatisches Ausblenden nach max. 3,2 s) ohne gegenseitiges Blockieren mit dem Funkfenster.

### Update 138 – Validierte Client-Autoritaet fuer Flugbewegung und Kamera-Lockstep (2026-12-23) `[Fixes]`
- **Dev:** server/movement_validator.gd (neu), shared/network_config.gd (p26), shared/net_sync.gd, shared/ship/ship.gd, client/flight/ship_camera.gd, client/ui/client_main.gd, server/server_main.gd
- **User:** Flugbewegung des eigenen Schiffs laeuft ruckelfrei mit lokaler Physik und serverseitiger Plausibilitaetspruefung; Kamera folgt dem interpolierten Schiff ohne Mikroruckler.

### Update 137 – Discovery-/Map-Handler ausgelagert und Gruppenwegpunkt-Loesch-Sync korrigiert (2026-12-23) `[Fixes]`
- **Dev:** server/discovery_handler.gd (neu), server/server_main.gd, client/ui/star_map.gd, client/ui/coop_ui.gd
- **User:** Geloeschte Gruppen-Wegpunkte werden nun bei allen Gruppenmitgliedern auf Karte, HUD und im Spielstand entfernt; Discovery- und Karten-Logik auf dem Server modularisiert.

### Update 136 – Nachrichten-Banner modularisiert, Event-Queue mit CommWindow abgestimmt und UI-Layering gehaertet (2026-12-23) `[Fixes]`
- **Dev:** client/ui/notice_banner.gd (neu), client/ui/comm_window.gd, client/ui/group_hud_panel.gd, client/ui/coop_ui.gd
- **User:** Zentrale Meldungen und Funksprueche laufen nun sauber nacheinander ohne Ueberlappung; Gruppeneinladungen liegen frei darunter und der Mauszeiger bleibt ueber allen Screens, Popups und Dialogen sichtbar.

### Update 135 – Kontaktliste modularisiert, Maus-Layering und Tradelane-Fraktionen korrigiert (2026-12-23) `[Fixes]`
- **Dev:** client/ui/contact_list_panel.gd (neu), client/ui/coop_ui.gd, client/ui/client_main.gd, shared/system_data.gd, tools/system_editor_panel.gd
- **User:** Kontaktliste ausgelagert; Mauszeiger verschwindet nicht mehr hinter Kontextmenues oder Gruppeneinladungen; NPC-Kontakte zeigen Fraktion und Schiffsname; Handelsrouten-Tore erben die System-Fraktion und faerben sich nach Gesinnung.

### Update 134 – NPC-Schildmodule repariert und Musik-Loops nahtlos gemacht (2026-12-23) `[Fixes]`
- **Dev:** shared/ship/ship.gd, shared/defs/ship_def.gd, data/ships/ship_eclipse.json, data/ships/ship_warg.json, client/audio/audio_manager.gd
- **User:** NPCs spawnen wieder mit aktiven Schilden (inkl. Kompatibilitaet fuer umbenannte Schild-IDs); Bar- und Space-Musik loopen nun ohne Unterbrechung.

### Update 124_p1_1 – Flug-Reconciliation und Kamera-Framing stabilisiert (2026-12-23) `[Fixes]`
- **Dev:** shared/ship/ship.gd, client/flight/ship_camera.gd, client/ui/client_main.gd
- **User:** Ruhigeres Fluggefuehl mit weniger Ruckeln und seitlichem Drift; dynamische Kamera-Distanz pro Schiffsgroesse sowie Erhalt von Zoom und Modus nach Jumpgate-Spruengen.

## [v0.5.5] – 2026-12-22 (Update 133)
Protokoll-Version: `25`

### Update 133 – MP-Testfixes Nachbesserung: Sound bei geteilten Wegpunkten (2026-12-22) `[Multiplayer & Bugfixes]`
- **Dev:** client/ui/client_main.gd: Projektil-Feindlichkeit fuer Hit-Musik getrackt (kein Battle-Music-Trigger mehr bei blockiertem Gruppen-FF); server/server_main.gd: Gruppenloot-Wertschwelle ($1000) fuer normale Commodities, Join/Leave-Benachrichtigungen an Online-Spieler, auto_open_room=false fuer Handelspartner beim Sitzungsstart.
- **Dev:** server/server_main.gd, client/ui/star_map.gd, client/ui/coop_ui.gd, client/ui/flight_hud.gd, client/ui/client_main.gd: Direkte Uebernahme geteilter Wegpunkte (inkl. _ensure_star_map-Hydrierung), Rechtsklick-Teilen einzelner Wegpunkte/Routen in der Navmap, gedrosselter Echtzeit-Sync beim Verschieben geteilter Wegpunkte & Beacons ohne Chat-/Notice-Spam, einheitliche Farbcodierung (Blau=eigen, Violett=geteilt).
- **Dev:** client/ui/coop_ui.gd: Chat-Input-Blur bei Aussenklick/ESC und skalierungsunabhaengige Hover-Pruefung fuer _step_chat_autohide, Chat-Farbcodierung (Blau=eigen, Violett=Gruppe, Weiss=Admin/Server/System/CMD), remove_child vor queue_free sowie stabiles Multi-Frame-Scroll-Restore (inkl. vbar.changed) im Inventar/Haendler/Bar, Infocard-Notice auch bei bekannten Karten; server/server_main.gd: Server-Notifications bei Gruppen-Lexikon-Sync und notify_infocard_received bei Infocard-Direkthandel.
- **Dev:** server/mission_runtime.gd: owner_group_id bei accept_board_offer gesetzt, Gruppen-Board-Aufloesung in get_peer_board_mission_id, Gruppen-Berechtigung fuer Logbuch, HUD-Tracker, Zonen- & Scan-Trigger, bind_group_board_missions/unbind_peer_from_group_mission sowie Owner-Uebergabe bei Disconnect; server/server_main.gd: Gruppen-Sync bei Annahme, Abbruch, Abschlussbelohnung (Rep/Log/HUD) sowie Gruppen-Beitritt/Verlassen/Kick/Disconnect.
- **Dev:** client/ui/coop_ui.gd: AudioManager.play_event_2d("mission_update", -7.0) in on_waypoints_shared bei nicht-live empfangenen Wegpunkten.
- **User:** Gruppen-Friendly-Fire (bei deaktiviertem FF) loest keine Kampfmusik mehr aus, guenstige Standard-Handelswaren landen direkt im eigenen Frachtraum statt im Gruppenloot-Pool, andere Piloten erhalten beim Beitreten eine Benachrichtigung, und Stations-Handel zwingt den Handelspartner nicht mehr automatisch in die Handelsmaske.
- **User:** Geteilte Wegpunkte erscheinen nun sofort auf Karte, HUD und Kontaktliste, lassen sich per Rechtsklick auf der Sternenkarte teilen und aktualisieren sich beim Verschieben (ebenso wie geteilte Beacons) in Echtzeit fuer Gruppenmitglieder. Eigene Wegpunkte und Beacons sind einheitlich blau, geteilte Wegpunkte und Gruppen-Beacons violett.
- **User:** Der Chat blendet sich wieder zuverlaessig automatisch aus und unterscheidet Nachrichten farblich (Blau = eigene, Violett = Gruppe, Weiss = Admin/Server/System). Der Scrollbalken im Haendler/Inventar springt nach Kaeufen nicht mehr zurueck, und geteilte oder gehandelte Infocards erzeugen nun eine sichtbare Benachrichtigung.
- **User:** Auftraege und Missionen werden nun automatisch mit der gesamten Gruppe geteilt (inkl. HUD-Wegpunkt, Logbuch, gemeinsamem Fortschritt bei Zonen/Scans/Kaempfen, Belohnung und Weiterfuehrung bei Gruppenwechsel oder Disconnect).
- **User:** Geteilte Gruppen-Wegpunkte spielen beim Empfang nun den Mission-Update-Sound ab.

## [v0.5.4] – 2026-12-22 (Updates 126–132)
Protokoll-Version: `25`

### Update 132 – Infocard Overhaul (Teil 4: Lexikon & Nav-Map-Verzahnung) (2026-12-22) `[UI & Gameplay]`
- **Dev:** Neu: shared/defs/infocard_helper.gd; Erweitert: shared/world_state.gd (sold_info_by_faction), server/save_manager.gd (persisted_loot, infocards, lexicon_entries, unlocked_access_keys), server/system_instance.gd (Loot-Meta & Persistenz), shared/net_sync.gd & shared/network_config.gd (PROTOCOL_VERSION 25), data/consumables.json (feste info_card_*-Haendlerslots entfernt).
- **Dev:** Neu: server/infocard_service.gd; Erweitert: server/server_main.gd (dynamische Drops, Bar-Angebote, Konsum/Alle-Lesen, Lexikon-Erzeugung, 1x Fraktionsverkauf, passives Sensor/Dock-Lexikon, Gruppen-Sync, Tod-Drops, Loot-Persistenz), server/group_manager.gd (Loot-Pool-Meta), server/trade_manager.gd (Infocard-P2P-Handel).
- **Dev:** Erweitert: client/ui/coop_ui.gd (Tab Verbrauchsitems, feste Slots nur fuer Nanobots/Schildbatterien, dynamische Infocards Gruen/Orange, Alle neuen lesen, Fraktionsverkauf, gruene HUD-Alert-Punkte, Bar-Datenkauf), client/ui/client_main.gd, client/flight/loot_visuals.gd, client/ui/trade_panel.gd, client/ui/info_inspector.gd.
- **Dev:** Erweitert: client/ui/lexicon_panel.gd (Objekt-Basisdaten, Geruechte mit ?, Tipps, Handelsrouten, Zugangscodes, Infocard erzeugen, ohne versteckte Gesamtanzahl), client/ui/star_map.gd (Rechtsklick/Info-Button Lexikoneintrag oeffnen & focus_on_world_object), client/ui/coop_ui.gd (bidirektionale Lexikon<->Nav-Map-Verdrahtung).
- **User:** Grundlage fuer das neue Infocard-, Lexikon- und Loot-Persistenz-System gelegt; alte feste Info-Card-Slots wurden aus dem Ausruestungshaendler entfernt.
- **User:** Infocards droppen nun dynamisch, koennen in Bars gekauft, im Inventar eingelesen, einmalig pro Fraktion verkauft, mit Spielern gehandelt und nach Schiffszerstoerung/Relogin geborgen werden.
- **User:** Verbrauchsitems-Ansicht zeigt nun dynamische Infocards (Gruen = neu, Orange = bekannt) mit Lesen/Alle-neuen-lesen und Fraktionsverkauf, gruenen HUD-Benachrichtigungspunkten, kaufbaren Bar-Infocards und Infocard-Spielerhandel.
- **User:** Lexikon zeigt nun Objekt-Basisdaten, Geruechte mit [?], Handelsrouten, Tipps und Zugangscodes, erlaubt das Erzeugen handelbarer Infocards direkt aus dem Lexikon und ist direkt mit der Sternenkarte verknuepft.

### Update 131 – Kein weites Ausschwingen beim Wegfliegen aus Stations-Ausweichsphaeren (2026-12-22) `[Flugsteuerung & Autopilot]`
- **Dev:** client/flight/ship_controller.gd (_apply_sphere_avoidance): Beim Aufenthalt innerhalb einer fremden Stations-Ausweichsphaere wird beim Wegfliegen (outward_dot >= 0 bzw. >= 0.35 in Hitbox-Naehe) nicht mehr ausgewichen; liegt die Station beim Abflug tatsaechlich im Weg, wird eng um den Hitbox-Schutzradius (dock_r + Puffer) ausgewichen statt ueber den 1K-Radius.
- **User:** Autopilot fliegt beim Start oder Wegfliegen von einer Station direkt auf das Ziel zu, ohne weit auszuschwingen; Hindernisse im Weg werden weiterhin umflogen.

### Update 130 – Korrekte radiale Sonnenbeleuchtung fuer alle Systemobjekte (2026-12-22) `[Fix]`
- **Dev:** shared/world/system_builder.gd: Sonnenlichter in _build_celestial von statischem DirectionalLight3D auf ungedaempftes OmniLight3D (omni_range=1000000, omni_attenuation=0.0) an Sonnenposition umgestellt; gegenlaeufiges NebulaRimLight in _build_environment auf sonnenlose Systeme beschraenkt und Ambient-Energie leicht auf 0.55 angehoben.
- **User:** Planeten, Stationen, Schiffe und Objekte im Weltraum werden nun immer auf der der Sonne zugewandten Seite korrekt beleuchtet.

### Update 129 – Multi-Waypoints, einheitliche Objekt-Wegpunkte und Erreichen vs. Andocken (2026-12-22) `[Navigation & Missionen]`
- **Dev:** Teil 1: PROTOCOL_VERSION 23->24; NetSync.sync_mission_state um waypoint_target_key & waypoint_action erweitert; MissionRuntime um _resolve_anchor_info_in_system, objektspezifische Annäherungsdistanzen sowie saubere Trennung Reach vs. Dock ergaenzt; ServerMain uebergibt Jump-Hop-Target-Keys; ShipController um stabile route_wp_id, Segment-Durchgangspruefung und Cruise-Erhalt beim Wegpunkt-Umschalten erweitert.
- **Dev:** Teil 2: StarMap speichert target_key & stabile Wegpunkt-IDs, prüft Ankunft systembezogen mit Objektradien und zeichnet Objekt-Wegpunkte einheitlich ohne Duplikate; FlightHUD rendert objektgebundene Missions-/Routen-Wegpunkte als einzelne Raute; CoopUI vereinheitlicht _ensure_star_map() und Options-Getter; ClientMain synchronisiert _auto_waypoint_chain beim Start, steuert Multi-Waypoints stabil ueber route_wp_id, hakt Objekt-Wegpunkte bei Ankunft/Dock/Sprung ab und dedupliziert Kontaktliste & 3D-Picking.
- **User:** Verbesserte Wegpunkt-Navigation: Das automatische Abfliegen mehrerer Wegpunkte bricht nicht mehr unterwegs ab, Zielobjekte wie Stationen und Sprungtore werden als einheitliche Wegpunkte behandelt und Missionsziele unterscheiden klar zwischen Erreichen und Andocken.
- **User:** Multi-Waypoints und automatisches Wegpunkt-Abfliegen funktionieren wieder zuverlaessig (auch nach Neustart); Stationen, Sprungtore und andere Objekte erscheinen als einheitliche Wegpunkte ohne doppelte Eintraege in Karte, HUD und Kontaktliste.

### Update 128 – Bar-Auftragsbrett & Barmann-Dialoge repariert (2026-12-22) `[Bugfix]`
- **Dev:** server/mission_runtime.gd: Ungueltigen Zugriff sys.system_data.name durch sys.system_data.system_name in _build_board_offer_from_def ersetzt und MobileStation-Fallback ergaenzt. server/server_main.gd: _get_station_name um MobileStation-Fallback erweitert. client/ui/comm_window.gd: Interaktive Bar-/Barmann-Comms (allow_while_docked) auch im angedockten Zustand direkt abspielbar gemacht, waehrend regulaere Weltraum-Comms weiterhin bis zum Abdocken warten.
- **User:** Das Auftragsbrett in der Stations-Bar zeigt wieder verfuegbare Missionen an und Gespraeche mit dem Barmann ueber Geruechte und lokale Lore werden wieder direkt angezeigt.

### Update 127 – Verkauf gelooteter Handelsgueter & Commodity-ID-Normalisierung behoben (2026-12-22) `[Bugfix]`
- **Dev:** data/loot_tables.json (Commodity-IDs auf commodity_*-Praefix vereinheitlicht); shared/data_registry.gd (resolve_commodity_id, Nutzung in get_commodity & roll_loot_table); server/economy_manager.gd (kanonische IDs in get_price/on_player_buy/on_player_sell); server/save_manager.gd (Auto-Migration bestehender Cargo-IDs beim Laden); server/server_main.gd (Kanonisierung in _on_tractor_requested, _on_group_loot_item_resolved, _on_buy_requested, _on_sell_requested inkl. Fehlermeldung bei unbekannter Ware, _on_mission_runtime_spawn_loot sowie Abschluss-Rueckmeldung in _on_commit_cargo_cart_requested); client/ui/coop_ui.gd (Marktpreis-Lookup ueber c_def.id).
- **User:** Gelootete Handelsgueter (Solo & Gruppen-Beute sowie bereits im Frachtraum gespeicherte Alt-Beute) lassen sich nun wieder regulaer zum echten Stationspreis verkaufen; der Frachthaendler bestaetigt abgeschlossene Transaktionen jetzt auch direkt im Spiel.

### Update 126 – Traktorstrahl-Loot-Aufnahme & typisierte Array-Zuweisungen behoben (2026-12-22) `[Bugfix]`
- **Dev:** server/server_main.gd (_on_tractor_requested, _recompute_and_sync_group_reputation, _on_group_loot_item_resolved), server/group_manager.gd (get_peer_group_members) und tools/mod_scope_analyzer.gd (analyze_delete_impact): ternaere Zuweisungen/Rueckgaben mit untypisierten Array-Literalen ([] / [pid]) auf explizit typisierte Array[int]/Array[String]-Zweige umgestellt.
- **User:** Fehler behoben, durch den Frachtcontainer per Traktorstrahl nicht mehr aufgenommen werden konnten, wenn man nicht in einer Gruppe war; zusaetzlich Login-Skriptfehler bei der Gruppen-Reputation beseitigt.

## [v0.5.3] – 2026-12-21 (Updates 116–125)
Protokoll-Version: `23`

### Update 125 – Basis-Moderation (/kick, /ban) & Server-Anomalie-Logging (2026-12-21) `[Multiplayer & Sicherheit]`
- **Dev:** server/moderation_logger.gd (neu): Persistentes Moderations-/Anomalie-Log unter <save_root>/logs/server_moderation.log mit 2-MB-Rotation, Ringbuffer sowie Input-Flood-/NaN-, Chat-Spam- und Login-Fehlversuchs-Pruefungen. server/server_config.gd: set_ban() optional um target_name erweitert. server/server_main.gd: Graceful-Disconnect-Queue, Admin-Befehle /kick, /ban (auf Account-UUID, online & offline), /unban, /bans, /modlog, /anomalies sowie Anomalie-Hooks in Login, Input, Chat, Docking, Sprungtoren, Handel und Debug-RPCs. client/ui/client_main.gd: Anzeige des konkreten Kick-/Ban-Grundes im Disconnect-/Menue-Status.
- **User:** Server-Admins koennen Stoerer jetzt per /kick und /ban (dauerhaft auf Account-UUID) entfernen sowie Sperren ueber /bans und /unban verwalten. Zusaetzlich protokolliert der Server Moderationsaktionen und Auffaelligkeiten automatisch in einer Logdatei (einsehbar per /modlog und /anomalies).

### Update 124 – Direct Player Trade (Two-Phase-Commit & Handelsverabredungen) (2026-12-21) `[Multiplayer & Handel]`
- **Dev:** Neu: server/trade_manager.gd, client/ui/trade_panel.gd. Geaendert: shared/network_config.gd (PROTOCOL_VERSION 23), shared/net_sync.gd (Trade-RPCs/Signale), server/save_manager.gd (atomares Schreiben per .tmp + rename_absolute + save_player_checked), server/server_main.gd (Trade-Verabredungen, Gruppen-Spontanhandel, Two-Phase-Commit mit Lock-Reset/2s-Cooldown, RPC-Sperre waehrend Sitzung, Rollback & Dual-Save, /trade-Befehl), client/ui/ui_icons.gd (player_trade Icon), client/ui/player_list_panel.gd (Anfragenliste & universumsweite Stationsauswahl), client/ui/coop_ui.gd & client/ui/client_main.gd (Stationsraum, Alert-Dots, kurzer HUD-Hinweis, Chat-Kontextmenue).
- **User:** Spieler koennen nun direkt miteinander handeln (Credits, Fracht, unbestueckte Ausruestung & Verbrauchsgueter). Handelsanfragen koennen jederzeit auch im Flug fuer jede bekannte Station im Universum gestellt und bestaetigt werden. Im neuen Stations-Handelsraum lassen sich bestaetigte Verabredungen inkl. Partnerstatus abarbeiten sowie Spontanhandel mit angedockten Piloten (in der gleichen Gruppe per Direktstart) ueber einen sicheren Two-Phase-Commit mit Lock-Reset und Sicherheitsfrist abschliessen.

### Update 123 – Chat-Feinschliff: Whisper, Kanal-/Spieler-Filter, RMB-Kontextmenue & Player-Liste (2026-12-21) `[Chat & Social]`
- **Dev:** shared/network_config.gd (PROTOCOL_VERSION 21->22); shared/net_sync.gd (notify_whisper_message RPC & whisper_message_received Signal); server/server_main.gd (/w, /whisper, /msg, /pm inkl. Namensaufloesung mit Leerzeichen & /help); client/ui/coop_ui.gd (strukturierter Chat-Ringpuffer, Kanal-Filter Alle/Global/System/Gruppe/Whisper mit Ungelesen-Zaehler, Einzelspieler-Filter, RMB-Kontextmenue auf Chat-Namen, lokale Befehle /r, /mute, /unmute, /block, /unblock, /filter, stilles Verwerfen blockierter Whispers); client/ui/player_list_panel.gd (Whisper- & Chat-Filter-Buttons inkl. Offline-Bereich); client/ui/client_main.gd (Whisper-Signal & stummer Block fuer Einladungs-Audio).
- **User:** Chat um Fluestern (/w, /r), Kanal-Filter (Alle, Global, System, Gruppe, Whisper), Einzelspieler-Filter, Rechtsklick-Kontextmenue auf Spielernamen im Chat-Verlauf sowie Whisper- und Filter-Aktionen direkt in der Online-/Offline-Spielerliste erweitert; blockierte Whispers werden still verworfen.

### Update 122 – PvP-Regeln, Friendly-Fire- & Safe-Zone-Pruefung (2026-12-21) `[Combat & PvP]`
- **Dev:** shared/system_data.gd (StationDef.safe_zone_radius Default 2000m, Zonen-Typen safe_zone/pvp_zone, Punktpruefungen), shared/world/system_builder.gd (Editor-only Preview fuer Regelzonen), tools/system_editor_panel.gd (Stations-Safe-Zone-Radius, 2D-Ring, manuelle safe_zone/pvp_zone im Editor & Pinsel), shared/network_config.gd & server/server_config.gd (pvp_friendly_fire, safe_zones_enabled, CLI-Flags), server/combat_manager.gd (zentrale PvP-/FF-/Safe-Zone-Pruefung fuer Direkttreffer, Splash-Damage, Flak, Minen, Homing & Hit-Assist inkl. gedrosseltem Block-Signal), server/server_main.gd (PvP-Rule-Resolver, /pvp & /serverinfo)
- **User:** PvP-Regelwerk erweitert: Server-Optionen fuer PvP-Modus, Gruppen-Friendly-Fire und Safe Zones. Stationen besitzen standardmaessig eine 2000-m-Safe-Zone (im System-Editor anpassbar) sowie manuell platzierbare Safe- und PvP-Zonen; Schutz gilt auch fuer Splash-Damage, Minen und Flak.

### Update 121 – Player Groups & PvPvE-Vorbereitung (2026-12-21) `[Multiplayer]`
- **Dev:** Teil 1: PROTOCOL_VERSION 20->21 (shared/network_config.gd), Gruppen-/Loot-Pool-RPCs in shared/net_sync.gd, neues server/group_manager.gd (Einladungen, Leitung, Kick/Promote, Need/Greed-Pool), owner_group_id/team_groups/group_branches in server/mission_runtime.gd sowie PvP-Hostility-Resolver-Hook in server/combat_manager.gd.
- **Dev:** Teil 2: server/server_main.gd vollstaendig mit GroupManager verdrahtet (Gruppen-RPCs, Status-Sync 4 Hz, Spielerliste mit echtem group_id/group_tag/is_group_leader, Chat-Tags & /g + /group Befehle, Gruppen-Beutepool beim Traktorstrahl inkl. Need/Greed-Vergabe, gruppenbasiertes Sharing fuer Wegpunkte/Beacons/Pings/Discovery, lokales Credit-Sharing 4500m, kein Friendly Fire in derselben Gruppe, peer_groups in MissionRuntime).
- **Dev:** Teil 3: Neue UI-Module client/ui/group_hud_panel.gd (Gruppen-Statusbalken & Einladungs-Banner) und client/ui/group_loot_panel.gd (Stations-Beutepool Need/Greed/Pass) sowie Erweiterung von client/ui/player_list_panel.gd um Gruppen-Gruendung, Einladen, Kicken, Promoten, Verlassen und Tag/Name-Bearbeitung.
- **Dev:** Teil 4: Client-Integration in client/ui/flight_hud.gd (Gruppen-Tags & Sensor-Bypass fuer Gruppenmitglieder), client/ui/coop_ui.gd (GroupHudPanel, GroupLootPanel als Stations-Tab mit Alert-Dot, Kontakt-Rechtsklick-Einladung, Chat-Mute-Kompatibilitaet fuer [TAG] Name), client/ui/client_main.gd (Gruppen-RPCs & menschliche Spieler dauerhaft in Wichtig/Schiffe mit players-Icon) sowie client/ui/star_map.gd (Gruppen-Kontextmenue-Status).
- **User:** Grundlage fuer Spielergruppen (Einladungen, Leitung, Kick/Promote, Gruppen-Beutepool mit Need/Greed) sowie Team-Vorbereitung fuer spaetere PvPvE-Missionen geschaffen.
- **User:** Gruppenverwaltung, Gruppen-Chat (/g), gruppenbasiertes Wegpunkt-/Beacon-/Ping-/Intel-Sharing, lokales Credit-Sharing, Friendly-Fire-Schutz sowie Stations-Beutepool (Need/Greed) serverseitig aktiv.
- **User:** Gruppen-Statusbalken im HUD, Einladungs-Banner, Stations-UI fuer den Need/Greed-Beutepool sowie Gruppenverwaltung direkt in der Online-Spielerliste hinzugefuegt.
- **User:** Spielergruppen vollstaendig im Client verfuegbar: Gruppen-Tag in Chat & HUD, Gruppen-Statusbalken, menschliche Spieler dauerhaft in den wichtigen Kontakten, Stations-Tab fuer Need/Greed-Beute sowie gruppenabhaengige Ping-/Beacon-Optionen.

### Update 120 – Header-Reihenfolge, F5-F11-Schnelltasten & Debug-Panel in Optionen (2026-12-21) `[UI]`
- **Dev:** project.godot, client/ui/coop_ui.gd, client/ui/options_panel.gd, client/ui/client_main.gd: Top-Right-Header auf Logbuch [F5], Karte [F6], Inventar [F7], Profil [F8], Info-Inspektor [F9], Spieler [F10], Lexikon [F11] umgeordnet; Tooltips/Notices & InputMap (toggle_lexicon -> F11 inkl. Migration aus client_settings.cfg) angepasst; hartcodiertes F10-Debug-Popup entfernt und hinter Dev-Options-Button im Optionen-Menue (inkl. X-Button im Debug-Panel) verschoben.
- **User:** Die Menueleiste oben rechts wurde neu geordnet und auf durchgaengige Schnelltasten gelegt: F5 Logbuch, F6 Karte, F7 Inventar, F8 Profil, F9 Info-Inspektor, F10 Spieler, F11 Lexikon. Das Entwickler-Debug-Panel ist nicht mehr an F10 gebunden, sondern ueber die Optionen (bei aktivierten Developer Options) erreichbar.

### Update 119 – Online-Spielerliste mit System, Gruppen-Tag & Mute/Block (2026-12-21) `[Multiplayer]`
- **Dev:** PROTOCOL_VERSION 19->20 (shared/network_config.gd); neuer RPC sync_player_list und Signal player_list_received (shared/net_sync.gd); serverseitiger Live-Broadcast _broadcast_player_list bei Systemwechsel, Dock/Undock, Fraktionswechsel und Disconnect (server/server_main.gd); neues client/ui/player_list_panel.gd mit Such-/System-/Social-Filter; Integration in CoopUI-Raum 'players' inkl. persistenter Mute-/Block-Listen in client_settings.cfg, Chat-/Map-Signal-Filterung und FlightHUD-Gruppensync (client/ui/coop_ui.gd, client/ui/client_main.gd).
- **User:** Die Spielerliste ([F8] / Spieler-Icon) zeigt jetzt alle verbundenen Piloten live mit aktuellem System, Dock-Status und Gruppen-Tag an. Einzelne Spieler lassen sich lokal muten (Chat ausblenden) oder blockieren (Chat, geteilte Wegpunkte, Beacons und Map-Pings ausblenden).

### Update 118 – Coop-First Profil, Direktstart & optionales Teilen (Modell A) (2026-12-21) `[Multiplayer]`
- **Dev:** Teil 1: shared/client_profile.gd (neu), shared/network_config.gd (PROTOCOL_VERSION=19, --bind-ip, --single-char/--multi-char), shared/playthrough_manager.gd (generate_default_name, rename_playthrough), shared/net_sync.gd (pilot_name/auto_spawned Login-RPC, request_rename_playthrough), server/server_config.gd (single_character_mode), server/account_manager.gd (ensure_default_character), server/server_main.gd (Bind-IP, Auto-Spawn im Single-Char-Modus, Playthrough-Umbenennung).
- **Dev:** Teil 2: client/ui/coop_ui.gd & client/ui/client_main.gd: Pilotenname im Hauptmenue via ClientProfile, 1-Klick-Direktstart lokal (127.0.0.1, --single-char, ohne Passwortabfrage), separater Coop-Freigabe-Dialog (Name, Passwort inkl. Entfernen-Option, PvP-Modus, Port) inkl. Persistenz in server_config.json, Inline-Umbenennung & Pausenmenue-Verwaltung (Umbenennen / Fuer Coop freigeben), verschlankter Join-Dialog mit Beschriftungen.
- **Dev:** Fix in client/ui/coop_ui.gd: _saved_host_mods wird beim Umschalten im MODS-Panel und in _save_client_settings() direkt synchronisiert; _quick_create_and_start_playthrough() startet ohne Standard-Mods (nur CLI --mods=); _build_mods_panel() aktualisiert offene Vorauswahl im 'Mit Mods...'-Panel.
- **User:** Vorbereitung fuer den vereinfachten Coop-Start: Automatisches lokales Pilotenprofil mit 1 Charakter pro Spielstand, lokale Server-Abschottung (Solo) und Umbenennen von Spielstaenden.
- **User:** Neues Spiel und lokale Spielstaende starten jetzt direkt ohne Login-, Passwort- oder Charakter-Dialog; Pilotenname, Spielstand-Umbenennung und optionale Coop-Freigabe sind direkt im Hauptmenue bzw. Pausenmenue erreichbar.
- **User:** Aenderungen in den Standard-Mods im Hauptmenue bleiben jetzt auch nach 'Neu laden' und beim Oeffnen von 'Mit Mods...' erhalten. '+ Neues Spiel' startet standardmaessig ohne Mods.

### Update 117 – Multiplayer-Basis: Server-Konfiguration & Account-UUIDs (2026-12-21) `[Multiplayer]`
- **Dev:** server/server_config.gd (neu), server/account_manager.gd, server/server_main.gd, shared/network_config.gd (PROTOCOL_VERSION=18), shared/net_sync.gd, shared/playthrough_manager.gd, client/ui/coop_ui.gd, client/ui/client_main.gd: Persistente server_config.json (Name, Passwort-Hash, PvP-Modus, Admin-/Ban-UUIDs), UUID-v4-Account-IDs mit Auto-Migration, sync_account_session RPC, /whoami & /serverinfo, Host-UI fuer Server-Name & PvP-Modus.
- **Dev:** Fix in server/server_config.gd: VALID_PVP_MODES von PackedStringArray-Konstruktor auf konstantes Array-Literal umgestellt.
- **User:** Server lassen sich jetzt ueber eine eigene server_config.json mit Server-Name, Passwortschutz, PvP-Modus und Admin-Rechten konfigurieren; jeder Account erhaelt eine eindeutige Account-UUID (einsehbar per /whoami).
- **User:** Startfehler beim Laden der Server-Konfiguration behoben.

### Update 116 – Mod-Workspace: ZIP/Ordner-Import & -Export, Dependencies und Scope-Tracking (2026-12-21) `[Creator & Modding]`
- **Dev:** Part 1: shared/mod_manager.gd (resolve_mod_load_order, write_manifest, ZIP-/Ordner-Import & -Export); shared/data_registry.gd (automatische Dependency-Aufloesung, einheitliches entry_layers-Tracking & Scope-Formatierung fuer alle Kategorien)
- **Dev:** Part 2: tools/mod_scope_analyzer.gd (Cross-Mod-Loeschpruefung, Copy-to-Mod inkl. Asset-Migration); tools/content_editor.gd (ZIP-/Ordner-Import & -Export, Mod-Info/Dependency-Dialog, Scope-Filter & Badges, In-Mod-Kopieren, Loeschschutz-Dialog, Faction-Reload-Fix)
- **Dev:** Part 3: tools/info_object_editor_panel.gd, tools/faction_editor_panel.gd, tools/mission_editor_panel.gd, tools/system_editor_panel.gd (einheitliche Scope-/Override-Badges, Farbkodierung und Cross-Mod-Loeschdialoge ueber ModScopeAnalyzer)
- **Dev:** Fix: tools/content_editor.gd (Stack-Label ueber volle Breite ohne Clipping + Tooltip); tools/universe_editor_panel.gd (Scope-Filter, Scope-Badges in Liste/Karte/Inspektor, In-Mod-Kopieren und Cross-Mod-Loeschdialog)
- **User:** Mods unterstuetzen jetzt Abhaengigkeiten (z.B. 215AS auf Basis von 800AS) sowie ZIP-/Ordner-Import und -Export; der Creator erkennt die genaue Herkunft aller Inhalte.
- **User:** Im Creator lassen sich Mods nun direkt als ZIP oder Ordner importieren/exportieren, Abhaengigkeiten pflegen, Objekte nach Scope filtern, inkl. Assets in Mods kopieren und vor dem Loeschen auf Cross-Mod-Referenzen pruefen.
- **User:** Alle Creator-Bereiche (Systeme, Fraktionen, Missionen, Info-Objects) zeigen nun einheitliche Mod-/Override-Badges und warnen vor dem Loeschen bei Cross-Mod-Referenzen.
- **User:** Die Mod-Stack-Anzeige wird nicht mehr abgeschnitten und der Universums-Editor zeigt nun direkt in Liste, Karte und Inspektor an, ob Systeme aus dem Basisspiel oder einem Mod stammen.

## [v0.5.2] – 2026-12-20 (Update 115)
Protokoll-Version: `17`

### Update 115 – Mod-abhaengiger Spawn, Start-Station-Flag & Editor-Markierungen (2026-12-20) `[Editor & World]`
- **Dev:** shared/system_data.gd (StationDef.is_spawn_station + get_spawn_stations), shared/data_registry.gd (default_system_source, set_default_system, clear_mod_default_system, has_explicit_write_default_system), server/account_manager.gd & server/save_manager.gd (dynamisches Startsystem statt sirius_01), server/server_main.gd (_pick_new_game_spawn_station: angedockter Start auf markierter Start-Station mit Zufalls-Fallback), tools/system_editor_panel.gd, tools/universe_editor_panel.gd & tools/content_editor.gd (Spawn-System/Mod-Override, Start-Station-Checkbox, deutliche 2D-Karten-/Listen-Markierungen und Status-Banner).
- **User:** Neue Charaktere starten nun abhaengig vom aktiven Mod angedockt auf der konfigurierten Start-Station (oder per Zufall auf einer intakten Station im Startsystem). Im System- und Universums-Editor lassen sich Spawn-System und Start-Stationen direkt festlegen und sind deutlich hervorgehoben.

## [v0.5.1] – 2026-12-20 (Updates 113–114)
Protokoll-Version: `17`

### Update 114 – Restreferenz _get_secret_text in star_map.gd bereinigt & Sprungloch-Inspektor ergaenzt (2026-12-20) `[UI & Bugfix]`
- **Dev:** data/consumables.json, shared/net_sync.gd, shared/network_config.gd (p16), server/server_main.gd, client/ui/client_main.gd, client/ui/coop_ui.gd, client/ui/star_map.gd: Altes Intel-/Secret-Reveal-System entfernt; hole_-Discovery & JumpHole-Rendering/Picking auf Nav-Map ergaenzt; Multi-Hop-BFS-Routing ueber JumpGates und JumpHoles fuer Missionswegpunkte implementiert.
- **Dev:** shared/playthrough_manager.gd (neu), shared/network_config.gd (p17, --playthrough), shared/net_sync.gd (notify_playthrough_info), server/save_manager.gd (set_custom_root), server/server_main.gd, client/ui/client_main.gd, client/ui/coop_ui.gd: Isolierte Server-Playthroughs unter user://playthroughs/<id>/ (Weltzustand, Story, Accounts & Charaktere pro Spielstand) sowie Hauptmenue-Auswahl inkl. ausgegrauter externer Freundes-Playthroughs.
- **Dev:** client/ui/logbook_panel.gd (neu), server/mission_runtime.gd (task_history, briefings, journal snapshot), server/server_main.gd (require_docked check), client/ui/comm_window.gd (Stations-Queue & Modal-Pause), client/ui/coop_ui.gd: Zweispaltiges Logbuch mit Filtern & Aufgabenverlauf, goldener Logbuch-Alert-Punkt, Entfernung von Tracker/Banner/Lexikon-Toast zugunsten eines zentralen Toast-Slots.
- **Dev:** shared/defs/mission_graph_def.gd (auto_start, next_mission_id), shared/data_registry.gd (mission_sources, sicheres Loeschen pro Mod-Kontext), tools/mission_editor_panel.gd ([BASE]/[MOD]-Anzeige), server/mission_runtime.gd (ensure_initial_story_missions, Verkettung, set_group_hostile), server/server_main.gd, data/missions/mission_gmg_01..04*.json (+ Mod 215_as): Story-Auto-Start bei neuem Playthrough, automatische Folge-Missionen, 8s-Scan-Phase & neutraler Spawn der Honshu-Aufklaerer (Despawn erst nach Rueckzugs-Timer).
- **Dev:** client/ui/coop_ui.gd (_raise_modal_layers): Verbliebene z_index/move_child-Referenz auf das entfernte _lexicon_toast_panel bereinigt.
- **Dev:** client/ui/star_map.gd (_emit_current_inspect_object): Verbliebenen _get_secret_text-Aufruf entfernt und Sprungloch-Typ/Zielsystem fuer den Info-Inspektor ergaenzt.
- **User:** Veraltete Geheimdaten-Kaeufe entfernt (einheitliches Lexikon-/Info-Card-System); entdeckte Sprungloecher erscheinen jetzt auf System- und Universumskarte und Missionsrouten fuehren auch ueber mehrstufige Sprungloch-Verbindungen (z. B. Honshu -> Sigma-7 -> Sigma-13).
- **User:** Neues Playthrough-System im Hauptmenue: Eigene Spielstaende mit Mod-Auswahl erstellen, verwalten und gemeinsam im Koop spielen; bei Freunden besuchte Playthroughs werden ausgegraut in der Uebersicht angezeigt.
- **User:** Neues Missions-Logbuch [F5] mit Liste, Filtern (Offen/Abgeschlossen/Gescheitert/Typ), aktueller Aufgabe inkl. optionaler Ziele und Verlauf ([✓]/[✗]); aufgeraeumte Benachrichtigungen mit goldenem Logbuch-Punkt und sauberer Comm-Warteschlange beim Andocken.
- **User:** Die GMG-Origins-Kampagne startet bei einem neuen Playthrough jetzt automatisch (erster Auftrag: Andocken auf Yukawa) und schaltet Folgemissionen nahtlos frei; die Honshu-Aufklaerer in Sigma-13 bleiben waehrend des Scans sichtbar und Missions-Dateien trennen Basisspiel und Mods sauber.
- **User:** Startfehler nach der Benachrichtigungs-Bereinigung behoben.
- **User:** Karten-Inspektor bereinigt und Detailanzeige fuer Sprungloecher ergaenzt.

### Update 113 – Changelog-Abschluss, Release-Notes-Archivierung & Pipeline-Bereinigung (2026-12-20) `[Tooling & Release]`
- **Dev:** tools/record_changelog.py (Archivierung nach release_notes/RELEASE_NOTES_v<VERSION>.md und Reset von RELEASE_NOTES.md nach release), tools/publish_pilot.sh (automatischer Release-Abschluss bei all/release + Nutzung archivierter Release-Notes), tools/update_project_index.sh & tools/audit_assets.py (backups/.backups/dist/site/release_notes/215AS_mod ausgeschlossen), tools/build_release.sh, tools/index_summaries.json, .gitignore, release-pipeline.md aktualisiert; veraltete DEPLOY.md, tools/build_creator.sh, tools/export_presets.template.cfg und lose Server-Binaries im Root entfernt; v0.5.0 (Updates 95-112) abgeschlossen.
- **User:** Interne Release- und Changelog-Pipeline korrigiert: Abgeschlossene Versionen werden sauber im Changelog getrennt und archiviert, sodass neue Release-Notes nur noch aktuelle Änderungen enthalten.

## [v0.5.0] – 2026-12-20 (Updates 95–112)
Protokoll-Version: `15`

### Update 112 – Auto-Start fuer Story-Missionen & Jump-Gate-Anker in Missions-Runtime/Validator (2026-12-20) `[Story & Missions-System]`
- **Dev:** server/mission_runtime.gd (auto_start_enabled, _can_auto_start_mission, _try_auto_start_missions_for_event, _try_auto_start_continuous_missions, _resolve_anchor_pos_in_system fuer Station/MobileStation/JumpGate/JumpHole/Prop in Zone-/Scan-Triggern & Wegpunkten), server/server_main.gd (auto_start_enabled aktivieren, on_player_docked bei angedocktem Login-Spawn, Gate-/Hole-/MobileStation-Anker in _resolve_runtime_spawn_pos), tools/narrative_validator.gd (anchors_by_sys/all_anchors fuer Jump-Gates & Jump-Holes bei Positions-/Fokus-Referenzen), tools/mission_cue_inspector.gd (Hinweistexte fuer Station-/Gate-IDs).
- **User:** Story-Missionen (inkl. Origins of GMG beim Andocken auf Yukawa und Folge-Kapitel) starten nun automatisch beim passenden Ereignis; Sprungtore und Sprungloecher funktionieren jetzt korrekt als Missions-Wegpunkte, Zonen- und Spawn-Anker ohne Validator-Fehler.

### Update 111 – Mehrere Sonnen, Mod-Loeschsystem, Raster-Sichtbarkeit & Tradelane-Auto-Benennung (2026-12-20) `[Editor & Weltbau]`
- **Dev:** Part 1: shared/data_registry.gd (Mod-Tombstones via deleted_entries.json fuer Loeschen/Umbenennen im Mod-Overlay), shared/system_data.gd (suns-Array mit abwaertskompatiblem sun-Property, suggest_trade_lane_name nach Prio Planeten>Jumpgates>Stationen), shared/world/system_builder.gd, client/ui/star_map.gd, client/ui/client_main.gd (Multi-Sun-Support).
- **Dev:** Part 2: tools/system_editor_panel.gd (Multi-Sun-UI, kontraststaerkeres Raster, Y=0 bei Platzierung/Drag + Alle-Y=0-Button, Tradelane-Auto-Benennung inkl. Live-Update/Sammelbutton, System-ID-Umbenennung ohne Kopie), tools/universe_editor_panel.gd (kontraststaerkeres Raster, Multi-Sun-Radius, Sprung-Referenz-Update bei Umbenennung), tools/content_editor.gd, tools/mission_editor_panel.gd, tools/info_object_editor_panel.gd (Umbenennung loescht alte ID statt Kopie).
- **User:** Sternensysteme unterstuetzen jetzt mehrere Sonnen, und das Loeschen von Basisspiel-Eintraegen in Mods bleibt dauerhaft erhalten.
- **User:** System- und Universums-Editor zeigen ein deutlicheres Raster, unterstuetzen mehrere Sonnen, platzieren Objekte auf Hoehe 0, benennen Tradelanes automatisch nach nahen Planeten/Toren/Stationen und loeschen bzw. benennen Eintraege in Mods ohne ungewollte Kopien um.

### Update 110 – Fraktions-Graph-Editor, Regionen-System und Editor-Zoom-Fix (2026-12-20) `[Editor & World]`
- **Dev:** Teil 1: DataRegistry (regions, faction_graph, Station->System->Region-Cache, Save/Delete-APIs), EconomyManager (regionale Preis-Multiplikatoren), PatrolManager (relations-Matrix & default_ship_id), MissionRuntime (Regions-Fallbacks & rvars), data/universe.json (initialer regions-Block).
- **Dev:** Teil 2: Neues Node- & Bubble-Editor-Panel tools/faction_editor_panel.gd mit Fraktions-Nodes, skalierbaren Gruppen-Bubbles, Faction/Bubble-Verbindungen, automatischer Reputationsberechnung (allies/enemies/relations/default_rep) und Reputations-Matrix.
- **Dev:** Teil 3: Regions-Editor in tools/universe_editor_panel.gd (Regions-Liste, Inspektor fuer Basis-/Waren-Preismultiplikatoren, Standard-Piraten & Standard-Lawfuls, Karten-Highlight) und Regions-Dropdown + Patrouillen-Schnellauswahl in tools/system_editor_panel.gd.
- **Dev:** Teil 4: Fraktionen-Tab in tools/content_editor.gd integriert; Creator-Window-Zoom auf CONTENT_SCALE_MODE_DISABLED mit speicherbarem UI-Zoom-Selector (75%-150%/Auto) umgestellt; Flow-Toolbars und flexible HSplitContainer in content_editor.gd, universe_editor_panel.gd, system_editor_panel.gd, mission_editor_panel.gd und info_object_editor_panel.gd.
- **User:** Regionen koennen nun eigene Preis-Grundwerte sowie Standard-Piraten und Standard-Lawfuls definieren, die automatisch in Handel und Auftraege einfliessen.
- **User:** Neuer visueller Fraktions-Editor mit Nodes, Gruppen-Bubbles und automatischer Berechnung von Fraktions-Beziehungen.
- **User:** Regionen lassen sich nun direkt im Universums-Editor anlegen, farblich markieren und mit Preis-Grundwerten sowie Standard-Piraten/-Lawfuls konfigurieren.
- **User:** Der Content-Editor skaliert nun sauber innerhalb der Fenstergrenzen (inkl. einstellbarem UI-Zoom) und enthaelt den neuen Tab 'Fraktionen (Graph)'.

### Update 109 – Alte Test-Missionen entfernt & Standard-Nebenmissionen im Missionseditor (2026-12-20) `[Missionen]`
- **Dev:** shared/defs/mission_graph_def.gd & server/mission_runtime.gd: Optionales board-Schema, instanziierbare Standard-Auftraege, dynamische Platzhalter ($current_system, $target_system, $home_station, $dest_station, $random_zone, $board_faction), collect_loot-Trigger, enter_zone hold_seconds, grant_credits & roll_random Cues sowie Auftragsbrett-Generator.
- **Dev:** server/mission_manager.gd, server/quest_manager.gd, server/side_mission_manager.gd, shared/defs/quest_def.gd, data/quests/ und mission_test_runtime_105/106 entfernt; server/server_main.gd, shared/data_registry.gd, client/ui/client_main.gd & coop_ui.gd vollstaendig auf MissionRuntime (inkl. Auftragsbrett, Loot-Spawns, Plattformen und sauberem Leerzustand ohne Start-Mission) umgestellt.
- **Dev:** tools/mission_cue_inspector.gd, tools/mission_editor_panel.gd & tools/narrative_validator.gd: Auftragsbrett-Sektion (board) im Missions-Inspektor, Button '+ Standard-Auftrag (Board)', [STD]/[BOARD]-Kennzeichnung, dynamische Platzhalter ($current_system, $target_system, $board_faction, $random_zone, $home_station, $dest_station), collect_loot, hold_seconds, grant_credits, roll_random sowie erweiterte Spawn-Optionen und Validator-Unterstuetzung.
- **Dev:** data/missions/mission_std_*.json (+ _texts.json): Alle 11 generischen Nebenmissionen (Piraten-Patrouille, VIP, 2-Wellen-Patrouille, Notsignal-Zufallsevent, Waffenplattformen, Artefakt-Fracht, Mini-Boss Gunship, Scan-Erkundung, Titan-Mining, Kurierflug, Inter-System-Einsatz) als bearbeitbare Editor-Graphen migriert; tools/index_summaries.json bereinigt.
- **Dev:** Fix server/server_main.gd: versehentlich mit _on_quest_action entfernte Variable _discovery_timer im Header wiederhergestellt.
- **User:** Veraltete Test-Missionen werden entfernt und generische Stations-Auftraege vollstaendig in das neue Editor-Missionssystem ueberfuehrt.
- **User:** Die alten Test- und Start-Missionen (u. a. Sektor-Sicherung) wurden entfernt; ein neues Spiel startet nun sauber ohne Alt-Mission.
- **User:** Standard-Auftraege fuer das Stations-Auftragsbrett koennen jetzt direkt im Missionseditor erstellt, bearbeitet und ueberall im Universum verwendet werden.
- **User:** Alle generischen Stations-Auftraege liegen jetzt als bearbeitbare Standard-Missionen im Missionseditor vor und koennen beliebig angepasst oder erweitert werden.
- **User:** Startfehler beim Laden des Server-Skripts behoben.

### Update 108 – Game-Editor (Teil 2): Info-Object-Editor, Validator/Linter & Dry-Run-Preview (2026-12-20) `[Editor]`
- **Dev:** Neu: tools/narrative_validator.gd, tools/info_object_editor_panel.gd, tools/mission_dry_run_panel.gd. Erweitert: shared/data_registry.gd (list/delete Info-Objects & save/delete Consumables), server/mission_runtime.gd (Dry-Run Trigger-/Edge-Simulation), tools/mission_editor_panel.gd (Validator-Tab, Node-/Edge-Fokussierung, Dry-Run-Tab & aktive Node-Hervorhebung), tools/mission_cue_inspector.gd, tools/system_editor_panel.gd & tools/content_editor.gd (Info-Objects-Tab, Stations-/Info-Card-Auswahlhilfe).
- **User:** Der Game-Editor bietet jetzt einen eigenen Info-Object-Editor inkl. Info-Card- und Stations-Verknuepfungshilfe, einen automatischen Validator mit Klick-Fokus auf Fehlerquellen sowie einen isolierten Dry-Run-Simulator zum schrittweisen Testen von Verzweigungsmissionen.

### Update 107 – Node-basierter Missionseditor, Cue-Inspektor & Auto-Layout (2026-12-19) `[Editor]`
- **Dev:** tools/mission_editor_panel.gd, tools/mission_cue_inspector.gd, tools/mission_auto_layout.gd, tools/content_editor.gd, tools/test_mission_editor_107.gd, shared/defs/mission_graph_def.gd, shared/data_registry.gd: GraphEdit-Missionseditor als neuen Creator-Tab integriert (Start/Phase/If-Else/Koop-Entscheidung/Abschluss/Abbruch, kompakte Condition-Felder an Nodes & Edges), Cue- & Text-Inspektor fuer geordnete Cues, Medien/Koop-Unterbrechungsgrad, Blackboard/Ruf/Info-Fragmente und direkte Bearbeitung von mission_<id>_texts.json, deterministisches Auto-Layout mit partiellem Fallback fuer extern ergaenzte Nodes sowie strikte 3-Datei-Speicherung.
- **Dev:** Fix in tools/mission_cue_inspector.gd (_get_fragment_options): InfoFragmentDef-Zugriff auf fragment_id/id abgesichert.
- **User:** Der Game-Editor bietet jetzt einen visuellen, Node-basierten Missionseditor mit Inspektor fuer Cues, Trigger und Texte sowie automatischem Layout fuer nicht-lineare Koop-Missionen.
- **User:** Fehler beim Auswaehlen von Missions-Nodes mit Info-Fragment-Cues im Editor behoben.

### Update 106 – Missions-Runtime Teil 2: Cue-Sequenzer, Koop-Medien, Entscheidungen & Musik-Override (2026-12-19) `[Gameplay]`
- **Dev:** PROTOCOL_VERSION 13->14 (shared/network_config.gd, shared/net_sync.gd); Cue-Sequenzer mit delay/comm/voice_line/image_2d/scene_3d/music_override sowie Abbruch bei Node-Wechsel/Abort, 3D-Ready-Check und Koop-Entscheidungssystem (decision-Node mit Timeout/Host-Fallback/Disconnect-Schutz) in server/mission_runtime.gd & server/server_main.gd; AudioManager Prioritaets-Override & Voice-Playback (client/audio/audio_manager.gd, data/audio_config.json); MissionMediaOverlay (client/ui/mission_media_overlay.gd) in coop_ui.gd & client_main.gd inkl. Tod-Rueckfall; Testmission test_runtime_106 + Headless-Test tools/test_mission_runtime_106.gd.
- **Dev:** Fix: Tick-Reihenfolge in server/mission_runtime.gd (_step_decisions vor _step_ready_checks/_step_cue_queues) + State-Sync nach Ready-Check-Abschluss; Dock-Reset in Test 5 von tools/test_mission_runtime_106.gd.
- **User:** Missionen koennen nun zeitlich geordnete Funksprueche und Sprachzeilen im Flug abspielen, lokale 2D-Terminals beim Andocken anzeigen, 3D-Sequenzen mit Gruppen-Bereitschafts-Check starten, gemeinsame Koop-Entscheidungen mit Abstimmung treffen und phasenabhaengige Missionsmusik einspielen.
- **User:** Verbesserte Stabilitaet bei Timern fuer Koop-Entscheidungen und 3D-Bereitschafts-Checks.

### Update 105 – Missions-Runtime (Teil 1): State-Machine, Trigger, Logik-Aktionen & Koop-Sync (2026-12-19) `[Missionen]`
- **Dev:** Neue host-autoritative Missions-State-Machine server/mission_runtime.gd fuer JSON-Missionsgraphen (If/Else-Edges via ConditionEvaluator, Spielwelt-Trigger: enter_system, enter_zone, scan_object, destroy_target, dock_station, timer, counter_reached/flag_equals; reine Logik-Aktionen: Blackboard-Flags/Counter/WorldState, Fraktionsruf, unlock_info_fragment, NPC/Loot-Spawn; sauberes Ignorieren/Loggen von Teil-2-Cues). Integration in server/server_main.gd, Save/Load in server/save_manager.gd, Koop- & Late-Join-Sync via shared/net_sync.gd (PROTOCOL_VERSION 12 -> 13 in shared/network_config.gd), HUD-Missions-Tracker & Debug-Steuerung (/mission, F10-Panel) in client/ui/client_main.gd & client/ui/coop_ui.gd, 5-Node-Testmission data/missions/mission_test_runtime_105*.json sowie Headless-Test tools/test_mission_runtime_105.gd.
- **Dev:** Fix: Compile-Time-Abhaengigkeit von server/mission_runtime.gd zu SystemInstance/NetSync in get_primary_mission_ui entfernt (Variant) und dynamisches load() in tools/test_mission_runtime_105.gd fuer fehlerfreien Headless-Start genutzt.
- **User:** Erster Teil der neuen Missions-Engine: Nicht-lineare JSON-Missionen mit echten Spielwelt-Triggern (Anflugzonen, Scannen, Andocken, Ziele zerstoeren, Timer), If/Else-Verzweigungen, Lexikon-Freischaltungen, Koop-Synchronisation (inkl. Late-Join), Speichern/Laden sowie kompakter Missionsziel-Anzeige im HUD.
- **User:** Fehlerbereinigung beim automatisierten Missions-Testlauf.

### Update 104 – Dynamische Info-Objects (Layered Lore) & Spieler-Lexikon (2026-12-19) `[Gameplay & Narrative]`
- **Dev:** shared/defs/info_object_def.gd, shared/world_state.gd, shared/defs/consumable_def.gd, shared/system_data.gd, shared/net_sync.gd, shared/network_config.gd (PROTOCOL_VERSION 11->12), server/server_main.gd, client/ui/client_main.gd, client/ui/coop_ui.gd, client/ui/lexicon_panel.gd, client/ui/ui_icons.gd, client/ui/options_panel.gd, project.godot, data/info_objects/{trenton_outpost,fort_bush_freeport,honshu_white_box}.json, data/consumables.json, data/systems/{system_si_01,test_system}.json, tools/test_layered_lore_104.gd
- **Dev:** Fix: is_inside_tree()-Guard in shared/world_state.gd (_build_faction_aliases); dynamisches SaveManager-Laden und Node-Cleanup in tools/test_layered_lore_104.gd
- **Dev:** Fix: Korrektes Escaping der Anfuehrungszeichen in _on_bar_rumor_requested (server/server_main.gd).
- **User:** Neues Gruppen-Lexikon [F10] mit mehrschichtigen Lore-Eintraegen (Layered Lore), automatischen Querverweisen ueber gemeinsame Tags, ungelesen-Markierungen, nicht-blockierenden Koop-Benachrichtigungen sowie Freischaltungen durch Stations-Andocken, Barmann-Gespraeche, Scans und verknuepfte Info-Cards.
- **User:** Stabilitaets-Fix fuer Headless-Tests und WorldState-Auswertung.
- **User:** Syntax-Fix fuer Barmann-Geruechte auf dem Server.

### Update 103 – Zentrales World-State-Blackboard, Condition-Evaluator & KI-freundliches Missions-/Info-JSON-Modell (2026-12-19) `[Engine & Datenmodell]`
- **Dev:** Neu: shared/world_state.gd (Autoload WorldState), shared/condition_evaluator.gd, shared/defs/mission_graph_def.gd (3-Datei-Trennung Logik/Layout/Texte), shared/defs/info_object_def.gd, Beispieldaten unter data/missions/ und data/info_objects/, Headless-Testskript tools/test_world_state_103.gd. Geaendert: project.godot, shared/net_sync.gd (sync_blackboard_snapshot/delta), shared/network_config.gd (PROTOCOL_VERSION 11->12), shared/data_registry.gd, server/save_manager.gd, server/server_main.gd (Persistenz, Late-Join-Sync, /ws, /eval, /validate_data), client/ui/client_main.gd.
- **Dev:** Fix in tools/test_world_state_103.gd: Testlauf nach Autoload-Start in SceneTree._process() verschoben, dynamisches Laden von server/save_manager.gd fuer Save/Load-Roundtrip und Autoload-Checks (WorldState, DataRegistry) ergaenzt.
- **User:** Technisches Fundament fuer nicht-lineare Koop-Missionen und mehrschichtige dynamische Lore-Eintraege integriert (synchronisierter Weltzustand, gemeinsame Bedingungslogik und modfaehige Missions-/Info-Daten).
- **User:** Headless-Validierungstest fuer World-State und Missionsdaten stabilisiert.

### Update 102 – Missions-KI ID-Kollision, Energiewaffen-Feuer & Reputation-Override (2026-12-17) `[Fix]`
- **Dev:** shared/ship/ship.gd, shared/net_sync.gd, shared/network_config.gd (PROTOCOL_VERSION 10->11), server/side_mission_manager.gd, server/patrol_manager.gd, server/ai_pilot.gd, server/combat_manager.gd, server/server_main.gd, client/ui/client_main.gd, client/ui/flight_hud.gd: Getrennter Entity-ID-Bereich fuer SideMissionManager (-30000) vs. PatrolManager (-50000) inkl. Kollisions-Guards; force_hostile Reputation-Override fuer Missions-, Nebenmissions- und Quest-Gegner auf Server und Client; Missionsschiffe bleiben am Missionswegpunkt statt Patrouillen anzusteuern; KI-Energiewaffen-Feuerkegel/Reichweite verbessert und Auto-Tuerme fuer KI-Schiffe ohne Primaerwaffen (z.B. Gunship) im Angriff aktiviert.
- **User:** Gegner in Missionen, Nebenmissionen und Quests sind jetzt unabhaengig von der Fraktions-Reputation immer feindlich, bleiben an ihrem Missionswegpunkt statt Patrouillen zu verfolgen und setzen wieder zuverlaessig ihre Energiewaffen und Geschuetztuerme ein.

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
