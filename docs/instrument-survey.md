# Instrument survey: which plugins first?

*28 Nov 2026. AI-assisted web research, checked against the pages cited. Scope: instruments in materials,
chemistry and physics labs. **[verify]** = not confirmed. Scores are partly judgement (marked).*

## 1. Question and method

**Question:** which instrument types should Dokima support first, and which file formats must each
read? We want this decided by evidence about labs in general, not by assumptions or one lab.

**Method:**
1. **How common (measured).** We checked 40 public equipment catalogues of university and research shared
   facilities (12 North America, 20 Europe, 8 Asia/Oceania) for 31 instrument types. Only text on the pages
   counted; unreadable catalogues were excluded, not guessed.
2. **Per instrument:** vendors, native and export formats, open readers and their licences (PyPI/GitHub
   metadata), calculations and standards, open reference data with known answers, and documented pain points.
3. **Score** = Common × Painful × Checkable × Buildable, each 1–3 (max 81):
   - **Common:** from the catalogue count, corrected for the bias in §2 (judgement where marked).
   - **Painful:** documented evidence of inconsistent results or format problems.
   - **Checkable:** open reference data or exact synthetic tests exist.
   - **Buildable:** permissively licensed readers exist and the maths is well defined.

## 2. How common are instruments? (catalogue count, N = 40)

| Instrument | % of catalogues | | Instrument | % of catalogues |
|---|---|---|---|---|
| SEM | 92 % | | Rheometer | 30 % |
| TEM | 72 % | | XRF | 30 % |
| XRD | 65 % | | DLS / zeta | 30 % |
| AFM / SPM | 65 % | | UTM (tensile etc.) | 28 % |
| XPS | 65 % | | DMA | 28 % |
| FTIR | 58 % | | Nanoindenter | 25 % |
| DSC | 55 % | | BET / gas sorption | 25 % |
| Optical microscope | 55 % | | Hardness tester | 22 % |
| Raman | 52 % | | Contact angle | 22 % |
| TGA | 50 % | | NMR | 20 % |
| EDS | 50 % | | Laser-diffraction sizer | 15 % |
| Profilometer / 3D surface | 45 % | | Fatigue / dilatometer | 12 % |
| UV-Vis | 42 % | | Impact / creep | 10 % |
| EBSD | 40 % | | Potentiostat / EIS | 8 % |
| | | | Battery cycler | 0 % |

**Biases (important):**
- **Shared facilities list expensive instruments.** Cheap, everyday ones sit in individual labs. In the 9
  metallurgy department lists in the sample, hardness testers appear in 7 and UTMs in 5, but in
  nanotech/cleanroom facilities they appear in almost none. The true share of labs with a UTM or hardness
  tester is much higher than 22–28 %.
- **Electrochemistry is invisible here.** Potentiostats and battery cyclers sit in individual chemistry and
  energy labs, so 0–8 % says nothing about how common they are. This is an **open question**.
- **TEM and XPS** are in many catalogues but few per campus, run by specialists.
- **EDS and EBSD** sit on SEMs and are often not listed separately, so their percentages are lower limits.
- The sample is not random (Asia/Oceania n = 8), so regional percentages are ±15 points or worse.

**Bias-corrected ranking (judgement):** SEM+EDS · XRD · optical microscope · DSC · FTIR · **UTM (tensile)**
· TGA · AFM · Raman · UV-Vis · hardness · potentiostat/EIS **[verify]**.

## 3. Scores

| Instrument (plugin scope) | Common | Painful | Checkable | Buildable | **Score** |
|---|---|---|---|---|---|
| **Tensile (UTM): E, Rp0.2/ReH/ReL, Rm, Ag** | 3* | 3 | 3 | 3 | **81** |
| **XRD: formats, background, peak fits, Scherrer** | 3 | 2 | 3 | 3 | **54** |
| **Areal surface texture: AFM topography + profilometers** | 3 | 3 | 3 | 2 | **54** |
| **BET / gas sorption** | 2 | 3 | 3 | 3 | **54** |
| DSC / TGA | 3 | 2 | 2 | 3 | 36 |
| EIS (potentiostat) | 2* | 2 | 3 | 3 | 36 |
| FTIR / Raman | 3 | 2 | 2 | 2 | 24 |
| Battery cycling | 2* | 2 | 2 | 3 | 24 |
| XPS | 2 | 3 | 2 | 2 | 24 |
| Optical: grain size (ASTM E112) | 3 | 2 | 2 | 2 | 24 |
| UV-Vis (Beer–Lambert, Tauc) | 2 | 2 | 2 | 3 | 24 |
| Nanoindentation | 2 | 2 | 2 | 2 | 16 |
| Rheometer | 2 | 2 | 2 | 2 | 16 |
| EDS quantification | 3 | 3 | 1 | 1 | 9 |
| DMA, DLS, NMR, EBSD | 2 | 1–2 | 1–2 | 1–2 | ≤ 8 |
| SEM image analysis | 3 | 2 | 1 | 1 | 6 |
| TEM, contact angle, XRF, laser diffraction, hardness, fatigue, creep, impact, dilatometry | 1–2 | 1–2 | 1 | 1–2 | ≤ 4 |

*\* Common corrected for the biases in §2 (judgement).* "Painful", "Checkable" and "Buildable" are
judgements based on the evidence in §4.

## 4. Evidence behind the top scores

