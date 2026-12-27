# F-Lancer Release- & Deploy-Pipeline

Nachschlagewerk für den vollständigen Build-, Changelog-, Release- und Dokumentations-Workflow von **F-Lancer Co-op**.

## Architektur & Beteiligte Komponenten

| Komponente | Ort / Ziel | Aufgabe |
| :--- | :--- | :--- |
| **Quellcode (privat)** | `chemengine/f-lancer` (`main`) | Entwicklung, Git-Historie, Godot-Projekt, Build-, Changelog- & Publish-Skripte |
| **Versionsquelle** | `shared/network_config.gd` | Zentrale `APP_VERSION` und `PROTOCOL_VERSION` für Client, Server und alle Skripte |
| **Export-Presets** | `export_presets.cfg` | Presets: `Windows Desktop`, `Linux Desktop`, `Linux Dedicated Server` (Creator ist im Client integriert) |
| **Changelog-Quelle** | `tools/changelog_data.json` + `tools/record_changelog.py` | Pflegt Updates pro ID (`add` / `release` / `render`), erzeugt `CHANGELOG.md`, `docs/changelog.md`, `RELEASE_NOTES.md` und archiviert abgeschlossene Releases nach `release_notes/RELEASE_NOTES_v<VERSION>.md` |
| **Projekt-Index** | `tools/update_project_index.sh` + `tools/index_summaries.json` | Erzeugt `PROJECT_INDEX.md` inkl. Funktions-Index (ohne `backups/`, `builds/`, `dist/`, `release_notes/`) |
| **Lokaler Build** | `tools/build_release.sh` | Exportiert Clients (Win/Linux) & Dedicated Server (Linux) nach `builds/`, erzeugt `.itch.toml`, Start-Skripte, Archive und `SHA256SUMS.txt` in `dist/` |
| **Website & Releases (öffentlich)** | `chemengine/f-lancer-pilot` | Spiegelt `docs/`, `mkdocs.yml`, `CHANGELOG.md`, `.github/ISSUE_TEMPLATE/` und `tools/pilot_pages.yml` (als `.github/workflows/pages.yml`); GitHub Actions baut GitHub Pages (`[https://chemengine.github.io/f-lancer-pilot/](https://chemengine.github.io/f-lancer-pilot/)`) |
| **Spieler-Frontend** | itch.io (`c-engine/f-lancer`) | Verteilt Windows- (`:windows`) und Linux-Clients (`:linux`) per `butler` inkl. Delta-Updates |

---

## Changelog- & Release-Notes-Ablauf

1. **Während der Entwicklung:** Jedes Update-Skript trägt seine Änderungen via `python3 tools/record_changelog.py add ...` als `unreleased` in `tools/changelog_data.json` ein. Dabei werden aktualisiert:
   - `CHANGELOG.md` (Abschnitt `[Unreleased]`, technische Dev- + User-Notizen)
   - `RELEASE_NOTES.md` (Entwurf der spielerrelevanten Änderungen für das nächste Release)
   - `docs/changelog.md` (Spieler-Historie für MkDocs / GitHub Pages)
2. **Beim Release (`record_changelog.py release --version <VERSION>`):**
   - Alle offenen (`unreleased`) Einträge werden fest der Version `<VERSION>` zugeordnet.
   - Die finalen Release-Notes werden nach `release_notes/RELEASE_NOTES_v<VERSION>.md` archiviert.
   - `CHANGELOG.md` und `docs/changelog.md` führen die Version unter `v<VERSION>` (kein `[Unreleased]`-Rest mehr).
   - `RELEASE_NOTES.md` wird automatisch geleert und steht sauber für das nächste Update bereit.
   - `tools/publish_pilot.sh` ruft diesen Schritt im Modus `all` und `release` standardmäßig automatisch auf (abschaltbar über `CUT_RELEASE=0`) und verwendet `release_notes/RELEASE_NOTES_v<VERSION>.md` für GitHub Release und die Zwischenablage (itch.io Devlog).

---

## Standard-Workflow für ein neues Release

