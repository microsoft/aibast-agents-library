# Copilot Instructions — AIBAST Agents Library

## Architecture

AIBAST Agents Library is the stable Microsoft downstream for the RAPP stack (see `CONSTITUTION.md` for architectural principles):

1. **Brainstem** (`rapp_brainstem/`) — The core. A local-first Flask server (Python 3.11) using GitHub Copilot's API for LLM inference. No API keys needed — just `gh auth login`. This is where all development happens.
2. **Spinal Cord** (`azuredeploy.json`, `deploy.sh`) — Azure deployment. ARM template creates Function App, Azure OpenAI, Storage, App Insights. All Entra ID auth.
3. **Nervous System** (`MSFTAIBASMultiAgentCopilot_*.zip`) — Power Platform solution for Copilot Studio. Connects the Azure Function to Teams and M365 Copilot.

The repository also owns `agents/@aibast-agents-library/`, `registry.json`, `build_registry.py`, `rapp_ai/`, the production guide, and Microsoft governance files. These are not upstream Grail mirrors.


## Running & Testing

```bash
# Start the brainstem server (creates venv at ~/.brainstem/venv if needed)
cd rapp_brainstem && ./start.sh    # port 7071

# Run all Brainstem tests
cd rapp_brainstem && python -m pytest tests -v

# Run a single test
python -m pytest tests/test_local_agents.py::TestLocalStorage::test_write_and_read -v

# Validate the AIBAST registry
python build_registry.py
python -m pytest tests -v

# Health check
curl -s localhost:7071/health | python3 -m json.tool
```

No linter or type-checker is configured.

## API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/` | GET | Serves `index.html` (chat UI) |
| `/chat` | POST | `{"user_input": "...", "conversation_history": [], "session_id": "..."}` |
| `/chat/stream` | POST | Server-sent events for streamed replies and agent activity |
| `/health` | GET | Status, model, loaded agents, token state |
| `/login` | POST | Start GitHub device code OAuth flow |
| `/login/poll` | POST | Poll for completed device code auth |
| `/login/status` | GET | Check current auth state |
| `/models` | GET | List available models |
| `/models/set` | POST | Change the active model |
| `/agents` | GET | List agent files with loaded agent names |
| `/agents/import` | POST | Upload an agent `.py` file |
| `/agents/export/<filename>` | GET | Download an agent `.py` file |
| `/agents/<filename>` | DELETE | Remove an agent `.py` file |
| `/voice` | GET | Voice mode status |
| `/voice/toggle` | POST | Toggle voice mode |
| `/voice/config` | GET | Read voice config from encrypted `voice.zip` |
| `/voice/config` | POST | Save voice config to encrypted `voice.zip` |
| `/voice/export` | POST | Export `voice.zip` for download |
| `/voice/import` | POST | Import `voice.zip` from upload |
| `/version` | GET | Server version (reads `VERSION` file) |
| `/debug/auth` | GET | Auth diagnostics |
| `/diagnostics/report` | POST | Prepare a privacy-scrubbed GitHub issue draft |

## Writing Agents

Agents extend `BasicAgent` (`agents/basic_agent.py`) with `name`, `metadata` (OpenAI function schema), and `perform()`:

```python
from agents.basic_agent import BasicAgent

class MyAgent(BasicAgent):
    def __init__(self):
        self.name = "MyAgent"
        self.metadata = {
            "name": self.name,
            "description": "Description the LLM reads to decide when to call this.",
            "parameters": {
                "type": "object",
                "properties": {"param1": {"type": "string", "description": "..."}},
                "required": ["param1"]
            }
        }
        super().__init__()

    def perform(self, param1="", **kwargs):
        return f"Result: {param1}"
```

- File must be named `*_agent.py` in the agents directory (subdirectories like `experimental/` are not auto-discovered)
- `perform()` must accept `**kwargs` — the LLM may pass unexpected args
- `to_tool()` on `BasicAgent` converts `metadata` to OpenAI function-calling format
- Agents importing `AzureFileStorageManager` get the local shim automatically
- For storage, use `from utils.azure_file_storage import AzureFileStorageManager` — the shim handles local vs cloud
- Return a string from `perform()` — this becomes the tool result the LLM sees

## Key Conventions

- **Python 3.11** target runtime; venv at `~/.brainstem/venv`
- **No API keys** for local dev — GitHub Copilot token exchange handles auth
- **Config via `.env`** — `GITHUB_TOKEN`, `GITHUB_MODEL` (`auto` by default), `SOUL_PATH`, `AGENTS_PATH`, `PORT`, `BRAINSTEM_LAN_MODE`, `BRAINSTEM_ALLOWED_HOSTS`, `VOICE_ZIP_PASSWORD` (see `.env.example`)
- **Local-first storage**: `local_storage.py` stores to `.brainstem_data/` on disk, mirroring the CommunityRAPP Azure File Storage layout (`shared_memories/memory.json` for shared, `memory/{guid}/user_memory.json` for per-user)
- **Soul file** (`soul.md`): System prompt loaded as the first message in every conversation. Users customize by editing it or pointing `SOUL_PATH` to their own
- **Skill-based onboarding**: `skill.md` uses the Moltbook pattern — YAML frontmatter, autonomous execution steps, ⏸️ pause points for user input, state saved to `~/.config/brainstem/state.json`
- **Single-file server**: All server logic lives in `brainstem.py` — auth, routing, LLM calls, agent orchestration. Keep it that way.

## Downstream Sync Safety

Never overwrite AIBAST-owned content with Grail equivalents: `agents/@aibast-agents-library/`, `registry.json`, `build_registry.py`, `rapp_ai/`, root `README.md`/`index.html`/`CLAUDE.md`, `docs/index.html`, `docs/tutorial.html`, `docs/rapp-guide.html`, `.github/`, legal/governance files, `.vscode/`, and `tools/`. Rewrite only Grail repository-identity URLs to `microsoft/aibast-agents-library`; review content-repository links such as CommunityRAPP individually.
