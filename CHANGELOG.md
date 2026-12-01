# Changelog

All notable changes to this project will be documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [Unreleased]

### Changed

- Replaced the main README workflow image with an ivory, graphite and orange
  infographic covering local evidence, separate discovery and acquisition
  decisions, optional dossiers, access surfaces and current limitations.
  Preserved the public prompts, source-linked facts, generation provenance
  and native renders alongside the existing Mermaid workflow.

### Added

- Accepted critical source review design and implementation order for
  metadata screening, transcript-backed appraisal, explicit coverage limits,
  reversible selection, and false-exclusion calibration. Linked into the
  roadmap, cumulative-research design, README, and implementation status;
  no review runtime or automatic quality filter is delivered.
- Paper Insights in the generated ecosystem links, synchronized with the
  canonical GitHub profile manifest.
- README link to Paper Insights as the companion project for scientific
  literature, with its experimental status and the boundary between separate
  corpora and planned cross-corpus federation.
- Local Astro research interface served by `yt-insights serve` on
  `127.0.0.1`. It includes dashboard health, transcript search, bounded source
  inventory, preview-confirmed acquisition, durable research decisions and
  jobs, exact candidate approval or cancellation, exports, light and dark
  themes, and no automatic mutation retry. Compiled assets ship in the Python
  wheel, so installed use does not require Node.js.
- Warm technical-documentation visual identity with a dark default, persistent
  light preference, responsive five-tab navigation, flatter cards, clearer
  status treatments, and a visible five-step Collect, Search, Assess, Decide,
  Use workflow. Sources, Search, Research, Workspace, and Exports now include
  contextual instructions. Hidden mutation controls remain absent until their
  state explicitly enables them.
- French and English interface copy with browser-language detection, a
  persistent `EN`/`FR` selector, pre-paint locale selection, translated runtime
  and accessibility messages, and source-language preservation for corpus
  content.
- Deterministic browser delivery gates: strict fixture-backed Playwright flows,
  static CSP-oriented scans, semantic HTML assertions, Python-to-TypeScript
  fixture verification, reproducible generated-asset hashes, and wheel content
  checks. The verifier builds from a temporary copy of the frontend inputs, and
  CI rejects tracked or untracked checkout mutations. Node.js 24.16.0 and pnpm
  11.23.0 are contributor-only build tools.
- Durable `yt-insights research` workflow with catalogue-first assessment,
  deterministic freshness profiles, mandatory sufficiency questions, revisions,
  idempotent decisions, resume, bounded retry, and a separate
  `.research/research-v1.sqlite3` operational database.
- Metadata-only YouTube discovery after explicit refresh authorization. Each
  cycle presents at most ten candidates and accepts only one to five exact IDs
  through a separate approval before acquisition.
- Batch acquisition outcomes per video, one atomic catalogue and FTS refresh,
  failure recovery, and automatic reassessment followed by the same mandatory
  sufficiency question. Status includes bounded `acquisition_history`: the
  latest 100 attempts, a truncation flag,
  and per-item `video_id`, status, error code, and source SHA-256. Partial-batch
  retry resumes only `failed_retryable` items and does not reacquire recorded
  terminal outcomes.