Alle Befehle werden im Projekt-Hauptordner (neben `project.godot`) ausgeführt.

### 1. Version festlegen & Projekt-Index prüfen

In `shared/network_config.gd` die neue Release-Version setzen (`PROTOCOL_VERSION` wird bereits bei RPC-Änderungen in `shared/net_sync.gd` erhöht):

```gdscript
const APP_VERSION: String = "0.6.0"
const PROTOCOL_VERSION: int = 15
```

Projekt-Index und Changelog-Entwurf kurz prüfen:

```bash
bash tools/update_project_index.sh
python3 tools/record_changelog.py render
```

Mit folgendem command wird optional manuell die version erhöht (idR nicht nötig):
```bash
python3 tools/record_changelog.py bump
```

### 2. Exportieren & Paketieren

```bash
./tools/build_release.sh all
```

Einzelziele bei Bedarf:

```bash
./tools/build_release.sh windows   # -> builds/client-windows & dist/*-windows.zip
./tools/build_release.sh linux     # -> builds/client-linux & dist/*-linux.tar.gz
./tools/build_release.sh server    # -> builds/server-linux & dist/*-server-linux.tar.gz
```

Erzeugte Ausgaben:
- `builds/client-windows/` (`F-Lancer.exe`, `.pck`, `.itch.toml`, `README_PLAYTEST.txt`, `start_dedicated_server.bat`)
- `builds/client-linux/` (`F-Lancer.x86_64`, `.pck`, `.itch.toml`, `README_PLAYTEST.txt`)
- `builds/server-linux/` (`F-Lancer-Server.x86_64`, `.pck`, `start_server.sh`)
- `dist/F-Lancer-v<VERSION>-*.{zip,tar.gz}` und `dist/SHA256SUMS.txt`

### 3. Export lokal gegentesten (empfohlen vor Publish)

Terminal 1 (Server):

```bash
./builds/server-linux/start_server.sh
```

Terminal 2 (Client):

```bash
./builds/client-linux/F-Lancer.x86_64
```

Prüfen: `[Server] Version: <VERSION>` ohne Fehler, Login, Hauptmenü/Optionen, Abdocken und die neuen Features des Releases.

### 4. Veröffentlichen (Changelog-Abschluss + GitHub Pages + GitHub Releases + itch.io)

```bash
./tools/publish_pilot.sh all
```

Ablauf im Detail:
1. **Changelog-Abschluss:** Führt automatisch `python3 tools/record_changelog.py release --version <VERSION>` aus -> ordnet alle offenen Updates `<VERSION>` zu, erstellt `release_notes/RELEASE_NOTES_v<VERSION>.md`, aktualisiert `CHANGELOG.md` & `docs/changelog.md` und leert `RELEASE_NOTES.md`.
2. **`docs`:** Aktualisiert Versionsnummer und Download-Links in `docs/index.md`, spiegelt `docs/`, `mkdocs.yml`, `CHANGELOG.md`, `.github/ISSUE_TEMPLATE/` und `tools/pilot_pages.yml` (als `.github/workflows/pages.yml`) nach `chemengine/f-lancer-pilot` (`main`). GitHub Actions baut daraus GitHub Pages.
3. **`release`:** Lädt die Archive + `SHA256SUMS.txt` als Pre-Release `v<VERSION>` mit den Notes aus `release_notes/RELEASE_NOTES_v<VERSION>.md` nach `chemengine/f-lancer-pilot` hoch.
4. **`itch`:** Validiert und pusht `builds/client-windows` (`:windows`) und `builds/client-linux` (`:linux`) per `butler` nach `c-engine/f-lancer` und kopiert `release_notes/RELEASE_NOTES_v<VERSION>.md` in die Zwischenablage.

Einzelmodi bei Bedarf:

```bash
./tools/publish_pilot.sh docs      # nur Website / GitHub Pages aktualisieren (schliesst kein Release ab)
./tools/publish_pilot.sh release   # Release abschliessen & GitHub Release hochladen
./tools/publish_pilot.sh itch      # nur itch.io Channels via butler pushen
```

