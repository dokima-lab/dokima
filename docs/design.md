# Dokima: design document (draft 1)

*Written 28 Nov 2026. Status: design, nothing built yet.
**[verify]** marks things we believe but haven't checked. "Open question" marks things still to decide.*

## 1. In one paragraph

Lab researchers spend hours turning raw instrument files into numbers: proprietary export formats,
Excel sheets, hand-applied standards, calibration corrections, and reports nobody can reproduce a year
later. General AI agents can help with the file wrangling, but they are bad at the analysis itself and
will happily invent a value they weren't given. **Dokima** is an open-source, lightweight assistant
for experimental data analysis. The LLM reads messy files, plans and explains. **Validated plugins
do the maths**, every number carries its provenance, the raw data is protected by the operating system
(on Windows in M1: changes are detected, not prevented), and every step can be undone. It runs on any OpenAI-compatible model endpoint, such as an institution's in-house server or a local model. Materials testing comes first
(tensile, AFM); any lab later.

## 2. Why this is worth building (evidence)

- **Agents fail at the analysis, not the measurement.** On virtual-instrument tasks, agents met 70–83 % of
  measurement criteria but only 28–46 % of scientific-analysis criteria (instrMCP / q-devBench, arXiv
  2610.41717). An AFM agent (AILA, Nat. Commun. 2025) departed from instructions and was sensitive to how
  prompts were worded. Moving the analysis into deterministic, tested code targets exactly this weakness.
- **Agents invent inputs.** Given a tensile file without the specimen geometry and left unattended, a
  general-purpose coding agent can fill in plausible-looking dimensions and report a confident but wrong
  modulus **[verify: measured in the benchmark, §7]**. A plugin that only refuses *missing* inputs is not
  enough (see §5.6).
- **The pain is documented.** Proprietary formats (62 % of instrument files in one teaching lab,
  Ferguson 2013 **[verify]**); analysis licences tied to the instrument PC; extraction from raw files called a
  widespread bottleneck (Datatractor 2024, MRS Bulletin 2025). Reference software for areal roughness
  from different national institutes has given different results on the same data **[verify: add citation]**.
