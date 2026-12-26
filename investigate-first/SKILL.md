---
name: investigate-first
description: Diagnose ambiguous bugs, failing behavior, or performance regressions before editing. Use for unknown causes, intermittent behavior, "diagnose this" / "debug this", throwing/failing code, or investigations needing evidence-ranked hypotheses.
---

# Investigate first

Gather evidence before changing product code.

1. **Build a fast, deterministic reproduction loop** — failing test at the bug's seam, curl/HTTP script, CLI invocation with fixture, trace replay, or minimal harness. For intermittent/flaky bugs, raise the reproduction rate (repeat, stress, narrow timing) until debuggable. If you genuinely cannot build a loop, stop, list what you tried, and ask for the missing environment access, captured artifact, or permission to instrument.
2. **Trace & observe** — separate observed symptom from inferred cause; trace inputs, state transitions, ownership boundaries, and exact failure output. For performance regressions, measure a baseline (timing/profiler) before editing.
3. **Rank 3–5 falsifiable hypotheses** — state the prediction each makes (`If <X> is the cause, then <changing Y> will produce <Z>`). Discard vague guesses.
4. **Instrument & falsify** — change one variable at a time. Prefer a debugger/REPL over logs; tag temporary logs with a unique prefix (e.g. `[DEBUG-xxxx]`) for single-grep cleanup. Do not edit product code until one credible mechanism explains the evidence.
5. **Stop exploration** once evidence names the cause or exact blocker. Report cause and proof; make no fix unless the task authorizes implementation.
6. **When a fix is authorized** — add a regression test at a real seam when one exists (or explicitly note the absence of a seam), re-run the original un-minimised repro to confirm resolution, and remove all `[DEBUG-...]` instrumentation and throwaway harnesses.
