# Coin Analyzer

[![Tests](https://github.com/adamo-sys/coin-analyzer/actions/workflows/tests.yml/badge.svg)](https://github.com/adamo-sys/coin-analyzer/actions/workflows/tests.yml)

Coin Analyzer is a local-first Python desktop application for managing a coin and banknote collection, tracking exact acquisition costs, understanding portfolio coverage, and asking grounded natural-language questions about collection data.

The project combines practical collector workflows with disciplined software engineering: deterministic analytics, backward-compatible JSON persistence, optional cloud AI, and explicit privacy boundaries.

## Current capability and qualification status

Manual-first collection entry, editing, search and persistence are implemented in source; recognition and cloud AI are optional. The Windows setup instructions below describe the source-supported workflow, not proof of successful setup on every host. The current manual-first Windows MVP candidate remains blocked pending dependency and runtime qualification.

In the frozen [Recognition30 v2 grounded baseline](https://github.com/adamo-sys/coin-analyzer/blob/2ea1917ab702809b4e2961c55bf9507297e7257e/docs/recognition30-v2-baseline-closeout.md), 1 of 30 specimens was fully identified correctly, 29 abstained, and none received an unsafe wrong identification. The correct candidate appeared in the top 10 for 11 of 30 specimens (Recall@10: 36.7%). This conservative, oracle-catalogue benchmark is not a production accuracy or safety guarantee; recognition remains advisory and collector confirmation is required.

## See it in action

| Main application | Portfolio Analytics |
| --- | --- |
| ![Main Coin Analyzer application](docs/screenshots/main-application.png) | ![Portfolio Analytics](docs/screenshots/portfolio-analytics.png) |

| Ask My Collection | Short demonstration |
| --- | --- |
| ![Ask My Collection with grounded evidence](docs/screenshots/ask-my-collection.png) | ![Short Ask My Collection demonstration](docs/screenshots/ask-my-collection-demo.gif) |

*All screenshots and demonstrations use synthetic collection data. No real collection records, API keys, or personal information are shown.*

## Quick start on Windows

### Requirements

- Windows
- Git, or download and extract the source ZIP
- Python 3.12 or newer (3.x)
- Tkinter, normally included with the Windows Python installer

### Install and run

```powershell
git clone https://github.com/adamo-sys/coin-analyzer.git
cd coin-analyzer

py -3.12 -m venv .venv

.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe coin_collection_gui.py
```

If `py` is unavailable or cannot find Python 3.12, use the installed
interpreter directly. Run `python --version` to confirm that it reports
Python 3.12 or a newer Python 3 version, then replace the `py` line with
`python -m venv .venv`. If `python` is unavailable, use the full path to
the installed `python.exe` in both commands.

If you downloaded the source ZIP, open PowerShell in the extracted folder
and start with the virtual-environment step. After installing dependencies, you
can also double-click `Launch_Coin_Analyzer.bat`.

### Add your first coin manually

Recognition is optional. After starting the desktop app, you can enter and save
what you know without running a detector or configuring AI:

1. Put your photographs in a permanent folder before selecting them. Click
   **Add Photos** to attach one or more images; selecting photos does not save a record.
2. Type the **Country**, **Denomination**, **Year**, **Grade**, and **Notes** you
   know in **Coin Details**. Leave unknown information blank.
3. Click **Save to Collection**. Wait for **Coin added to collection**, then
   dismiss the message. The form clears and the saved row appears in **Collection**.
4. Type a year, country, or saved ID in **Search:**. Select the matching row and
   click **View Details** to reopen its metadata and photographs. Select each
   photo row in **Item Details** to see its preview.
5. After closing the app, start it again from the same project folder and repeat
   the search. Use **Edit Item** and its **Save** button to change an existing record.

Ordinary first entry stores references to the selected source photographs; keep
those files at their original paths. Back up the files separately as well as
`data/collection.json`. **Backup packages contain photo references and metadata,
not photograph file contents.** Restoring a package does not restore the photos.

See [Your first coin: add, save, find, and reopen](USER_GUIDE.md#your-first-coin-add-save-find-and-reopen)
for the full walkthrough and [Backup and recovery](docs/BACKUP.md) for coverage.
These instructions describe the current source-supported workflow; they do not
claim completed native, packaged, or novice acceptance.

If the app does not start, run the offline Doctor with the same interpreter.

```powershell
.\.venv\Scripts\python.exe -m coin_analyzer_doctor --json
```

## Why this project exists

Collectors often spread their records across spreadsheets, photographs, notes, price references, and memory. That makes simple questions surprisingly difficult:

- Do I already own this coin?
- Is a candidate a duplicate or a meaningful upgrade?
- What did I actually spend, including shipping, tax, and buyer's premium?
- How complete is my acquisition history?
- Which holdings can be compared without mixing currencies or inventing valuations?

Coin Analyzer brings those workflows into one Windows desktop application. The core works locally without an account or network connection. When the optional Ask My Collection integration is enabled, natural-language answers remain grounded in deterministic Python tools rather than model-generated calculations.

## Project at a glance

| Metric | Value |
| --- | --- |
| Language | Python |
| Desktop UI | Tkinter |
| Storage | Local JSON |
| AI | Optional OpenAI Responses API |
| Architecture | Local-first with an explicit optional cloud boundary |
| Financial arithmetic | `Decimal` acquisition money |
| Primary platform | Windows |

## What it helps you do

### Keep a usable collection record

Add, edit, search, inspect, import, and export coin and banknote records. Items support multiple photographs, collection metadata, grades, quantities, references, comments, and backward-compatible optional fields.

The live collection is stored in `data/collection.json`. It is local runtime data, ignored by Git, and created automatically on the first successful save.

### Track the real cost of acquisitions

Record purchase price, shipping, buyer's premium, tax, acquisition date, source, and currency. Monetary components use `Decimal`, reject invalid or negative values, preserve entered precision, and produce a derived read-only total.

Missing cost remains different from an explicitly recorded zero-dollar acquisition. Currencies remain separate; Coin Analyzer does not silently convert or combine them.

### Understand portfolio coverage

Portfolio Analytics reports:

- Exact recorded costs grouped by currency
- Acquisition cost, date, source, and legacy-estimate coverage
- Source and acquisition-year breakdowns
- A bounded comparable-CAD subset with explicit exclusions
- Approximate estimated gain/loss and ROI only where the stored data is comparable
- Collection growth, series progress, health, risks, and suggested focus areas

Legacy `estimate_cad` values remain approximate. Portfolio reports do not perform exchange-rate conversion, market forecasting, tax analysis, or investment advice.

### Make collection-aware decisions

Deterministic collection engines identify likely duplicates, better-grade upgrade candidates, known date-run gaps, want-list matches, acquisition priorities, and collection-quality opportunities. Supporting workflows include collection dashboards, acquisition review, listing analysis, deal ranking, photo-assisted entry, Photo Inbox, Image Assessment, Canadian reference providers, Connected Data, and confirmed observations.

OCR and image-recognition utilities are experimental or advisory. Pixel-derived output never becomes an authoritative collection fact without review.

### Ask grounded natural-language questions

Ask My Collection supports standalone questions such as:

> How many Canadian one-cent records are in my collection?

> Which 1967 holdings are duplicates?

> Show my recorded acquisition cost by currency.

> What percentage of my records have acquisition costs?

> Show the comparable-CAD portfolio summary.

The language model interprets the question and explains evidence. It does **not** calculate collection totals or modify collection records. Deterministic Python engines remain the source of truth, and verified tool summaries remain visible alongside evidence identifiers and limitations.

If a model explanation introduces unsupported numeric wording or fails validation, Coin Analyzer falls back to deterministic tool text.

## Engineering highlights

- **Local-first architecture:** collection management, persistence, analytics, and intelligence work without cloud services.
- **Grounded AI:** the model plans and explains; allowlisted deterministic tools calculate.
- **Exact money:** acquisition components use `Decimal`, not binary floating point.
- **Derived totals:** `total_cost` cannot become stale because it is calculated from its components.
- **Backward compatibility:** older JSON and CSV records load without migrations or fabricated acquisition data.
- **Atomic persistence:** collection writes use a validated temporary-file replacement workflow.
- **Optional dependency isolation:** core startup and CI do not require the OpenAI SDK or an API key.
- **Regression coverage:** automated tests cover backend, persistence, workflows, integrations, and headless GUI behavior.
- **OCR review package boundaries:** Sprint 19 adds AST-based import-boundary enforcement for OCR review workflow, persistence, and desktop integration modules.
- **Decision records:** accepted architectural choices are documented as ADRs.

## How grounded AI works

```mermaid
flowchart LR
    U["Collector"] --> GUI["Tkinter application"]
    GUI --> C["CoinCollection"]
    C --> P["Atomic local JSON persistence"]
    GUI --> W["CollectorWorkspace and legacy-integrated workflows"]
    W --> E["Deterministic intelligence and portfolio engines"]

    GUI --> A["Ask My Collection"]
    A --> Q["Structured query plan"]
    Q --> T["Allowlisted read-only tools"]
    T --> E
    E --> B["Bounded sanitized evidence"]
    B --> X["Grounded explanation"]

    O["Optional OpenAI Responses API"] -. planning and explanation .-> A
```

The current GUI is intentionally described as it exists: it directly owns several collection workflows while selected panels use `CollectorWorkspace` as a unified service layer. The architecture documentation distinguishes implemented coupling from future dependency guardrails.

## Privacy model

Core use is local. Ask My Collection introduces an optional, explicit cloud boundary.

Planning requests send only:

- The standalone question
- System instructions
- Schemas for eleven allowlisted read-only tools

Explanation requests send only:

- The standalone question
- System instructions
- Bounded sanitized tool results
- Evidence identifiers, limitations, and truncation status

The adapter does not send complete collection records, notes, comments, images, absolute paths, credentials, local state files, or conversation history. Requests use `store=False`, and each question is treated as standalone.

A controlled live-provider acceptance test using 10 synthetic records and `gpt-5.6` completed six representative questions with exact agreement between model wording and deterministic results. The sample used 12 successful provider calls, averaged approximately 5.4 seconds end to end per question, and cost approximately US$0.083 at the published rates available during the test. These figures are acceptance observations, not performance guarantees.

## Optional Ask My Collection setup

Core collection management does not require an API key or AI dependency.

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements-ai.txt
$env:OPENAI_API_KEY = "<your-api-key>"
$env:COIN_ANALYZER_OPENAI_MODEL = "gpt-5.6"
.\.venv\Scripts\python.exe coin_collection_gui.py
```

Set the credential only in the launching environment. Do not place it in source files, screenshots, fixtures, or documentation. Provider availability, pricing, and model support are external dependencies and may change.

## Testing

Run the complete `unittest` suite from the repository root:

```powershell
.\.venv\Scripts\python.exe -m unittest discover -s . -p "test_*.py"
```

The [v1.1.0 release](docs/releases/v1.1.0.md#release-validation) recorded **4,833 passing tests** from 4,857 discovered, with 24 skips on native Windows. Normal tests use isolated fixtures, temporary directories, and fake AI adapters; they do not load the live collection or make provider calls.

See [TESTING.md](TESTING.md) for fixture, OCR experiment, GUI, and manual-acceptance guidance.

## Current boundaries

- Windows is the primary supported desktop platform.
- `coin_collection_gui.py` is the supported GUI entry point; `main.py` and `gui.py` are legacy or experimental surfaces.
- The integrated Tkinter GUI still owns several workflows directly; the service layer is not yet its exclusive dependency.
- Collection storage is single-user local JSON, not a concurrent database.
- Users are responsible for independent backups of live collection data and photographs.
- Acquisition currencies are reported separately; no exchange-rate conversion is performed.
- Legacy estimates are approximate and are not live market valuations.
- Ask My Collection is read-only, session-only, and provider-dependent. UI cancellation ignores a late response but does not terminate an in-flight HTTP request.
- OCR, recognition, grading, and template experiments require collector review and may have optional local dependencies.
- OCR review import boundaries are enforced with dedicated AST-based boundary tests in `tests/test_sprint19_ocr_review_package_boundaries.py`.

## Repository tour

| Path | Purpose |
| --- | --- |
| [`coin_collection_gui.py`](coin_collection_gui.py) | Supported Tkinter application entry point and integrated presentation/controller layer |
| [`coin_collection.py`](coin_collection.py) | Collection model, acquisition validation, import/export, and JSON persistence |
| [`collector_workspace.py`](collector_workspace.py) | Unified service layer used by selected panels and workflows |
| [`grounded_collection_assistant.py`](grounded_collection_assistant.py) | Provider-neutral grounding, tool allowlist, evidence, and validation |
| [`portfolio_performance.py`](portfolio_performance.py) | Deterministic portfolio and financial analytics |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Current architecture, data flows, subsystem boundaries, and extension points |
| [`USER_GUIDE.md`](USER_GUIDE.md) | Detailed collector workflows and application guidance |
| [`TESTING.md`](TESTING.md) | Test strategy, fixtures, commands, and manual checks |
| [`docs/adr/`](docs/adr/) | Accepted architecture decision records |
| [`docs/ENGINEERING_PLAYBOOK.md`](docs/ENGINEERING_PLAYBOOK.md) | Contribution workflow, review gates, testing, and release practices |
| [`ROADMAP.md`](ROADMAP.md) | Durable product direction and future candidates |
| [`RELEASE_HISTORY.md`](RELEASE_HISTORY.md) | Historical internal development milestones |

## Key architectural decisions

- [ADR-001: Local-first architecture](docs/adr/ADR-001-local-first.md)
- [ADR-002: JSON over SQLite](docs/adr/ADR-002-json-over-sqlite.md)
- [ADR-003: Decimal representation for money](docs/adr/ADR-003-decimal-money.md)
- [ADR-004: Derived acquisition totals](docs/adr/ADR-004-derived-acquisition-totals.md)
- [ADR-005: Portfolio financial comparability](docs/adr/ADR-005-portfolio-financial-comparability.md)
- [ADR-006: Grounded collection assistant](docs/adr/ADR-006-grounded-collection-assistant.md)

## Project direction

The internal `v8.x` and `v9.x` labels document historical development phases. Public semantic-version release preparation is tracked separately and will not rewrite that history. Runtime provenance uses the public semantic-version line; unreleased development builds use the latest published version with a `+dev` suffix.

See the [roadmap](ROADMAP.md) for current direction. Feature candidates require repository inspection, explicit acceptance criteria, and an approval gate before implementation.

## Contributing

Start with the [Engineering Playbook](docs/ENGINEERING_PLAYBOOK.md) and use the repository's engineering-change issue template. Changes are expected to preserve backward compatibility, include proportionate regression coverage, and remain small enough to review as one coherent decision.

## License

Licensed under the [Apache License 2.0](LICENSE).


### Offline Doctor

Run `python -m coin_analyzer_doctor` with the project interpreter for safe local
runtime diagnostics. Optional OCR/AI limitations do not block core readiness.
The default does not inspect your collection or create persistence probe files;
configured AI remains unverified and no network request is made.

```powershell
.\.venv\Scripts\python.exe -m coin_analyzer_doctor --json
.\.venv\Scripts\python.exe -m coin_analyzer_doctor --collection "C:\my-collection\collection.json"
.\.venv\Scripts\python.exe -m coin_analyzer_doctor --collection "C:\my-collection\collection.json" --managed-images "C:\my-collection\coin_photos\collection"
.\.venv\Scripts\python.exe -m coin_analyzer_doctor --probe-directory "C:\my-collection"
```

Paths explicitly opt in to read-only collection/image checks or an owned,
disposable write/lock probe. Images require a selected collection. No live lock
is acquired or repaired, no image is decoded, and no collection is modified.
Missing first-run storage is not corruption. A successful disposable probe does
not guarantee a later live save. Cleanup failures are reported for manual review.

`--json` emits one schema-version-1 document with stable diagnostic IDs and no
private paths/content. Exit codes: **0** core and requested required checks pass
(optional limitations may show **degraded**); **1** a required check is unavailable
or unverified; **2** invalid arguments. Unrequested storage checks stay unverified.
See [the readiness contract](docs/architecture/RUNTIME_READINESS.md) for limits.
