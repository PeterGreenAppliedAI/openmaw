# OpenMAW - Getting Started (From Scratch)

> Fork of [OpenClaw](https://github.com/openclaw/openclaw) v2026.2.10
> Model stack: GLM-4.7 Flash, Qwen3 Coder 30B, Nemotron 30B

---

## 1. Prerequisites

| Requirement | Version | Check |
|-------------|---------|-------|
| Node.js | >= 22.12.0 | `node -v` |
| pnpm | 10.x | `pnpm -v` |
| Git | any | `git -v` |

```bash
# Install Node 22 (if needed)
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs

# Install pnpm
corepack enable
corepack prepare pnpm@latest --activate
```

---

## 2. Build From Source

```bash
git clone <your-fork-url> openmaw
cd openmaw

pnpm install
pnpm build
pnpm ui:build        # builds the web control UI
```

Verify it worked:

```bash
node openclaw.mjs --version
# Should output: 2026.2.10
```

---

## 3. Onboard (First-Time Setup)

Interactive wizard - sets up config, workspace, and gateway:

```bash
pnpm openclaw onboard
```

**What it asks (and what to pick):**

| Prompt | Recommended |
|--------|-------------|
| Flow | Quickstart (unless you need remote access) |
| Workspace | Default (`~/.openclaw/workspace`) |
| Auth choice | `custom-api-key` (for your local models) |
| Base URL | Your inference endpoint (see step 4) |
| API key | Whatever your endpoint needs (or blank for local) |
| Install daemon | Yes if you want it always running |

For non-interactive setup (scripting):

```bash
pnpm openclaw onboard --non-interactive \
  --auth-choice custom-api-key \
  --no-install-daemon
```

---

## 4. Configure Your Model Stack

All config lives in `~/.openclaw/openclaw.json` (JSON5 format, comments OK).

### Option A: Models via Ollama (easiest)

```bash
# Pull your models
ollama pull glm4:latest
ollama pull qwen3-coder:30b
ollama pull nemotron:30b

# OpenClaw auto-discovers Ollama at localhost:11434
```

OpenClaw detects Ollama automatically. You just need to set which model to use:

```bash
pnpm openclaw config set agents.defaults.model.primary "ollama/glm4:latest"
```

### Option B: Models via vLLM / LM Studio / Custom Endpoint

Edit `~/.openclaw/openclaw.json`:

```json5
{
  "models": {
    "mode": "merge",
    "providers": {
      // GLM-4.7 Flash - fast inference, tool calls
      "glm-flash": {
        "baseUrl": "http://127.0.0.1:8000/v1",
        "apiKey": "none",
        "api": "openai-completions",
        "models": [{
          "id": "glm-4.7-flash",
          "name": "GLM-4.7 Flash",
          "reasoning": false,
          "input": ["text"],
          "cost": { "input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0 },
          "contextWindow": 128000,
          "maxTokens": 8192
        }]
      },
      // Qwen3 Coder 30B - code generation
      "qwen-coder": {
        "baseUrl": "http://127.0.0.1:8001/v1",
        "apiKey": "none",
        "api": "openai-completions",
        "models": [{
          "id": "qwen3-coder-30b",
          "name": "Qwen3 Coder 30B",
          "reasoning": true,
          "input": ["text"],
          "cost": { "input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0 },
          "contextWindow": 131072,
          "maxTokens": 16384
        }]
      },
      // Nemotron 30B - summarization, general tasks
      "nemotron": {
        "baseUrl": "http://127.0.0.1:8002/v1",
        "apiKey": "none",
        "api": "openai-completions",
        "models": [{
          "id": "nemotron-30b",
          "name": "Nemotron 30B",
          "reasoning": false,
          "input": ["text"],
          "cost": { "input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0 },
          "contextWindow": 32768,
          "maxTokens": 4096
        }]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        // Primary model for general use
        "primary": "glm-flash/glm-4.7-flash",
        // Fallback chain if primary is down
        "fallbacks": [
          "qwen-coder/qwen3-coder-30b",
          "nemotron/nemotron-30b"
        ]
      }
    }
  }
}
```

> **Note:** If all 3 models run on the same endpoint (e.g. one vLLM instance),
> use the same `baseUrl` for all providers. If using Ollama for all, just use
> Option A above.

### Option C: Single Ollama Endpoint, Multiple Models

```json5
{
  "models": {
    "mode": "merge",
    "providers": {
      "ollama": {
        "baseUrl": "http://127.0.0.1:11434/v1",
        "api": "openai-completions",
        "models": [
          { "id": "glm4:latest",       "name": "GLM-4.7 Flash" },
          { "id": "qwen3-coder:30b",   "name": "Qwen3 Coder 30B", "reasoning": true },
          { "id": "nemotron:30b",       "name": "Nemotron 30B" }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "ollama/glm4:latest",
        "fallbacks": ["ollama/qwen3-coder:30b", "ollama/nemotron:30b"]
      }
    }
  }
}
```

---

## 5. Start the Gateway

```bash
# Production (from built dist/)
node openclaw.mjs gateway --port 18789 --verbose

# Development (auto-reload on code changes)
pnpm gateway:watch
```

The gateway runs on `http://localhost:18789` by default.

### Verify it's running

```bash
pnpm openclaw health
# or
pnpm openclaw doctor
```

### Run as background daemon

```bash
pnpm openclaw onboard --install-daemon
# Creates a systemd user service (Linux) or launchd agent (macOS)
```

---

## 6. Send Your First Message

```bash
# Direct agent call
pnpm openclaw agent --message "Hello, what model are you?"

# Check which models are available
pnpm openclaw models list

# Check channel status
pnpm openclaw channels status
```

---

## 7. Docker (Alternative)

If you prefer containers:

```bash
# Build image + run onboarding + start gateway
./docker-setup.sh
```

Or manually:

```bash
docker build -t openmaw:local .
docker compose up -d openclaw-gateway
```

Pass model endpoints via environment or mount your `~/.openclaw` config:

```bash
OPENCLAW_CONFIG_DIR=~/.openclaw \
OPENCLAW_WORKSPACE_DIR=~/.openclaw/workspace \
docker compose up -d openclaw-gateway
```

---

## 8. Key Paths & Files

| What | Where |
|------|-------|
| Config | `~/.openclaw/openclaw.json` |
| Credentials | `~/.openclaw/credentials/` |
| Sessions | `~/.openclaw/sessions/` |
| Agent data | `~/.openclaw/agents/<agentId>/` |
| Workspace | `~/.openclaw/workspace/` |
| Source entry | `openclaw.mjs` |
| Built output | `dist/` |

---

## 9. Useful Commands

```bash
pnpm openclaw doctor              # Diagnose config issues
pnpm openclaw config list          # Show current config
pnpm openclaw config set KEY VAL   # Set a config value
pnpm openclaw models list          # List available models
pnpm openclaw channels status      # Check channel connections
pnpm openclaw logs                 # View gateway logs
pnpm openclaw agent --message "x"  # Talk to the assistant
```

---

## 10. Dev Loop Cheatsheet

```bash
pnpm install          # Install deps
pnpm build            # TypeScript build -> dist/
pnpm ui:build         # Build web UI
pnpm check            # Lint + format check (oxlint/oxfmt)
pnpm test             # Run tests (vitest)
pnpm gateway:watch    # Dev mode with auto-reload
pnpm tsgo             # TypeScript type-check only
```

---

## Model Role Mapping (Your Stack)

| Role | Model | Why |
|------|-------|-----|
| **Primary / Tool calls** | GLM-4.7 Flash | Fast, good at structured output |
| **Code generation** | Qwen3 Coder 30B | Purpose-built for code tasks |
| **Summarization / General** | Nemotron 30B | Strong general reasoning |

To route specific tasks to specific models, use multi-agent config:

```json5
{
  "agents": {
    // Default agent uses GLM Flash
    "defaults": {
      "model": { "primary": "ollama/glm4:latest" }
    },
    // Named agents can override the model
    "coder": {
      "model": { "primary": "ollama/qwen3-coder:30b" }
    },
    "summarizer": {
      "model": { "primary": "ollama/nemotron:30b" }
    }
  }
}
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `dist/` missing | Run `pnpm build` |
| Node version error | Need Node >= 22.12.0 |
| Gateway won't start | Run `pnpm openclaw doctor` |
| Model not found | Check `pnpm openclaw models list` and verify endpoint is reachable |
| Ollama not detected | Ensure `ollama serve` is running on port 11434 |
| Config invalid | Run `pnpm openclaw doctor --fix` |
| Port 18789 in use | `pnpm openclaw gateway --port 18790` or kill existing process |
