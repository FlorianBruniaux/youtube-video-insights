# Workflow infographic provenance

Status: **accepted after local connector correction and integrated in the README**.
The two native Gemini responses remain unchanged and retain their original
rejection history. The delivered PNG is a reviewed derivative of the second.

## Sources and generation

- Public project baseline: `c64f2bc8efdf79f0df4b6e101b301c46a4ecf17e`, package 0.2.0.
- Language: English, matching the principal README. No translated README or localized workflow raster was found. The application's FR/EN interface is untouched.
- [Public source-linked fact inventory](prompts/yt-insights-workflow.facts.md).
- First [self-contained prompt](prompts/yt-insights-workflow.attempt-1.en.txt) and [native rejected JPEG](originals/yt-insights-workflow.attempt-1.rejected.jpg).
- Second [self-contained prompt](prompts/yt-insights-workflow.en.txt) and [native rejected JPEG](originals/yt-insights-workflow.attempt-2.rejected.jpg).
- Generation date: 2026-12-01. Model requested by the existing unmodified CLI: `gemini-3-pro-image`. One final image returned per CLI invocation, aspect argument `3:2`; no image inputs, private corpus, correspondence or private project facts supplied.
- Both responses: JPEG, 1264 × 848 native pixels. The CLI wrote them under a PNG suffix; the preserved files above retain the original bytes with a truthful JPEG extension. This metadata mismatch does not require regeneration.

## Review and local correction

Both native images were opened and read. The visible pipeline claims and
numeric bounds were checked against the public implementation. The intended
main diagram has seven directed connectors, no acquisition loop, a separate
refresh decision and exact-ID acquisition approval. The optional dossier is an
output, not a source to ingest.

1. First render: body copy and main workflow readable, but the decision panel
   is yellow/amber rather than the specified vivid orange. The collection
   sketch also contains an unrequested small text label. Rejected before
   integration. Its seven main connectors otherwise followed the brief.
2. Second render: orange and sketch text improved. An extra approval-to-index
   refresh arrow creates an unintended second connection from APPROVE to
   ACQUIRE. The decision-to-output connector starts alongside the question
   instead of the sufficient answer. The collection sketch contains extra
   downward arrows outside the closed connector inventory. Native response
   rejected before integration. No third generation request was made.
3. Local correction: the [editable SVG overlay](yt-insights-workflow.repair.svg)
   references the preserved second JPEG using a relative path. It copies nearby
   paper texture to remove the extra approval connector, connects the sufficient
   answer to the existing output arrow, and redraws the collection document
   sketch without arrows or writing. No visible copy or project claim changed.
   The overlay is a graphics source, not a new Gemini prompt.
4. The [delivered PNG](yt-insights-workflow.png) was rendered locally from that
   SVG with Chromium at 1264 × 848, the native dimensions. It was opened and read
   at native size and at 1000 pixels wide. All seven main connectors were traced
   and the text inventory checked, including the limits and numeric bounds.
   No upscaling, cropping, additional model call or paid edit was used.

The existing [dark English workflow raster](yt-insights-workflow.jpg) and
[detailed Mermaid source](cumulative-research-workflow.mmd) are preserved.
No runtime code, global instructions, skills, hooks or CLI configuration changed.
An optional macOS Vision OCR attempt failed with a framework error; no OCR pass
is claimed. Text inspection was visual.

To render the editable source, open the SVG in a browser with its `originals/`
directory alongside it, at its declared 1264 × 848 canvas. Export at native
size. The README uses the self-contained PNG and does not depend on an external
renderer, a personal filesystem path, or a remote image service.

## Cost and evidence limits

- Logical Gemini generation calls: **2**. Provider/API errors: **0**.
- Successful final image responses: **2**. Native responses accepted directly: **0**. Native responses rejected: **2**. Reviewed local derivative delivered: **1**.
- [Official Standard pricing](https://aistudio.google.com/docs/pricing#gemini-3-pro-image), checked 2026-12-01: USD 0.134 per 1K/2K image for the requested model.
- Estimated image-output cost: **2 × USD 0.134 = USD 0.268**. Input tokens, text/thinking and taxes are excluded. This is a rate-based estimate, not verified billing. The CLI does not retain returned usage metadata, so actual billed usage is **UNKNOWN**.
- Source review is a static documentation/code check. It does not establish a successful live YouTube acquisition, runtime quality, or a new human relevance evaluation. Runtime tests were not rerun for this image-only documentation change.

## SHA-256 receipts

See [the portable generation record](prompts/yt-insights-workflow.generation.json)
for prompt, native-image, editable-overlay and final-image hashes, dimensions
and per-attempt status. Hashes identify the exact reviewed bytes; semantic
acceptance comes from the inspection described above.
