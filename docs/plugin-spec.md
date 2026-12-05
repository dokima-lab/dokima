# Plugin specification (draft 2)

*28 Nov 2026. How Dokima plugins are built, checked and run. Follows `design.md`.
Draft 2 applies an independent review. **[verify]** = not yet confirmed against the source; **Proposal** =
not decided yet; **M2** = deferred, not in milestone 1.*

## 1. Kinds of plugin and their life

| Kind | Turns … | … into | Example |
|---|---|---|---|
| **Reader** | a vendor or open file | the internal format (§3) | generic CSV reader, Zwick `.zs2` reader, `.x3p` reader |
| **Analysis** | internal-format data + measured inputs + settings | results with units and provenance | tensile (ISO 6892-1), areal surface texture (ISO 25178) |
| **Writer** | internal-format data or results | an open export format | CSV, Parquet, JSON (M1); NeXus/HDF5, Frictionless package (M2) |

**All three kinds run the same way:** a fresh, sandboxed Python process that may write only to its own
output folder (§5). Readers matter as much as analyses here, because they parse untrusted vendor files.

```
install  → from our organisation's registry, or a URL/folder the user gives (§10)
check    → `dokima plugin check` validates plugin.yaml; `dokima plugin test` runs its tests (§8)
load     → one core extension registers the tools from the parsed manifest (§2.5)
use      → reader → input provenance check → analysis → core validates output → writer/report → save point
adapt    → agent copies the plugin into the workflow, edits it, re-runs its tests → result labelled Lab (§11)
```

## 2. The manifest: `plugin.yaml`

The core reads the manifest **without running any plugin code**. `dokima plugin check` validates it
against a JSON Schema and prints plain, line-numbered errors ("line 14: `unit: mm/s` is not a length").

### 2.1 Fields every plugin has
```yaml
manifest_version: 1              # the core refuses manifests it doesn't understand
name: tensile
kind: analysis                   # reader | analysis | writer
version: 0.1.0                   # semantic versioning: MAJOR.MINOR.PATCH
licence: MIT
requires: {dokima-core: ">=0.1,<0.2"}
summary: Tensile test evaluation to ISO 6892-1
skill: SKILL.md
errors:                          # every error the plugin can raise, so the agent and tests know them
  E_NO_FORCE: "No force channel found."
  E_NO_EXTENSOMETER: "This value needs an extensometer channel."
```
There is **no `badge:` field**. A badge comes only from the registry (§9); a manifest that claims one is
rejected.

### 2.2 Analysis plugin: tensile (M1)
```yaml
calibration: calibration/template.yaml
reference_sets:
  - id: npl-tenstand
    source: https://npl.co.uk/products-services/advanced-materials/tensile-testing
    sha256: "<of the downloaded zip>"
    licence: "[verify]"             # if redistribution isn't allowed, CI downloads it; it is never committed
operations:
  evaluate:
    standard: {id: ISO 6892-1, edition: "2019"}               # [verify edition]
    data:
      - {quantity: force}
      - any_of:                                                # extension or strain, from a stated channel
          - {quantity: extension, channel: [extensometer, crosshead]}
          - {quantity: strain, channel: [extensometer]}
    inputs:
      geometry:                   {type: choice, options: [rectangular, round], measured: true,
                                   sources: [user_message, file_metadata, nominal]}
      width:                      {type: quantity, unit: mm, measured: true, when: "geometry == rectangular",
                                   sources: [user_message, file_metadata, nominal]}
      thickness:                  {type: quantity, unit: mm, measured: true, when: "geometry == rectangular",
                                   sources: [user_message, file_metadata, nominal]}
      diameter:                   {type: quantity, unit: mm, measured: true, when: "geometry == round",
                                   sources: [user_message, file_metadata, nominal]}
      original_gauge_length:      {type: quantity, unit: mm, measured: true,      # L0, used for A
                                   sources: [user_message, file_metadata, nominal]}
      extensometer_gauge_length:  {type: quantity, unit: mm, measured: true, optional: true,   # Le
                                   sources: [user_message, file_metadata, instrument_record]}
      extensometer_class:         {type: choice, options: ["0.2", "0.5", "1", "2", "none"], measured: true,
                                   sources: [user_message, calibration_record]}
      final_gauge_length:         {type: quantity, unit: mm, measured: true, optional: true,   # Lu, measured by hand after fracture
                                   sources: [user_message]}
      testing_rate_method:        {type: choice, options: [A1, A2, B], measured: true, optional: true,
                                   sources: [user_message, file_metadata]}
    settings:
      modulus_window: {type: range, default: [0.10, 0.40], unit: "1", of: "Rp0.2 or ReH",   # [verify Annex G]
                       note: "fraction of the yield value"}
      yield_mode: {type: choice, options: [auto, proof, upper_lower], default: auto,
                   rule: "auto = upper_lower if a force drop of >0.5 % follows the first maximum, else proof"}  # [verify rule]
    outputs:
      E:      {unit: GPa, requires: "extensometer channel and extensometer_class <= 1"}     # [verify class]
      "Rp0.2": {unit: MPa, requires: "extensometer channel and extensometer_class <= 1"}
      ReH:    {unit: MPa, optional: true, requires: "yield_mode resolved to upper_lower"}
      ReL:    {unit: MPa, optional: true, requires: "yield_mode resolved to upper_lower"}
      Rm:     {unit: MPa}
      Ag:     {unit: "%", requires: "extensometer channel and extensometer_class <= 2"}   # [verify class]
      A:      {unit: "%", computed: "(Lu - L0) / L0", requires: final_gauge_length, label_with: L0}
    timeout_s: 120
```
**Rules:**
- **The core enforces `requires:` and `when:`**, not the plugin. If a condition fails, the output is left
  out and the report says why ("E not computed: needs an extensometer of class 1 or better").
