<p align="center">
  <img src="https://github.com/doolijb/serene-pub/raw/main/static/readme-header.png" alt="Serene Pub" width="100%"/>
</p>

<p align="center">
  <b><a href="https://github.com/doolijb/serene-pub">GitHub Repo</a> •
  <a href="https://github.com/doolijb/serene-pub/wiki/Home">Wiki Home</a> •
  <a href="https://github.com/doolijb/serene-pub/releases">Downloads</a> •
  <a href="https://github.com/doolijb/serene-pub/issues">Issues</a></b>
</p>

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
