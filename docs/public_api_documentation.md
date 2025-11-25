# Data Sharing Interface Documentation

This document catalogs the public-facing components described in `README.md` so collaborators, students, and statisticians can follow a repeatable data-sharing contract. Each component below outlines its responsibilities, required inputs, expected outputs, and example usage patterns.

## Component Catalog

### 1. Raw Data Package
- **Purpose:** Preserve provenance by giving analysts an untouched view of the measurements.
- **Inputs:** Whatever the measurement device or collection process emits by default.
- **Outputs:** Bit-for-bit copies of the original files, accompanied by contextual notes (file creator, acquisition software, timestamps).
- **Usage Instructions:**
  1. Export the artifacts directly from the source system without opening them in spreadsheet or statistical software.
  2. Verify you have not run transformations, removed rows, or summarized values.
  3. Transfer the files using lossless formats (e.g., ZIP/TAR) and checksum them to guard against corruption.
- **Examples:** Binary instrumentation dumps, multi-tab Excel workbooks, JSON payloads from collection APIs, or lab notebook transcriptions (`README.md` describes these representative cases).

### 2. Tidy Data Set Component
- **Purpose:** Provide a rectangular dataset optimized for analysis while remaining reproducible.
- **Inputs:** Raw data plus the processing recipe defined below.
- **Outputs:** CSV/TSV files (or single-sheet spreadsheets) where each column represents a variable, each row an observation, and tables are normalized per data "kind".
- **Usage Instructions:**
  1. Create one table per variable family (e.g., clinical vs. genomic).
  2. Add descriptive column headers (e.g., `AgeAtDiagnosis` instead of abbreviations).
  3. Include key columns that support joins across tables (patient IDs, sample IDs).
  4. Avoid multi-worksheet Excel files, macros, and color-coded metadata—encode everything as text.
- **Examples:** A clinical table with patient demographics plus a large matrix of exon counts for RNA-Seq studies, as illustrated in `README.md`.

### 3. Code Book Component
- **Purpose:** Document schema, encoding decisions, and study design choices that are not obvious from the tidy files alone.
- **Inputs:** Final tidy tables and knowledge of data collection protocols.
- **Outputs:** A prose document (Markdown, Word, or similar) containing:
  - Variable-by-variable definitions with units.
  - Summarization rules (e.g., how exons were aggregated).
  - Experimental design notes (cohorts, randomization, censoring).
- **Usage Instructions:**
  1. Create sections such as “Study Design” and “Code Book”.
  2. Describe how each categorical, ordinal, or continuous variable is encoded (text values preferred over numeric surrogates).
  3. Explain missing or censored values and introduce paired boolean flags (e.g., `VariableNameCensored`).

### 4. Transformation Recipe (Instruction List/Script)
- **Purpose:** Enable full reproducibility from raw input to tidy output.
- **Inputs:** Raw files, software/environment versions, parameter sets.
- **Outputs:** Executable scripts (R, Python, shell) or detailed pseudocode with step-by-step procedures.
- **Usage Instructions:**
  1. Specify software versions and operating systems.
  2. Enumerate each transformation step, including parameters and expected intermediate artifacts.
  3. Run the script multiple times to confirm deterministic results, and have a peer verify the process when possible.
- **Examples:** Sequential steps such as running vendor software with fixed parameters, extracting specific columns, and assembling them into the tidy matrix (mirroring the guidance in `README.md`).

### 5. Analyst Response Package
- **Purpose:** Define what collaborators should expect after delivering the above artifacts.
- **Outputs Expected from the Analyst:**
  - Analysis scripts covering every procedure.
  - The exact code used to execute analyses.
  - Resulting figures and output files for reproducibility dossiers.
- **Usage Instructions:** Review each returned artifact, ask clarifying questions, and ensure you can narrate every analysis choice to stakeholders.

## End-to-End Example Workflow
1. **Collect raw measurements** (e.g., RNA-Seq counts, demographics) and export untouched files.
2. **Build tidy tables** by organizing clinical data and genomic matrices with clear headers and join keys.
3. **Author the code book** describing every variable, summarization decision, and study design factor.
4. **Automate the pipeline** using scripts or pseudocode so others can regenerate the tidy data.
5. **Share the bundle** (raw data, tidy data, code book, recipe) with the statistician.
6. **Receive analysis deliverables** (scripts, code, outputs) and validate that they align with your study narrative.

## Quick Reference
| Component | Mandatory Artifacts | Key Usage Tip |
|-----------|--------------------|---------------|
| Raw Data | Original files, acquisition notes | Never modify or summarize before sharing |
| Tidy Data | One table per variable kind | Encode every attribute as explicit text |
| Code Book | Variable/unit dictionary, design notes | Explain missing/censored data mechanisms |
| Recipe | Scripts or pseudocode with versions | Document OS/software versions alongside steps |
| Analyst Package | Scripts, code, outputs | Perform spot checks and ask questions |

Following this contract keeps collaboration loops short and ensures every result is auditable from raw measurements through final analysis.
