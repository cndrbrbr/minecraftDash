# BlueMap für den Schulcampus

Webkarte der Welt `schulcampus` auf dem Lobby-Server, erreichbar unter
<https://karte-campus.meckminecraft.de/> (Eintrag in `homepage/welt-ansicht.html`, Proxy im `Caddyfile`).

## Einrichten (einmalig, auf dem Lobby-Server)

1. **Plugin**: aktuelle `BlueMap-*-spigot.jar` (https://bluemap.bluecolored.de/) nach `plugins/` des Lobby-Servers legen, Server neu starten.
2. **core.conf**: in `plugins/BlueMap/core.conf` `accept-download: true` setzen (BlueMap lädt die Minecraft-Texturen).
3. **webserver.conf**: `port: 8100` (Standard). Der Port wird nicht nach außen freigegeben, Caddy erreicht ihn intern als `lobby:8100`.
4. **Karten**: in `plugins/BlueMap/maps/` alle automatisch angelegten Karten löschen (Lobby, Nether usw.) und `maps/schulcampus.conf` aus diesem Ordner hineinlegen.
5. In der Konsole `bluemap reload`, danach rendert BlueMap die Welt (`bluemap` zeigt den Fortschritt).

## Erreichbar machen

1. **DNS**: A-Record `karte-campus.meckminecraft.de` → gleiche IP wie `meckminecraft.de` (entfällt bei Wildcard-Eintrag).
2. **Caddy**: Block ist im `Caddyfile` schon drin; Caddy neu laden:
   `docker compose -f docker-compose.yml -f compose.caddy.yml -f compose.homepage.yml restart caddy`
   Achtung: `setup.sh` überschreibt das Caddyfile – dann den Block wieder ergänzen.
3. Caddy und der `lobby`-Container müssen im selben Docker-Netz sein (wie schon bei `mc2` für Inigresso).
