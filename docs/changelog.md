# Changelog

Übersicht aller spielerrelevanten Änderungen an **F-Lancer Co-op** (neueste Version oben).

## v0.6.2 – 2026-12-30 (Update 179)

Protokoll-Version: `36`

### Build & Mod-Distribution
- Release-Archive sind deutlich kleiner, da nur tatsaechlich im Mod genutzte Audio-Dateien mitgepackt werden, und fehlerhafte WAV-Reimports waehrend des Exports sind behoben.

## v0.6.1 – 2026-12-30 (Updates 168–178)

Protokoll-Version: `36`

### Schiffe & VFX
- Grosskampfschiffe (z. B. Rheinland Cruiser) unterliegen keinen knappen Stat-Obergrenzen mehr, besitzen proportional skalierte Triebwerkseffekte und zerbrechen bei Zerstoerung ohne unnatuerliches Taumeln in einer mehrstufigen Explosionskette samt driftenden Truemmerteilen.

### KI & Kampf
- Schiffe nutzen nun feste Klassen (Fighter / Capital Ship), die Kampf- und Zerstoerungsverhalten steuern. Grosskampfschiffe kaempfen ruhig auf Breitseiten-Distanz, und Geschuetztuerme verteilen ihr Feuer bei Umzingelung gestaffelt auf mehrere Angreifer, waehrend koordinierte Salven gezielt gegen anfliegende Schiffe und Formationen abgefeuert werden.

### Debug & Testing
- Das /spawn-Kommando spawnt ohne Parameter automatisch passende feindliche Schiffe des aktuellen Systems und akzeptiert beliebige Schiffs-IDs, Fraktionen oder Mengen (/spawn list). Missionen koennen im Editor mit einem Debug-Start-Node versehen und im Spiel per /mission debug oder /mission goto direkt an beliebigen Stellen getestet werden.
- Missions-Debug-Spruenge teleportieren den Spieler nun zuverlaessig direkt zum Zielort (inkl. automatischem Abdocken und Systemwechsel). /spawn erkennt alle geladenen Basis- und Mod-Schiffe flexibel ueber ID, Anzeigenamen, Modellnamen oder Klasse.

### Gameplay & Balance
- Versehentliche Treffer auf neutrale oder verbuendete Schiffe loesen den Feindstatus nun erst ab einem konfigurierbaren Schadensanteil (Schild + Huelle, Standard 25%) aus statt nach wenigen Streifschuessen; in Story-Missionen erscheinen keine stoerenden Open-World-Funkwarnungen mehr bei Querschlaegern, und in den Developer Options steht ein globaler Slider fuer die Schadensschwelle bereit.

### Kampf & Netzwerk
- Raketen lenken wieder zuverlaessig ins gewaehlte Ziel, Schuesse spawnen beim Strafen direkt an den Waffenmuendungen, groessere Missionsgefechte blockieren das Feuer nicht mehr und Gegner fliegen deutlich ruhiger.
- Netzwerk-Staus in grossen Gefechten weiter reduziert, Raketen erfassen und verfolgen Ziele nun auch dynamisch im Flug mit Naeherungszuender, Treffer nutzen echte Schiffsabmessungen inkl. Latenz-Ausgleich und in den Developer Options gibt es einen prozentualen Hitbox-Slider.
- Grossgefechte mit 12-20 Schiffen und Dutzenden Schnellfeuerwaffen laufen nun ohne Feuerraten-Einbrueche oder Netzwerkstaus; Projektile werden als kompakte Salven uebertragen, per MultiMesh gerendert und starten beim Strafen exakt an den Waffenmuendungen.

### Audio & Editor
- Mod-Musiktracks koennen jetzt automatisiert als benannte Musik-Overrides (inkl. einzelner regionaler Space-, Danger- und Battle-Tracks) registriert, direkt im Missionseditor ausgewaehlt und im Spiel ueber aktive Mods abgespielt werden.

### HUD & UI
- Schiffsnamen, Gruppentags und Farben stimmen nun zwischen Flug-HUD und Kontaktliste ueberein. Nicht ausgewaehlte Schiffe zeigen im HUD keine stoerenden Namenslabels mehr, und Off-Screen-Richtungspfeile sitzen naeher an der Bildschirmmitte statt hinter HUD-Panels.
- Benannte Missions-NPCs werden in HUD und Kontaktliste nun einheitlich im Freelancer-Format mit ihrem Namen und optionaler Fraktion (z. B. RGS - Fischer, Dragons - Hakkera oder nur Sinclair ohne Fraktion) angezeigt, ohne von der Option fuer Freelancer-Pilotennamen verfremdet zu werden.

### Flugsteuerung & Missionen
- Waehrend des Anflugs oder Andockens laesst sich nun jederzeit der Mausflug zum manuellen Ausweichen/Steuern aktivieren, ohne den Autopiloten abzubrechen; beim Deaktivieren uebernimmt der Autopilot wieder. Shift+W schaltet den Reiseflug und S beendet ihn, ohne den Anflugmodus zu verlassen (F1 beendet weiterhin den Autopiloten). Missionen koennen Rufwerte nun gezielt als Mindestwert fuer die gesamte Koop-Gruppe absichern und Stations-Provokationen fuer sicheres Docking zuruecksetzen.

### Build & Mod-Distribution
- Mitgelieferte Test-Mods werden beim Spielstart nun automatisch installiert bzw. aktualisiert und fuer neue Spielstaende direkt vorausgewaehlt, sodass Koop-Tester ohne manuelles Entpacken sofort starten koennen.

