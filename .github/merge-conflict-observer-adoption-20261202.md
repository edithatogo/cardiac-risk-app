# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/cardiac-risk-app` on `master`, starting from
commit `5ad4389c006a7724cd711efc1ad6666b78abd4b9` and tree `0fe945d06f3607a034567aa48aef4db3f28cc5f1`. It is part of the
repositories-with-open-PRs cohort; that classification does not assert that each
current PR is conflict-free.

This maintenance caller applies to this deprecated SMART/FHIR app fork only. It preserves the deprecated and not-actively-maintained status, cardiac risk formulas, observation/demographic mappings, visualization, dependencies and historical compatibility. No patient data, FHIR endpoint, clinical calculation or application runtime is accessed or executed.

Both central source references select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`. The reusable workflow
has Git blob `8f05c4e0f48445c1c45da0027a9f3541a2dd49f2`.
Only `contents: read` and `pull-requests: read` are granted. There are no caller
steps, local checkout or inherited secrets. The shared job checks out its fixed
central source without persisted credentials, reads current metadata and may
acquire bounded public Git objects to prepare at most two isolated proposals in
12 minutes. It cannot write repository refs, publish PRs, merge, execute models
or treat a proposal as verified consumer acceptance.

PR changes, default-branch pushes, eligible workflow wake-ups, daily checks and
manual invocation request reconciliation. The self-loop guard excludes the
three reconciliation workflow names. GitHub serial concurrency may coalesce
pending events; a separate run for every event is not promised.

## Ownership and validation

The complete current open-PR file inventories were checked: #5 (`4221684c7f6c`).
The proposed paths do not overlap those PRs. The existing workflows and their
permissions, settings, required checks and application sources are preserved.

The proposed caller passed actionlint 1.7.12 and offline/pedantic Zizmor 1.31.1.
Exact caller/shared-source checks and 16 negative controls rejected altered
source pins, write permissions, inherited secrets, local execution, unsafe
checkout, unbounded timeouts, weakened event/serialization guards and duplicate
YAML keys. The staged change passed the existing pinned Gitleaks 8.30.1 scanner
with its unchanged shared configuration. Repository ignore files and inline
allowances cannot waive this check.
This is scoped source validation, not whole-history privacy or consumer-suite
qualification. Exact file bytes, Git blobs and the proposed tree are retained
in the publication handoff.

The package manifest provides a local preview and no automated npm test script. Dependency installation, browser/preview and synthetic FHIR/risk-model checks were not run for this maintenance-only addition. No clinical or browser compatibility claim is made. The existing privacy workflow and all applicable final proposed-head requirements remain required.

## Integration and rollback

- [x] Prepare the scoped source change and its validation evidence.
- [ ] Recheck the latest default head and active PR paths before publication.
- [ ] Pass applicable checks and integrate through the normal repository process.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this caller. No upstream fork change, local-computer installation,
runtime migration, application release or additional authority is implied.

## Applicable source context

- [readme.md](https://github.com/edithatogo/cardiac-risk-app/blob/5ad4389c006a7724cd711efc1ad6666b78abd4b9/readme.md)
- [CONTRIBUTING.md](https://github.com/edithatogo/cardiac-risk-app/blob/5ad4389c006a7724cd711efc1ad6666b78abd4b9/CONTRIBUTING.md)
- [package.json](https://github.com/edithatogo/cardiac-risk-app/blob/5ad4389c006a7724cd711efc1ad6666b78abd4b9/package.json)
- [.github/pull_request_template.md](https://github.com/edithatogo/cardiac-risk-app/blob/5ad4389c006a7724cd711efc1ad6666b78abd4b9/.github/pull_request_template.md)
- [.github/workflows/privacy-secrets.yml](https://github.com/edithatogo/cardiac-risk-app/blob/5ad4389c006a7724cd711efc1ad6666b78abd4b9/.github/workflows/privacy-secrets.yml)
