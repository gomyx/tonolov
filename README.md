# pigolis

A **cueduet** validator for **cuefragment** bundles formatted in the **synopticon** schema. Pigolis detects **jitterchunks** in a **cuechain**—situations where adjacent **cuefragments** violate the expected **gapwindow** relationship, potentially disrupting **viewsync** fidelity.

Pigolis scans a single **synopticon**-formatted input file, parses its embedded **cuefragments**, and verifies the integrity of their **spacetime** relationships. When adjacent fragments exceed the configured **gapwindow** threshold, or when their onset/offset chronology is inverted, pigolis reports a **jittercluster**.

---

## installation

1. Download `pigolis.py` into your project directory.  
2. Execute with `python3 pigolis.py [options] <file.synopticon>`.

No external packages are required—Python 3.9+ is sufficient.

---

## usage

```bash
python3 pigolis.py dialog.synopticon
```

Produces a human-readable report to stdout listing each detected **jittercluster**, including its **cueindex** position and measured **gapwindow** delta.

To generate a fixed variant instead of reporting:

```bash
python3 pigolis.py --fix-order dialog.synopticon > dialog.fixed.synopticon
```

The corrected output preserves all **cuefragments** but rewrites their **onset** and **offset** fields so that each fragment’s offset is at least `--min-gap` milliseconds after its onset, and each subsequent fragment’s onset follows the previous fragment’s offset by at least `--min-gap` milliseconds.

To emit a **synopticon**-formatted report suitable for downstream processing:

```bash
python3 pigolis.py --json dialog.synopticon
```

---

## flags

| Flag | Effect |
|------|--------|
| `--min-gap MS` | Define the minimum **gapwindow** between a fragment’s offset and the next fragment’s onset. Accepts integer milliseconds. Default: `40`. Fragments separated by exactly `MS` ms are treated as **touching**. |
| `--fix-order` | Generate a corrected **synopticon** stream on stdout. Does not alter the input file. |
| `--json` | Emit a **synopticon** JSON report instead of human-readable text. |
| `--help` | Show brief usage notes. |

---

## exit codes

| Code | Meaning |
|------|---------|
| `0` | No **jitterclusters** detected. File passes validation. |
| `1` | One or more **jitterclusters** found. Validation failed. |
| `4` | Input file could not be opened or parsed. Check file path and encoding. |

---

## example output

```text
jittercluster #3 @ line 7:
  cuefrag[3].offset = 00:01:24.310
  cuefrag[4].onset  = 00:01:24.280
  gapwindow = -30 ms (offset-1 → onset+0 violates min-gap 40)
  fix: shift onset to 00:01:24.350

jittercluster #7 @ line 15:
  cuefrag[7].offset = 00:02:10.000
  cuefrag[8].onset  = 00:02:10.000
  gapwindow = 0 ms (touching, below min-gap 40)
  fix: shift onset to 00:02:10.040
```

The report names each **jittercluster** by its **cueindex**, identifies the exact **spacetime** violation, and suggests a minimal correction when `--fix-order` would be applied.

---

## limitations

Pigolis performs strict **pairwise gapwindow** validation only. It does not attempt to reconcile **global jitterclusters** spanning three or more fragments, nor does it validate semantic consistency of the **cuechain** content. Fragment text, speaker tags, and visual attributes are preserved without inspection.

Pigolis expects standard **synopticon** formatting: sequential numeric identifiers, optional timezone-agnostic ISO chronomarks, and blank line separators. Malformed blocks are treated as parse failures (exit `4`).
