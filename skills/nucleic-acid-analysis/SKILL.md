---
name: nucleic-acid-analysis
description: >
  Read and extract nucleic-acid quantification data (Qubit, TapeStation, qPCR)
  from per-experiment data folders. Use when the user wants to read a
  Metadata.xlsx, TapeStation CSVs, or Qubit values from an experiment folder.
---

# Nucleic-acid Quantification Reading Skill

Utilities for reading and extracting nucleic-acid quantification metrics (Qubit, TapeStation, qPCR) from per-experiment data files.

These helpers are deliberately format-driven: they discover columns by fuzzy name matching and coerce messy instrument exports into clean numbers, so they work across a range of assays and naming conventions without hard-coding any one lab's layout.

---

## Data source

Files live in a per-experiment folder under a configurable data directory. Point `DATA_DIR` at your shared/synced data root, then resolve a folder per experiment.

```python
import os, time
from pathlib import Path

def data_root() -> Path:
    """Root directory holding per-experiment folders. Set DATA_DIR to override."""
    return Path(os.environ.get("DATA_DIR", Path.home() / "lab-data"))

def find_experiment_folder(exp_id: str) -> Path | None:
    """Find an experiment's folder by matching its ID as a path prefix."""
    root = data_root()
    matches = [p for p in root.rglob(f"{exp_id}*") if p.is_dir()]
    return matches[0] if matches else None

def read_with_retry(fn, attempts: int = 3, delays=(2, 5, 10)):
    """Run a read callable with retries — useful when files sync from the cloud."""
    last = None
    for i in range(attempts):
        try:
            return fn()
        except Exception as e:  # noqa: BLE001
            last = e
            if i < attempts - 1:
                time.sleep(delays[i])
    raise last
```

> **Read-only by policy.** Treat the data directory as read-only — never write, move, rename, or delete files there. All output goes to the working directory.

---

## Fuzzy column matching

Column names vary across experiments — different assays, Unicode vs ASCII, abbreviated vs full names. Always use this helper:

```python
def find_column(df, candidates: list[str]) -> str | None:
    """Find the first matching column from a list of candidate names (case-insensitive).
    Normalises Unicode micro sign (µ, U+00B5) to ASCII 'u' for matching.
    Returns the actual column name from the DataFrame, or None."""
    def norm(s: str) -> str:
        return s.lower().strip().replace("µ", "u")
    col_map = {norm(c): c for c in df.columns}
    for name in candidates:
        actual = col_map.get(norm(name))
        if actual is not None:
            return actual
    return None
```

---

## Metadata.xlsx

Read the primary data sheet (commonly `Sheet1`). Some files carry a second sheet such as `'data to plot'` — a derived summary for plotting that can be ignored.

```python
import pandas as pd

folder = find_experiment_folder("EXP123")
meta_files = read_with_retry(lambda: list(folder.glob("*Metadata*.xlsx")))
df = read_with_retry(lambda: pd.read_excel(meta_files[0], sheet_name="Sheet1"))
```

### Qubit column candidates

A workflow often has more than one Qubit measurement — e.g. an intermediate QC reading and a post-library-prep reading. List every name variant you expect and let `find_column` pick the one present:

```python
# Intermediate QC Qubit
rna_qubit_col = find_column(df, [
    "RNA Qubit Conc (ng/ul)",
    "Qubit RNA conc. (ng/µL)",   # variant with Unicode µ
    "Qubit Conc (ng/ul)",
    "Qubit (ng/ul)",
])

# Final library Qubit
lib_qubit_col = find_column(df, [
    "Final Lib Qubit Conc (ng/ul)",
])
```

### TapeStation column candidates

Different TapeStation assays use different column names. Cover the assays you run:

```python
# High-sensitivity DNA assay (library QC)
ts_dna_conc = find_column(df, ["TapeStation HS D5000 100-1000 bp Conc (ng/ul)"])
ts_dna_peak = find_column(df, ["TapeStation HS D5000 peak (bp)"])
ts_dna_molarity = find_column(df, ["TapeStation HS D5000 100-1000 bp Molarity (pM)"])

# High-sensitivity RNA assay
ts_rna_conc = find_column(df, [
    "TapeStation HS RNA Conc (ng/ul)",
    "TapeStation HS RNA conc. (ng/µL)",  # Unicode µ variant
])
ts_rna_peak = find_column(df, ["TapeStation HS RNA peak (bp)"])
ts_rna_molarity = find_column(df, ["TapeStation HS RNA Molarity (pM)"])

# gDNA assay
ts_gdna_conc = find_column(df, ["TapeStation gDNA Conc (ng/ul)"])
ts_gdna_peak = find_column(df, ["TapeStation gDNA peak (bp)"])
```

### Common Metadata columns

