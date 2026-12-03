# Changes

## 2026-12-03 repository hygiene

- Add a root `.gitattributes` following the line-ending policy already documented in `espectre-collect/.gitattributes`: `.cmd` blobs stay CRLF, `.ps1` check out CRLF, and `.npz`/`.png`/`.zip` are declared binary.
- Re-encode `capture/WiFiPresence-Start.cmd` and `live-mvp/run.cmd` to CRLF so GitHub ZIP downloads remain cmd.exe-safe.
- Add the CI workflow badge to the README and a favicon placeholder to the four HTML pages to remove `favicon.ico` 404s.
- No data, model, gate, or runtime behavior change; all public pilot bytes remain unchanged and the existing verification suite passes unmodified.

## 2026-11-19 continuous live detection and course evidence

- Add a single start/stop switch for continuous local detection and retain durations for existing API callers.
- Publish the local empty-reference, quality diagnostics and limited transport recovery changes. File replay retains the frozen model.
- Summarize the public pilots, private-study aggregates, live demonstration and course evidence gaps in [the progress report](reports/PROGRESS-2026-11-19.md).

## 2026-11-05 independent repository

- Extract project-only history into SaMappp/WiFiPresence and update canonical source links.
- Preserve all existing public pilot bytes, exclusions, software safeguards and experimental limitations. New recordings, models and private logs remain outside the repository.
- Add an automated offline/public-code verification workflow. Keep the existing website as a static entry and the old source directory as an archival copy.

## 2026-10-29 presence research workbench

Added small-model training/readiness/audit/inference commands, file input and local interface, bounded live raw receiver with explicit cleanup/readback, and 20 scientific-boundary/integration tests. Real fitting is refused for the unchanged pilot corpus. Synthetic fixtures remain isolated. This extends research tooling and does not assert validated presence or interference rejection.

## 2026-10-22 public progress revision

Added portable source/capture adapters, six real pilot and two excluded diagnostic files, redacted session records, field confirmations, initial quality results, explicit exclusions, source notices, current requirement/course checks, and updated handoff/status documents. Personal-site files are outside this change. Original local October 16 documents/PPTX remain historical course submission drafts. No research threshold was relaxed, no real model fitted, and no new experiment or instructor message was performed during packaging.

## 2026-11-05

- Publish the bounded live MVP code, static project entry, local launch scripts and updated documentation.
- Keep new raw data/models private; retain original public pilots byte-for-byte.
- Strengthen stop/cleanup races and raw-session ownership checks; keep UNKNOWN and known false-positive limitations explicit.
