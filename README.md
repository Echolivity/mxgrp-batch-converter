<div align="center">

<img src="assets/echolivity-tools-mark.svg" alt="Echolivity Tools" width="92">

# MXGRP Batch Converter

### Your Maschine kits. In Ableton Live 12.

**Convert Native Instruments Maschine `.mxgrp` groups into Ableton Drum Racks — in batches, with validation and a report for every run.**

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776ab?style=flat-square)](https://www.python.org/)
[![Platform](https://img.shields.io/badge/platform-Windows%20tested-267e9b?style=flat-square)](#requirements)
[![License](https://img.shields.io/badge/license-MIT-4c9a72?style=flat-square)](LICENSE)

<img src="assets/mxgrp-converter-banner.svg" alt="MXGRP Batch Converter — Maschine groups to Ableton Live Drum Racks" width="100%">

[Get started](#get-started) · [How it works](#how-it-works) · [Results](#real-library-results) · [Limitations](#limitations)

</div>

---

## Turn a library of kits into a library of Drum Racks

Moving a Maschine collection into Ableton shouldn't mean rebuilding kits one by one. MXGRP Batch Converter reads Maschine group files, resolves their sample references, and builds Ableton Live 12 Drum Rack presets from an Ableton Drum Essentials template.

It is designed to be **careful before it is clever**: preview the run, inspect the report, then execute when you're happy.

<details>
<summary><strong>At a glance</strong></summary>

- Batch conversion of Maschine `.mxgrp` groups to Ableton `.adg` presets.
- Dry-run mode with CSV reports and logs before any presets are written.
- Structural validation before output, followed by atomic writes.
- SHA-256 content-based change detection for incremental runs.
- Preserves pad order and reports unsupported plugin/drum-synth content instead of silently dropping it.

</details>

## Real-world conversion, not a toy demo

<div align="center">

| **5,462** | **5,055** | **0** |
|:---:|:---:|:---:|
| Groups scanned | Racks written | Reported errors |

<sub>Author-reported full-library Windows run. The generated racks were structurally validated; not every rack was individually auditioned.</sub>

<img src="assets/library-run-summary.svg" alt="Full library conversion results" width="100%">

</div>

## How it works

<img src="assets/conversion-pipeline.svg" alt="Discover, parse and check, generate, validate and write" width="100%">

1. **Discover** — scan the Maschine library for `.mxgrp` files.
2. **Parse and check** — read pad records, resolve samples, and flag unsupported content.
3. **Generate** — use your Ableton Drum Essentials template to build the Drum Rack.
4. **Validate and write** — re-read the generated structure, validate pads, notes and sample references, then write atomically.
5. **Report** — produce CSV output, logs and a manifest for repeatable runs.

## Get started

### Requirements

- Windows (the tested platform)
- Python 3.8+ (standard library only)
- Ableton Live 12 and its **Drum Essentials** pack to use the generated racks
- The template file **`Wrong Sided Kit.adg`** from that pack

> This repository does not include Native Instruments or Ableton content. Use your own Maschine libraries and Ableton template.

### 1. Download the project

Clone the repository or download the source, then open PowerShell in the project folder.

### 2. Preview the conversion

Start with a dry run. It discovers and checks the library and writes reports/logs — **it does not write Drum Rack presets**.

```powershell
python batch_convert.py "H:\Maschinelib" "D:\NI Drum Racks" `
  --template "D:\abpcks\Drum Essentials\Drums\Hybrid\Wrong Sided Kit.adg" --dry-run --report ".\reports"
```

Review the CSV report before proceeding.

### 3. Execute

When the dry-run results look right, run the same command with `--execute`:

```powershell
python batch_convert.py "H:\Maschinelib" "D:\NI Drum Racks" `
  --template "D:\abpcks\Drum Essentials\Drums\Hybrid\Wrong Sided Kit.adg" --execute --report ".\reports"
```

To run one regression kit only:

```powershell
python batch_convert.py "H:\Maschinelib" "D:\NI Drum Racks" `
  --template "D:\abpcks\Drum Essentials\Drums\Hybrid\Wrong Sided Kit.adg" --execute --only "3onIt Kit" --report ".\reports"
```

### Optional: run the tests

```powershell
$env:MXGRP_3ONIT = "H:\Maschinelib\Amplified Funk Library\Groups\Kits\3onIt Kit.mxgrp"
$env:MXGRP_TEMPLATE = "D:\abpcks\Drum Essentials\Drums\Hybrid\Wrong Sided Kit.adg"
python -m unittest discover -s tests -v
```

## Built for safe batch work

| Protection | What it means |
|---|---|
| Dry-run first | Inspect what will happen before writing presets. |
| Source files stay untouched | The converter never modifies or deletes source files. |
| No surprise overwrites | Existing outputs are not replaced unless `--overwrite` is passed. |
| Validate before writing | Generated XML is re-read and checked for pad count, notes and sample references. |
| Atomic output | A failed write should not leave a half-written preset. |
| Content-based change detection | SHA-256 includes source, template, converter/parser versions, sample root and options — not just timestamps. |
| Explicit warnings | Missing samples, parse uncertainty and unsupported plugin content are reported. |

## Conversion results

The author's full-library run scanned **5,462** `.mxgrp` files. The 5,055 racks written matched the dry-run prediction exactly.

| Outcome | Kits |
|---|---:|
| Converted — all 16 pads are samples | 2,859 |
| Converted partial — sample pads converted; unsupported plugin/drum-synth pads left empty | 2,147 |
| Skipped — already up to date | 49 |
| Skipped — multizone instrument | 211 |
| Skipped — no supported sample pads | 177 |
| Held for short-kit review | 19 |
| **Total racks written** | **5,055** |

These are reported conversion and structural-validation results, not a claim that every generated rack was individually auditioned.

## What is and isn't converted

**Supported and verified**

- Sample-based Maschine kits, with pad order preserved.
- Sample names matched exactly, then by a unique whitespace-normalized match in the same folder.
- Maschine pad names used as labels in the generated rack.
- RIFF-aware WAV reading, including LIST, bext and extensible chunks.
- Validation of generated XML, pad count, MIDI notes and sample references.

**Known limitations**

- Maschine plugin and drum-synth pads are reported as unsupported and left empty. NI effects are ignored.
- Pad-to-MIDI mapping assumes note 36 + pad index (Maschine default); custom note maps are not read.
- Multizone instruments are skipped. Multizone samplers inside a normal kit use only the first zone, with a warning.
- Volume, pitch, envelope and effect settings are not converted.
- The template's default sample rate (44.1 kHz) and `BrowserContentPath` string are retained.
- Short kits are held for review by default. `--accept-short-kits` assumes pads 1..N; verify those kits in Maschine first.
- Uncertain name-sequence parsing is held as `REVIEW_PARSE_UNCERTAIN` rather than guessed.

### Verification status

- **3onIt Kit:** pads 10–12 verified as Sidestick / Tom / Vocal; rack loads in Live 12.
- **Cachophony Kit** and **Amplified Funk “Chakra Kit”:** sample pads retain the same MIDI notes/pad numbers as Maschine; unsupported synth/plugin pads are empty.
- **DaOne Kit:** a sample name containing a double space was resolved by the whitespace-normalized unique fallback and recorded in the report.
- Automated suite: **9 tests, OK**, including parser order, pad 10–12 regression, XML escaping, dry-run safety, execution/ADG verification, missing/corrupt samples and extensible WAV reading.
- Push 2 layout has not been verified. Only a few racks were opened in Live; the remaining racks are structurally validated, not individually auditioned.

## Command reference

| Option | Purpose |
|---|---|
| `--dry-run` | Discover, validate and report without writing racks |
| `--execute` | Perform conversion |
| `--overwrite` | Replace existing or stale outputs |
| `--only TEXT` | Process matching kit(s) only |
| `--accept-short-kits` | Allow kits with fewer than 16 pad records |
| `--accept-parse-warnings` | Continue despite parse warnings |
| `--allow-missing-samples` | Permit missing sample references |
| `--no-previews` | Disable previews |
| `--no-xmp` | Disable XMP output |

## Project structure

| File | Role |
|---|---|
| `batch_convert.py` | Main entry point: discovery, validation, dry-run/execute, manifest, CSV reports and logs |
| `mxgrp_parser.py` | Structured `.mxgrp` record parser |
| `mxgrp_to_drumrack.py` | ADG generation, RIFF reader and validator |
| `tests/test_regression_3onit.py` | 3onIt regression tests |
| `FORMAT_NOTES.md` | Reverse-engineered format notes and unknowns |

## Under the hood

Based on [24407kt/mxgrp-to-drumrack](https://github.com/24407kt/mxgrp-to-drumrack) (MIT). The upstream `.adg` template-generation technique is retained; the original generator remains as `generate_drum_rack_adg_legacy` for regression comparison.

Notable fixes and improvements include:

- Pad 10–12 rotation fixed by selecting generator branches using `ReceivingNote`.
- Structured parsing of sound records so reused samples do not shift pad positions.
- Explicit reporting of unsupported plugin pads.
- Template branches cleaned and IDs renumbered.
- Missing/corrupt samples block output unless explicitly allowed.
- More than 16 sounds is an error; fewer than 16 records are held for review by default.

## License and attribution

MIT License. See [LICENSE](LICENSE).

Not affiliated with or endorsed by Native Instruments or Ableton. The `.mxgrp` format is reverse-engineered and may change.

---

<div align="center">

**ECHOLIVITY TOOLS**

*Built for hands-on music making.*

</div>