- **The gap looks open.** The closest projects we found (K-Dense scientific skills, OpenScience, Biomni,
  ToolUniverse) mainly target biology and general research workflows **[verify]**. We found none that
  reads tensile/AFM/DSC instrument files, checks its results against reference data and records
  per-number provenance **[verify: a search can't prove absence]**. The harness and packaging parts
  already exist, so we build on pi rather than writing a new agent.

## 3. What it is and isn't

| It is | It is not |
|---|---|
| An assistant for **analysing experimental data** you already measured | A materials-discovery tool (CuspAI, Periodic Labs territory) |
| A **thin fork of pi** with lab defaults, sandbox, provenance and plugins | A new agent framework written from scratch |
| **Validated plugins** that do the maths | A chatbot that computes numbers in its head |
| For **one researcher on their own PC** (Windows, macOS, Linux) | A multi-user lab server (later, maybe) |
| Model-agnostic: any OpenAI-compatible endpoint, including local models | Tied to one AI vendor or a cloud service |

## 4. Principles

1. **Tiny core, everything else is a plugin** (the Godot principle: Godot's editor is itself built with the
   Godot engine). The core is the agent loop, the sandbox, the plugin loader and the safety checks
   (fingerprints, input provenance, history), because safety can't be optional. Our own readers, reports,
   notebook export and calibration support are plugins in the same format the community uses.
2. **The LLM never does the maths.** It reads, plans, asks and explains. Numbers come from plugin code.
3. **Provenance in and out.** Every output number names its file, method, standard and plugin version.
   Every measured *input* names where it came from (§5.6).
4. **Raw data is never written**, enforced by the operating system on macOS and Linux, not by asking the
   model nicely. On Windows in M1, changes are detected afterwards (fingerprints) but not prevented, and the
   report says so.
5. **Built for non-coders.** Errors are explained in plain words with a next step. No git, Python or
   terminal knowledge required to undo, re-run or share.
6. **Privacy by default.** File contents only go to the model endpoint the user chose. An in-house
   server is not the user's PC, so contents do leave the PC; a local model keeps them on it.
   An optional cloud planner (not in M1) would see metadata only.
7. **Validation first.** A plugin earns the *Verified* badge only by passing official reference tests.

## 5. Architecture

```
┌───────────────────────────────────────────────────────────────────┐
│ HARNESS: thin fork of pi (MIT), version pinned                    │
│  lab branding · short system prompt · any OpenAI-compatible model │
│  · plan/approve flow · telemetry off                              │
├───────────────────────────────────────────────────────────────────┤
│ LAB CORE (safety, always on)                                      │
│  workspace & input manifest · fingerprints · sandbox layers ·     │
│  history (save point per action) · input provenance check ·       │
│  Python via uv · plugin loader + trust badges                     │
│ BUILT-IN PLUGINS (same format as community ones)                  │
│  report.html · marimo notebook · readers · calibration support    │
├───────────────────────────────────────────────────────────────────┤
│ DOMAIN PLUGINS                                                    │
│  M1: tensile (ISO 6892-1) · areal surface texture (ISO 25178)     │
│  later: DSC · AFM force curves · XRD · compression · hardness ·   │
│  Raman · electrochemistry · HPC jobs (DFT, LAMMPS)                │
└───────────────────────────────────────────────────────────────────┘
```

### 5.1 Harness: a thin fork of pi
- **Why pi:** it is MIT-licensed, small (about 150 MB installed), runs with a very short system prompt,
  has a documented extension API and SDK, and officially supports rebranding a source fork.
- **What the fork changes:** app name and config folder (`.pi` → ours), default system prompt, default
  tools (lab file tools instead of coding ones), removal of coding-only commands (e.g. `/share`),
  telemetry off. Everything else goes in extensions and packages, so pi updates can be pulled in.
- **Upstream policy:** pin an exact pi version; merge upstream every few weeks after our tests pass.
  pi has shipped about 290 releases in a year, 4 with breaking changes since 1.0 (counted from its
  changelog on 28 Nov **[verify]**).

### 5.2 Workspace and folder layout
```
my-project/
  raw.json                     ← manifest: paths to the user's data + SHA-256 fingerprints (no copies, no links)
  workflows/
    2026-12-01_tensile-batch3/
      inputs.json              ← which raw files this task used + where each measured input came from
      code/                    ← plugin code used, or the adapted copy (Lab code)
      outputs/                 ← result tables, plots
      uv.lock                  ← exact Python package versions for this workflow
      notebook.py              ← marimo notebook that re-runs the analysis
      report.html              ← step-by-step record, updated after each step
  .dokima/                     ← hidden: history, Dokima's lock file
```
- **Referenced, never copied.** Raw data stays where it is; the project records each file's path and
  fingerprint in a manifest. We don't use filesystem links: on Windows, symbolic links need Developer Mode
  or admin, and a hard link is the same physical file, so writing through it would change the original.
- **raw.json** lists each file with a short id (R1, R2, …; a counter keeps them from being reused), its path, real path (links
  resolved), path relative to the project, SHA-256, size, and earlier paths and fingerprints. Files are
  added with `/raw add` or by the model's `add_raw_files` tool; the project's own files are never raw data,
  and the home folder or the top of a drive is never made a project.
- **Checks:** every listed file is fully fingerprinted at session start, and files the model read or
  searched are checked again after each run. There is no fingerprint cache, so a changed file is never
  reported as unchanged; a file that changes while it is read (still being exported) is reported, not
  fingerprinted.
- **Missing or changed files:** if a file is gone or its fingerprint changed, the agent says so in plain
  words with a next step, and the model is told not to use it. For a missing file Dokima searches nearby
  (bounded: 20,000 entries, 10 s) and only reports files whose full fingerprint matches; **only the user
  relinks** (`/raw relink`). A changed file stays marked until the user accepts the new version
  (`/raw accept`, old fingerprint kept) or restores the original.
- **Network drives** (mainly Windows) get a plain warning that protection there is detection-only, and the
  work continues on that basis. At session start their files are checked by size only; the full check
  happens when they are used.

### 5.3 Sandbox (layered)
| Layer | macOS | Linux | Windows |
|---|---|---|---|
| Our file tools write only inside the workflow; no writes to config/extension folders | ✓ | ✓ | ✓ |
| OS sandbox for shell and Python | Seatbelt via Anthropic `sandbox-runtime` (Apache-2.0) | bubblewrap via sandbox-runtime. Needs bubblewrap, socat and ripgrep installed, and on Ubuntu 24.04+ a one-time admin step (AppArmor user-namespace setting). A Landlock fallback would be our own code: **[verify]**, not in M1 | **M1: none, labelled "light protection"**: no general shell tool for the agent, and adapting plugin code needs explicit user approval. M2 options: sandbox-runtime's Windows alpha (one-time admin prompt), a no-admin write-restricted-token helper ported from Codex (Apache-2.0) **[verify]**, or Microsoft MXC on Windows 11 **[verify]** |
| Fingerprint re-check of every raw input (and of calibration records) after each run | ✓ | ✓ | ✓ |
| Network off for analysis code | ✓ | ✓ | advisory only |

**Plugin code runs only in the sandbox.** pi runs extensions inside its own process, outside any
sandbox. So plugin authors don't write TypeScript: **one reviewed core extension reads every
`plugin.yaml` and registers the tools from the parsed data**, with no code generation, and all plugin logic
lives in Python, which always runs sandboxed. This also removes most of the two-language burden.

**Planned check (week 3):** a deliberately hostile prompt tries a shell append to a raw file, a Python
append and a write outside the workspace; all must be refused by the OS sandbox, a write inside the
workflow must work, and the raw file's SHA-256 must be identical before and after. **Known gaps:** pi
itself runs outside the sandbox; `/tmp` stays writable; reads are not restricted.

### 5.4 History (save points)
A save point after every agent action, shown as "undo" and "go back to step N", never as git. Raw files
are never stored, only their fingerprints. **Decided:** **isomorphic-git** (pure JavaScript, MIT, no git
install), because pi is a TypeScript harness (dulwich is the Python equivalent).

### 5.5 Plugins
**Parts of a plugin:**
```
tensile/
  plugin.yaml        ← manifest: formats, quantities, standard, inputs, settings, outputs, errors (no badge field)
  SKILL.md           ← short domain knowledge for the model (Agent Skills format)
  pyproject.toml, uv.lock ← Python dependencies, locked
  python/            ← the calculation (deterministic)
  calibration/       ← calibration template: shape of this machine's calibration data + how it's applied
  tests/             ← reference/ (known answers), synthetic/, edge/; must pass for a badge
```
No hand-written TypeScript: the core registers each plugin's tools from its manifest. The full rules are in
`docs/plugin-spec.md`.
- **Trust badges:** **Verified** (we ran the official reference tests) · **Community** (shared, with its
  own tests) · **Lab** (a lab's own or adapted code, its responsibility, may stay private). Every result
  shows the badge of the code that produced it.
- **Plugins are also templates.** For an odd format the agent copies the plugin's code into
  `workflows/<task>/code/`, adapts it there and re-runs the plugin's reference tests on the adapted copy.
  Results from that copy are labelled *Lab*. A good adaptation can be submitted for review.
- **Three kinds of plugin:** **readers** (vendor or open file → the internal format), **analyses**
  (internal format → results), **writers** (results or data → open export formats such as CSV, Parquet,
  JSON, NeXus/HDF5, x3p, Frictionless data packages). One reader serves many analyses; analyses never touch
  vendor formats.
- **One internal hand-over format:** a Parquet table plus a JSON description of each column's quantity and
  unit and the file metadata, based on the open Frictionless Table Schema. With *n* readers and *m*
  analyses this needs *n + m* pieces of code instead of *n × m*.
- **Nothing proprietary from us.** We only ship open-source code and open formats we have the right to
  use. Users may wrap their own licensed vendor software in a Lab plugin on their own PC.
- **How a call runs:** each analysis call is a fresh Python process inside the sandbox.
- **Badges in practice:** `dokima plugin test` runs a plugin's tests anywhere. Verified = our CI ran the
  official reference tests and the plugin passed independent review; Community = its own tests pass;
  Lab = anything else.
- **Distribution:** the `dokima-lab` GitHub organisation, with repos split by licence (e.g. MIT
  readers, GPL readers) and plugins as separate repos; Community plugins from any git repo; Lab plugins
  from a local folder; npm packages once public.
- **Fetching on demand:** if a file needs a reader that isn't installed, the agent finds it and asks the
  user to approve, showing name, licence and badge. From our organisation: one approval. From anywhere
  else: a clear "untested code" warning, then approval. Nothing installs silently.
- **Agent Skills compatible**, so the domain knowledge also works in Claude Code and Codex.
- **Definition of done (every plugin):** (1) reads the most common vendor/export formats from the survey;
  (2) every calculation follows the cited standard, with standard and settings shown in the report;
  (3) passes reference tests with known answers; (4) edge-case tests: missing columns, wrong units, noisy or
  truncated data, out-of-range values, odd files; (5) a plain-language error for each failure; (6) calibration
  template; (7) user documentation with an example; (8) its benchmark tasks; (9) independent review before the
  Verified badge. After M1 the same tests keep running on every change.
- **Licences:** core and our plugins MIT. Plugins depending on GPL readers (Gwyddion, HyperSpy, nanite)
  ship as separate GPL packages. LGPL readers such as AFMReader: **[verify]** whether separate packaging is
  needed.

### 5.6 Input provenance: no invented values
Each plugin declares its *measured inputs* (gauge length, width, thickness, sample mass, heating rate…).
A tool call must give each one a **source**, and the core checks it **in code** before the plugin runs:

| Source type | Check |
|---|---|
| `user_message` (with the quoted text) | The quote appears in a real user message, **names this input or a synonym** ("width", "breite", "b") and contains the number (unit-normalised). "Specimen 12.5" does not count as a width |
| `column_map` (column → quantity + unit) | Confirmed by the user or read from the file header; e.g. "Force in kN", "strain in %" |
| `file_metadata` (file + field) | The core re-reads that field from the file |
| `nominal` (drawing or standard reference) | Allowed, but shown as "nominal" in the report |
| `instrument_record` / `calibration_record` (id) | The record exists in the lab folder and was **valid on the test date** (not today) |

If the check fails, the tool refuses with a plain message ("I couldn't find where the 12.5 mm width came
from; please tell me the width"). This closes the invented-input failure (§2). **To validate in M1:**
unit conversions (cm → mm, g → mg), numbers written in words, and false refusals (correct values wrongly
rejected).

### 5.7 Calibration
Each plugin ships a **calibration template** as a reference, not a hard rule:
- **Tensile:** an ISO 7500-1 verification puts the force system into a class (pass/fail), with the measured
  errors at several force points; extensometers are classed under ISO 9513.
- **Areal surface texture (AFM and profilometers):** scanner X/Y/Z calibration with pitch and step standards (per instrument), plus tip
  state. Spring constant and deflection sensitivity matter for force curves (M2), and those are **per tip
  and per session**.

The lab's calibration records live in **one lab-shared folder**. Default policy: **show raw and corrected
values side by side, with the raw value as the reported result and the corrected one as information**,
because accredited labs usually report uncorrected values from a machine within its class. Each lab can
change the policy. If the machine was out of its class or the certificate had expired on the test date,
the agent stops and explains rather than "correcting" (a 7 % error means recalibrate, not adjust). Certificates can be entered by dropping in the
PDF; the model extracts the table and the user confirms each value.

### 5.8 Models and roles
- **Default: everything on one model the user configures**, e.g. an institution's in-house server or a
  local model. Smaller open-weight models may call tools less reliably; required inputs are enforced in code anyway (§5.6), so a weaker model fails safely.
- **Optional cloud planner** (Claude/GPT) for new-task plans, **after M1**. The core would send it file
  names, formats and sizes, never file contents. **Open question:** how strictly to define "metadata".
- Any OpenAI-compatible endpoint works, including local models.

### 5.9 Python environment
uv ships with the agent and creates each workflow's environment automatically, with exact versions in the
workflow's `uv.lock`, so the analysis can be re-run later. Building an environment needs network access
the first time, and re-running years later assumes the packages are still downloadable; an offline wheel
cache is a later option.

### 5.10 What the user sees
- **New task:** a short plan in plain words, then approve, then it runs. Re-runs skip the plan.
- **During and after:** `report.html` (static, works offline, can be emailed) updated after each step,
  plus `notebook.py`.
- **M2:** our own web UI built on pi's RPC/SDK, designed for lab users.

## 6. Milestone 1 (target: mid-February 2027)

**Scope:** fork + lab core + tensile + areal surface texture (AFM and profilometers; chosen from the
instrument survey, `docs/instrument-survey.md`) + benchmark. Terminal and report.html only.
The 11 weeks include Christmas, so this is tight; the cut list below
says what goes first if we slip.

| Week | Work | Done when |
|---|---|---|
| 1 (30 Nov) | Fork pi at a pinned version; rename and branding; launcher; telemetry off; CI | Launches as Dokima on macOS/Linux/Windows; CI green |
| 2 | Workspace, raw-file manifest + fingerprints, missing/changed-file handling. **Start writing benchmark tasks** | Tests for moved, renamed and changed files with plain messages |
| 3 | Sandbox layers (§5.3) + attack suite: appends, rename/delete of raw files, links inside the workflow pointing at raw data, writes from an extension; a default Ubuntu 24.04 machine | 0 raw-file changes on macOS/Linux; Windows labelled |
| 4 | Plugin loader, manifest, generated extensions, badges, Python bridge via uv, plugin template. **Benchmark tasks and tolerances committed** | Template plugin installs from a folder and passes its own tests |
| 5 | Input provenance check (§5.6) and history (undo, including after Python wrote outputs) | Invented-input cases refused; false-refusal and unit cases pass; undo works |
| 6 | Plan/approve flow, report.html | A new task shows a plan; report updates per step |
| 7–8 | **Tensile plugin:** CSV and Instron CSV; Rp0.2 or ReH/ReL, Rm, Ag (needs extensometer), A as a user-measured input, E only with an extensometer (ISO 6892-1:2019 Annex G **[verify edition/annex]**); calibration template | Matches the NPL TENSTAND agreed values within tolerance (**[verify]** licence and access) |
| 9–10 | **Areal surface texture plugin (AFM + profilometers):** readers for the most common vendor formats, chosen from the instrument survey (map each format to a reader that really reads it **[verify]**); levelling (F-operator), S- and L-filters stated in the report; Sa, Sq, Sz per ISO 25178 | Exact on synthetic surfaces; agrees with Gwyddion at the same filter settings on public sample files |
| 11 | Run the benchmark (§7); buffer; docs; install guide; Windows check; first release | Results table committed; a non-coder can install from the README |

**Cut list, in order:** (1) Zwick .zs2 format; (2) AFM vendor formats beyond the most common one or two; (3) step height (it's
ISO 5436-1, not ISO 25178); (4) calibration *correction* (keep the template and the stop-if-expired check);
(5) the marimo notebook; (6) the optional Claude Code comparison.

## 7. How we prove it works (benchmark)

About **30 tasks** (tensile + AFM) with known answers, run by a script. To keep it fair, not rigged in
our favour:
- **Three systems, same model (one open-weight model, named with the results):** (A) plain pi; (B) pi with the *same* Python libraries and
  SKILL.md but without our provenance check, badges or sandbox; (C) Dokima. B vs C shows what our
  core adds beyond "good code plus instructions". Optional: Claude Code without plugins.
- **Tasks fixed in advance:** tasks and tolerances are committed in week 4, before plugin work. About a
  third come from outside our own work (published example files and tasks written by independent
  testers) and include unusual formats.
- **Scored on:** values correct within tolerance; invented and missing inputs caught; **false refusals**
  (correct inputs wrongly rejected); raw data unchanged (fingerprints); report complete; time taken.
- **3–5 runs per task**, reporting the spread, plus a per-task table, not just one average.
- **Headline:** "With the same model, plain pi got X % right, pi with our code and skill Y %, Dokima
  Z %; invented-input cases caught: …; false refusals: …".
- **Real-world check:** public instrument sample files from several vendors, and volunteer testers
  (open question). Testers' data stays on their machines; nothing is published without permission.

## 8. After milestone 1 (roadmap, not commitments)
- **M2:** web UI · full Windows sandbox · DSC plugin (indium reference standard for temperature and
  enthalpy) · AFM force curves (with tip calibration) · optional cloud planner · plugin organisation and a
  contribution guide with a test runner (Galaxy-style). Contributions open after M1.
- **M3+:** XRD, compression, hardness, Raman, electrochemistry · subagents (e.g. a separate checker) ·
  HPC connectors (DFT, LAMMPS, job monitoring) · a plugin hub.

## 9. Risks
| Risk | Mitigation |
|---|---|
| pi changes fast (breaking releases) | Pin versions; merge on a schedule; our tests gate every merge |
| Two languages (TS layer + Python) | Plugin authors write Python and YAML only; one core extension registers tools from manifests |
| Windows sandbox without admin is weak in M1 | Labelled "light protection"; no general shell; fingerprints catch changes; full sandbox in M2 |
| Linux sandbox needs admin on Ubuntu 24.04+ | One-time setup documented; otherwise light protection, labelled |
| Reference data licences (NPL TENSTAND, AFM samples) | Check before building each plugin; synthetic references as backup |
| Model quality varies by model and version | Required inputs and provenance enforced in code, not by the model; benchmark re-run on model changes |
| Small team, broad vision | Milestone 1 is deliberately two plugins; everything else is roadmap |
| Nobody uses it | Find volunteer testers in a few labs before M2 (open question) |

## 10. Open questions
1. ~~History library~~: decided, isomorphic-git (§5.4).
2. Exact definition of "metadata" the optional cloud planner may see (§5.8).
3. NPL TENSTAND licence and access; AFMReader LGPL packaging. **[verify]**
4. ~~Project name~~: Dokima (trademark search before the first release).
5. Whether pi's built-in `/share` and similar commands can be hidden without fork changes. **[verify]**
6. ~~M1 instrument types~~: tensile + areal surface texture, from the instrument survey; which vendor formats
   the texture plugin reads first is still open.

## Glossary
- **Harness:** the program around an AI model that runs the conversation, tools and files (e.g. pi, Claude Code).
- **Fork:** our own copy of someone else's open-source code, which we change and maintain.
- **Seatbelt, bubblewrap, Landlock, MXC:** operating-system mechanisms (macOS, Linux, Linux, Windows) that stop a program writing where it isn't allowed.
- **sandbox-runtime:** Anthropic's open-source tool that applies those mechanisms to commands.
- **SHA-256 fingerprint:** a short code computed from a file's bytes; any change to the file changes it.
- **Provenance:** the record of where a number came from (file, method, standard, plugin version, input sources).
- **RPC/SDK:** ways for another program (like our future web UI) to drive pi.
- **isomorphic-git / dulwich:** git written in JavaScript / Python, so no separate git installation is needed.
- **uv:** a fast tool that installs Python and packages automatically.
- **marimo:** a Python notebook stored as a plain `.py` file that re-runs reliably.
- **Agent Skills:** an open format for SKILL.md files that several agents (pi, Claude Code, Codex) understand.
- **NPL TENSTAND:** reference tensile curves with agreed results from the UK National Physical Laboratory.
- **Rp0.2 / ReH / ReL / Rm / Ag / A / E:** proof strength at 0.2 % offset / upper and lower yield strength / tensile strength / uniform elongation / elongation after fracture / Young's modulus.
- **Sa / Sq / Sz:** arithmetic mean height / root-mean-square height / maximum height of a surface (ISO 25178).
- **S-filter, L-filter, F-operator:** the filtering and form removal applied before computing roughness; results are only comparable with the same settings.
- **Galaxy-style:** like the Galaxy bioinformatics platform, where every shared tool must ship tests that run automatically.

## Sources
pi: github.com/earendil-works/pi (MIT). Prior work: K-Dense scientific-agent-skills
(github.com/K-Dense-AI/scientific-agent-skills), OpenScience (github.com/synthetic-sciences/openscience),
Biomni (github.com/snap-stanford/Biomni), ToolUniverse (arXiv 2509.23426), instrMCP (arXiv 2610.41717),
AILA (PMC12521570). Sandboxes: github.com/anthropics/sandbox-runtime, openai.com/index/building-codex-windows-sandbox,
github.com/microsoft/mxc. Data and readers: NPL TENSTAND (npl.co.uk/products-services/advanced-materials/tensile-testing),
zs2decode (github.com/cpetrich/zs2decode), AFMReader (github.com/afm-spm/afmreader), Gwyddion (gwyddion.net),
NIST SRM 2232a. Pain points: Ferguson 2013 (JESLIB), Datatractor (arXiv 2410.18839), MRS Bulletin 2025
(doi 10.1557/s43577-025-00925-8). Calibration: ISO 7500-1, ISO 9513; AFM cantilever round robin and SNAP
procedure (PMC5505948).
