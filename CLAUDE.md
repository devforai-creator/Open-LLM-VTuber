# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Open-LLM-VTuber is a voice-interactive AI companion with Live2D avatar support that runs completely offline. It's a cross-platform Python application (macOS, Windows, Linux) supporting real-time voice conversations, visual perception, and Live2D character animations.

**Primary Goal**: End-to-end latency below 500ms (user speaks -> AI voice heard). Performance is critical.

**Key Principles**:
- **Offline-Ready**: Core functionality MUST work without an internet connection
- **Cross-Platform**: All core logic must run on macOS, Windows, and Linux
- **Fully Async**: FastAPI + Uvicorn backend with WebSocket real-time communication

## Essential Commands

### Development
- **Install dependencies**: `uv sync`
- **Run server**: `uv run run_server.py`
- **Run with verbose logging**: `uv run run_server.py --verbose`
- **Update project**: `uv run upgrade.py`

### Code Quality
- **Lint code**: `uv run ruff check .`
- **Format code**: `uv run ruff format .`
- **Run pre-commit hooks**: `pre-commit run --all-files`

### Package Management
- Use `uv add`, `uv remove`, `uv run` instead of pip
- After adding dependencies to `pyproject.toml`, also add to `requirements.txt`

## Coding Standards

### Type Hints (Required)
- Target Python 3.10+
- Use `|` for unions: `str | None` (NOT `Optional[str]`)
- Use built-in generics: `list[int]`, `dict[str, float]` (NOT `List[int]`, `Dict[str, float]`)
- All function signatures MUST have type hints

### Docstrings
- Google Python Style for all public modules, functions, classes, methods
- Must include: Summary, `Args:`, `Returns:`, and optionally `Raises:`

### Logging
- Use `loguru` for all logging output
- Log messages in English

## Architecture Overview

### Core Components

**WebSocket Server** (`src/open_llm_vtuber/server.py`):
- FastAPI-based server handling WebSocket connections
- Serves frontend, Live2D models, and static assets

**Service Context** (`src/open_llm_vtuber/service_context.py`):
- Central dependency injection container
- Manages all engines (LLM, ASR, TTS, VAD, etc.)
- Each WebSocket connection gets its own service context instance

**WebSocket Handler** (`src/open_llm_vtuber/websocket_handler.py`):
- Routes WebSocket messages to appropriate handlers
- Manages client connections, groups, and conversation state

### Modular Engine System (Factory Pattern)

**Agent System** (`src/open_llm_vtuber/agent/`):
- `agent_factory.py` - Factory for creating different agent types
- `agents/` - Agent implementations (basic_memory, hume_ai, letta, mem0)
- `stateless_llm/` - Stateless LLM implementations (Claude, OpenAI, Ollama, etc.)

**ASR Engines** (`src/open_llm_vtuber/asr/`):
- Multiple backends: Sherpa-ONNX, FunASR, Faster-Whisper, OpenAI Whisper, etc.

**TTS Engines** (`src/open_llm_vtuber/tts/`):
- Multiple options: Azure TTS, Edge TTS, MeloTTS, CosyVoice, GPT-SoVITS, etc.

**VAD** (`src/open_llm_vtuber/vad/`):
- Silero VAD for voice activity detection

### Configuration System

**Config Manager** (`src/open_llm_vtuber/config_manager/`):
- Pydantic v2 models for validation (`main.py`)
- Type-safe configuration classes

**Config Files**:
- `conf.yaml` - User configuration
- `config_templates/conf.default.yaml` - English template
- `config_templates/conf.ZH.default.yaml` - Chinese template
- `characters/` - Character-specific configurations

### Conversation System (`src/open_llm_vtuber/conversations/`)
- `conversation_handler.py` - Main orchestration
- `single_conversation.py` - Individual conversations
- `group_conversation.py` - Multi-user conversations
- `tts_manager.py` - Audio streaming

### MCP Integration (`src/open_llm_vtuber/mcpp/`)
- Model Context Protocol tool execution
- Server registry and parameter extraction

## Development Guidelines

### Adding New Engines
1. Create interface in appropriate directory (e.g., `asr_interface.py`)
2. Implement concrete class following existing patterns
3. Add to factory class (e.g., `asr_factory.py`)
4. Update Pydantic models in `config_manager/main.py`
5. Update BOTH config templates (`conf.default.yaml` and `conf.ZH.default.yaml`)

### WebSocket Message Handling
1. Add message type to `MessageType` enum in `websocket_handler.py`
2. Create handler method following `_handle_*` pattern
3. Register in `_init_message_handlers()` dictionary

### Configuration Changes
- Always update BOTH `conf.default.yaml` and `conf.ZH.default.yaml`
- Update Pydantic models in `src/open_llm_vtuber/config_manager/main.py`
- Maintain backward compatibility when possible

### Platform-Specific Features
- Platform-specific or hardware-specific features (e.g., CUDA) must be optional
- Application should start and run core features even if optional components are unavailable
- Use graceful fallbacks or clear error messages

## Key File Locations

- **Entry point**: `run_server.py`
- **Main server**: `src/open_llm_vtuber/server.py`
- **Config validation**: `src/open_llm_vtuber/config_manager/main.py`
- **Frontend**: `frontend/` (Git submodule from `Open-LLM-VTuber-Web`)
- **Live2D models**: `live2d-models/`
- **Character definitions**: `characters/`
- **Chat history**: `chat_history/`
- **Cache**: `cache/`

## Quality Assurance

- **Ruff** for linting and formatting
- **Pre-commit hooks** for automated checks
- **GitHub Actions** for CI/CD
- No automated test suite currently; manual testing through web interface
