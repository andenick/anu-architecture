# Anu Architecture — Specification

> **Standalone version.** Anu Architecture is a member skill of the
> [Anu Framework](https://github.com/andenick/anu-framework). This repo
> extracts it as an independent, installable tool for users who want the
> 8-phase scaffold without adopting the full framework.

---

# Anu Architecture

*Lineage: pre-release v1.1 -> AnuData Architecture v2.0 (May 2026) -> Anu Architecture v2.1 (May 2026 — renamed for framework-name consistency).*

*This document specifies the architecture, not a particular release of the tool. For the version you have installed, run `anu-architecture --version`; for what changed between releases, see [`../CHANGELOG.md`](../CHANGELOG.md).*

## Description

Anu Architecture is a standardized, self-contained architecture for bespoke econometric data construction and analysis projects. It lives inside a project's `Technical/AnuArchitecture/` folder and provides a unified, chronological, self-documenting framework where every script, dataset, output, and decision is tracked in a single contained structure.

### Core Principles

1. **Containment**: Everything in one folder. Zip it and hand it to a reviewer.
2. **Chronological Legibility**: Numbered scripts run in a defined order. Anyone can reconstruct the pipeline.
3. **Separation of Concerns**: Raw data is never modified. Manual adjustments are clearly delineated from programmatic processing.
4. **Reproducibility Without Agents**: The entire pipeline runs via a single master orchestrator (e.g., `Rscript run.R` or `python run.py`) without AI agent intervention.
5. **Audit Trail**: Every transformation, parameter choice, and model run is logged in structured JSON.
6. **Exploration Preservation**: Exploratory work feeds `data/scratch/` (ephemeral); conclusions go to DECISION_LOG.md. E## scripts are never deleted — they are the permanent record of the research process.
7. **No Synthetic Data**: Every value in every CSV must come from a real, documented source. If data is unavailable, the series is `data_unavailable` — never filled with trends, noise, or estimates. Missing data is a gap to be resolved, not a hole to be papered over. `np.random` in a data construction script is always wrong.
8. **Public Reproducibility**: Every L## script must either call a public API or include a comment with the public download URL. No private or machine-local data paths in the pipeline. If data comes from a non-API source, the L## header must include a `PUBLIC SOURCE:` line with the URL where anyone can obtain this data. Retrofitting this onto a finished project is far more expensive than doing it from the first script.
9. **Source Specification Before Code**: Before writing any L## or P## script, produce a Source Specification listing: variable name, source agency, table/series ID, units, frequency, URL, and date range. This is the contract the code must fulfill. Writing the code first and checking it against the source documentation afterwards reliably produces silent concept mismatches — in one unpublished internal pilot, roughly a fifth of the constructed series were affected. Treat that proportion as indicative of the failure mode, not as a measured benchmark: it comes from a single project and is not independently auditable.
10. **No Proxies Without Justification**: If the exact source is unavailable, document why and what proxy is used. Proxies must be flagged in project_registry.json with `"proxy": true` and a justification. CPI is not PPI. Earnings is not compensation. Yield is not total return. Every concept substitution degrades faithfulness.

## Execution and evidence requirements

Keep raw inputs read-only. Save manual adjustments separately so a reader
can trace a final observation back to the original file. For each source,
record the version or retrieval date, file hash, units and transformations.
If you lack access to a source, document the gap. Resume loading only when
you have a verified copy or access to the documented source.

An independent reviewer should inspect the source and identify the exact
files they reviewed by hash. Record who did the work and which tools they
used. Keep earlier attempts and repeat the affected checks when you change
a file. The standalone CLI creates project scaffolding and runs mechanical
checks. The full framework handles certification and STEP_LOG records.

The generated Python runners and CLI look for phase scripts numbered 01
through 99. They skip the 00 orchestrator so it cannot call itself. In
Setup, the S prefix identifies a script.

Before sharing an export, check the distribution rights for each series
and variant. A code license does not grant distribution rights to the
underlying data. Keep the complete audit trail internally and exclude
restricted material from the public copy. The CLI's `audit` command checks
reproducibility. Obtain the owner's approval separately for each delivery
destination.

## When to Use

- **Original econometric research**: Panel econometrics, time-series analysis, empirical testing
- **Long-running research projects**: Multi-test empirical studies with robustness requirements
- **Complex data construction**: Multi-source panel building, cross-dataset linking
- **Any project requiring**: Reproducibility, audit trail, validation, manual adjustment tracking

**NOT for**: Replicating published data series (use Anu Replicator for that — see Relationship section).

## Relationship to Anu Framework

Anu Architecture is a **first-class skill within the Anu Framework**, complementing Anu Replicator:

| | Anu Replicator | Anu Architecture |
|---|---|---|
| **Purpose** | Replicate published data series (e.g., the statistical appendices of a published book) | Original econometric research and empirical analysis |
| **Phases** | L## + P## + V## + M## (4 phases) | S## + L## + P## + V## + M## + A## + O## + E## (8 phases) |
| **Central config** | `series_registry.json` | `project_registry.json` |
| **Language** | Python only | Any (R, Python, Stata, Mixed — user-configured) |
| **Validation** | Reference value checks inside P## | Dedicated V## phase with standardized checklist |
| **Analysis** | Not applicable (replication only) | Full econometric estimation, robustness, diagnostics |
| **Home** | `Technical/ANU_REPLICATOR/` | `Technical/AnuArchitecture/` |

A project can have **both** `Technical/ANU_REPLICATOR/` and `Technical/AnuArchitecture/`. They share the L##/P## naming convention and auto-discovery pattern but serve different purposes.

Anu Architecture **borrows** from Anu Replicator:
- L##/P## naming and glob-based script auto-discovery
- `paths.R`/`paths.py` centralized path management
- LOAD_LOG.json / PROCESS_LOG.json audit trails
- Result dict pattern (status, outputs, validation)
- Config-driven pipeline (registry JSON as single source of truth)

Anu Architecture **adds**:
- Validation as a first-class phase (V##)
- Manual adjustment tracking with audit manifest (M##)
- Analysis/robustness/diagnostics (A## + V## post-analysis)
- Exploration preservation (E##)
- Intermediate data checkpoints (int-data/)
- Standardized pre/post-analysis checklist
- Language-agnostic design

### Legacy folder name

Projects scaffolded before the May 2026 rename used `Technical/AnuData/` rather than `Technical/AnuArchitecture/`. Both layouts are functionally identical; the framework does not force a migration. Tooling that walks a project tree should recognize either folder name.

---

## The Eight Prefixes

The table below is the reads/writes contract. For what each phase *means*
— and what belongs in it versus the phase next door — [`THE_8_PHASES.md`](THE_8_PHASES.md)
is canonical.

| Prefix | Name | Purpose | Reads From | Writes To |
|--------|------|---------|------------|-----------|
| **S##** | Setup | Package installation, workspace config, environment variables, API keys, path validation | (system) | `logs/setup/` |
| **L##** | Load | Load raw data from files AND APIs into standardized format. Handles caching, vintage tracking. Every L## must document: Public Source URL, API endpoint params, units, vintage date. | `data/user-inputs/` + external APIs + project `Inputs/` | `data/raw-data/` |
| **P##** | Process | Clean, transform, merge, reshape, construct analysis-ready datasets | `data/raw-data/` | `data/int-data/` + `data/final-data/` |
| **V##** | Validate | Data integrity, completeness, distributions, cross-checks. Also includes **model diagnostics** after analysis (Sargan, AR tests, Hausman, specification tests). | `data/final-data/` or `outputs/analysis/` | `logs/validation/` + `outputs/validation/` |
| **M##** | Manual Adjust | Documented, justified manual corrections with full audit trail. High standard of proof. Never modify `final-data/` — always write to `adjusted-final-data/`. | `data/final-data/` | `data/adjusted-final-data/` |
| **A##** | Analyze | Econometric estimation, statistical tests, model fitting. Includes **robustness** (specification curves, sensitivity, alternative estimators) and **comparison** (cross-model/cross-theory adjudication). | `data/final-data/` or `data/adjusted-final-data/` | `outputs/analysis/` |
| **O##** | Output | Publication-quality tables, figures, reports, LaTeX, PDF generation. Includes comparison outputs. **O## runs LAST after everything else.** | `outputs/analysis/` | `outputs/deliverables/` |
| **E##** | Explore | Standalone exploratory scripts. New data sources, methods, visualizations, prototypes. Outputs are **ephemeral** (go to `data/scratch/`). E## scripts are never deleted. | Any | `data/scratch/` |

## Running Order

```
S## -> L## -> P## (+ E## runs concurrently) -> V## -> M## -> A## -> V## (diagnostics) -> O## (LAST)
```

- **S##** runs first to ensure environment is ready
- **L##** loads all raw data
- **P##** processes data; **E##** exploration can run concurrently with P## (after L## completes)
- **V##** validates the processed data (first pass: data quality)
- **M##** applies any justified manual adjustments
- **A##** runs all analysis (estimation, robustness, comparison)
- **V##** runs again for model diagnostics (second pass: post-estimation checks)
- **O##** runs **LAST** — generates all final outputs after everything else is complete

## Script Conventions

- **XX01-XX99**: Individual scripts, numbered to reflect execution order. **These are the unit of execution** — the master orchestrator discovers and runs them directly, in numeric order.
- **XX00**: *Optional* per-phase convenience runner. It runs XX01-XX99 for its own phase only, so you can execute one phase by hand (`python code/loading/L00_run_all.py`). The master orchestrator **skips XX00** — if it did not, every script would run twice. XX00 files are scaffolded for Python projects; R and Stata scaffolds rely on the master orchestrator alone.
- **Numbers mean execution order, nothing else.** No reserved ranges, no semantic sub-bands. If you need to insert between XX03 and XX04, renumber the phase and follow the Renumbering Protocol below.
- Every script must include a standard header block declaring Purpose, Inputs, Outputs, and Dependencies (see Script Header Standard below).
- Naming pattern: `XX##_descriptive_name.ext` (e.g., `L01_load_fred_indpro.py`)
- File extension determined by project language config (`.R`, `.py`, `.do`, `.jl`)
- **Letter suffixes (A01b, P03b) are NOT allowed** — they are invisible to the orchestrator glob and break pipeline discovery. Renumber instead.
- **Only the 8 defined phase prefixes are valid**: S, L, P, V, M, A, O, E. Do not invent new prefixes (e.g., no "N##" for robustness — use A## instead).

## Script Header Standard

Every script (XX01+, not XX00 orchestrators) must begin with a header block:

```python
"""
P07: Construct Marxian Variables
================================
Phase:   Processing
Purpose: Compute lending rate, economy profit rate, and interest-profit
         spread for Marxian credit theory tests.

Inputs:
  - data/int-data/unified_panel.parquet  (from P04)
  - data/raw-data/fred_macro.parquet     (from L07)

Outputs:
  - data/int-data/unified_panel.parquet  (adds 3 columns)

Dependencies:
  - P04 must have run (unified_panel must exist)
  - L07 must have run (fred_macro must exist)

Studies: STUDY_04_COINTEGRATION
"""
```

Required fields: Script ID & title, Phase, Purpose, Inputs (with source script in parentheses), Outputs, Dependencies. Studies is optional (A## phase only).

The Dependencies field is the safety mechanism for renumbering — when you renumber P07 to P09, grep for "P07" in all script headers and update.

## Renumbering Protocol

When inserting, removing, or reordering scripts within a phase, complete ALL steps:

1. **Rename files** to new numbers. Example: inserting new P04 between P03 and P04 means rename P04->P05, P05->P06, ..., then create new P04.
2. **Update script headers** — In every renamed script, update the Script ID line. In ALL scripts in the phase, update Dependencies references to reflect new numbers.
3. **Update project_registry.json** — Search for old script IDs in `loading_scripts`, `processing_scripts`, `analysis_scripts` arrays. Update all references.
4. **Update CHECKLIST.md** — Update every `- [x] XX##: description` line that references a changed number.
5. **Update DECISION_LOG.md** — Search for old script IDs in DEC entries. Update references. Add a new DEC entry documenting the renumbering and why.
6. **Update VERSION_LOG.md** — Do NOT rewrite historical entries (they document what existed at that version). Add a note to the current version entry documenting the renumbering.
7. **Preserve logs** — LOAD_LOG.json, PROCESSING_LOG.json: do NOT rename references in old log entries. Old logs reflect what ran at the time. New pipeline runs will produce entries with new script IDs.
8. **Verify orchestrator** — Run `python run.py --dry-run` to confirm all scripts are discovered in the correct order.

---

## `anu-architecture init` — Interactive Setup

`anu-architecture init` prompts for project configuration on the command line. **Language is NOT hardcoded** — you specify the preferred language for each new project. Pass `--yes` to skip the prompts and take the defaults.

### Interactive Prompts

```
$ anu-architecture init

> Project name?
> Language? [R / Python / Stata / Mixed]
> Location? [./<project name>] (default)
> How many studies/tests?
> Study names? (comma-separated)
> Data sources? (comma-separated)
```

### What `anu-architecture init` Creates

1. **Full folder structure** (see Folder Structure below)
2. **Master orchestrator** (`run.R`, `run.py`, or `run.do` per language choice)
3. **`project_registry.json`** with study stubs from user input
4. **`utils/paths.py`** / **`paths.R`** / **`paths.do`** with all path constants
5. **`config/api_keys.env.example`** with placeholder keys and free-registration URLs
6. **`README.md`** with project overview and running instructions
7. **`DECISION_LOG.md`** (empty template with format guide)
8. **`CHECKLIST.md`** (auto-populated from study configuration)
9. **L## stubs** for each data source specified
10. **A## stubs** for each study specified
11. **`.gitignore`** (ignore config/api_keys.env, data/raw-data/api/, data/scratch/, logs/runs/)
12. **XX00 per-phase orchestrators** — Python scaffolds only; they are optional (see Script Conventions)

An empty `docs/` folder is created for study documentation; the METHODOLOGY / DATA_SOURCES / VARIABLE_CODEBOOK / ASSUMPTIONS documents described below are conventions you fill in, not files `init` writes.

---

## Folder Structure

```
Technical/AnuArchitecture/
|
+-- README.md                          # Project overview, running instructions
+-- run.R                              # Master orchestrator (language-specific)
+-- project_registry.json              # Single source of truth for study config
+-- DECISION_LOG.md                    # Structured record of all design decisions
+-- CHECKLIST.md                       # Auto-generated validation/analysis checklist
|
+-- code/                              # ALL scripts
|   +-- setup/          S##            # Package install, env config
|   +-- loading/        L##            # Data loading (files + APIs)
|   +-- processing/     P##            # Data transformation and construction
|   +-- validation/     V##            # Data validation + model diagnostics
|   +-- manual/         M##            # Manual adjustments + ADJUSTMENT_LOG.md
|   +-- analysis/       A##            # Estimation + robustness + comparison
|   +-- outputs/        O##            # Publication-quality outputs (RUNS LAST)
|   +-- exploration/    E##            # Standalone exploration (ephemeral outputs)
|
+-- data/                              # ALL data
|   +-- user-inputs/                   # Specifications, parameters, configs (YAML)
|   +-- raw-data/                      # L## output (never manually edited)
|   |   +-- LOAD_LOG.json
|   +-- int-data/                      # P## intermediate checkpoints
|   |   +-- PROCESSING_LOG.json
|   +-- final-data/                    # Analysis-ready datasets (P## output)
|   |   +-- DATA_DICTIONARY.md
|   +-- adjusted-final-data/           # M## output (clearly separate from final-data)
|   |   +-- ADJUSTMENT_MANIFEST.json
|   +-- scratch/                       # E## ephemeral outputs (cleared periodically)
|
+-- outputs/                           # ALL outputs (internal to Anu Architecture)
|   +-- validation/                    # V## outputs
|   +-- analysis/                      # A## outputs (organized by study/test)
|   +-- exploration/                   # E## summary outputs (optional, non-ephemeral)
|   +-- deliverables/                  # O## outputs (publication-ready)
|       +-- tables/
|       +-- figures/
|       +-- reports/
|       +-- OUTPUT_CATALOG.json
|
+-- utils/                             # Shared utility code (self-contained)
|   +-- paths.R                        # All path constants
|   +-- config_loader.R                # Load registries and YAML configs
|   +-- transforms/                    # Reusable transform functions
|   +-- estimators/                    # Econometric estimation wrappers
|   +-- diagnostics/                   # Post-estimation diagnostic functions
|   +-- io/                            # Data I/O utilities
|   +-- logging/                       # Audit trail utilities
|
+-- logs/                              # Execution and audit logs
|   +-- setup/
|   +-- validation/
|   +-- runs/                          # Timestamped run logs (JSON)
|
+-- shiny/                             # Interactive visualization (optional)
|
+-- tests/                             # Automated tests (optional)
|
+-- docs/                              # Study documentation
    +-- METHODOLOGY.md
    +-- DATA_SOURCES.md
    +-- VARIABLE_CODEBOOK.md
    +-- ASSUMPTIONS.md
```

---

## project_registry.json

Single source of truth for study configuration. `version` is the *project's* own version and is yours to bump; `architecture` is stamped by `anu-architecture init` from the version of the tool that scaffolded the project.

```json
{
  "version": "0.1.0",
  "project": "Project Name",
  "architecture": "Anu Architecture v2.2",
  "language": "R",
  "author": "Author Name",

  "studies": {
    "STUDY_01": {
      "name": "Study Name",
      "method": "Estimation method",
      "dependent_variable": "variable_name",
      "key_prediction": "description",
      "analysis_scripts": ["A01"],
      "status": "PENDING"
    }
  },

  "datasets": {
    "main_panel": {
      "description": "Dataset description",
      "loading_scripts": ["L01", "L02"],
      "processing_scripts": ["P01", "P02"],
      "format": "parquet"
    }
  }
}
```

---

## Data Flow

```
Project Inputs/ (read-only source data)
    | L## (loads, never modifies source)
data/raw-data/
    | P## (transforms)
data/int-data/ (intermediate checkpoints)
    | P## (final construction)
data/final-data/ (analysis-ready)
    | V## (validates)
    | M## (manual adjustments if needed)
data/adjusted-final-data/ (if adjustments applied)
    | A## (estimation + robustness)
outputs/analysis/ (results)
    | V## (model diagnostics)
    | O## (LAST -- formats for publication)
outputs/deliverables/ (tables, figures, reports)
    | manual promote
Project Outputs/YYYY.MM.DD Description/ (dated-folder convention)
```

**Primary data format**: Apache Parquet (fast, compact, preserves types). CSV only for `data/user-inputs/` (human-editable) and final deliverables when CSV is the target format.

---

## Manual Adjustment Standards

Every M## adjustment requires **all five** of:

1. **Specific reason**: Why this adjustment is necessary (not "data looks wrong")
2. **Evidence**: Source documentation proving the adjustment is correct
3. **Original values**: Exact values before adjustment
4. **Adjusted values**: Exact values after adjustment
5. **Reversibility**: Can this be undone? How?

Adjustments are written to `data/adjusted-final-data/` — **never** to `final-data/`. The `ADJUSTMENT_MANIFEST.json` records every adjustment with all five fields. A## scripts must explicitly choose whether to read from `final-data/` or `adjusted-final-data/`.

---

## DECISION_LOG.md Format

Structured entries recording every design decision:

```markdown
## DEC-001: Decision Title (YYYY-MM-DD)

**Decision**: What was decided.

**Rationale**: Why this choice was made.

**Alternatives Considered**:
- Alternative 1 (rejected: reason)
- Alternative 2 (rejected: reason)

**Impact**: What this decision affects going forward.
```

---

## CHECKLIST.md

Auto-generated by `anu-architecture init`, populated from the study configuration. Covers:

- **Pre-Analysis**: All S##, L##, P##, V## items checked
- **Analysis**: All A## studies estimated, diagnostics pass
- **Outputs**: All O## deliverables generated and cataloged

Agents and humans check items off as they complete them.

---

## Output Promotion

When deliverables are ready for the project's root `Outputs/` folder:
1. O## scripts generate publication-ready files to `outputs/deliverables/`
2. Manual copy to `Outputs/YYYY.MM.DD Description/` (dated-folder convention)
3. Decision recorded in DECISION_LOG.md

---

## Master Orchestrator

The master orchestrator (`run.R`, `run.py`, or `run.do`) is the single entry point. The flags a scaffolded orchestrator accepts differ by language — only these exist:

```
# Python (run.py)
python run.py                    # Full pipeline: S -> L -> P -> V -> M -> A -> V -> O
python run.py --dry-run          # List what would execute; run nothing
python run.py --setup-only       # Just S##
python run.py --validate-only    # Just V##
python run.py --from P           # Resume from the processing phase onward

# R (run.R)
Rscript run.R                    # Full pipeline
Rscript run.R --dry-run          # List what would execute; run nothing

# Stata (run.do)
stata -b do run.do               # Full pipeline (no flags)
```

The installed CLI runs the same pipeline language-agnostically, dispatching each script to the interpreter its extension implies:

```
anu-architecture run [--project PATH] [--dry-run] [--validate-only] [--from P]
```

The master orchestrator auto-discovers scripts by glob pattern (e.g., `list.files("code/loading", pattern = "^L[0-9]{2}_.*\\.R$")`) and runs them in numeric order, excluding the optional XX00 per-phase runners so that nothing executes twice.

---

## Integration with Project Structure

- Anu Architecture lives in your project's `Technical/AnuArchitecture/` folder
- Source data read from `Inputs/` (read-only, never modified)
- Published outputs promoted to `Outputs/` (dated-folder convention, e.g. `Outputs/YYYY.MM.DD Description/`)
- **Self-contained**: The entire Anu Architecture folder can be zipped and given to a reviewer

---

## `anu-architecture status`

Check current state of an Anu Architecture project:
- Read `project_registry.json` for study definitions
- Read `CHECKLIST.md` for completion tracking
- Scan `code/` directories for script counts per phase
- Scan `data/` directories for data presence
- Scan `outputs/` for deliverable status
- Report: studies defined, scripts written, data loaded, analyses complete, outputs generated

---

## `anu-architecture checklist`

Display the current CHECKLIST.md with completion status. Useful for agents picking up where a previous session left off.

---

## Public Reproducibility Requirements

### Data Acquisition Priority (MANDATORY for L## scripts)

Every L## loading script must acquire data using this priority order:

1. **PUBLIC API** — Always try first (FRED, BEA, BLS, World Bank, IMF). Requires user-provided API key from `config/api_keys.env`.
2. **DOWNLOADED FILE** — If API unavailable or key missing. Script must document the exact public URL for manual download.
3. **MANUAL EXTRACTION from PDFs/scans** — Last resort, for methodology text or historical data only available in the book PDF.

### L## Script Source Documentation (MANDATORY)

Every L## script header must include:
```
Source: [Institution Name]
Series/Table: [Specific identifier]
Public URL: [Direct link to data page]
Description: [What this data is]
Original Data: [URL of the original published dataset or appendix, if applicable]
```

### API Key Management

- Store keys in `config/api_keys.env` (ALWAYS gitignored)
- Ship `config/api_keys.env.example` with placeholder values and FREE registration URLs
- L## scripts MUST gracefully degrade when keys are missing (warn, don't crash)
- README lists all required API keys with registration links

### No Private Data Sources

Data projects intended for public repositories must NEVER reference:
- Internal databases or private data repositories
- Proprietary APIs without public alternatives
- Files that exist only on the author's machine

Every value in the final output must be traceable to a publicly accessible source.

### .gitignore Requirements

Every public data project MUST exclude:
- `config/api_keys.env` (real API keys)
- `data/raw-data/api/` (cached responses — regenerated by pipeline)
- `__pycache__/`, `*.pyc`

The shipped `.gitignore` template encodes this standard; keep real keys and
regenerable cache out of version control.

---

## Error Handling

- **Project structure incomplete** (missing Inputs/Technical/Outputs): Warn user, suggest initializing the standard project folders first
- **Data sources not found**: L## scripts should fail loudly with diagnostic errors (principle: FAIL LOUDLY from Anu Standard)
- **Missing packages**: S## scripts check for required packages and report what's missing
- **Anu Architecture already exists**: If `Technical/AnuArchitecture/` (or legacy `Technical/AnuData/`) already exists, report current state instead of overwriting

---

## Logging

Every script execution is logged to `logs/runs/` as structured JSON:

```json
{
  "run_id": "run_YYYY-MM-DDTHH-MM-SS",
  "script": "A01_test1_mean_reversion.R",
  "started": "ISO timestamp",
  "completed": "ISO timestamp",
  "status": "ok",
  "input_files": [{"path": "...", "hash": "sha256:..."}],
  "output_files": [{"path": "...", "hash": "sha256:..."}],
  "parameters": {},
  "key_results": {}
}
```

---

## Versioning (inside a scaffolded project)

This section is about the research project you scaffold, not about this tool. A scaffolded project does not get a CHANGELOG:

- **No CHANGELOG file in the project** — git tags mark milestones, and Evolutionary Versioning below is the heavier mechanism when a project needs one
- DECISION_LOG.md tracks project-level decisions
- Git log is the changelog

The tool itself versions differently: this repository does ship a [`CHANGELOG.md`](../CHANGELOG.md) and tags releases `vX.Y.Z` on `main`.

---

## Evolutionary Versioning (Snake-Shedding Model)

For long-running research projects, Anu Architecture supports **evolutionary versioning** — discrete versions where each is a complete, self-contained state of the project.

### Version Numbering

```
v0.1  -- Planning (plan document, study definitions)
v0.2  -- Initialized (Anu Architecture scaffolded, environment validated)
v0.3  -- Data loaded (all L## complete, LOAD_LOG verified)
v0.4  -- Panel constructed (all P## complete, validation passed)
v0.5  -- Exploration complete (E## analysis done, specifications refined)
v1.0  -- FIRST COMPLETE PIPELINE (all studies estimated, scorecard produced)
v1.1+ -- Iterations (new data, revised specifications, additional KB entries)
v2.0  -- MAJOR REVISION (structural changes, new theories, new data sources)
```

### Archive Structure

```
Technical/AnuArchitecture/
+-- _archive/
|   +-- v0.1_YYYY-MM-DD/           # Planning snapshot
|   +-- v0.2_YYYY-MM-DD/           # Post-init snapshot
|   +-- ...
+-- _version_history/
    +-- VERSION_LOG.md              # What changed per version and why
    +-- MIGRATION_NOTES.md          # Technical notes for rebuilds
```

### When to Version Up

- **Only when the user explicitly requests it**
- After natural milestones (loading, validation, each study, synthesis)
- When incorporating significant new knowledge that changes specifications
- When a fundamental design decision changes

### Archive Process

1. Copy current state of `code/`, `data/`, `outputs/`, `logs/` to `_archive/vX.Y_DATE/`
2. Record what changed and why in `_version_history/VERSION_LOG.md`
3. Rebuild incorporating new knowledge from the previous version
4. **Never delete** old versions — they are the permanent record of evolution

---

## `anu-architecture version [up|log|archive]`

Additional commands for evolutionary projects:

- **`anu-architecture version up`**: Archive current state, increment version, update VERSION_LOG.md
- **`anu-architecture version log`**: Display VERSION_LOG.md showing evolution history
- **`anu-architecture version archive`**: List all archived versions with dates and descriptions

---

## Assumptions Register

For rigorous research projects, Anu Architecture projects should maintain an `ASSUMPTIONS.md` file tracking every assumption:

```markdown
## Data Assumptions
- ASM-D01: [Description] -- Source: [KB doc / paper / data inspection]

## Methodological Assumptions
- ASM-M01: [Description] -- Source: [methodology paper]

## Theoretical Assumptions
- ASM-T01: [Description] -- Source: [theory paper]
```

Every assumption should be revisited when versioning up.

---

## Canonical references

- [the Anu Framework glossary](https://github.com/andenick/anu-framework/blob/main/docs/ANU_FRAMEWORK_GLOSSARY.md) — shared vocabulary for all framework terms.

---

*Part of the [Anu Framework](https://github.com/andenick/anu-framework); maintained there and released standalone from this repository.*
*Lineage: pre-release v1.0 (2026-04-05) -> pre-release v1.1 (2026-04-06) -> AnuData v2.0 (2026-05-09) -> Anu Architecture v2.1 (2026-05-15)*
*First application: an applied research project (2026-04-05)*
