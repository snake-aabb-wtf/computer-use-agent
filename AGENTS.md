# AGENTS.md — Computer Use Agent (v0.2.1)

Guidance for AI agents maintaining this repository (`Python 3.10+`, UTF-8).

## Overview

Desktop automation agent driven by a perception → reasoning → action loop:
`Screenshot → LLM (OpenAI SDK) → JSON action (+ repair) → Execute (pyautogui/plugin) → Verify`

**Console scripts (`pyproject.toml`):**
- `cua` (`python -m computer_use_agent`) — interactive REPL, one-shot task, `--replay <file>`, `--record <file>`, `--dry-run`
- `cua-serve` (or `cua --serve`) — stdlib HTTP REST API (`GET /health`, `POST /run`, `GET /status/<id>`, `GET /tasks`, `GET /stream/<id>` SSE, `POST /stop`, `POST /cancel/<id>`)
- `cua-mcp` (or `cua --mcp`) — stdio JSON-RPC 2.0 MCP server (5 `cua.*` tools)

## Module Map (`computer_use_agent/`, 23 files)

- **Core loop**: `__main__.py` (argparse + overrides), `agent.py` (`Agent`, `SessionStats`, `steer`/`queue_task`, `RecordSink` lifecycle), `llm.py` (`chat`, jittered backoff, streaming, `reasoning_content` fallback), `executor.py` (12 built-in actions, CJK clipboard paste, plugin dispatch)
- **Screen & UIA**: `screen.py` (`mss` multi-monitor / `CAPTURE_REGION` / `ImageGrab` fallback), `uia_tree.py` (Windows UIA tree + SOM overlay), `visual_effects.py` (Win32 click/drag overlay)
- **Reliability**: `prompts.py` (prompt builder + thread-safe `_PROMPT_CACHE`), `sanitization.py` (role alternation fix + multi-pass `repair_json`), `token_budget.py` (frozen `BudgetConfig`, 3-layer history cap), `guardrails.py` (`ToolCallGuardrails`: exact-fail, same-tool accumulation, no-progress on `screenshot`/`wait`)
- **Interfaces & Ops**: `cli.py` (Rich + `prompt_toolkit` REPL, SQLite `SessionDB`), `tui.py`, `api.py`, `mcp_server.py`, `plugins.py` (`ActionRegistry`, `~/.config/cua/plugins/`, `CUA_PLUGINS_DIR`, `cua_plugins`), `replay.py` (`RecordSink` + playback), `webhook.py`, `config.py` (`pydantic-settings` + `os.getenv` fallback), `logger.py` (`RotatingFileHandler`, 12 secret-redaction patterns, `text`/`json`), `i18n.py` (`zh-CN`/`en-US`), `notify.py`

Deep-dive docs (do not duplicate here): [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/CONFIGURATION.md](docs/CONFIGURATION.md), [docs/API.md](docs/API.md), [docs/PLUGINS.md](docs/PLUGINS.md).

## Critical Invariants & Pitfalls

1. **Three capture modes (`CAPTURE_MODE`)**:
   - `som` (Windows UIA numbered overlays, `{"element": N}`), `vision` (grid + pixel `[x, y]`), `uitars` (0–1000 normalized coords + action-name mapping via `executor.normalize_action()`, plus `_slide_image_window(max_images=5)` in `agent.py`).
   - `prompts.py` defines `TOOL_GUIDANCE_SOM`, `TOOL_GUIDANCE_VISION`, and `TOOL_GUIDANCE_UITARS` separately. Update all three when adding or changing built-in actions.
2. **Prompt caching (`prompts.py`)**:
   - `get_system_prompt()` caches by `(screen_width, screen_height, model, capture_mode)` in `_PROMPT_CACHE` (under `_PROMPT_CACHE_LOCK`). Clear `_PROMPT_CACHE` in tests or dynamic reloads; `Agent.__init__` appends `build_plugin_guidance()` and `[Screen Info]` per instance rather than mutating the cache.
3. **SOM target safety (`uia_tree.py`, `executor.py`)**:
   - `uiautomation` uses `.ClassName` (property, not `GetClassName()`). `get_elements(max_elements=100)` caps elements to avoid prompt bloat.
   - `_resolve_click_target()` raises `ValueError` when an `element` index is missing—never silently fall back to screen center.
4. **Reasoning models & JSON repair (`llm.py`, `sanitization.py`)**:
   - Reasoning models often return `content=None` and populate `reasoning_content`; check both in streaming and non-streaming paths.
   - `repair_json()` cascades through strict `json.loads` → `strict=False` → trailing-comma strip → bracket close → excess closing strip → control-char escape → `"{}"`. When `action` is missing after repair, `_parse_action()` sets `_error=True` so `Agent` counts consecutive errors.
5. **MCP stdout isolation (`mcp_server.py`)**:
   - `run_mcp_server()` writes JSON-RPC to `stdout`; keep `setup_logger(stream=sys.stderr)` so logs never corrupt protocol frames.
6. **Agent loop & config (`agent.py`, `config.py`)**:
   - Keep `try/except Exception` guards in `Agent.run()` so tasks return a status string instead of crashing; `dry_run` returns on the first non-`done` action without touching the desktop.
   - `config.py` validates env vars via `pydantic-settings` (`Settings`) and exports module-level uppercase constants (`config.LLM_MODEL`, etc.) for backward compatibility.
7. **Windows file encoding**:
   - All `.py` files must be UTF-8. Never use PowerShell `Set-Content` on files containing Chinese text (it writes GBK).

## Testing, Quality & Git

- **Dependencies**: Core deps are in `pyproject.toml` (`pydantic-settings` and `mss` are core, not optional); dev tools are in `.[dev]`.
- **Tests (`tests/`, 14 files)**: Prefer `python -m pytest tests/ -m "not integration"` (see [CONTRIBUTING.md](CONTRIBUTING.md)). Note that legacy standalone scripts (e.g., `tests/test_all.py`) block on `input("Press Enter to exit...")` at the bottom when invoked directly with `python`; write new tests like `tests/test_regressions.py` without `input()` and with UTF-8 stdio handling on Windows.
- **Checks**: `ruff check computer_use_agent/ tests/`, `mypy computer_use_agent/ --ignore-missing-imports`, `bandit -r computer_use_agent/ -ll`.
- **Git**: Follow Conventional Commits (`feat:`, `fix:`, `docs:`, `test:`, etc.), one logical change per commit, push to `main`.
