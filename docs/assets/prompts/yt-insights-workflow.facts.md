# Workflow infographic: public fact inventory

Source baseline: [`c64f2bc8efdf79f0df4b6e101b301c46a4ecf17e`](https://github.com/FlorianBruniaux/youtube-video-insights/tree/c64f2bc8efdf79f0df4b6e101b301c46a4ecf17e), package version 0.2.0. This is the public `main` snapshot inspected for the image, not a claim about a new release.

| Visible claim | Public implementation or documentation at the baseline |
|---|---|
| Video, playlist or channel; preview and confirmation; VTT and metadata via yt-dlp | [README: Start here and acquisition](../../../README.md#start-here), [`acquisition.py`](../../../src/yt_insights/acquisition.py), [`downloader.py`](../../../src/yt_insights/downloader.py) |
| Local SQLite catalog and timestamped FTS5 passages; search without an LLM | [README: Four local data layers](../../../README.md#four-local-data-layers), [`catalog.py`](../../../src/yt_insights/catalog.py), [`search/`](../../../src/yt_insights/search/) |
| Local assessment reads evidence, coverage and discovery freshness without calling YouTube or an LLM | [`assess_local()` and `_freshness()`](../../../src/yt_insights/research/assessment.py), [`ResearchWorkflow.start()`](../../../src/yt_insights/research/workflow.py) |
| Human sufficient/refresh decision; refresh discovery separate from exact-ID approval | [`decide()`, `discover()`, `approve()`](../../../src/yt_insights/research/workflow.py), [`decide_sufficiency()` and `approve_candidates()`](../../../src/yt_insights/research/store.py) |
| At most 10 discovery candidates | [`_MAX_CANDIDATES = 10`](../../../src/yt_insights/research/discovery.py), `discover(... limit=10)` in [`workflow.py`](../../../src/yt_insights/research/workflow.py) |
| Separate approval of 1 to 5 exact IDs; cancel or remain pending | [`approve_candidates()`](../../../src/yt_insights/research/store.py), [`approve()` and `cancel()`](../../../src/yt_insights/research/workflow.py) |
| Only approved sources acquired; index refresh and reassessment | [`acquire()`, `_continue_acquisition()`, `_finish_reindexing()`, `_assess_session()`](../../../src/yt_insights/research/workflow.py) |
| Deterministic dossier and manifest with sources, timestamps and coverage limits | [`export_dossier()`, `_render_dossier()`, `_manifest_payload()`](../../../src/yt_insights/research/dossier.py) |
| CLI, bilingual local web app, loopback address, read-only MCP for assistant clients | [README: Local web research flow](../../../README.md#local-web-research-flow), [`web/server.py`](../../../src/yt_insights/web/server.py), [`mcp_server.py`](../../../src/yt_insights/mcp_server.py) |
| Optional local/cloud LLM insights, Markdown reports and Shorts suggestions | [`analyzer.py`](../../../src/yt_insights/analyzer.py), [`reporter.py`](../../../src/yt_insights/reporter.py), [`shorts.py`](../../../src/yt_insights/shorts.py), [`backends/`](../../../src/yt_insights/backends/) |
| Existing subtitles, no audio transcription; coverage is not quality; dossiers excluded from indexes | [README: product boundaries](../../../README.md), [`dossier.py`](../../../src/yt_insights/research/dossier.py), [`search/corpus.py`](../../../src/yt_insights/search/corpus.py) |

## Diagram interpretation and limits

- The first row shows initial collection and local preparation. Research then starts from prepared local indexes. No acquisition is implied by a local assessment.
- The sufficient branch completes the session. Dossier export is an available explicit action, not an automatic write or a required completion step. Export is also supported for eligible waiting sessions; this overview does not enumerate every exportable state.
- Acquisition and index refresh can fail. The image shows the successful refresh path; partial failures and manual recovery remain documented in the README and implementation. It promises neither successful YouTube acquisition nor complete coverage.
- Reassessment and its new human question are written in the final refresh card. No return connector implies repeated acquisition of already recorded outcomes.
- Coverage summarizes bounded local evidence. Discovery freshness concerns the last successful discovery, not the truth or quality of a source. Critical source review is planned and not depicted as implemented.
- Optional LLM analysis has a configurable transcript character budget (default 10,000). Long-form analysis is not chunked. The infographic makes no full-transcript LLM analysis claim.
- No hosted interface, writable MCP, audio transcription, vector retrieval, automated quality verdict or cross-corpus paper federation is claimed.

## Existing visual inventory

- `yt-insights-workflow.jpg`: previous English dark/neon raster, inspected before replacement in the README. Its high-level six-stage flow and human gate are relevant, but it groups discovery and approval and gives no explicit source-quality limitation. Retained as a historical asset.
- `cumulative-research-workflow.mmd`: existing detailed Mermaid source, preserved unchanged. It retains resumable, cancel and reassessment branches omitted from the overview. It is not a pixel source for the new raster.
- No translated README or localized workflow image is tracked at this baseline. The application has FR/EN interface copy; no application assets were regenerated.
- Visual direction uses ivory paper, graphite, orange, condensed headings, hard shadows and useful pencil sketches. No functional content from another project is reused.
