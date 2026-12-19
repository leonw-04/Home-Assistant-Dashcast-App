# TECHO5 Dashcast – Home-Assistant-App-Repository

Dieses Repository stellt den offiziellen [TECHO5-Dashcast-Server](https://github.com/HuskerMinion/techo5/tree/main/dashcast) als Home-Assistant-OS-App bereit.

Damit können TECHO5-Geräte wie der Echo Show 8 Home-Assistant-Dashboards im Modus **Streamed** anzeigen – einschließlich Custom Cards, Themes und integrierter Home-Assistant-Seiten.

## Installation

1. In Home Assistant **Einstellungen → Apps → App Store** öffnen.
2. Oben rechts das Menü und **Repositories** auswählen.
3. Dieses Repository hinzufügen:

   `https://github.com/leonw-04/Home-Assistant-Dashcast-App`

4. Im App Store **TECHO5 Dashcast** suchen und installieren.
5. Die Home-Assistant-Adresse, einen langlebigen Zugriffstoken eines Nicht-Administrator-Benutzers und einen zufälligen Dashcast-Schlüssel eintragen.
6. Die App starten.

Die vollständige Anleitung steht in der [App-Dokumentation](techo5_dashcast/DOCS.md).

## Technischer Aufbau

- Verwendet das originale Upstream-Image `ghcr.io/huskerminion/techo5-dashcast` als Basis.
- Enthält keinen Fork des Dashcast-Programms.
- Übergibt die Konfiguration über die Home-Assistant-App-Optionen an Dashcast.
- Enthält einen kleinen Chrome-Launcher, damit Chromium nicht auf eine größere Docker-`/dev/shm`-Zuweisung angewiesen ist. Diese Einstellung wird vom Supervisor nicht direkt angeboten.

## Unterstützte Architekturen

- `amd64` (typische x86-64-Home-Assistant-VM unter Proxmox)
- `aarch64`

## Upstream

Dashcast wird von [HuskerMinion](https://github.com/HuskerMinion/techo5) entwickelt. Dieses Repository verpackt den Server lediglich für Home Assistant OS.

Die Sicherheitshinweise des Upstream-Projekts gelten weiterhin: einen eigenen Home-Assistant-Benutzer ohne Administratorrechte verwenden, TCP-Port 9555 nur im Heimnetz freigeben und keinesfalls am Router ins Internet weiterleiten.
