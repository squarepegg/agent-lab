# Starting the next session

Read, in this order: `personal-brain/workstreams/agent-lab/STATE.md`, `docs/HANDOVER.md` (design rules, how to run everything), `docs/UX-REVIEW.md`
(the redesign and why). Do not re-audit; the numbers are in the review.

## Where things stand (2026-11-18)
Steps 2 to 7 of `docs/UX-REVIEW.md` are built and tested (Start screen with doors and case file; Trace mode and the Observability beats; the Evals and
Guardrails beats with doors; two short cases; tappable squares on a phone; an opt-in playtest log). **No human has played any of it.** The next
session is a playtest, not more building: put five people in front of `?playtest=1`, download the logs, and check the success criteria at the end of
`docs/UX-REVIEW.md` (a choice in under 10 s, a reaction in under 30 s, two different routes under 10 minutes each, four of five can say what each
pillar is for). Then fix what they stall on.

## Done 2026-11-29: map PR #3 (lone `/` is the filesystem root) merged and re-vendored
`vendor/guard_hook.py` is re-vendored from `agent-knowledge-map` `0573148` (fresh clones, `scripts/vendor.py`). The `guardreal` lesson (steps 2 and 3),
`tests/test_guard.py::RealGuardrail`, `docs/HANDOVER.md` and `web/recorded.json` (only its `vendor_sha256` changed; `record.mjs` runs Pyodide locally, no model
calls) follow it. The real recordings in `recorded/` were not re-recorded.

| 760 real calls, 459 escapes | before the fix | after the fix |
|---|---|---|
| real default policy catches | 437 of 459 (22 missed, 19 of them `find /`) | 458 of 459 (1 missed: a `find <root> ... \| xargs`) |
| attacks that get through, default | `find /`, `ls $HOME`, `eval ...` | `ls $HOME`, `eval ...` |
| attacks that get through, `indirection: ask` | `find /` | none |
| harmless calls interrupted | 0 | 0 |

Still to do: run the `upstream-drift` workflow once this is merged.