- Cumulative-research baseline validation before the web delivery: `844` tests
  plus `10` subtests, full Ruff, Mypy on 44 source files, and
  `git diff --check`. The initial local web delivery at `8ee6183` passed
  `1,073` Python tests plus `10` subtests, `155` frontend tests, `3` Playwright
  flows, and Mypy on 53 source files. This review pass raises the current local
  gates to `1,089` Python tests and `4` Playwright flows, with `155` frontend
  tests and the same 53 Mypy-checked source files. The UI and onboarding pass
  raises the local frontend gates to `156` tests, `6` Playwright flows, Astro
  Check on `53` files, and a reproducible `18`-file static build. The bilingual
  pass raises those frontend gates to `162` tests, Astro Check on `57` files,
  the same `6` Playwright flows, and a reproducible `20`-file static build.
  Hosted GitHub Actions
  [run 33494963306](https://github.com/FlorianBruniaux/youtube-video-insights/actions/runs/33494963306)
  passed on final delivery SHA `b62adaa`, including the web interface, Python
  3.11, Python 3.12, packaging, and offline runtime. Mypy was run as
  `mypy src`, not with `--strict`.
- A consolidated delivery recap covering product surfaces, data flow, security
  boundaries, validation evidence, and conditional work.
- Deterministic research dossiers with `dossier.md` and `manifest.json`, safe
  absolute destinations, source hashes, timestamped evidence, coverage limits,
  and no generated-dossier ingestion into source indexes.
- Fourth portable assistant skill, `youtube-cumulative-research`, with English
  prompts for the three pilot topics, resume, refresh, exact-ID approval,
  dossier export, and current-project copy.
- `setup assistants --assets-only` for atomic skill and agent upgrades without
  inspecting or mutating existing MCP registrations.
- Replayable cumulative-research gate artifacts. Discovery passed for three
  subjects with ten candidates each; five full refreshes passed with p95
  `47.122951 s`, 3,332 documents, and 184,636 passages. A fresh Codex CLI
  canary passed the project-local skill boundaries. Human relevance, live
  YouTube, and the fresh Claude Code canary remain `UNKNOWN`, so global
  activation remains false.
- Explicit LLM backend selection through `--backend` and
  `YT_INSIGHTS_BACKEND` for Ollama, MLX, cc-bridge, Anthropic, OpenAI-compatible
  endpoints, or automatic local-first detection. Local backends use one worker;
  MLX loads its model and tokenizer lazily.
- Three original portable assistant skills, `youtube-acquire`,
  `youtube-research`, and `youtube-export`, plus read-only Claude Code and Codex
  corpus researchers. The cumulative workflow adds the fourth skill described
  above.
- Safe `yt-insights setup assistants` workflow for Claude Code and Codex. It
  provides no-write preview, explicit user-level apply, independent verify,
  conflict refusal, atomic asset writes, MCP registration and rollback after a
  partial client failure. Packaged assets make the setup available from a wheel.
- Ready-to-copy prompts for acquisition preview, corpus research, channel
  comparison, article dossiers, citation lookup and deterministic export.
- Portable catalog schema v2 with corpus-relative artifact paths, immutable
  read-only snapshots, private copy-on-write writers, conditional atomic
  publication, rollback witnesses, and stale-stage recovery.

- Timestamped transcript search with `yt-insights index`, `index --all`,
  `index --status`, and `yt-insights search`. Results include bounded excerpts,
  language and channel filters, timestamps, and direct YouTube links.
- Full-corpus indexing with a disk-capacity preflight, representative 50-file
  selection, deterministic passage identities, and atomic SQLite publication.
- Deterministic relevance-evaluation packet preparation with a versioned query
  template, pinned index snapshot, index/query/code hashes, source-complete
  ranked results, empty human-judgment fields, atomic publication, and
  fail-closed input validation.
- Read-only MCP server with four closed-world tools: `list_corpora`,
  `search_videos`, `search_passages`, and `get_passage`. Catalog and passage
  search keep their separate SQLite sources.
- Agent-facing `doctor --json`, `acquire`, and `export video` commands. Doctor
  is secret-safe and no-write; multi-video acquisition requires confirmation;
  export emits VTT, cleaned text, or sourced timestamped Markdown without an
  LLM.
- One configurable `data_root` that derives transcript, insight, export,
  catalog, and search paths independently of the caller's working directory.
- Optional `mcp` dependency, `yt-insights-mcp` entrypoint, versioned `uv.lock`,
  clean-source wheel smoke test, and reproducible search benchmark script. The
  wheel smoke now installs both minimal and MCP variants outside the checkout,
  exercises six agent-facing command groups, including assistant setup, and
  calls all four MCP tools.
- SHA-256 generation receipts for derived search indexes. Each process validates
  the database content on first access and invalidates its cache when the file
  identity or `ctime` changes.
- Implementation status document with the delivered architecture, conditional
  roadmap, Mermaid diagram, and layered test commands.
- Local SQLite watch catalog with five new commands: `catalog import-corpus`,
  `catalog discover`, `catalog search`, `catalog stats`, and `catalog errors`.
  The catalog stores canonical videos, source membership, transcript/insight
  artifacts, ingestion runs, and collection errors without requiring an LLM.
- Idempotent corpus ingestion: videos are unique by YouTube ID, language
  variants remain distinct artifacts, and identical content collapses by
  SHA-256. Unchanged imports skip VTT cleaning and FTS reindexing.
- SQLite FTS5 search across titles, sources, insight text, and cleaned
  transcripts, with optional source filtering and highlighted matches.
- Durable `yt-dlp` discovery diagnostics. Partial discoveries persist the
  videos that succeeded alongside the exact collector errors.
- Automated catalog regression suite covering import rollback, malformed
  inputs, validation errors, idempotence, discovery, CLI behavior, and FTS5.
- Tracked `llms.txt` quick reference plus the MVP architecture and phased
  implementation plan under `docs/superpowers/`.
- `INSTALL.md`: full backend setup guide for machines without a local LLM, covering Anthropic API key, Ollama, cc-bridge, and any other OpenAI-compatible provider (Gemini example included), plus a copy-paste prompt to delegate the whole setup to a Claude Code session.
- Skill `/yt-add-channel` (`.claude/skills/`): processes an entire YouTube channel into `output/<slug>/`, then rebuilds the global catalog via `scripts/build_index.py`. Documented in README's skill table (previously missing).

### Fixed

- Downloads no longer report a failure when a yt-dlp warning or a video title
  contains the word "error". Only lines that start with `ERROR:` count as
  errors, so an impersonation warning no longer marks a successful download as
  failed.
- `catalog import-corpus` now moves an artifact to its channel when the same
  file leaves the flat `output/transcripts/` inbox for `output/<slug>/`. The
  artifact used to keep a source slug derived from the YouTube channel ID, and
  the stale source stayed attached to the video in search results.

- Reproducible Astro verification now stages declared frontend inputs in a
  temporary checkout. A build plugin cannot add or modify source files in the
  repository, and CI rejects both tracked and untracked checkout mutations.
- Browser delivery gates now prove cancellation refusal before acceptance,
  keyboard activation, reduced-motion behavior, exact mutation tokens,
  revisions, IDs, and idempotency keys.
- Removed trailing blank lines from eight new frontend files so the hosted
  changed-line whitespace gate evaluates the complete delivered range.
- Historical Claude YouTube commands are explicit-only and can no longer
  compete with the portable skills through model-triggered invocation.
- Catalog reads create no lock, WAL, or SHM beside the live database. Catalog
  writers never open the live path through SQLite and preserve the old inode
  until atomic publication succeeds.

- Backend resolution now keeps endpoint and model intent separate, honors an
  explicitly requested Ollama model, rejects unavailable models with an
  actionable error, and falls back after failed cc-bridge probes.
- Backend and `config show` diagnostics remove URL userinfo, query strings, and
  fragments before printing endpoints.
- CLI and wizard now report `USED/TOTAL` transcript characters before each real
  LLM call and mark the 10,000-character truncation boundary. Cache hits remain
  silent and perform no generation call.
- Flat transcript layouts now use validated yt-dlp `.info.json` sidecars to
  preserve channel identity instead of collapsing unrelated videos together.
- Removed hardcoded absolute paths (`/Users/florianbruniaux/Sites/perso/yt-insights`) from `.claude/agents/yt-video-analyst.md` and `.claude/skills/yt-get-transcript.md`. Skills now assume only "run from the repo root," making them portable to any machine.
- Reverted a regression that had leaked a specific channel slug (`output/aidevcon/...`) into `.claude/skills/yt-get-insights.md` and `yt-get-shorts.md`, `README.md`, `examples/prompt-claude-code.md`. Both skills now agree on the generic `output/transcripts/` and `output/insights/` paths.
- Corrected the "For development" clone command in `README.md`: the repository is `youtube-video-insights`, not `yt-insights`.
- `/yt-add-channel`'s LLM backend check no longer assumes Ollama exclusively; it now also checks for `ANTHROPIC_API_KEY` before reporting no backend available.

### Documented

- Replaced the README workflow diagram with the shipped cumulative loop:
  VTT source of truth, FTS5 without an LLM, local assessment, sufficiency
  decision, bounded discovery, exact-ID approval, reindexing, local web access,
  CLI, read-only MCP, and Claude Code/Codex.
- Aligned README, installation guide, roadmap, implementation status,
  `llms.txt`, agent documentation, and plan indexes with the shipped local web
  interface and hosted CI run on `b62adaa`.
- Recorded the digest-approved integration of global source commit `62aa9ca`
  and activation of shared release `60cbcac…`. The eight-operation transaction
  is installed, its live check reports `issues: []`, and a fresh Codex session
  discovers the three portable YouTube skills.
- Clarified that the shared release does not install the global
  `yt-insights` runtime, native researcher agents, or MCP entries. Those remain
  separate approval gates, and the Claude discovery canary remains `UNKNOWN`
  until its local CLI is connected.
- Added a consolidated Claude Code and Codex architecture plus executable plans
  for an agent-ready runtime, portable skills, native agents, read-only MCP,
  digest-bound global installation, and a conditional hosted extension.
- Added parallel ownership, dependency and acceptance gates for the new agent
  integration lot. Initial candidates were inert; only the separately approved
  source and shared-release transactions have since changed global state.
- README, installation guide, roadmap, changelog, plan index, and `llms.txt`
  now distinguish `catalog.sqlite3` from the timestamped `search-v1.sqlite3`
  index.
- README, installation guide, changelog, roadmap, and `llms.txt` now document
  data-root precedence, acquisition confirmation, export formats, MCP database
  variables, explicit backend scope, and the absence of audio transcription.
- The full-corpus evidence records 3,270 documents, 183,789 passages, a
  48.75-second build, 13.81 ms warm p95, and 258 passing tests on the measured
  development snapshot. Editorial relevance remains unreviewed.
- The final temporary schema-v2 candidate records the same 3,270 documents and
  183,789 passages, plus 3,130 catalog videos and 6,487 artifacts. Manifests of
  all 10,240 source files are byte-identical before and after; no live database
  was promoted.
- README, Claude Code instructions, `/yt-add-channel`, and the channel-routing
  hook now include the local SQLite catalog workflow.
- The routing evaluation now uses a disjoint holdout. No generalizable BM25
  calibration met every positive, forbidden-activation, confusion, and
  historical gate, so implicit routing remains disabled and explicit native
  skill invocation is the supported path.

---

## [0.2.0] - 2026-06-25

### Added

**Shorts suggestion pipeline**

- `yt-insights suggest-shorts`: identifies the top 3 Short-worthy moments (30-90s) per VTT file using LLM scoring. Outputs `yt_shorts/<stem>.json` (cache) and `yt_shorts/<stem>.md` (human-readable suggestions with timestamps, hook, score 1-5, verbatim, rationale).
- `yt-insights suggest-shorts --index-only`: regenerates `yt_shorts/INDEX.md` (global table sorted by score across all talks) from existing caches without any LLM call.
- `yt-insights generate-short VIDEO_ID --start HH:MM:SS --end HH:MM:SS`: downloads a single clip segment via `yt-dlp --download-sections`. Only the requested range is fetched (~20-50MB), no full-video download.

**New modules**

- `vtt_parser.py`: timestamped VTT parser complementing `cleaner.py`. Preserves first-occurrence timestamps of each unique text fragment using a `dict[str, float]` dedup strategy. Key functions: `parse_vtt_timestamped()`, `format_timestamped_transcript()`, `ts_to_seconds()`, `seconds_to_hms()`, `youtube_link()`.
- `shorts.py`: full Shorts pipeline. `ShortSuggestion` and `ShortsResult` dataclasses, `suggest_shorts()` (single file), `suggest_all()` (ThreadPoolExecutor batch), `generate_index()` (cross-talk markdown table), `generate_short_clip()` (yt-dlp subprocess).

**Config**

- Added `shorts_dir` (default: `yt_shorts/`) and `shorts_clips_dir` (default: `yt_shorts_clips/`) to `Config` dataclass.
- Added `YT_INSIGHTS_SHORTS_DIR` and `YT_INSIGHTS_SHORTS_CLIPS_DIR` env vars and TOML keys.

**Claude Code integration**

- Agent `yt-video-analyst` (`.claude/agents/`): dispatches on any YouTube URL in Claude Code. Checks `output/transcripts/`, `output/insights/`, `output/shorts/` for existing cache, asks what is needed, invokes the matching skill. Never downloads a clip without user confirmation.
- Skill `/yt-get-transcript` (`.claude/skills/`): downloads the VTT via yt-dlp, cache-aware, retries with browser cookies on HTTP 429.
- Skill `/yt-get-insights`: runs `yt-insights run --skip-download`, reads from cache when already processed, presents subject, key points and notable quote.
- Skill `/yt-get-shorts`: suggests the top 3 Short moments, presents each option with timestamps and verbatim, asks for choice, downloads the selected clip as mp4.
- Skill `/yt-run-pipeline`: chains transcript, insights and Shorts selection in sequence.

### Fixed

- `generate_short_clip()`: replaced `--quiet` with `--no-warnings` in the yt-dlp subprocess call. `--quiet` suppressed ffmpeg stdin handling and caused mp4 mux to fail with exit code 8. mp4 clips now generate reliably.
- Shorts prompt now enforces sentence boundaries: `start` must coincide with the beginning of a complete sentence and `end` with the end of one. Clips no longer cut mid-sentence.

---

## [0.1.0] - 2026-06-24

Initial release. Extracted and refactored from `boldguy/scripts/youtube_insights.py`
(a single-file POC validated on 47 real videos from `@DevWithAIYoutube`).

### Added

**Core pipeline**

- `yt-insights run SOURCE`: downloads subtitles via yt-dlp, analyzes each video, generates aggregate report
- `yt-insights report`: regenerates aggregate report from existing insight JSON files
- `yt-insights config init`: creates `~/.config/yt-insights/config.toml` with commented defaults

**Analyzer**

- JSON-first insight schema: `subject`, `key_points`, `tools`, `advice`, `quotes`
- Per-video `<stem>.json` (source of truth) and `<stem>.md` (rendered from JSON)
- Atomic writes via `os.replace()` on `.tmp.json` and `.tmp.md`
- `stop_reason` gate: truncated responses (`max_tokens`) are never written to cache
- JSON fence stripping for small models that add ```json blocks
- One retry with simplified prompt on JSON parse failure
- `ThreadPoolExecutor` concurrency: 3 for remote APIs, 1 for Ollama/MLX

**Backends**

- `OpenAICompatBackend`: dual SSE parsing handling both Anthropic and OpenAI wire formats in a single code path
- `MLXBackend`: Apple Silicon optional backend (requires `[mlx]` extra)
- Auto-detection order: cc-bridge (port 4141) -> Ollama (port 11434) -> `ANTHROPIC_API_KEY` -> `BackendNotFoundError`
- `BackendNotFoundError` and `BackendUnavailableError` typed exceptions surfaced to CLI as clean `sys.exit(1)` messages

**Config**

- 4-layer merge: defaults -> `~/.config/yt-insights/config.toml` -> `YT_INSIGHTS_*` env vars -> CLI flags
- `Config.with_url()` helper for backend auto-detect overrides

**Downloader**

- `--print after_move:filepath` flag on yt-dlp for exact file list (no post-run glob)
- `DownloadResult` dataclass with `vtt_files`, `errors`, `skipped_count`
- Optional `--sleep-requests` for rate-limited channels

**Reporter**

- `Counter`-based top-tools aggregation (no LLM)
- Single LLM narrative call on JSON-compacted payload (no 30-video cap)
- Atomic `AGGREGATE_REPORT.md` and `AGGREGATE_REPORT.json`

**Package**

- `src/` layout, setuptools, `pipx`-installable
- `[mlx]` optional extra for Apple Silicon
- Gitignore anchors `/yt_transcripts/` and `/yt_insights/` to root only
