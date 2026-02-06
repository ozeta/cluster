[🇬🇧 English](README.en.md) | [🇮🇹 Italiano](README.md) | [🇩🇪 Deutsch](README.de.md)

---

# Dev Container Configuration

This directory contains the development container configuration for PandaOS Cluster.

## What's Included

- **Base Image**: Node.js 20 (LTS) on Debian Bookworm
- **Features**:
  - Git
  - GitHub CLI
  - Zsh with Oh My Zsh
  
## VS Code Extensions

The devcontainer automatically installs useful extensions for:
- TypeScript/JavaScript development
- React development
- ESLint and Prettier for code quality
- GitLens for Git integration
- Docker support

## Ports

- **3001**: Server (WebSocket/OBD Service)
- **5173**: Client (Vite dev server)

## Usage

### First Time Setup

1. Open the repository in VS Code
2. When prompted, click "Reopen in Container"
3. Wait for the container to build and dependencies to install
4. Start developing!

### Manual Rebuild

If you need to rebuild the container:
1. Press `F1` or `Ctrl+Shift+P`
2. Search for "Dev Containers: Rebuild Container"
3. Select the command

## Post-Create Command

The container automatically runs `npm run install:all` after creation, which installs dependencies for:
- Root project
- Client (React app)
- Server (Node.js backend)

## Notes

- This devcontainer is optimized for development, not for deployment
- Hardware-specific features (GPIO, OBD-II) won't work in the container
- Use the demo/mock mode for development without hardware
- Shell history is persisted between container rebuilds
