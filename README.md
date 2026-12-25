# Quality Engineering Toolkit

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
