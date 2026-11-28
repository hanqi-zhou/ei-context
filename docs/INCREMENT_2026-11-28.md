# Integration increment, 28 November 2026

The standalone offline library is now merged on main. Package version is 0.2.0.
No package publication occurred.

## Foundation merges

| PR | Merge commit |
|---|---|
| #6 | 553ccaa6f0562823deab3d98674a2b22f8399c95 |
| #7 | 84df526c3c9438968e183084a311831369841c0f |
| #8 | 19f98c0eaa5486ed14764686f6f5b25946350bd3 |
| #9 | ee1ed7b8919cede624cd2f7597d51ad1e46f46ca |
| #10 | f07a6c83a5487f3027732b4015f2a2fe95638be9 |
| #16 | a652294b28f9bcd692bbdb0b68686a8b2a688246 |

Dependent PRs were retargeted to main and merged using merge commits with expected
head SHAs. Reviewed comments were checked against the integrated source and regressions.
The integrated main source/tests match PR #16's previously tested head exactly.

## This follow-up

Add exact provider/source exclusions before ranking, retaining documented
cross-provider semantics for legacy bare exclusions. Test primary and supporting
references, mixed provenance, serialisation, combined filters and ranker inputs.
Document scope compatibility, database upgrade, backup, rollback and failure behaviour.

## Verification

Local Python 3.12.14 commands on foundation head and merged main passed.

- `python -m pip install -e '.[dev]'`
- `python -m pytest -q` — 51 passed on main, 52 with this follow-up.
- `python -m ruff check .`
- `python -m mypy` — strict, 18 source files.
- `python -m build` — wheel and sdist.
- `python examples/offline_resume.py` — independent subprocesses, continuity PASS.
- `python examples/adapters.py` — synthetic adapter PASS.
- `python scripts/evaluate.py` — six synthetic queries, perfect smoke retrieval.
- `python scripts/evaluate_memory.py` — scoped memory quality and 100/1000 record timings.

Main archive independently built into /tmp/ei-main-dist. Wheel installed using
`python -m pip install --no-deps --force-reinstall <wheel>` into a venv with
system-site-packages for Pydantic, then demo run from /tmp passed. This verifies
the installed artifact without an editable checkout. The sdist also built its wheel.
Pytest emitted dependency deprecation warnings.

Hosted main CI passed on Python 3.11–3.13, including build, migrations, negative ACL
tests, lineage, demos and evaluations.
https://github.com/hanqi-zhou/ei-context/actions/runs/46179365471

## Limits and next action

Memory search measured p50/p95 of 5.29/8.13ms at 100 records and 62.55/86.86ms
at 1000 with tracemalloc. These local measurements retain the existing synchronous
temporary FTS implementation. Issue #14 still requires 10k+ and concurrency testing.
Issue #15 still has broad workstream-level potential-conflict warnings.
Approval attests authorship/provenance and does not validate a recommendation.
Structured support statuses remain pending. Production identities remain host-owned.

Next action is review of the qualified-exclusion regression and compatibility matrix.
The handoff's docs/EI_LEARNING_BOUNDARY.md was absent from the integrated Context tree.
The dependency boundary is covered by DESIGN.md and Learning's PROJECT_BOUNDARIES.md.