| Column | Assay |
|--------|-------|
| `RNA Qubit Conc (ng/ul)` | RNA Qubit |
| `Final Lib Qubit Conc (ng/ul)` | Library Qubit |
| `TapeStation HS D5000 100-1000 bp Conc (ng/ul)` | HS DNA |
| `TapeStation HS D5000 peak (bp)` | HS DNA |
| `TapeStation HS D5000 100-1000 bp Molarity (pM)` | HS DNA |
| `TapeStation HS RNA Conc (ng/ul)` | HS RNA |
| `TapeStation HS RNA peak (bp)` | HS RNA |
| `TapeStation HS RNA Molarity (pM)` | HS RNA |
| `TapeStation gDNA Conc (ng/ul)` | gDNA |
| `TapeStation gDNA peak (bp)` | gDNA |
| `Aim` | Free-text condition/label for the row |
| `Sample` | Sample identifier |
| `PCR.cycles` | PCR cycling protocol |

Not every column is present in every file — `find_column` returns `None` when a candidate is absent, so guard for it.

---

## Sentinel values (non-numeric cells)

Qubit and TapeStation columns frequently contain non-numeric placeholders:

| Value | Meaning | Treatment |
|-------|---------|-----------|
| `'TL'`, `'Too low'` | Below detection limit | → `0.0` |
| `'/'` | Not measured / not applicable | → `None` (skip) |
| `'-'` | Not run / not applicable | → `None` (skip) |
| a cross-reference ID (e.g. another experiment's ID) | Data lives in another experiment's file | → `None` (skip, log warning) |
| `'358 & 21458'` | Two peaks in one cell | → parse first value, or flag |
| `''`, `'nan'`, `NaN` | Empty | → `None` (skip) |

```python
import re

def qubit_to_float(val) -> float | None:
    """Convert a Qubit/TapeStation cell value to float.
    Returns 0.0 for 'TL'/'Too low', None for missing/not-measured."""
    if val is None or (isinstance(val, float) and pd.isna(val)):
        return None
    s = str(val).strip()
    sl = s.lower()
    if sl in ("tl", "too low"):
        return 0.0
    if sl in ("/", "-", "", "nan"):
        return None
    # Bare cross-reference to another experiment ID → skip
    if re.fullmatch(r"[a-z]{2,4}\d{2,}", sl):
        return None
    # Handle dual-peak values like "358 & 21458" — take the first
    if " & " in s:
        s = s.split(" & ")[0].strip()
    try:
        return float(s)
    except ValueError:
        return None
```

---

## TapeStation sampleTable CSV

When Metadata.xlsx is missing or you need per-peak detail, read the sampleTable CSVs.

### Assay schemas

| Assay | Conc column | Unit | Extra columns |
|-------|------------|------|---------------|
| **HS RNA** | `Conc. [pg/µl]` | pg/µl | `RINe`, `28S/18S (Area)` |
| **HS DNA** | `Conc. [pg/µl]` | pg/µl | — |
| **gDNA** | `Conc. [ng/µl]` | ng/µl | `DIN` |

**Unit conversion**: HS RNA and HS DNA concentrations are in **pg/µl** — divide by 1000 for ng/µl. gDNA is already in ng/µl.

### Reading sampleTable CSVs

```python
def read_sample_tables(folder: Path, assay: str = "all") -> pd.DataFrame:
    """Read and concatenate sampleTable CSVs from a folder.
    assay: 'hsrna', 'hsdna', 'gdna', or 'all'.
    Filters out ladder wells. Returns combined DataFrame."""
    csvs = list(folder.rglob("*sampleTable.csv"))
    xlsxs = list(folder.rglob("*sampleTable.xlsx"))

    frames = []
    for f in csvs:
        try:
            df = read_with_retry(lambda p=f: pd.read_csv(p, encoding="latin-1"))
            if assay == "hsrna" and "RINe" not in df.columns:
                continue
            if assay == "hsdna" and ("RINe" in df.columns or "DIN" in df.columns):
                continue
            if assay == "gdna" and "DIN" not in df.columns:
                continue
            frames.append(df)
        except Exception as e:
            print(f"  Warning: could not read {f.name}: {e}")

    for f in xlsxs:
        try:
            frames.append(read_with_retry(lambda p=f: pd.read_excel(p, sheet_name="in")))
        except Exception as e:
            print(f"  Warning: could not read {f.name}: {e}")

    if not frames:
        return pd.DataFrame()

    combined = pd.concat(frames, ignore_index=True)
    if "Sample Description" in combined.columns:
        combined = combined[~combined["Sample Description"].str.lower().str.contains("ladder", na=False)]
    return combined
```

### Concentration extraction from CSVs

```python
def get_csv_concentration(df: pd.DataFrame) -> tuple[str, float]:
    """Get concentration column and unit multiplier from a sampleTable DataFrame.
    Returns (column_name, multiplier_to_ng_ul)."""
    if "Conc. [ng/µl]" in df.columns:
        return "Conc. [ng/µl]", 1.0       # gDNA — already ng/µl
    if "Conc. [pg/µl]" in df.columns:
        return "Conc. [pg/µl]", 0.001      # HS RNA / HS DNA — pg to ng
    col = find_column(df, ["Conc. [pg/µl]", "Conc. [ng/µl]"])
    if col and "ng" in col.lower():
        return col, 1.0
    if col:
        return col, 0.001
    return None, 1.0
```

### Alert flags

TapeStation CSVs have an `Alert` column with string flags:
- `'!'` — warning (e.g. low signal)
- `'!!'` — error / out-of-range (sample may be unreliable)

Always check and report alert flags when presenting results.

---

## compactPeakTable CSVs (per-peak detail)

For per-peak analysis (e.g. fragment-size distributions), use compactPeakTable CSVs:

```python
peak_csvs = list(folder.rglob("*compactPeakTable.csv"))
```

Key columns: `Well`, `Sample Description`, `Peak`, `Size [bp]`, `Calibrated Conc. [pg/µl]`, `Peak Molarity [pmol/l]`, `From [bp]`, `To [bp]`, `% Integrated Area`.

Multiple rows per sample (one per detected peak) — useful when sampleTable gives a single summary concentration but the user wants peak-level detail.

---

## Standalone Qubit .xlsx files

Some experiments have a standalone Qubit export file (e.g. `EXP123 Qubit.xlsx`) instead of or alongside Metadata.xlsx. These are raw instrument exports with non-standard headers (`Unnamed: 0`, `Unnamed: 1`, ...) and cannot be reliably parsed without visual inspection. When encountered, warn the user and fall back to manual entry.

---

## Free-text label normalisation

The `Aim`/condition column is free text and inconsistent across rows (capitalisation, kit long-names, abbreviations). Normalise to short labels with a lookup table you maintain for your own conditions. Example shape:

```python
# Replace these example keys/values with your own conditions.
LABEL_NORM = {
    "condition a long name (supplier)": "A",
    "condition a 1h": "A", "condition a 2h": "A",
    "condition b long name (supplier)": "B",
    "negative control": "Neg ctl",
}

def normalise_label(aim: str, order: list[str]) -> str | None:
    label = LABEL_NORM.get(aim.lower().strip())
    if label is None:
        label = aim.strip()
        if label and label not in order:
            print(f"  Warning: unknown label '{aim}', using raw name")
    return label if label in order else None
```

When a label is not found in the table, use the raw name and print a warning.

---

## Reusable helper: build_panel_data

```python
def build_panel_data(experiments, qubit_col_candidates, order):
    """Read Metadata.xlsx for a list of (exp_id, root) pairs.
    Returns (data_dict, exp_ids_dict) keyed by normalised label.
    qubit_col_candidates: list of candidate column names (passed to find_column)."""
    data    = {e: [] for e in order}
    exp_ids = {e: [] for e in order}
    cands = qubit_col_candidates if isinstance(qubit_col_candidates, list) else [qubit_col_candidates]
    for exp_id, root in experiments:
        folder = find_experiment_folder(exp_id)
        if not folder:
            continue
        meta_files = read_with_retry(lambda: list(folder.glob("*Metadata*.xlsx")))
        if not meta_files:
            continue
        df = read_with_retry(lambda: pd.read_excel(meta_files[0], sheet_name="Sheet1"))
        qubit_col = find_column(df, cands)
        if qubit_col is None:
            print(f"  Warning: no Qubit column found in {meta_files[0].name}")
            continue
        for _, row in df.iterrows():
            label = normalise_label(str(row.get("Aim", "")), order)
            if label is None:
                continue
            val = qubit_to_float(row.get(qubit_col))
            if val is None:
                continue
            data[label].append(val)
            exp_ids[label].append(exp_id)
    for e in order:
        if not data[e]:
            data[e] = None
    return data, exp_ids
```

---

## Tips

1. **All reads use retry logic** — files may need time to sync from the cloud.
2. **Check units** — Qubit is ng/µl; TapeStation HS RNA / HS DNA conc is pg/µl (÷1000); gDNA is ng/µl.
3. **Note dilutions** — document any sample dilutions before measurement.
4. **Never write to the data directory** — all output goes to the working directory.
5. **Unicode µ vs ASCII u** — `find_column()` normalises this automatically.
6. **Dual-peak cells** — values like `'358 & 21458'` — `qubit_to_float()` takes the first.
7. **Cross-references** — a bare experiment ID in a value cell means the data lives in another experiment's file.
8. **Not every assay column is present in every file** — always guard for `None`.