### Content-Editor & Spielstart
- Mods koennen nun komplette Start-Loadouts (Schiff, Waffen, Module, Fracht, Verbrauchsgueter, Credits, Ruf und Start-Station/-Position) definieren. Das als Standard markierte Start-Loadout wird im Schnellstart automatisch angewendet; bei der Charaktererstellung koennen Spieler aus allen definierten Start-Loadouts waehlen.
- Speichern per Strg+S im neuen Loadout-Editor funktioniert nun fehlerfrei.
- Primaerwaffen und Geschuetztuerme sind im Loadout-Editor nun wieder vollstaendig auswaehlbar.

### KI, Missionen & System-Editor
- NPCs in Missionen, Patrouillen, Stations-Verteidigungen und per /spawn koennen nun feste NPC-Loadouts (Schiff, Bewaffnung, Module, Munition und Fracht) nutzen; mitgefuehrte Loadout-Fracht wird bei Zerstoerung anteilig als zusaetzlicher Loot gedroppt.

## v0.6.0 – 2026-12-28 (Updates 162–167)

Protokoll-Version: `31`

### Audio & Editor
- Fuer jede Region lassen sich im Universums-Editor nun eigene Musik-Tracks fuer Normal, Danger und Battle (inkl. Vorschau und Standard-Fallback) festlegen, die beim Systemwechsel automatisch ueberblenden.

### Fix
- Begleit- und Eskortschiffe im Formationsflug passen ihre Geschwindigkeit nun exakt an den Gruppenfuehrer an (auch im Reiseflug), ueberholen nicht mehr in Schleifen und fliegen ruhig ohne hochfrequentes Ruckeln.
- Ladezeiten bei grossen Mods drastisch verkuerzt und Haenger beim Starten neuer lokaler Spielstaende behoben; Verbindungsstatus und eventuelle Startfehler werden nun zuverlaessig im Hauptmenue angezeigt.

### Editor
- Die Asset-Auswahl im Editor uebernimmt nun den gewaehlten Pfad zuverlaessig und kopiert bereits im Mod liegende Assets nicht mehr versehentlich in Ueberordner.

### UI & Navigation
- Beim Abdocken waehrend einer aktiven Mission oeffnet sich nun die System-NavMap mit Missions-Briefing und Continue-Button zum eigentlichen Abdocken; Wegpunkte & Beacons stehen links, die System-Info bleibt der Universumskarte vorbehalten.

### Tools
- Neues Entwickler-Tool zum Durchsuchen und Extrahieren von Freelancer-Raumfunk- und Voice-Audio-Dateien.
- Der Audio-Extraktor kann nun im Raw-Modus saemtliche Clips aus Freelancer-UTF-Archiven ohne Limit und ohne INI-Zuordnung entpacken.
- Der Audio-Extraktor sortiert Film- und Flugdialoge nun automatisch in eine einheitliche Missions-Ordnerstruktur und kann bisher unbekannte Hash-Dateien aufloesen.

## v0.5.9 – 2026-12-28 (Updates 153–161)

Protokoll-Version: `31`

### Missionen & HUD
- 2D-Missionsbilder bewegen sich nun sanft per Zoom/Pan, neue Missions-Phasen melden sich mit Sound und Beschreibung im Banner und Wegpunkt-Texte im Flug-HUD werden nicht mehr abgeschnitten oder mit dem Node-Titel ueberladen.
- Fehlerlog-Meldung beim ersten Empfang von Missions-Updates behoben.

### Missionen & Audio
- Musik wird bei Dialogen und Voicelines automatisch sanft gedaempft, 2D-Briefings unterstuetzen eigene Hintergrundmusik sowie direkte Entscheidungs-Buttons ohne Zeitlimit.
- Missionen koennen nun beim Oeffnen bestimmter Stationsraeume (Bar, Hangar, Ausruestungs-, Schiffs-, Fracht- oder Fraktionshaendler) ausgeloest werden; Koop-Entscheidungen unterstuetzen unendliche Bedenkzeit (Timeout 0) und optionales Zurueckspringen bei Ablehnung.

### Mission-Editor
- Im Missions-Editor bleiben der ausgewaehlte Node, der Inspektor-Status und die Kamera-Position nach dem Speichern erhalten; der '+ Cue'-Button bleibt dank eigenem Cue-Scrollbereich immer sichtbar.

### Missionen & Briefing
- Mehrere 2D-Briefing-Bilder wechseln nun synchron zu den Sprachzeilen statt durchzurauschen, 'Briefing ueberspringen' ueberspringt komplette Szenen sauber und Missions-Update-Banner stoeren waehrend aktiver Briefings nicht mehr.

### Missionen & Editor
- Entscheidungs-Buttons erscheinen in 2D-Briefings erst nach Ende des Dialogs, 2D-Briefings koennen sich danach automatisch zurueck in die Bar schliessen und umbenannte Nodes ziehen ihre Edge-IDs im Editor automatisch nach.

### Missionen & UI
- Logbuch- und Briefing-Fenster werden nicht mehr abgeschnitten, 2D-Missionsbilder erscheinen verzerrungsfrei in einheitlicher Groesse und das Missions-Logbuch zeigt abgespielte Voiceline-Dialoge als lesbares Protokoll statt Bild-Buttons an.
- Entscheidungs-Fenster und eingebettete Auswahl-Buttons in 2D-Briefings bleiben nun bei jeder Bildschirmgroesse und UI-Skalierung vollstaendig sichtbar und scrollbar.
- Dialog-Protokolle im Missions-Logbuch sind nun chronologisch an den jeweiligen Missionsschritten einsortiert und zeigen die neuesten Eintraege oben.
- Auf Stationen und nach 2D-Briefings erscheint das Entscheidungs-Fenster nun mittig ueber dem 2D-Bild mit vollstaendig lesbarem Beschreibungstext und Auswahl-Buttons ohne kleinen Scrollbereich.

