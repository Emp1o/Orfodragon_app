**English** | [Русский](README.ru.md)

# OrfoDragon (ОрфоДракон)

A desktop trainer for Russian Unified State Exam / Basic State Exam (ЕГЭ / ОГЭ) language prep: stress (ударения) and punctuation practice in a game-like format (flashcards, spaced repetition, XP, streaks, leagues).

The app is a **Python backend** (standard library only, no third-party packages) plus an **Electron wrapper** for desktop (Windows / macOS / Linux).

## Project layout

```
orfodragon/
├── main.py                   # Python backend entry point
├── backend/                  # server core (0 external dependencies)
│   ├── config.py              # constants: paths, port, version
│   ├── db/                    # SQLite connection and key-value store
│   ├── domain/                # business logic: cards, SRS, gamification, EGE mode, etc.
│   └── api/server.py          # HTTP server and routing
├── electron/                  # desktop wrapper
│   ├── main.js                 # Electron main process
│   ├── preload.js              # preload script
│   └── package.json            # dependencies and electron-builder config
├── data/                       # stress dictionary and FIPI (ФИПИ) word list
├── static/index.html           # entire frontend (SPA)
├── icons/                      # app icons
└── ARCHITECTURE.md             # detailed architecture notes
```

A full description of how the modules are structured and how they interact is in [`ARCHITECTURE.md`](./ARCHITECTURE.md).

## Requirements

- **Python 3.11+** (the backend uses only the standard library; no dependency install is needed)
- **Node.js 18+** and npm (for the Electron wrapper)

## Running in development

### Backend only (in the browser)

```bash
python main.py
```

The server finds a free port (starting at `17832`) and opens the app in the browser at `http://127.0.0.1:<port>`.

### Full app (Electron)

```bash
cd electron
npm install
npm start
```

Electron starts the Python backend in the background and opens the app window.

## Building desktop distributables

From the `electron/` folder:

```bash
npm run dist:mac      # macOS (.dmg, .zip)
npm run dist:win      # Windows (nsis + portable)
npm run dist:linux    # Linux (rpm, AppImage)
```

Built artifacts appear in `electron/dist/` (this folder is not stored in the repository; it is generated locally).

## User data

Progress is stored in an SQLite database in the standard OS user-data directory:

- Windows: `%APPDATA%/OrfoDragon`
- macOS: `~/Library/Application Support/OrfoDragon`
- Linux: `$XDG_DATA_HOME/OrfoDragon` (defaults to `~/.local/share/OrfoDragon`)

## License

The project is private (`UNLICENSED`).
