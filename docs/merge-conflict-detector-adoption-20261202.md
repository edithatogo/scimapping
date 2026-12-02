# Read-only conflict detector adoption plan

This bounded plan records the repository automation addition required by the
planning and documentation steps in AGENTS.md. It owns only this new record and
`.github/workflows/merge-conflict-reconcile.yml`; existing source adapters,
analyses, dependencies, scientific evaluation and security workflow work remain
with their current owners.

The caller references
`edithatogo/repository-standards/.github/workflows/reusable-merge-conflict-reconcile.yml`
at `aeacff32cb94f989d5bd8a6b71ae4721b1fbaac1`. Its `standards_revision` input uses
the same immutable revision. It observes PR changes, main pushes, other workflow
activity, manual requests and a daily schedule, with read-only contents/PR
permissions, no inherited secrets and no local PR-code execution. The shared job
is bounded to 12 minutes; reconciliation is serialized and excludes its own
workflow-run wakeups.

This change requires no bibliographic service credentials, data collection,
language-model download, model evaluation or scientific promotion. Advisory
artifacts and bounded proposals do not authorize branch writes, PR updates or
merges.

## Source and ownership

- Base: `ee74a4c17d4cf88b19e0d879bd81f2eed297de7e`.
- Actual Git tree: `920090150e23cb02dd1129745ec9681d5aba5577`.
- Read AGENTS.md, README, CONTRIBUTING and PROTOCOL.md. The module-creation and
  academic-evaluation protocol remains separate because no analysis module or
  scientific claim changes.
- All four current open-PR file inventories were inspected. Neither new path
  was present or claimed. Existing security and refactoring PRs remain intact.

## Acceptance

- [x] Prepare the canonical immutable caller in an isolated checkout.
- [x] Validate its YAML and source/event/permission/recursion boundaries using
  Python 3.15.2 and PyYAML 6.0.3, including unique keys, matching immutable pins,
  read-only permissions, source-only checkout, the shared 12-minute timeout and
  run-number/event-focus wiring.
- [ ] Publish a reviewable PR while central-source qualification is pending;
  preserve the existing native check/review process. Merge only after central
  qualification and the applicable consumer gates pass.
- [ ] Observe the receiving-main reconciliation job and retain its source/run
  evidence before describing the detector as operational.

No application or dataset test result is claimed from source preparation.
Keep unavailable local checks and pending native checks explicit; do not install
credentials, download models or alter dependency declarations to test this
metadata-only consumer.

Local `actionlint` and `zizmor` were unavailable. Existing privacy and FAIR
checks passed on the unchanged base; native checks and receiving-main execution
for this adoption remain pending.


## Current shared implementation — P8

The receiving target for this PR is now central commit `815472862ddc38564816363f1d7d98a9a83306dd`,
built from implementation source `521a9fdce31ffec7995f66caf545c18e4e472024`. This supersedes the
prior receiving pin recorded above; earlier native validation and limitations
remain historical evidence for the unchanged consumer application source.

The current generated caller has SHA-256 `b37f2d2dc9529984fa4344798b0f81b156fff1c3ef44cacbc79c99b020fb33f1`
and Git blob `b6026f5074633270fee39c09e35364cf480eca6d`. Its parsed observer contract passed with
both immutable references matching, one read-only job and no inherited secrets.
The shared provider adds bounded query-size recovery while retaining complete
pagination and the existing request, time and byte limits. Fresh hosted checks
on this resulting PR head and receiving-branch delivery remain required.