## v0.5.8 – 2026-12-27 (Updates 148–152)

Protokoll-Version: `30`

### Netzwerk & Kampf
- KI- und Mitspieler-Schiffe fliegen wieder fluessig ohne Vor- und Zurueck-Ruckeln in der Flugbahn.
- Eigene Schuesse fliegen zuverlaessig direkt Richtung Mauscursor und Vorhaltepunkt ohne Ausreisser.
- Salven von Primaerwaffen und Geschuetztuermen konvergieren nun auch bei voller Fahrt und Manoevern exakt im Mauscursor.
- Keine spielerrelevante Aenderung (Parser-Korrektur).

### Bugfix
- Story-Missionen koennen nun direkt auf das Betreten einer Stations-Bar reagieren.
- Erste Story-Mission 'Extraktion: Von Claussen' spielbar hinzugefuegt.
- Fehler beim Laden des Missions-Editors behoben.

### Missionen & KI
- Begleit-NPCs fliegen nun in Formation, folgen durch Handelsrouten und Sprungtore/-loecher und zeigen ihre echten Namen; Missions-Funksprueche funktionieren auch angedockt.

### Editor
- Im Missions-Editor lassen sich Verbindungen nun direkt am Node loeschen und Cues per Drag & Drop sortieren oder zwischen Nodes verschieben.

### Missionen & Audio
- Missions-Voicelines (WAV, OGG, MP3 aus Basisspiel und Mods) werden nun zuverlaessig und nacheinander abgespielt. Bar-Briefings zeigen Hintergrundbild, Sprachausgabe mit optionalen Untertiteln und Fortschritt sowie den abschliessenden Zusammenfassungstext. Funknachrichten im Flug koennen nun Text und Sprachausgabe kombiniert abspielen.
- Parse-Fehler beim Laden externer WAV-Dateien behoben.
- Komprimierte WAV-Voicelines (z. B. MP3-in-WAV oder ADPCM) werden nun direkt ohne vorherige Konvertierung abgespielt.

## v0.5.7 – 2026-12-24 (Updates 140–147)

Protokoll-Version: `27`

### Fixes
- Neue Sprungtore zeigen mit der Anflugseite ins System und spawnen Schiffe seitlich in Ausflugrichtung; Tor-Hitboxen und dynamische Sicherheitsabstaende verhindern Kollisionen; Regionen koennen ein eigenes Standard-Jumpgate-Modell definieren.

### Kampagne & Architektur
- Koop-Kampagnen unterstuetzen jetzt verbuendete Fluegelmaenner, Eskort-Konvois, NPC-gegen-NPC-Gefechte, Seitenwechsel mitten im Kampf, Hüllen-Schwellen-Events und Abdock-Trigger fuer zusammenhaengende Story-Missionen.

### Editor
- Im System-Editor bleibt die 2D-Kartenansicht beim Verschieben von Objekten per Drag&Drop stabil; im Universums-Editor bleibt beim Aendern eines Verbindungstyps die bearbeitete Verbindung ausgewaehlt.
- Im System-Editor bleiben Zoom und Kartenposition beim Speichern erhalten; beim Verlassen einer Seite oder beim System-/Mod-Wechsel warnt der Editor nun vor ungespeicherten Aenderungen (Speichern, Verwerfen oder Abbrechen).
- Beim Speichern bleibt das ausgewaehlte Objekt im System-Editor und in den JSON-Tabs ausgewaehlt; Strg+S speichert jetzt in allen Editor-Ansichten und das Schliessen des Fensters warnt bei ungespeicherten Aenderungen.
- Alle Standard-Editoren (Schiffe, Waffen, Equipment, Handelsgueter, Stationen und Sprungtore) zeigen jetzt ungespeicherte Aenderungen an und fragen vor dem Wechseln, Neuanlegen oder Schliessen nach.

### Creator & Modding
- Der Content-Editor bietet jetzt hoehere UI-Zoom-Stufen bis 250%, merkt sich Favoriten-Ordner im Dateidialog ueber Neustarts hinweg und erlaubt das Ausblenden/Loeschen von Basisspiel-Fraktionen innerhalb eigener Mods.

### Bugfix
- Stationen verkaufen Schiffe jetzt gezielt je nach Ausstattung, Region und Tech-Level. Freigeschaltete Fraktionshändler (ab Status Verbündet) bieten exklusive Fraktionsschiffe, Ausrüstung und bessere Handelspreise. In der Schiffsliste werden nun Vorschau-Icons angezeigt.
- Behebt einen Ladefehler beim Oeffnen von Sternensystemen mit konfigurierten Stations-Schiffshaendlern.

## v0.5.6 – 2026-12-23 (Updates 124–139)

Protokoll-Version: `26`

