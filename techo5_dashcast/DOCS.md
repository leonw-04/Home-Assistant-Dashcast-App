# TECHO5 Dashcast – Dokumentation

Diese App betreibt den offiziellen Dashcast-Server direkt in Home Assistant OS. Sie ist für TECHO5-Geräte wie den Echo Show 8 gedacht.

## 1. Eigenen Home-Assistant-Benutzer anlegen

Dashcast öffnet dein Dashboard mit den Rechten des Home-Assistant-Benutzers, zu dem der Zugriffstoken gehört.

1. Öffne **Einstellungen → Personen → Benutzer**.
2. Lege beispielsweise den Benutzer `dashcast` an.
3. Deaktiviere **Administrator**.
4. Melde dich einmal mit diesem Benutzer an.
5. Öffne das Benutzerprofil und gehe zu **Sicherheit → Langlebige Zugriffstoken**.
6. Erstelle einen Token und kopiere ihn. Home Assistant zeigt ihn nur einmal an.

Verwende keinen Administrator-Token. Dashcast ist für die Anzeige von Dashboards vorgesehen, nicht für eine administrative Browsersitzung.

## 2. App konfigurieren

Öffne **Einstellungen → Apps → TECHO5 Dashcast → Konfiguration**.

| Option | Wert |
|---|---|
| Home-Assistant-Adresse | Normalerweise `http://homeassistant:8123` aus dem App-Netzwerk |
| Home-Assistant-Token | Token des zuvor angelegten Benutzers ohne Administratorrechte |
| Dashcast-Schlüssel | Zufälliges Geheimnis mit mindestens 16 Zeichen |
| Zusätzliche Webseiten | Optional; leer lassen, wenn keine eigenen Webseiten angezeigt werden sollen |
| Dashboard bereithalten | Standard: `5m` |
| Anzahl vorbereiteter Dashboards | Standard: `4`; an die Zahl der Bildschirme anpassen |

Erzeuge einen sicheren Dashcast-Schlüssel auf einem Rechner mit OpenSSL:

```sh
openssl rand -base64 24
```

Trage den erzeugten Wert bei **Dashcast-Schlüssel** ein. Auf jedem TECHO5-Gerät, das sich mit diesem Server verbindet, muss derselbe Schlüssel eingetragen werden.

Die Standardadresse `http://homeassistant:8123` verwendet den internen Home-Assistant-Hostnamen im Supervisor-Netzwerk. Falls Dashcast Home Assistant damit nicht erreicht, verwende stattdessen die LAN-IP deiner Home-Assistant-VM, beispielsweise `http://192.168.1.10:8123`.

Speichere die Einstellungen und starte die App beziehungsweise starte sie neu.

## 3. Echo Show 8 verbinden

Der Echo Show und die Home-Assistant-App müssen sich gegenseitig im Heimnetz erreichen können.

1. Ermittle die LAN-IP deiner Home-Assistant-VM.
2. Öffne die TECHO5-Einrichtungsseite des Echo Show.
3. Öffne den Reiter **Screen**.
4. Trage unter **Dashboard server** die LAN-Adresse der Home-Assistant-VM mit Port ein, beispielsweise `192.168.1.10:9555`.
5. Trage denselben Dashcast-Schlüssel ein, den du in der App konfiguriert hast.
6. Speichere. Die Einrichtungsseite sollte anzeigen, ob die Verbindung erfolgreich war.

Auf dem Echo Show wird die LAN-IP der Home-Assistant-VM verwendet – nicht der interne Hostname `homeassistant`.

## 4. Dashboard auswählen

In Home Assistant:

1. Öffne **Einstellungen → Geräte & Dienste → Geräte**.
2. Wähle dein TECHO5-Echo-Show-8-Gerät aus.
3. Stelle im Bereich **Konfiguration** den Punkt **Dashboard** auf **Streamed**.
4. Wähle unter **Dashboard to show** das gewünschte Dashboard aus.
5. Aktiviere optional **Dashboard when idle**, damit das Dashboard anstelle der Uhr angezeigt wird.

Auf einem Echo Show öffnest du das Dashboard, indem du vom linken Rand der Uhranzeige nach innen wischst.

## 5. Netzwerk und Sicherheit

- Halte TCP-Port **9555** ausschließlich in deinem vertrauenswürdigen Heimnetz erreichbar.
- Richte keine Portfreigabe für TCP 9555 am Router ein.
- Verwende einen eigenen Home-Assistant-Benutzer ohne Administratorrechte.
- Behandle den Home-Assistant-Token und den Dashcast-Schlüssel wie Passwörter.
- Jeder im Netzwerk, der den Server erreichen und den Schlüssel kennt, kann die Dashboards sehen und bedienen.

Die Verbindung zwischen TECHO5-Gerät und Dashcast wird mit dem gemeinsamen Schlüssel verschlüsselt.

## 6. Fehlerbehebung

### Die App startet nicht

Öffne den Reiter **Protokoll** der App. Dashcast beendet sich, wenn `HA_URL`, `HA_TOKEN` oder `DASHCAST_KEY` fehlt oder der Schlüssel kürzer als 16 Zeichen ist.

### Der Echo Show kann sich nicht verbinden

- Prüfe, ob die App läuft.
- Prüfe, ob TCP-Port 9555 aktiviert und über die LAN-IP der Home-Assistant-VM erreichbar ist.
- Trage auf der TECHO5-Einrichtungsseite die LAN-IP der Home-Assistant-VM mit `:9555` ein.
- Prüfe, ob der Schlüssel auf dem Gerät exakt mit dem Schlüssel in der App übereinstimmt.

### Dashcast kann sich nicht bei Home Assistant anmelden

Prüfe zuerst `HA_URL`. Die Standardadresse `http://homeassistant:8123` ist der interne Supervisor-Netzwerkname. Falls er in deiner Installation nicht aufgelöst wird, verwende die LAN-IP deiner Home-Assistant-VM.

Prüfe außerdem, ob der Token vollständig ist und zum eigens angelegten Benutzer gehört.

### Die Bildschirmtastatur für Textfelder erscheint nicht

Die TECHO5-Firmware muss die Weiterleitung der Dashcast-Tastatur unterstützen. Aktualisiere TECHO5 auf eine aktuelle Version.

## Upstream-Projekt

- [TECHO5-Dashcast-Quellcode und Verwendung](https://github.com/HuskerMinion/techo5/tree/main/dashcast)
- [TECHO5-Dokumentation zu Dashboards](https://github.com/HuskerMinion/techo5/blob/main/docs/dashboards.md)
