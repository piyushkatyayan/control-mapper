# control-mapper

**Map one internal control to many compliance frameworks — test it once, evidence it everywhere.**

Most GRC teams re-test the *same* control several times: once for ISO 27001, again for SOC 2, again for DORA. `control-mapper` inverts that. Each control is mapped **once** to every framework requirement it satisfies. You run a single set of control tests, and the tool tells you:

- how much of **each** framework is now *evidenced* (mapped to a passing control),
- where the **gaps** are, and exactly which failing or untested control is blocking each requirement,
- a clean **control register** for audit.

> Illustrative reference project. Contains **no client data**. Framework references are simplified for demonstration and should be reviewed against the current published standards before any real use.

## Why this exists

A single failed backup-restore test shouldn't be discovered three separate times in three separate audits. If your control library is mapped properly, one test result propagates to ISO 27001 A.8.13, SOC 2 A1.2, NIS2 Art.21(2)(c) and DORA Art.12 at the same time — and so does the gap when it fails. That is the duplication this removes.

## Frameworks covered in the demo library

| Framework | Reference scheme used |
|---|---|
| ISO/IEC 27001:2022 | Annex A control identifiers |
| SOC 2 | Trust Services Criteria |
| NIS2 Directive | Article 21 measures |
| DORA (Reg. 2022/2554) | Selected articles |

## Quick start

```bash
pip install -r requirements.txt

# Theoretical coverage (every control assumed implemented):
python control_mapper.py

# Coverage from a real test cycle:
python control_mapper.py --results sample_test_results.yaml
```

On Windows, if `python` is not recognised, use `py` instead.

## Example output

```
================================================================
 control-mapper — multi-framework coverage summary
================================================================
 Controls in library : 12
 Passed / Failed / Not tested : 9 / 2 / 1
----------------------------------------------------------------
 Framework                            Evidenced    Mapped
----------------------------------------------------------------
 ISO/IEC 27001:2022 (Annex A)         14 ( 82%)        17
 SOC 2 (Trust Services Criteria)      10 ( 77%)        13
 NIS2 Directive (Art. 21)              8 ( 89%)         9
 DORA (Regulation 2022/2554)           5 ( 50%)        10
================================================================
```

A full markdown report (coverage table, open gaps with the blocking control named, and the control register) is written to `coverage_report.md`. A pre-generated sample is included in this repo as [`coverage_report.md`](coverage_report.md).

## How it works

1. **`control_library.yaml`** — each control has an `id`, an `objective`, and a `frameworks` block listing the requirements it satisfies in each scheme.
2. **`sample_test_results.yaml`** — the outcome of one assessment cycle: each control is `pass`, `fail`, or `not_tested`.
3. **`control_mapper.py`** — joins the two: a requirement is *evidenced* only when mapped to at least one **passing** control. Anything mapped but not evidenced becomes a named gap.

## Extending it

- Add controls by appending to `control_library.yaml`. No code change needed.
- Add a framework by adding a new key under `frameworks:` and a label in `FRAMEWORK_LABELS`.
- Feed real (sanitised) test results by editing the results YAML or generating it from your GRC tooling export.

## Files

| File | Purpose |
|---|---|
| `control_mapper.py` | the engine |
| `control_library.yaml` | controls mapped to frameworks |
| `sample_test_results.yaml` | one assessment cycle |
| `coverage_report.md` | sample generated report |
| `requirements.txt` | dependencies |

## License

MIT — see [LICENSE](LICENSE).