### Fixes
- Ruhigeres Fluggefuehl mit weniger Ruckeln und seitlichem Drift; dynamische Kamera-Distanz pro Schiffsgroesse sowie Erhalt von Zoom und Modus nach Jumpgate-Spruengen.
- NPCs spawnen wieder mit aktiven Schilden (inkl. Kompatibilitaet fuer umbenannte Schild-IDs); Bar- und Space-Musik loopen nun ohne Unterbrechung.
- Kontaktliste ausgelagert; Mauszeiger verschwindet nicht mehr hinter Kontextmenues oder Gruppeneinladungen; NPC-Kontakte zeigen Fraktion und Schiffsname; Handelsrouten-Tore erben die System-Fraktion und faerben sich nach Gesinnung.
- Zentrale Meldungen und Funksprueche laufen nun sauber nacheinander ohne Ueberlappung; Gruppeneinladungen liegen frei darunter und der Mauszeiger bleibt ueber allen Screens, Popups und Dialogen sichtbar.
- Geloeschte Gruppen-Wegpunkte werden nun bei allen Gruppenmitgliedern auf Karte, HUD und im Spielstand entfernt; Discovery- und Karten-Logik auf dem Server modularisiert.
- Flugbewegung des eigenen Schiffs laeuft ruckelfrei mit lokaler Physik und serverseitiger Plausibilitaetspruefung; Kamera folgt dem interpolierten Schiff ohne Mikroruckler.
- Bis zu 3 kurze Meldungen erscheinen nun gestapelt (neueste unten, automatisches Ausblenden nach max. 3,2 s) ohne gegenseitiges Blockieren mit dem Funkfenster.

## v0.5.5 – 2026-12-22 (Update 133)

Protokoll-Version: `25`

### Multiplayer & Bugfixes
- Gruppen-Friendly-Fire (bei deaktiviertem FF) loest keine Kampfmusik mehr aus, guenstige Standard-Handelswaren landen direkt im eigenen Frachtraum statt im Gruppenloot-Pool, andere Piloten erhalten beim Beitreten eine Benachrichtigung, und Stations-Handel zwingt den Handelspartner nicht mehr automatisch in die Handelsmaske.
- Geteilte Wegpunkte erscheinen nun sofort auf Karte, HUD und Kontaktliste, lassen sich per Rechtsklick auf der Sternenkarte teilen und aktualisieren sich beim Verschieben (ebenso wie geteilte Beacons) in Echtzeit fuer Gruppenmitglieder. Eigene Wegpunkte und Beacons sind einheitlich blau, geteilte Wegpunkte und Gruppen-Beacons violett.
- Der Chat blendet sich wieder zuverlaessig automatisch aus und unterscheidet Nachrichten farblich (Blau = eigene, Violett = Gruppe, Weiss = Admin/Server/System). Der Scrollbalken im Haendler/Inventar springt nach Kaeufen nicht mehr zurueck, und geteilte oder gehandelte Infocards erzeugen nun eine sichtbare Benachrichtigung.
- Auftraege und Missionen werden nun automatisch mit der gesamten Gruppe geteilt (inkl. HUD-Wegpunkt, Logbuch, gemeinsamem Fortschritt bei Zonen/Scans/Kaempfen, Belohnung und Weiterfuehrung bei Gruppenwechsel oder Disconnect).
- Geteilte Gruppen-Wegpunkte spielen beim Empfang nun den Mission-Update-Sound ab.

## v0.5.4 – 2026-12-22 (Updates 126–132)

Protokoll-Version: `25`

### Bugfix
- Fehler behoben, durch den Frachtcontainer per Traktorstrahl nicht mehr aufgenommen werden konnten, wenn man nicht in einer Gruppe war; zusaetzlich Login-Skriptfehler bei der Gruppen-Reputation beseitigt.
- Gelootete Handelsgueter (Solo & Gruppen-Beute sowie bereits im Frachtraum gespeicherte Alt-Beute) lassen sich nun wieder regulaer zum echten Stationspreis verkaufen; der Frachthaendler bestaetigt abgeschlossene Transaktionen jetzt auch direkt im Spiel.
- Das Auftragsbrett in der Stations-Bar zeigt wieder verfuegbare Missionen an und Gespraeche mit dem Barmann ueber Geruechte und lokale Lore werden wieder direkt angezeigt.

### Navigation & Missionen
- Verbesserte Wegpunkt-Navigation: Das automatische Abfliegen mehrerer Wegpunkte bricht nicht mehr unterwegs ab, Zielobjekte wie Stationen und Sprungtore werden als einheitliche Wegpunkte behandelt und Missionsziele unterscheiden klar zwischen Erreichen und Andocken.
- Multi-Waypoints und automatisches Wegpunkt-Abfliegen funktionieren wieder zuverlaessig (auch nach Neustart); Stationen, Sprungtore und andere Objekte erscheinen als einheitliche Wegpunkte ohne doppelte Eintraege in Karte, HUD und Kontaktliste.

### Fix
- Planeten, Stationen, Schiffe und Objekte im Weltraum werden nun immer auf der der Sonne zugewandten Seite korrekt beleuchtet.

### Flugsteuerung & Autopilot
- Autopilot fliegt beim Start oder Wegfliegen von einer Station direkt auf das Ziel zu, ohne weit auszuschwingen; Hindernisse im Weg werden weiterhin umflogen.

### UI & Gameplay
- Grundlage fuer das neue Infocard-, Lexikon- und Loot-Persistenz-System gelegt; alte feste Info-Card-Slots wurden aus dem Ausruestungshaendler entfernt.
- Infocards droppen nun dynamisch, koennen in Bars gekauft, im Inventar eingelesen, einmalig pro Fraktion verkauft, mit Spielern gehandelt und nach Schiffszerstoerung/Relogin geborgen werden.
- Verbrauchsitems-Ansicht zeigt nun dynamische Infocards (Gruen = neu, Orange = bekannt) mit Lesen/Alle-neuen-lesen und Fraktionsverkauf, gruenen HUD-Benachrichtigungspunkten, kaufbaren Bar-Infocards und Infocard-Spielerhandel.
- Lexikon zeigt nun Objekt-Basisdaten, Geruechte mit [?], Handelsrouten, Tipps und Zugangscodes, erlaubt das Erzeugen handelbarer Infocards direkt aus dem Lexikon und ist direkt mit der Sternenkarte verknuepft.

