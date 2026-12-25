# Quality Engineering Toolkit: engineering guide

Defect Pareto analysis and evidence-based corrective-action tracking with reproducible overdue status.

## 1. Run a quality review

Node.js 20+.

```sh
node demo.mjs examples/sample.json
node --test
```

The fictional defect list has 70 defects; the first two categories comprise 77.14%. A target of 80% therefore selects the first three categories, but this is prioritization, not a root-cause conclusion.

## 2. Input

JSON: defects contains {category, count}, repeated categories are combined. Optional actions contains id, description, owner, status (open, in-progress, verified), optional dueDate YYYY-MM-DD, and nonempty evidence for verified actions. Optional asOf date YYYY-MM-DD makes due-date status deterministic: an open action is overdue only if its dueDate is before asOf. Without asOf date no overdue assessment is made. Use targetPercent (0–100, exclusive zero) to identify the smallest ranked set reaching that share of defects.

## 3. Evidence workflow

Use templates/5-whys.md to document testable causal hypotheses. Use templates/8d.md to record containment, verified root/escape cause, corrective action, implementation, validation and recurrence prevention. Only enter fictional data in public issues. Evidence field being present is not proof that a correction is effective; a qualified reviewer still needs to evaluate it.

## Contribution and privacy

Use only authorized input. Keep real personal, employer and participant records out of issues, pull requests and sample datasets. Reproduce bugs using invented data, include the release version and exact command, and verify changes with the supplied tests. This tool is not certified to make product-release, safety or financial decisions.