- `A` is labelled with its gauge length (A for proportional L0, or e.g. A₅₀ₘₘ for a fixed L0), because
  values for different L0 can't be compared.
- Every setting has a default, and the report shows the value used and whether it was the default, plus
  which branch `auto` took.

### 2.3 Analysis plugin: areal surface texture (M1)
```yaml
operations:
  areal_parameters:
    standard: {id: ISO 25178-2, edition: "2021"}                  # [verify edition]
    data:
      - {kind: array, quantity: height, axes: 2}
    inputs:
      instrument_type: {type: choice, options: [afm, stylus, optical], measured: true,
                        sources: [user_message, file_metadata, instrument_record]}
    settings:
      f_operator:  {type: choice, options: [plane, polynomial2, polynomial3, none], default: plane}
      s_filter_um: {type: number, unit: µm, optional: true, default: null, note: "short-wavelength cut-off"}
      l_filter_um: {type: number, unit: µm, optional: true, default: null, note: "long-wavelength cut-off"}
    outputs:
      Sa:  {unit: nm}
      Sq:  {unit: nm}
      Sz:  {unit: nm}
      Ssk: {unit: "1"}
      Sku: {unit: "1"}
    timeout_s: 300
```
**Rule:** the report always states the F-operator and both filter settings (or "none"), because Sa/Sq/Sz
from different settings aren't comparable.

### 2.4 Reader and writer plugins
```yaml
# reader
manifest_version: 1
name: read-zwick-zs2
kind: reader
licence: MIT                               # depends on zs2decode (MIT)
reads:
  - format: zwick-testxpert-zs2
    extensions: [.zs2]
    magic: {offset: 0, hex: "[verify]"}     # bytes the file must start with
produces:
  - {kind: table, quantities: [force, extension, time], specimens: many}
---
# writer
manifest_version: 1
name: write-tabular
kind: writer
licence: MIT
writes:
  - {format: csv, extension: .csv, accepts: [table, results]}
  - {format: parquet, extension: .parquet, accepts: [table]}
  - {format: json, extension: .json, accepts: [results]}
```
**Matching a file to a reader (M1):** by `extensions` + `magic` only. If more than one reader matches, the
agent asks the user. Custom `detect()` code is **M2**, and even then it only runs for installed plugins,
inside the sandbox.

### 2.5 How tools reach the agent (decided)
Draft 1 had the core *generate* a TypeScript file per plugin. The review showed a risk: text from a
plugin's manifest written into code could inject code that runs outside the sandbox. Decision: **one core
extension reads every manifest and registers the tools directly from the parsed data**, with no code
generation. Plugin authors still write only Python and YAML. *Decided 28 Nov.*