## v0.5.3 – 2026-12-21 (Updates 116–125)

Protokoll-Version: `23`

### Creator & Modding
- Mods unterstuetzen jetzt Abhaengigkeiten (z.B. 215AS auf Basis von 800AS) sowie ZIP-/Ordner-Import und -Export; der Creator erkennt die genaue Herkunft aller Inhalte.
- Im Creator lassen sich Mods nun direkt als ZIP oder Ordner importieren/exportieren, Abhaengigkeiten pflegen, Objekte nach Scope filtern, inkl. Assets in Mods kopieren und vor dem Loeschen auf Cross-Mod-Referenzen pruefen.
- Alle Creator-Bereiche (Systeme, Fraktionen, Missionen, Info-Objects) zeigen nun einheitliche Mod-/Override-Badges und warnen vor dem Loeschen bei Cross-Mod-Referenzen.
- Die Mod-Stack-Anzeige wird nicht mehr abgeschnitten und der Universums-Editor zeigt nun direkt in Liste, Karte und Inspektor an, ob Systeme aus dem Basisspiel oder einem Mod stammen.

### Multiplayer
- Server lassen sich jetzt ueber eine eigene server_config.json mit Server-Name, Passwortschutz, PvP-Modus und Admin-Rechten konfigurieren; jeder Account erhaelt eine eindeutige Account-UUID (einsehbar per /whoami).
- Startfehler beim Laden der Server-Konfiguration behoben.
- Vorbereitung fuer den vereinfachten Coop-Start: Automatisches lokales Pilotenprofil mit 1 Charakter pro Spielstand, lokale Server-Abschottung (Solo) und Umbenennen von Spielstaenden.
- Neues Spiel und lokale Spielstaende starten jetzt direkt ohne Login-, Passwort- oder Charakter-Dialog; Pilotenname, Spielstand-Umbenennung und optionale Coop-Freigabe sind direkt im Hauptmenue bzw. Pausenmenue erreichbar.
- Aenderungen in den Standard-Mods im Hauptmenue bleiben jetzt auch nach 'Neu laden' und beim Oeffnen von 'Mit Mods...' erhalten. '+ Neues Spiel' startet standardmaessig ohne Mods.
- Die Spielerliste ([F8] / Spieler-Icon) zeigt jetzt alle verbundenen Piloten live mit aktuellem System, Dock-Status und Gruppen-Tag an. Einzelne Spieler lassen sich lokal muten (Chat ausblenden) oder blockieren (Chat, geteilte Wegpunkte, Beacons und Map-Pings ausblenden).
- Grundlage fuer Spielergruppen (Einladungen, Leitung, Kick/Promote, Gruppen-Beutepool mit Need/Greed) sowie Team-Vorbereitung fuer spaetere PvPvE-Missionen geschaffen.
- Gruppenverwaltung, Gruppen-Chat (/g), gruppenbasiertes Wegpunkt-/Beacon-/Ping-/Intel-Sharing, lokales Credit-Sharing, Friendly-Fire-Schutz sowie Stations-Beutepool (Need/Greed) serverseitig aktiv.
- Gruppen-Statusbalken im HUD, Einladungs-Banner, Stations-UI fuer den Need/Greed-Beutepool sowie Gruppenverwaltung direkt in der Online-Spielerliste hinzugefuegt.
- Spielergruppen vollstaendig im Client verfuegbar: Gruppen-Tag in Chat & HUD, Gruppen-Statusbalken, menschliche Spieler dauerhaft in den wichtigen Kontakten, Stations-Tab fuer Need/Greed-Beute sowie gruppenabhaengige Ping-/Beacon-Optionen.

### UI
- Die Menueleiste oben rechts wurde neu geordnet und auf durchgaengige Schnelltasten gelegt: F5 Logbuch, F6 Karte, F7 Inventar, F8 Profil, F9 Info-Inspektor, F10 Spieler, F11 Lexikon. Das Entwickler-Debug-Panel ist nicht mehr an F10 gebunden, sondern ueber die Optionen (bei aktivierten Developer Options) erreichbar.

### Combat & PvP
- PvP-Regelwerk erweitert: Server-Optionen fuer PvP-Modus, Gruppen-Friendly-Fire und Safe Zones. Stationen besitzen standardmaessig eine 2000-m-Safe-Zone (im System-Editor anpassbar) sowie manuell platzierbare Safe- und PvP-Zonen; Schutz gilt auch fuer Splash-Damage, Minen und Flak.

### Chat & Social
- Chat um Fluestern (/w, /r), Kanal-Filter (Alle, Global, System, Gruppe, Whisper), Einzelspieler-Filter, Rechtsklick-Kontextmenue auf Spielernamen im Chat-Verlauf sowie Whisper- und Filter-Aktionen direkt in der Online-/Offline-Spielerliste erweitert; blockierte Whispers werden still verworfen.

