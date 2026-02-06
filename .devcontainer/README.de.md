# Dev Container Konfiguration

Dieses Verzeichnis enthält die Entwicklungscontainer-Konfiguration für PandaOS Cluster.

## Was enthalten ist

- **Basis-Image**: Node.js 20 (LTS) auf Debian Bookworm
- **Features**:
  - Git
  - GitHub CLI
  - Zsh mit Oh My Zsh
  
## VS Code Erweiterungen

Der Devcontainer installiert automatisch nützliche Erweiterungen für:
- TypeScript/JavaScript-Entwicklung
- React-Entwicklung
- ESLint und Prettier für Codequalität
- GitLens für Git-Integration
- Docker-Unterstützung

## Ports

- **3001**: Server (WebSocket/OBD-Dienst)
- **5173**: Client (Vite-Entwicklungsserver)

## Verwendung

### Ersteinrichtung

1. Repository in VS Code öffnen
2. Bei Aufforderung auf "Im Container erneut öffnen" klicken
3. Warten Sie, bis der Container erstellt und Abhängigkeiten installiert sind
4. Beginnen Sie mit der Entwicklung!

### Manuelles Neuerstellen

Wenn Sie den Container neu erstellen müssen:
1. Drücken Sie `F1` oder `Strg+Umschalt+P`
2. Suchen Sie nach "Dev Containers: Container neu erstellen"
3. Wählen Sie den Befehl aus

## Post-Create-Befehl

Der Container führt nach der Erstellung automatisch `npm run install:all` aus, wodurch Abhängigkeiten installiert werden für:
- Root-Projekt
- Client (React-App)
- Server (Node.js-Backend)

## Hinweise

- Dieser Devcontainer ist für die Entwicklung optimiert, nicht für den Einsatz
- Hardwarespezifische Funktionen (GPIO, OBD-II) funktionieren im Container nicht
- Verwenden Sie den Demo-/Mock-Modus für die Entwicklung ohne Hardware
- Shell-Verlauf wird zwischen Container-Neuerstellungen beibehalten
