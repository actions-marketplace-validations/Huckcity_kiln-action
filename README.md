# Kiln FHIR validator: GitHub Action

Validate FHIR resources (JSON or XML) in your pipeline against the FHIR specification,
implementation guides and profiles, with [Kiln](https://kilnfhir.com/), a fast, standalone FHIR
validator. No Java and no server: one native binary, about a second to set up, and the
official R4 examples validate in 4 seconds.

```yaml
- uses: actions/checkout@v4
- uses: Huckcity/kiln-action@v1
  with:
    files: fhir/examples
    ig: hl7.fhir.us.core#7.0.0
```

The step fails when any resource has errors, and every issue is printed with its file, line,
column and FHIRPath location.

## Inputs

| Input | Default | What it does |
|---|---|---|
| `files` | (required) | Files or folders to validate, space separated. Folders are searched for `.json` and `.xml` files |
| `ig` | | Implementation guide packages, space separated (`id#version`, a `.tgz` file or a folder) |
| `profile` | | Profile URLs every resource must conform to, space separated |
| `fhir-version` | `4.0` | `4.0`, `4.3` or `5.0` |
| `args` | | Extra `kiln validate` arguments, e.g. `--no-tx`, `--best-practice warning`, `--load profiles/` |
| `version` | `latest` | Kiln release tag to use |
| `licence-key` | | Kiln Pro licence key, for the inputs below. Pass it from a secret |
| `report` | | Kiln Pro: reports to write, `format:file` with `sarif`, `junit` or `html` |
| `baseline` | | Kiln Pro: a baseline file; only issues not recorded in it fail the build |
| `fail-on` | `error` | Kiln Pro: `error` or `warning` |

Runs on Linux (x64, arm64), macOS (Apple silicon, Intel) and Windows runners. Packages are
downloaded from packages.fhir.org into the runner's FHIR package cache; add
`actions/cache` on `~/.fhir/packages` to reuse them between runs. SNOMED CT, LOINC and other
external code systems are checked through tx.fhir.org unless you pass `args: --no-tx`.

## Code scanning and test reports (Kiln Pro)

With a [Kiln Pro](https://kilnfhir.com/pro/) licence, issues can appear as code-scanning alerts
on pull requests, and as test results:

```yaml
- uses: Huckcity/kiln-action@v1
  with:
    files: fhir
    ig: hl7.fhir.uv.ips#2.0.0
    licence-key: ${{ secrets.KILN_LICENSE }}
    report: sarif:kiln.sarif junit:kiln-junit.xml html:kiln-report.html
    baseline: .kiln-baseline.json
- uses: github/codeql-action/upload-sarif@v3
  if: always()
  with:
    sarif_file: kiln.sarif
```

Create the baseline once with `kiln validate fhir --write-baseline .kiln-baseline.json` and
commit it. From then on, only new issues fail the build.

## About

Kiln agrees with the HL7 reference validator on 93.7% of the 2,912 official R4 examples, and
runs the FHIR validator test suite as its judge. The source, full results and limitations are at
[github.com/Huckcity/kiln](https://github.com/Huckcity/kiln). This action is MIT licensed; Kiln
itself is AGPL-3.0-or-later, with a commercial licence in Kiln Pro.