### Multiplayer & Handel
- Spieler koennen nun direkt miteinander handeln (Credits, Fracht, unbestueckte Ausruestung & Verbrauchsgueter). Handelsanfragen koennen jederzeit auch im Flug fuer jede bekannte Station im Universum gestellt und bestaetigt werden. Im neuen Stations-Handelsraum lassen sich bestaetigte Verabredungen inkl. Partnerstatus abarbeiten sowie Spontanhandel mit angedockten Piloten (in der gleichen Gruppe per Direktstart) ueber einen sicheren Two-Phase-Commit mit Lock-Reset und Sicherheitsfrist abschliessen.

### Multiplayer & Sicherheit
- Server-Admins koennen Stoerer jetzt per /kick und /ban (dauerhaft auf Account-UUID) entfernen sowie Sperren ueber /bans und /unban verwalten. Zusaetzlich protokolliert der Server Moderationsaktionen und Auffaelligkeiten automatisch in einer Logdatei (einsehbar per /modlog und /anomalies).

## v0.5.2 – 2026-12-20 (Update 115)

Protokoll-Version: `17`

### Editor & World
- Neue Charaktere starten nun abhaengig vom aktiven Mod angedockt auf der konfigurierten Start-Station (oder per Zufall auf einer intakten Station im Startsystem). Im System- und Universums-Editor lassen sich Spawn-System und Start-Stationen direkt festlegen und sind deutlich hervorgehoben.

## v0.5.1 – 2026-12-20 (Updates 113–114)

Protokoll-Version: `17`

### Tooling & Release
- Interne Release- und Changelog-Pipeline korrigiert: Abgeschlossene Versionen werden sauber im Changelog getrennt und archiviert, sodass neue Release-Notes nur noch aktuelle Änderungen enthalten.

### UI & Bugfix
- Veraltete Geheimdaten-Kaeufe entfernt (einheitliches Lexikon-/Info-Card-System); entdeckte Sprungloecher erscheinen jetzt auf System- und Universumskarte und Missionsrouten fuehren auch ueber mehrstufige Sprungloch-Verbindungen (z. B. Honshu -> Sigma-7 -> Sigma-13).
- Neues Playthrough-System im Hauptmenue: Eigene Spielstaende mit Mod-Auswahl erstellen, verwalten und gemeinsam im Koop spielen; bei Freunden besuchte Playthroughs werden ausgegraut in der Uebersicht angezeigt.
- Neues Missions-Logbuch [F5] mit Liste, Filtern (Offen/Abgeschlossen/Gescheitert/Typ), aktueller Aufgabe inkl. optionaler Ziele und Verlauf ([✓]/[✗]); aufgeraeumte Benachrichtigungen mit goldenem Logbuch-Punkt und sauberer Comm-Warteschlange beim Andocken.
- Die GMG-Origins-Kampagne startet bei einem neuen Playthrough jetzt automatisch (erster Auftrag: Andocken auf Yukawa) und schaltet Folgemissionen nahtlos frei; die Honshu-Aufklaerer in Sigma-13 bleiben waehrend des Scans sichtbar und Missions-Dateien trennen Basisspiel und Mods sauber.
- Startfehler nach der Benachrichtigungs-Bereinigung behoben.
- Karten-Inspektor bereinigt und Detailanzeige fuer Sprungloecher ergaenzt.

## v0.5.0 – 2026-12-20 (Updates 95–112)

Protokoll-Version: `15`

### Dev-Tools & UI
- Optionale Developer Options im Einstellungsmenü schalten Reputation-Slider im Piloten-Profil und Test-Befehle frei.

### Kampf, KI & HUD
- Stationen und Fraktions-Objekte zeigen im HUD jetzt ihre echte Gesinnungsfarbe (grün/weiß/rot); Auto-Türme schießen nicht mehr auf verbündete Piraten, werden erst im aktiven Gefecht aktiv und unterstützen angegriffene Verbündete inkl. Gefechtsmusik.

### Gameplay, UI & Audio
- Handelsrouten werden erst in Sensorreichweite eines Tores auf der Karte aufgedeckt und docken präziser an; Mobile Stationen erscheinen nur in Sensorreichweite und können eigene Jäger starten; neue 360°-Turmansicht mit [H]; sanfterer Reputationsverlust sowie weiches Ein-/Ausfaden der Danger-Musik.

### Kamera, Kampf & UI
- Mobile Stationen erscheinen in der Kontaktliste nur in Sensorreichweite, bleiben auf der Karte nach Entdeckung aber dauerhaft sichtbar; neuer Kamera-Zoom mit Bild auf/ab in Flug- und Turmansicht [H] inkl. schiffsgrößenabhängigem Abstand und normalem Zielkreuz; globaler Rufverlust-Faktor in den Dev-Optionen; verbündete Stationen feuern keine Raketen/Minen mehr auf Spieler.