### 5. Stand im privaten Code-Repo sichern & Devlog posten

Alle durch Release und Publish aktualisierten Dateien (`shared/network_config.gd`, `tools/changelog_data.json`, `CHANGELOG.md`, `RELEASE_NOTES.md`, `release_notes/`, `docs/index.md`, `docs/changelog.md`, `PROJECT_INDEX.md`) committen:

```bash
git status
git add -A
git commit -m "Release v0.5.7"
git push
```

Anschließend den in die Zwischenablage kopierten Text aus `release_notes/RELEASE_NOTES_v<VERSION>.md` als Devlog im itch.io-Dashboard (`[https://itch.io/dashboard](https://itch.io/dashboard)`) einfügen.

---

## Optionale Umgebungsvariablen

| Variable | Standardwert | Verwendung |
| :--- | :--- | :--- |
| `GODOT_BIN` | `godot` | Abweichender Pfad zur Godot-Executable beim Bauen |
| `PILOT_REPO` | `chemengine/f-lancer-pilot` | Öffentliches Ziel-Repo für Pages und GitHub Releases |
| `ITCH_TARGET` | `c-engine/f-lancer` | Zielprojekt auf itch.io (`user/projekt`) |
| `ITCH_PUSH_SERVER` | `0` | Auf `1` setzen, um zusätzlich `builds/server-linux` nach `:dedicated-server` auf itch.io zu pushen |
| `CUT_RELEASE` | `auto` | `auto` schließt bei `all`/`release` offene Updates für `APP_VERSION` ab; `0` = nur rendern; `1` = immer abschließen |
| `RELEASE_NOTES_FILE` | _(automatisch)_ | Überschreibt die verwendete Release-Notes-Datei (Standard: `release_notes/RELEASE_NOTES_v<VERSION>.md`, Fallback: `RELEASE_NOTES.md`) |

Beispiel:

```bash
ITCH_PUSH_SERVER=1 ./tools/publish_pilot.sh all
```

---

## Voraussetzungen auf einem neuen Entwicklungsrechner (Arch Linux)

```bash
# Pakete
sudo pacman -S godot zip github-cli python

# GitHub CLI anmelden
gh auth login

# butler (itch.io CLI) installieren & anmelden
mkdir -p ~/.local/bin
curl -L -o /tmp/butler.zip [https://broth.itch.zone/butler/linux-amd64/LATEST/archive/default](https://broth.itch.zone/butler/linux-amd64/LATEST/archive/default)
python3 -c "import zipfile; zipfile.ZipFile('/tmp/butler.zip').extractall('$HOME/.local/bin')"
chmod +x ~/.local/bin/butler && rm -f /tmp/butler.zip
butler login
```

Zusätzlich in Godot unter **Editor → Exportvorlagen verwalten** die zur Godot-Version passenden Export-Templates laden.

---

## Voraussetzungen auf einem neuen Entwicklungsrechner (Windows / Git Bash)

Für die `.sh`-Skripte wird **Git Bash** (Teil von *Git for Windows*) verwendet; Paketinstallationen erfolgen vorab in **PowerShell**.

### 1. Basis-Pakete & Windows-Einstellungen (PowerShell)

```powershell
winget install --id GitHub.cli
winget install --id Python.Python.3.12
winget install --id GnuWin32.Zip
```

Danach zwei Windows-Einstellungen anpassen und alle offenen Terminals neu starten:

1. **App-Ausführungsaliase deaktivieren:** Unter *Windows-Einstellungen → Apps → Erweiterte App-Einstellungen → App-Ausführungsaliase* die Microsoft-Store-Einträge für `python.exe` und `python3.exe` abschalten.
2. **`zip` zum `PATH` hinzufügen:** Unter *Umgebungsvariablen für dieses Konto bearbeiten → Benutzervariablen → Path → Neu* den Pfad `C:\Program Files (x86)\GnuWin32\bin` eintragen (`tar` und `sha256sum` bringt Git Bash bereits mit).

### 2. Godot ablegen & Exportvorlagen laden

