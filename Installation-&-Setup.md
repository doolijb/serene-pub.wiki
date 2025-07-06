# 📦 Installation & Setup

## Quick Start (No Install Required)

1. Download the latest release from [GitHub Releases](https://github.com/doolijb/serene-pub/releases)
2. Extract the archive anywhere
3. Read the included `INSTRUCTIONS.txt`
4. Run `run.sh` (Linux/macOS) or `run.cmd` (Windows)
5. Open `http://localhost:3000` in your browser

## Build from Source

### Requirements
- [Node.js](https://nodejs.org/en)
- (Optional) [Ollama](https://ollama.com/download)

### Steps
```bash
bun i
bun run db:migrate
bun run dev
```

Visit [http://localhost:5173](http://localhost:5173)

## Environment Variables
```bash
PORT=8080 HOST=127.0.0.1 ./run.sh
```

Available options: `HOST`, `PORT`, `SOCKET_PATH`, `ORIGIN`, `BODY_SIZE_LIMIT`, `SHUTDOWN_TIMEOUT`, `IDLE_TIMEOUT`
