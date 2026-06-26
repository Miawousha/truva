# Truva — organization model

This repository holds Truva's graybox organization model as a versioned,
CI-validated source of truth. The model is the directory `org/` (graybox
split-file layout: `org/org.json` plus one JSON file per entity under each
container). It is edited the way code is edited — clone, branch, change,
open a PR — and `graybox validate` is the merge gate.

## Local loop (works today)

From a checkout of the graybox toolchain:

```bash
graybox validate ./org          # whole-tree referential + schema check
graybox lint ./org              # authoring-debt findings
graybox report ./org --out report.md   # the diagnosis deliverable
```

(Until the graybox CLI is published, run these from a graybox repo checkout as
`npm run -s graybox -- validate <path-to-this-repo>/org`.)

## CI merge gate

`.github/workflows/validate.yml` runs `npx --yes @graybox/cli validate ./org` on
every PR and push to `main`. It activates once `@graybox/cli` is published (Phase B).

## Provenance

This model originated from public research — it contains no client-confidential
data. A frozen teaching snapshot also lives in the graybox repo under
`fixtures/truva.json` and may drift from this canonical, edited copy.
