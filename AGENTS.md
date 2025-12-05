# Repository Guidelines

## Project Structure & Module Organization
- Entry point: `run_server.py` starts the FastAPI/WebSocket backend and serves the `frontend/` submodule (initialize Git submodules if `frontend/index.html` is missing).
- Core code: `src/open_llm_vtuber/` (`agent`, `asr`, `tts`, `vad`, `config_manager`, `mcpp`, `conversations`, `translate`, `utils`). New engines should follow the factory pattern and add Pydantic models in `config_manager/main.py`.
- Configs: user overrides in `conf.yaml`; templates in `config_templates/` (English + Chinese). Characters in `characters/`; Live2D assets in `live2d-models/`; other media in `assets/`, `avatars/`, `backgrounds/`, `prompts/`.
- Utility scripts live in `scripts/`; docs pointers in `doc/`.

## Build, Test, and Development Commands
- Install/update deps: `uv sync`
- Run server: `uv run run_server.py` (add `--verbose` for debug)
- Upgrade helpers: `uv run upgrade.py`
- Lint: `uv run ruff check .`
- Format: `uv run ruff format .`
- Run all hooks: `pre-commit run --all-files`

## Coding Style & Naming Conventions
- Python 3.10+; 4-space indents. Require type hints; use `|` unions and built-in generics (`list[int]`).
- Google-style docstrings for public APIs. Names: `snake_case` for functions/vars, `PascalCase` for classes, `UPPER_SNAKE` for constants.
- Log with `loguru` (English). Keep async paths non-blocking.
- Manage deps with `uv add/remove`; mirror additions to `requirements.txt`.
- Any config schema change must update both templates in `config_templates/` and validation in `config_manager/main.py`.

## Testing Guidelines
- No dedicated test suite yet; rely on lint + manual checks. Run `uv run ruff check .` and `uv run ruff format .` before pushing.
- Smoke test: `uv run run_server.py`, verify the Web UI loads and a basic voice/LLM round trip works (host/port come from `conf.yaml`).
- When adding engines or message types, exercise that path via the Web UI and watch logs for regressions.

## Commit & Pull Request Guidelines
- Use short, imperative commits (e.g., `Fix TTS factory`, `Add cartesia engine`); reference issues when applicable.
- PRs should state the problem, solution, and verification (commands or scenarios). Link related issues/roadmap items.
- Attach screenshots/clips for UI or behavior changes; call out config/template updates and any migration notes.
- Keep diffs focused and consistent with the standards above.

## Security & Configuration Tips
- Do not commit secrets; keep keys only in local `conf.yaml` and redact examples.
- Models cache under `models/` (also via `HF_HOME`/`MODELSCOPE_CACHE`); clean or move with care to avoid data loss.