Beide Dateien der passenden Godot-Version (`Godot_v<VERSION>-stable_win64.exe` und `Godot_v<VERSION>-stable_win64_console.exe`) in einen festen Ordner ohne Leerzeichen legen, z. B. `C:\Tools\Godot\`.

Anschließend Godot einmalig öffnen und unter **Editor → Exportvorlagen verwalten** die passenden Export-Templates laden.

### 3. Git Bash einrichten (Git, `python3`-Wrapper, `butler`, `GODOT_BIN`)

Alle folgenden Befehle in **Git Bash** ausführen:

```bash
# Zeilenenden auf LF halten, GitHub anmelden und Repo klonen
git config --global core.autocrlf input
gh auth login
gh repo clone chemengine/f-lancer

# python3-Wrapper anlegen (Windows legt standardmäßig nur 'python' an)
mkdir -p ~/.local/bin
printf '#!/usr/bin/env bash\nexec python "$@"\n' > ~/.local/bin/python3
chmod +x ~/.local/bin/python3

# butler (itch.io CLI, Windows-Build) herunterladen, mit relativen Pfaden entpacken & anmelden
cd ~/.local/bin
curl -L -o butler.zip https://broth.itch.zone/butler/windows-amd64/LATEST/archive/default
python -c "import zipfile; zipfile.ZipFile('butler.zip').extractall('.')"
rm -f butler.zip
./butler.exe login
./butler.exe status c-engine/f-lancer

# PATH und GODOT_BIN dauerhaft in ~/.bashrc eintragen und über ~/.bash_profile laden
grep -qxF 'export PATH="$HOME/.local/bin:$PATH"' ~/.bashrc 2>/dev/null || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
echo 'export GODOT_BIN="/c/Tools/Godot/Godot_v4.8-stable_win64_console.exe"' >> ~/.bashrc
grep -qxF 'test -f ~/.bashrc && . ~/.bashrc' ~/.bash_profile 2>/dev/null || echo 'test -f ~/.bashrc && . ~/.bashrc' >> ~/.bash_profile
source ~/.bash_profile
```

*(Pfad bei `GODOT_BIN` bei einem Godot-Update entsprechend anpassen.)*

### 4. Prüf-Befehle & Windows-Abweichungen

```bash
# Einrichtung prüfen (in Git Bash)
which python3 zip butler
"$GODOT_BIN" --version

# Git for Windows aktualisieren
git update-git-for-windows
```

* **Lokaler Test:** Statt `./builds/server-linux/start_server.sh` lokal `builds/client-windows/start_dedicated_server.bat` und `builds/client-windows/F-Lancer.exe` nutzen.
* **Hängende Test-Server beenden (PowerShell/CMD):** `taskkill /IM Godot*.exe /F` (ersetzt `pkill`).
* **Hinweise zu Linux-Releases & Zwischenablage:** Unter NTFS erstellte `.tar.gz`-Archive behalten Linux-Executable-Bits (`+x`) ggf. nicht zuverlässig; für `publish_pilot.sh` wird unter Windows statt `wl-copy`/`xclip` das eingebaute `clip.exe` benötigt.
---

## Nützliche Prüf- und Wartungsbefehle

```bash
# Offene Updates manuell einer Version zuordnen & Release-Notes archivieren
python3 tools/record_changelog.py release --version 0.6.0

# Changelog-Dateien ohne Versionsschnitt neu erzeugen
python3 tools/record_changelog.py render

# Projekt-Index & Asset-Audit aktualisieren
bash tools/update_project_index.sh
python3 tools/audit_assets.py

# Status der Channels auf itch.io prüfen
butler status c-engine/f-lancer

# Releases im öffentlichen Repo auflisten
gh release list --repo chemengine/f-lancer-pilot

# Fehlerhaftes Release inkl. Tag wieder löschen
gh release delete v0.6.0 --repo chemengine/f-lancer-pilot --cleanup-tag -y

# Laufende lokale Test-Server beenden
pkill -f "godot.*--server" || true
```
