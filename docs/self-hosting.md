# Server selbst hosten

## Variante A: Schnellstart über den Client (Host Co-op)
Im Login-Fenster **Host Co-op** klicken. Der Client startet automatisch einen lokalen Headless-Server auf UDP-Port `7777`.

- **Ohne Router-Konfiguration (empfohlen für Freunde):** Alle Mitspieler treten einem gemeinsamen **Tailscale**- oder **ZeroTier**-Netzwerk bei und nutzen die VPN-IP des Hosts.
- **Über das Internet:** Im Router **UDP Port 7777** an die lokale IP des Host-PCs weiterleiten und die öffentliche IP weitergeben.

## Variante B: Dedizierter Linux-Server

1. `F-Lancer-v<version>-server-linux.tar.gz` auf den Server kopieren und entpacken.
2. Starten:
   ```bash
   ./start_server.sh --server-password=DEIN_PASSWORT
   ```
3. Optionales Flag `--no-pvp` deaktiviert Spieler-gegen-Spieler-Schaden.

### Beispiel `systemd`-Service
```ini
[Unit]
Description=F-Lancer Co-op Dedicated Server
After=network.target

[Service]
Type=simple
WorkingDirectory=/opt/flancer-server
ExecStart=/opt/flancer-server/F-Lancer-Server.x86_64 --headless -- --server --server-password=DEIN_PASSWORT
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### Spielstände & Backups
Der Server speichert Accounts, Charaktere und Weltzustand im Godot-User-Verzeichnis (`~/.local/share/godot/app_userdata/<Projektname>/saves/` bzw. unter Windows `%APPDATA%\Godot\app_userdata\<Projektname>\saves\`). Vor einem Server-Update diesen Ordner sichern.

### Firewall
Nur **UDP 7777** (eingehend) muss freigegeben sein.