Example of what the agent sees (generated from §2.2):
```json
{"name": "tensile.evaluate",
 "description": "Tensile test evaluation to ISO 6892-1",
 "parameters": {"data": "id of an internal-format table",
                "inputs": {"width": {"value": "number (mm)", "source": "where it came from"}, "…": "…"},
                "settings": {"yield_mode": "auto | proof | upper_lower", "…": "…"}}}
```

### 2.6 Shared vocabulary: `quantities.yaml` (core-owned)
Readers and analyses must use the same names, or nothing matches. The core ships one list:
```yaml
force:      {dimension: force, synonyms: [load, kraft, F]}
extension:  {dimension: length, synonyms: [elongation, weg, displacement]}
strain:     {dimension: dimensionless, synonyms: [dehnung, epsilon]}
height:     {dimension: length, synonyms: [z, topography, höhe]}
time:       {dimension: time, synonyms: [zeit, t]}
```
**Matching rule:** an analysis runs only if every required `data` item has exactly one match in the
data. Zero or several matches → the agent asks the user. New quantities are added to the core list by
pull request, not invented by plugins.

## 3. The internal format
Every file carries `"format_version": 1`; the core refuses versions it doesn't know.

### 3.1 Table (most data)
`name.parquet` (data) + `name.table.json` (description, based on the open Frictionless Table Schema):
```json
{
  "format_version": 1,
  "fields": [
    {"name": "force", "type": "number", "quantity": "force", "unit": "N",
     "original_name": "Kraft", "original_unit": "kN"},
    {"name": "extension", "type": "number", "quantity": "extension", "unit": "mm",
     "channel": "extensometer", "original_name": "Weg"}
  ],
  "specimen_id": "S3",
  "lab": {
    "source": {"path": "/data/tensile/batch3.zs2", "sha256": "…", "reader": "read-zwick-zs2@0.1.0"},
    "instrument": {"make": "ZwickRoell", "model": "from file", "serial": "from file"},
    "test_date": "2026-11-20",
    "vendor_metadata": {"…": "every header field the reader found"},
    "needs_confirmation": ["force.unit", "extension.channel"]
  }
}
```
- A file with several specimens becomes one table per specimen, linked by `specimen_id`.
- The history stores the **fingerprints** of Parquet files, not the files; they can be regenerated from the
  raw data by re-running the reader.
- pyarrow (needed for Parquet) is a large package **[verify size]**; we measure it in week 4 and fall back
  to CSV inside if it's too heavy.