### Missionen, Quests & Kamera
- Offene Nebenmissionen und Quests bleiben nach dem Ausloggen erhalten und werden beim erneuten Login inklusive HUD-Wegpunkt fortgesetzt; neues modbares System für mehrstufige Quest-Reihen über data/quests/*.json; die Verfolgerkamera sitzt näher hinter dem Schiff (skaliert mit der Schiffsgröße) und bietet [Pos1] zum Zurücksetzen sowie einen Default-Zoom-Regler in den Visuals-Optionen (bei aktiven Dev-Options).

### Allgemein
- Neues In-Flight Comm-Fenster mit Charakter-Portrait, animiertem Funk-Filter und Funk-Audio für Startfreigaben, Warnungen, Stationsalarme sowie Story- und Nebenmissions-Meldungen, ohne den Spielfluss im Multiplayer zu unterbrechen.
- Stationen senden nach dem Anflug jetzt per Funk eine Andock-Bestätigung oder -Verweigerung (inkl. Abbruch bei feindlicher Gesinnung); eigene Charakter-Portraits aus assets/images/portraits/ werden automatisch nach Fraktion und Rolle geladen.

### Gameplay & Editor
- Sprungloecher funktionieren nun vollstaendig im Spiel (inkl. Anflug, Autopilot, Kontakte und Spezialtypen wie zyklisch, instabil oder unberechenbar). Zusaetzlich steht im Creator nun ein eigener Universums-Editor zum Anlegen, Verschieben und Verbinden von Sternensystemen zur Verfuegung.

### Fix
- Gegner in Missionen, Nebenmissionen und Quests sind jetzt unabhaengig von der Fraktions-Reputation immer feindlich, bleiben an ihrem Missionswegpunkt statt Patrouillen zu verfolgen und setzen wieder zuverlaessig ihre Energiewaffen und Geschuetztuerme ein.

### Engine & Datenmodell
- Technisches Fundament fuer nicht-lineare Koop-Missionen und mehrschichtige dynamische Lore-Eintraege integriert (synchronisierter Weltzustand, gemeinsame Bedingungslogik und modfaehige Missions-/Info-Daten).
- Headless-Validierungstest fuer World-State und Missionsdaten stabilisiert.

### Gameplay & Narrative
- Neues Gruppen-Lexikon [F10] mit mehrschichtigen Lore-Eintraegen (Layered Lore), automatischen Querverweisen ueber gemeinsame Tags, ungelesen-Markierungen, nicht-blockierenden Koop-Benachrichtigungen sowie Freischaltungen durch Stations-Andocken, Barmann-Gespraeche, Scans und verknuepfte Info-Cards.
- Stabilitaets-Fix fuer Headless-Tests und WorldState-Auswertung.
- Syntax-Fix fuer Barmann-Geruechte auf dem Server.

### Missionen
- Erster Teil der neuen Missions-Engine: Nicht-lineare JSON-Missionen mit echten Spielwelt-Triggern (Anflugzonen, Scannen, Andocken, Ziele zerstoeren, Timer), If/Else-Verzweigungen, Lexikon-Freischaltungen, Koop-Synchronisation (inkl. Late-Join), Speichern/Laden sowie kompakter Missionsziel-Anzeige im HUD.
- Fehlerbereinigung beim automatisierten Missions-Testlauf.
- Veraltete Test-Missionen werden entfernt und generische Stations-Auftraege vollstaendig in das neue Editor-Missionssystem ueberfuehrt.
- Die alten Test- und Start-Missionen (u. a. Sektor-Sicherung) wurden entfernt; ein neues Spiel startet nun sauber ohne Alt-Mission.
- Standard-Auftraege fuer das Stations-Auftragsbrett koennen jetzt direkt im Missionseditor erstellt, bearbeitet und ueberall im Universum verwendet werden.
- Alle generischen Stations-Auftraege liegen jetzt als bearbeitbare Standard-Missionen im Missionseditor vor und koennen beliebig angepasst oder erweitert werden.
- Startfehler beim Laden des Server-Skripts behoben.

### Gameplay
- Missionen koennen nun zeitlich geordnete Funksprueche und Sprachzeilen im Flug abspielen, lokale 2D-Terminals beim Andocken anzeigen, 3D-Sequenzen mit Gruppen-Bereitschafts-Check starten, gemeinsame Koop-Entscheidungen mit Abstimmung treffen und phasenabhaengige Missionsmusik einspielen.
- Verbesserte Stabilitaet bei Timern fuer Koop-Entscheidungen und 3D-Bereitschafts-Checks.

### Editor
- Der Game-Editor bietet jetzt einen visuellen, Node-basierten Missionseditor mit Inspektor fuer Cues, Trigger und Texte sowie automatischem Layout fuer nicht-lineare Koop-Missionen.
- Fehler beim Auswaehlen von Missions-Nodes mit Info-Fragment-Cues im Editor behoben.
- Der Game-Editor bietet jetzt einen eigenen Info-Object-Editor inkl. Info-Card- und Stations-Verknuepfungshilfe, einen automatischen Validator mit Klick-Fokus auf Fehlerquellen sowie einen isolierten Dry-Run-Simulator zum schrittweisen Testen von Verzweigungsmissionen.

### Editor & World
- Regionen koennen nun eigene Preis-Grundwerte sowie Standard-Piraten und Standard-Lawfuls definieren, die automatisch in Handel und Auftraege einfliessen.
- Neuer visueller Fraktions-Editor mit Nodes, Gruppen-Bubbles und automatischer Berechnung von Fraktions-Beziehungen.
- Regionen lassen sich nun direkt im Universums-Editor anlegen, farblich markieren und mit Preis-Grundwerten sowie Standard-Piraten/-Lawfuls konfigurieren.
- Der Content-Editor skaliert nun sauber innerhalb der Fenstergrenzen (inkl. einstellbarem UI-Zoom) und enthaelt den neuen Tab 'Fraktionen (Graph)'.

### Editor & Weltbau
- Sternensysteme unterstuetzen jetzt mehrere Sonnen, und das Loeschen von Basisspiel-Eintraegen in Mods bleibt dauerhaft erhalten.
- System- und Universums-Editor zeigen ein deutlicheres Raster, unterstuetzen mehrere Sonnen, platzieren Objekte auf Hoehe 0, benennen Tradelanes automatisch nach nahen Planeten/Toren/Stationen und loeschen bzw. benennen Eintraege in Mods ohne ungewollte Kopien um.

### Story & Missions-System
- Story-Missionen (inkl. Origins of GMG beim Andocken auf Yukawa und Folge-Kapitel) starten nun automatisch beim passenden Ereignis; Sprungtore und Sprungloecher funktionieren jetzt korrekt als Missions-Wegpunkte, Zonen- und Spawn-Anker ohne Validator-Fehler.

## v0.2.1 – 2026-12-16 (Updates 82–94)

Protokoll-Version: `6`

### HUD & Zielerfassung
- **Präzisere Zielauswahl:** Weit entfernte Schiffe und Objekte haben nun eine distanzabhängig schrumpfende Klick-Hitbox statt einer pauschalen 48-px-Fläche.
- **Vorhaltepunkt nur in Waffenreichweite:** Der Lead-Indikator (Zielkreuz) und Aim-Assist werden nur noch innerhalb der Feuerreichweite der aktiven Primärwaffe mit der größten Reichweite angezeigt.

### Handelsrouten & Audio
- **Volle Handelsrouten-Geschwindigkeit:** Schiffe erreichen in Handelsrouten nun volle `950 m/s` (vorher durch das Physik-Limit bei ~509 m/s gedeckelt).
- **Sanftes Ein- und Ausgleiten:** Kein Zucken mehr beim Eintritt in die Handelsroute sowie sanfteres Hochbeschleunigen und Ausbremsen am Ende bzw. beim Verlassen.
- **Eigene Tradelane-Sounds:** Handelsrouten nutzen eigene Ramp-Up-, Loop- und Ramp-Down-Sounds statt des normalen Reiseflug-Sounds.
- **Keine Audio-Aussetzer mehr:** Triebwerks- und Reiseflug-Loops laufen nahtlos ohne Pausen oder Knackser am Loop-Übergang.
- **Klarerer Reiseflug-Sound:** Im Reiseflug und in Handelsrouten wird das normale Triebwerksgeräusch sanft abgesenkt.

### Audio & Content-Editor
- **Individuelle Modul-Sounds:** Triebwerks-, Boost-, Reiseflug-, Schild- und Traktorstrahl-Sounds gehören nun direkt zu den jeweiligen Ausrüstungsmodulen und wechseln live beim Umbau.
- **Content-Editor:** Sound-Auswahl mit direktem Vorhör-Button (`>`) im Equipment-Tab; veraltete Schiffs-Sound-Option entfernt.

### Engine & Stabilität
- **Stabilere Client- & Server-Skripte:** Interne Skript-Warnungen und verwaiste UI-Variablen wurden vollständig bereinigt.

### Mobile Stationen
- **Aktive Mobile Stations:** Mobile Stationen patrouillieren nun tatsächlich entlang ihrer Routen durch das System und lassen sich anwählen, anfliegen und andocken.
- **Geheimdaten auf der Systemkarte:** Mobile Stationen erscheinen mit Live-Position auf der 2D-Systemkarte; ihre Wegpunkt-Route wird erst nach Geheimnis-Aufdeckung (Stufe 3) sichtbar und im 3D-Raum nicht mehr eingeblendet.

### KI, Fraktionen & Co-op
- **Fraktionsbeitritt:** Spieler können NPC-Fraktionen beitreten (`/joinfaction <fraktion>`) und sie wieder verlassen (`/leavefaction`). Angriffe auf nicht-verfeindete Fraktionen führen zu Verwarnung, Rausschmiss, Reputationsverlust und temporärem bzw. dauerhaftem Ban.
- **Freelancer-ähnliche Patrouillen-Reputation:** Einzelne Abschüsse kippen eine Fraktion nicht mehr sofort auf feindlich, sondern senken die Reputation moderat und bauen über Zeit abklingenden Heat auf.

### Mobile Stationen, Hangar & KI-Kampf
- **Flüssiges HUD & echte Fraktionsfarbe:** Mobile Stationen werden im HUD wie echte Schiffe verfolgt (kein Ruckeln des Zielkastens mehr), färben sich bei Feindschaft rot und verweigern feindlichen Spielern das Andocken.
- **Weiche Kurven & sicheres Abdocken:** Mobile Stationen fliegen weite, natürliche Kurvenbögen an Wegpunkten; beim Abdocken startet das Schiff an der aktuellen Position seitlich neben der Station.
- **Kein Hangar-Kasten im Weltraum:** Der 3D-Hangar läuft jetzt in einem vollständig isolierten Vorschaufenster, und angedockte Spieler sind im 3D-Weltraum unsichtbar.
- **Taktischeres Fraktionsverhalten:** 1–2 Streifschüsse auf Neutrale/Verbündete lösen zunächst eine Funk-Warnung aus; ab dem 3. Treffer schalten Einheiten im HUD sofort auf rot, rufen Verstärkung im 4,5-km-Umkreis und mobile Stationen starten Begleitjäger.
- **Faires Co-op-Reputationsmodell:** Nur Mitspieler im 4-km-Kampfumkreis werden lokal miteskaliert und erhalten 50 % Assist-Reputation, statt die gesamte Gruppe systemweit zu bestrafen.

### Tooling & Release
- **Aktuelle Release-Notes & Changelog-Seite:** Änderungen werden jetzt automatisch pro Update erfasst und für GitHub Releases, GitHub Pages (`docs/changelog.md`) und itch.io aufbereitet.

## v0.2.0 – 2026-12-14 (Updates 68–75)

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