**Tensile (81).**
- *Painful:* NPL reports "still major difficulties with obtaining reliable modulus measurements from the
  tensile test"; the TENSTAND project exists because commercial tensile software disagreed.
- *Checkable:* NPL TENSTAND, 63 ASCII curves with agreed values, free download (licence not stated
  **[verify]**); NIST AM Bench IN625 curves (NIST open licence).
- *Buildable:* generic CSV exports; Zwick `.zs2` via zs2decode (MIT, reverse-engineered). No open reader for
  native Instron/MTS/Shimadzu files; their CSV exports must do.

**XRD (54).**
- *Buildable:* fairmat-readers-xrd (Apache-2.0: xrdml, rasx, brml, raw v4) and geddes (MIT: xy, raw, uxd,
  brml, ras, rasx, xrdml). xylib is LGPL and unmaintained since 2020.
- *Checkable:* opXRD, 92,552 patterns, CC BY 4.0; synthetic patterns; NIST SRM 640/660 certificate values.
- *Limit:* the thing users most want is phase identification, which needs a reference database; the open
  COD lacks much of the paid ICDD data. M1-level XRD = formats, background, peak fits, Scherrer.

**Areal surface texture (54).**
- *Painful:* reference software from national institutes has disagreed on the same data **[verify: citation]**;
  results depend on filter settings (S-filter, L-filter, F-operator); ISO 21920 replaced ISO 4287/4288 in
  2021 and changed defaults, so old specs and new results can disagree.
- *Checkable:* synthetic surfaces with closed-form answers (e.g. a sinusoid of amplitude A has
  Sq = A/√2, Sa = 2A/π); NIST SMATS online comparison.
- *Buildable:* AFM formats via SciFiReaders (MIT: Bruker, Asylum `.ibw`, NT-MDT `.mdt`, Nanosurf `.nid`,
  `.gwy`, `.sxm`) and pySPM (Apache-2.0). Profilometers: `.x3p` is an open ISO format (ISO 25178-72); the
  main multi-format reader, surfalize, is GPL, so an MIT plugin would need its own x3p reader or a separate
  GPL package. Exact ISO filter behaviour is the hard part.
- *Why "areal surface texture" rather than "AFM topography":* the same ISO 25178 maths serves AFMs (65 %)
  and profilometers (45 %), so one plugin covers both and is more general.

**BET (54).**
- *Painful:* the same 18 isotherms given to 61 labs gave widely different BET areas (Osterrieth et al.,
  Adv. Mater. 2022); BETSI was created to apply the Rouquerol criteria consistently.
- *Checkable:* NIST ISODB (37.7k isotherms, free API); BAM-PM-102 certified area (5.41 m²/g).
- *Buildable:* pyGAPS + adsorption-file-parser (MIT: Micromeritics `.xls`, Quantachrome `.txt`, BEL, 3P).

**DSC/TGA (36)** and **EIS (36)** are strong next candidates: TA Instruments publishes its own MIT reader
(tadatakit) and a JSON schema; NETZSCH via pyngb (MIT); NIST indium SRM 2232a values (156.5985 °C,
28.58 J/g). EIS has impedance.py (MIT) and an exact ASTM G106 dummy-cell test. BioLogic `.mpr` readers are
mostly GPL-3.

## 5. Licence picture
Many of the best readers are GPL: HyperSpy/rosettasciio, orix, kikuchipy, surfalize, Gwyddion, galvani,
nanite, TopoStats. Permissive options exist for the top candidates (tensile CSV/zs2decode, XRD
fairmat-readers/geddes, AFM SciFiReaders/pySPM, BET pyGAPS, thermal tadatakit/pyngb, EIS impedance.py).
Our rule stands: MIT core and plugins; plugins that need GPL code ship as separate GPL packages. Not legal
advice.

## 6. What this means for milestone 1 (decided: tensile + areal surface texture)
- **Tensile is confirmed as plugin 1** (top score on every criterion).
- **Plugin 2:** the evidence supports **areal surface texture** (generalising the planned "AFM topography" to
  cover AFMs *and* profilometers), tied with XRD and BET.
- **First candidates for M2:** XRD, BET, DSC/TGA, EIS.
- **Open questions:** how common potentiostats and battery cyclers really are (catalogues can't tell); NPL
  TENSTAND licence; the national-institute roughness comparison citation.

## Sources (main)
Catalogues: 40 URLs, listed in `docs/survey-catalogues.md`.
Readers and licences: PyPI JSON metadata (28 Nov 2026); hyperspy.org/rosettasciio; pycroscopy.github.io/SciFiReaders;
github.com/cpetrich/zs2decode; pypi.org/project/fairmat-readers-xrd; docs.rs/crate/geddes; github.com/TA-Instruments/tadatakit;
github.com/GraysonBellamy/pyngb; pypi.org/project/pygaps; impedancepy.readthedocs.io; pypi.org/project/surfalize.
Reference data: npl.co.uk/products-services/advanced-materials/tensile-testing; data.nist.gov (mds2-2760);
zenodo.org/records/14254270 (opXRD); nist.gov ISODB; webshop.bam.de (BAM-PM-102); NIST SP 260-242 (indium).
Pain points: NPL MGPG98 (eprintspublications.npl.co.uk/3782); Osterrieth et al. 2022 (spiral.imperial.ac.uk/handle/10044/1/108714);
Major et al. 2020 XPS errors (pnnl.gov); digitalsurf.com and polytec.com on ISO 21920; PMC5505948 (AFM force-curve interlab).
