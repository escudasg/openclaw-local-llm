# openclaw-local-llm

Docker Compose setup to run [OpenClaw](https://github.com/openclaw/openclaw) agentic AI with a local LLM via [Ollama](https://ollama.com), entirely managed within Docker.

## Stack

- **Ollama** (ROCm) — local LLM inference with AMD GPU support
- **OpenClaw Gateway** — agentic AI orchestration layer
- **Agent workspaces** — isolated directories per agent role (analyst, coder, researcher, main-agent)

## Requirements

- Docker & Docker Compose
- AMD GPU with ROCm support (or adjust the Ollama image for CPU/NVIDIA)
- OpenClaw local Docker image (`openclaw:local`)

## Usage

### 1. Build the OpenClaw image

Clone and build from the upstream source:

```bash
git clone https://github.com/openclaw/openclaw.git openclaw-app
cd openclaw-app
docker build -t openclaw:local .
```

### 2. Start the stack

```bash
docker compose up -d
```

### 3. Access OpenClaw

OpenClaw gateway is available at: `http://localhost:18789`

## Services

| Service | Port | Description |
|---------|------|-------------|
| ollama | 11434 | Local LLM API |
| openclaw-gateway | 18789 | OpenClaw AI gateway |

## Configuration

Key Ollama environment variables in `docker-compose.yml`:

| Variable | Value | Description |
|----------|-------|-------------|
| `HSA_OVERRIDE_GFX_VERSION` | `10.3.0` | AMD GPU compatibility |
| `OLLAMA_CONTEXT_LENGTH` | `8192` | Context window size |
| `OLLAMA_KEEP_ALIVE` | `60m` | Model stay-loaded duration |
| `OLLAMA_MAX_LOADED_MODELS` | `1` | Max concurrent models |
