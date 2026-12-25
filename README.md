# Quality Engineering Toolkit

**Practical defect prioritization and continuous-improvement worksheets for engineers.** Explore the included synthetic examples and templates.

[![Automated release](https://github.com/faresnov/quality-engineering-toolkit/actions/workflows/release.yml/badge.svg)](https://github.com/faresnov/quality-engineering-toolkit/actions/workflows/release.yml) [![Releases](https://img.shields.io/github/v/release/faresnov/quality-engineering-toolkit?include_prereleases)](https://github.com/faresnov/quality-engineering-toolkit/releases)

Turn a defect count list into a Pareto report and track evidence-based corrective actions using structured 5-Why and 8D templates.

An independently written, MIT-licensed portfolio project by [Fares Al-Shubeilat](https://faresnov.com). This repository contains only original code and synthetic examples; no employer or research participant records.

## Quick start

Node.js 20+; no package installation required.

```sh
node demo.mjs
node --test
```

The demo reads the supplied synthetic example. Adapt the exported functions to your own authorized data. This is an educational analysis tool, not a certified inspection, validation or release system.

## Inputs

`defects` is an array of categories and nonnegative integer counts; repeated categories are aggregated. Optional `actions` has IDs, description, owner, status, and required evidence before verified status. Templates are in `templates/`.

## License

MIT. Contributions and issue reports welcome.

## Versioned release & technical guide

- [Download source releases](https://github.com/faresnov/quality-engineering-toolkit/releases)
- [Engineering tutorial and input/output reference](docs/ENGINEERING_GUIDE.md)
- [Changelog](CHANGELOG.md)
- [Contributing](CONTRIBUTING.md)

Current source version: **v0.2.0**.

## Explore related projects

- [Shopfloor Insights](https://github.com/faresnov/shopfloor-insights) — Interactive fault Pareto and yield analytics
- [Manufacturing Traceability Toolkit](https://github.com/faresnov/manufacturing-traceability-toolkit) — Serial-level traceability

[All projects and visual demos](https://faresnov.com/#open-source) · [Report an issue](https://github.com/faresnov/quality-engineering-toolkit/issues) · [Contribution guide](CONTRIBUTING.md). Please use only fictional reproductions when filing issues.

## Faresnov Engineering ecosystem

Part of [Faresnov Engineering](https://faresnov.com/engineering), an independent collection of practical open-source analysis tools. Use [Shopfloor Insights](https://github.com/faresnov/shopfloor-insights) for test-log Pareto and I-MR measurement analysis; this toolkit focuses on defect counts, corrective actions and structured improvement records. Inputs remain separate. See the [software catalog](https://faresnov.com/engineering) for repositories, demos and tutorials.