### 3.2 Array (height maps, images) (decided)
`name.npy` (NumPy's open format) + `name.array.json`:
```json
{"format_version": 1,
 "axes": [{"name": "y", "unit": "µm", "step": 0.0195, "size": 512},
          {"name": "x", "unit": "µm", "step": 0.0195, "size": 512}],
 "axis_order": "row = y, column = x",
 "values": {"quantity": "height", "unit": "nm", "dtype": "float64", "missing": "NaN = not measured"},
 "lab": {"…": "…"}}
```
**Very large arrays** use **Zarr** (open format, MIT licence) instead of `.npy`, with the same JSON
description; Zarr stores data in chunks, so huge maps don't have to fit in memory. dokima-core reads both.
The size cut-off between `.npy` and Zarr is measured in week 4, not guessed.

Safety rule: `.npy` arrays are always loaded with `allow_pickle=False` (a "pickled" array can run code when
opened) and an explicit data type.

### 3.3 Units
Units are checked with **pint** (BSD-3, `>=0.24`). It understands `%`, `µm` and `um`. Rules:
- Ratios are written as `unit: "1"` plus `of:` (e.g. `of: Rm`), never as free text.
- Temperature *differences* and rates use `delta_degC` or `K`; plain `degC` is only for absolute values.
- Strain columns must always state `%` or `1`, because both have the same dimension.

### 3.4 When a reader isn't sure
The reader lists unclear items in `needs_confirmation` (e.g. "Kraft" in kN or N? "Weg" from the
extensometer or the crosshead?). The agent asks, and the answer is stored as a `column_map` source (§6).

## 4. The Python contract
### 4.1 What a plugin provides
```python
# python/tensile/__init__.py
from dokima_core import Table, Inputs, Settings, Result, LabError

def evaluate(data: Table, inputs: Inputs, settings: Settings) -> Result:
    force = data.column("force", unit="N")          # numpy array, already in N
    strain = data.strain(gauge_length=inputs.extensometer_gauge_length)   # dokima-core helper
    area = inputs.area()                             # from geometry, width/thickness or diameter, in mm²
    rm = force.max() / area                          # N/mm² = MPa
    ...
    return Result(values={"Rm": (rm, "MPa")},
                  method={"Rm": "maximum force / original cross-section (ISO 6892-1)"},
                  warnings=[], artefacts=["curve.png"])
```
- `dokima-core` is the small Python library that ships with the core: it reads and writes the internal
  format, converts units, and offers helpers like `data.column()`. Plugin authors don't handle file
  formats or provenance themselves.
- `inputs` arrive **already checked** (§6) as plain numbers in the manifest's units.
- The plugin doesn't check `requires:` conditions; the core does (§2.2).

### 4.2 Errors in plain language
```python
raise LabError("E_NO_FORCE",
               message="I can't find a force column in batch3.zs2.",
               next_step="Tell me which column holds the force.")
```
- Codes must be listed in the manifest's `errors:`.
- `message` and `next_step` are capped at 300 characters and shown to the model **as data**, never as
  instructions, so a malicious plugin can't use them to steer the agent.
- Any other exception: the core shows "the plugin crashed" plus the log path, never a raw traceback.

## 5. How the core runs a plugin
**Phase A, at install or approval time (network allowed):** the core creates the workflow's Python
environment from the plugin's `pyproject.toml` and `uv.lock` with `uv sync --locked`. Nothing is resolved
fresh, so the same versions are installed every time.

**Phase B, every call (network off, sandboxed):**
1. The core creates `workflows/<task>/runs/<n>/` with `request.json` (paths to internal-format files,
   checked inputs, settings, operation) and an empty `out/` folder.
2. It starts a fresh process: `<workflow>/.venv/bin/python -I -m dokima_core.run request.json`, with
   `UV_OFFLINE=1` and the network blocked.
3. **The plugin may write only to `runs/<n>/out/`.** Raw files are readable; everything else in the
   workflow (`inputs.json`, earlier results, `report.html`) is read-only to it.
4. The plugin writes `out/response.json`. **The core validates it** against the manifest: only declared
   outputs, correct units, sizes within limits.
5. Only then does the core copy results into `outputs/`, add the provenance block, update `report.html`
   and make a save point.
6. Time limit from `timeout_s`; on timeout the process is stopped and the user gets a plain message.
7. **Writers** produce files in `out/` too; copying an export *outside* the workflow is done by the core
   after the user approves the destination.

On Windows in M1 there's no OS sandbox (design §5.3): steps 3–4 are still enforced by checking file
fingerprints before and after, and the report says "light protection".

## 6. Provenance records
**`inputs.json` (per workflow):**
```json
{
  "plugins": [{"name": "tensile", "version": "0.1.0", "tree_sha256": "…", "badge": "Verified"}],
  "raw_files": [{"raw_id": "R1", "path": "/data/tensile/batch3.zs2", "sha256": "…",
                 "reader": "read-zwick-zs2@0.1.0", "table": "batch3_S3.table.json", "table_sha256": "…"}],
  "column_map": [{"field": "force.unit", "answer": "kN", "source": {"type": "user_message", "message_id": 2}}],
  "measured_inputs": {
    "width": {"value": 12.5, "unit": "mm",
              "source": {"type": "user_message", "message_id": 3, "quote": "width 12.5 mm"}},
    "geometry": {"value": "rectangular",
                 "source": {"type": "user_message", "message_id": 3, "quote": "flat specimen"}}
  },
  "calibration_records": [{"id": "UTM-2-force-2026", "sha256": "…"}],
  "sandbox": "full"
}
```
`raw_id` is the file's id in the project's `raw.json`, so a file the user relinked after a move keeps its
provenance; `path` and `sha256` are the values at the time of the run.

**Check rules per source type:**
| Source | Number inputs | Choice/yes-no inputs |
|---|---|---|
| `user_message` | quote is in that user message, names the input or a synonym, contains the number | quote is in that message and names the option or a synonym from `quantities.yaml`/the manifest |
| `column_map` | the user's answer to a `needs_confirmation` question | same |
| `file_metadata` | value matches the field in the reader's fingerprinted `table.json` | same |
| `nominal` | allowed; shown as "nominal" | same |
| `instrument_record` / `calibration_record` | record exists, fingerprint matches, valid **on the test date** | same |

**Each result also records:** Dokima, dokima-core and Python versions; operating system; sandbox level;
the reader chain; every setting (default or changed); the standard and edition; the `uv.lock` fingerprint;
time; the model used; and the save-point id.

## 7. Calibration template
`calibration/template.yaml` is a reference, not a rule. For tensile:
```yaml
instrument_type: universal testing machine
requires_class:                       # what this analysis needs   [verify ISO 6892-1 clauses]
  force: "1"
  extensometer: {yield_and_modulus: "1", elongation: "2"}
records:
  force_verification:                 # ISO 7500-1
    transducer_id: str
    certificate: {number: str, issuer: str, valid_from: date, valid_to: date}
    ranges: [{from_N: number, to_N: number, class: {choices: ["0.5", "1", "2", "3"]}}]
    points: [{nominal_N: number, indicated_N: number, relative_error_pct: number}]
  extensometer_verification:          # ISO 9513
    extensometer_id: str
    gauge_length_mm: number
    range_mm: number
    class: {choices: ["0.2", "0.5", "1", "2"]}
how_applied: >
  Report the raw value. If the lab policy allows, also show a corrected value as information.
  Stop and explain if: the certificate wasn't valid on the test date; the maximum force lies outside
  every classified range; or the class in that range is worse than required.
```
For areal surface texture the template records scanner X/Y/Z calibration (pitch and step standards) per
instrument. Tip calibration is for force curves (M2).

## 8. Tests
```
tests/
  reference/<case>/   input files + inputs.yaml + expected.yaml
  synthetic/<case>/   generated data with exact known answers
  edge/<case>/        bad inputs + the expected error code
```
`expected.yaml` states each value with its tolerance and where the expected value comes from:
```yaml
values:
  Rm:     {value: 503.3, unit: MPa, tolerance: {relative: 0.002}}
  "Rp0.2": {value: 357.0, unit: MPa, tolerance: {absolute: 0.5}}
source: "synthetic curve, analytic solution (see generate.py)"
```
**What every kind must test:**
- *Readers:* file → expected columns, units, metadata and specimen split.
- *Analyses:* reference + synthetic values; every `errors:` code has an edge case.
- *Writers:* round trip (write, read back, compare).
- *Core:* manifest validation, quantity matching, version mismatch, and hostile plugins (writing outside
  `out/`, a pickled `.npy`, a wrong `tree_sha256`).

Reference data that may not be redistributed is downloaded by CI from its `source`, checked against its
`sha256`, and never committed. `dokima plugin test <folder>` runs everything through the same runner
and sandbox as real use and prints a plain pass/fail table.

## 9. Badges and trust
- **Lab:** no passing tests, adapted in a workflow, or private.
- **Community:** its own tests pass, run by the core **locally at install time**. In plain words: "this
  plugin's own tests pass; Dokima hasn't checked it".
- **Verified:** lives in our organisation; our CI passed the official `reference_sets` and its own tests on
  Windows, macOS and Linux; the licence check passed (GPL dependencies only in GPL repos); independent
  review against the 9-point definition of done passed.

**How the core knows something is Verified:** our organisation's `registry` repo holds `verified.json`
with name, version, **`tree_sha256`** (a fingerprint of every file in the plugin, including its
`uv.lock`) and a test-report link. The core **recomputes the fingerprint on every load**, so a copied or
edited plugin can't claim the badge. Dependencies are covered because the `uv.lock` (with package hashes)
is part of the fingerprint and is installed with `--locked`. Signing `verified.json` is an **open question**
(M2).

**Pinning:** each workflow records the exact plugin versions and fingerprints it used (`inputs.json`), so
re-running an old workflow uses the same code even after a plugin update.

## 10. Fetching and installing
1. A file arrives that no installed reader claims.
2. The agent looks it up in **our registry only**. It never proposes code it found on the web by itself.
   A user may give a URL or folder explicitly.
3. It asks, e.g. *"batch3.zs2 needs the reader read-zwick-zs2 (MIT, Verified). Install it?"*
   - For a user-given source outside our organisation: *"This reader isn't tested by Dokima. Its
     results will be labelled Community or Lab."*
   - On Windows in M1 (no sandbox), add: *"It will run with your full user rights. Install anyway?"*
4. On approval it installs to `~/.dokima/plugins/<name>@<version>/`. Nothing installs silently.

**M1 scope:** install from our registry and from a local folder. Installing from other URLs is **M2**.

## 11. Adapting a plugin in a workflow
1. The agent copies the plugin (code **and** manifest) into `workflows/<task>/code/`, renamed
   `tensile~<task>`, and records `derived_from: tensile@0.1.0 (tree_sha256 …)`.
2. It edits the copy. On Windows in M1, only after the user approves.
3. The core re-runs the original plugin's reference and synthetic tests against the copy.
4. Results are labelled **Lab**, with *"adapted from tensile 0.1.0; reference tests passed (12/12)"*
   or *"failed 2/12: see report"*.
5. Turning an adaptation into a new plugin (`plugin new --from`) is **M2**.

## 12. The template
`dokima plugin new --kind analysis --name compression` creates:
```
compression/
  plugin.yaml  SKILL.md  README.md  LICENSE
  pyproject.toml  uv.lock                  # Python dependencies, locked
  python/compression/__init__.py       # contract stub with TODOs
  calibration/template.yaml
  tests/{reference,synthetic,edge}/        # one example each + the standard edge cases
  .github/workflows/test.yml               # runs `dokima plugin test` on 3 OS
```
The agent can run this command itself when asked to start a new plugin.

## 13. Worked example: CSV → tensile → JSON
1. **Reader** `read-csv-generic` reads `spec3.csv` with header `Kraft;Weg`. It maps them to `force` and
   `extension` via the synonyms in `quantities.yaml`, but lists `force.unit` and `extension.channel` in
   `needs_confirmation`.
2. **Agent:** *"Is Kraft in N or kN? Is Weg measured by an extensometer or the crosshead?"* User: *"kN,
   extensometer, class 1"*. These are stored as `column_map` and `user_message` sources.
3. **Provenance check:** geometry, width 12.5 mm, thickness 2 mm and L0 = Le = 50 mm are found in user
   message 3.
4. **Analysis** `tensile.evaluate` runs in a fresh sandboxed process writing only to `runs/1/out/`.
   It returns E = 210 GPa, Rp0.2 = 357.0 MPa, Rm = 503.3 MPa, the known answers of the plugin's synthetic
   test curve. A isn't computed: no Lu was given, and the report says so.
5. **The core** validates the response, then the writer produces `outputs/results.json`, the report is
   updated and save point 7 is made.
6. **Had Weg come from the crosshead:** E and Rp0.2 are left out with *"needs an extensometer of class 1 or
   better"*. Rm is still reported.

## 14. Deferred to M2
`detect()` code in readers · installing from arbitrary URLs · `plugin new --from` · NeXus/HDF5 and
Frictionless-package writers · signing `verified.json` · AFM force curves.

## 15. Open questions
1. ~~§2.5 tool registration~~: decided, one core extension reads manifests.
2. ~~§3.2 array format~~: decided, `.npy` + JSON, and Zarr for very large arrays.
3. ~~Package names~~: `dokima-core` (PyPI, import `dokima_core`) and `@dokima-lab/dokima` (npm; the command
   is still `dokima`), installed only from those exact names (no lookalike packages). npm refuses the plain
   name `dokima` as too similar to an existing package.
4. The ISO 6892-1 clauses, the Annex G modulus window, the yield-drop rule, the extensometer classes and
   the ISO 25178-2 edition. **[verify]** against the standards before weeks 7–8.
5. pyarrow size (§3.1). **[verify]** in week 4.

## Glossary
- **Semantic versioning (semver):** version numbers MAJOR.MINOR.PATCH; a MAJOR change may break things.
- **Magic bytes:** the first bytes of a file, which identify its format.
- **Lockfile (`uv.lock`):** an exact list of package versions and fingerprints, so installs are identical.
- **CI:** automatic tests that run on GitHub for every change.
- **Parquet:** an open, compact file format for tables.
- **Frictionless Table Schema:** an open standard for describing table columns (names, types, units).
- **UCUM:** a formal code system for units, possibly used later.
- **Dimension vs quantity:** *dimension* is the kind of unit (length, force); *quantity* is what was
  measured (extension, height). Extension and height are both lengths.
- **Tree fingerprint (`tree_sha256`):** one fingerprint computed over every file of a plugin.
- **Prompt injection:** text written to trick an AI model into doing something it shouldn't.
