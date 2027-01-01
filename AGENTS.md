# SCALE agent contract

## Scope

The research core is only `P x lambda` and E0/E1/E2 -> E3 prediction. Phase 0 is deterministic, planar, and synthetic. Do not independently turn any of these into a primary direction: a new planner, MARP, PCTM as independent novelty, dynamic footprint, SLAM, sensor reliability, FOV planning, perception, multi-robot, or a dual-platform benchmark.

## Scientific integrity

- Never fabricate results.
- Never label synthetic data as physical data.
- Prevent train/test or evaluation leakage when E2 is introduced.
- Never cherry-pick runs manually without recording the selection rule and exclusions.
- Never hard-code a benchmark outcome.

## Engineering principles

- Build the minimum working loop first.
- Prefer configuration over hard-coded experiment parameters.
- Prefer simple code over premature abstraction.
- Test the mathematics and geometry.
- Put reproducibility first: configuration -> run -> raw data -> metric -> figure/table.

If a feature cannot clearly help answer RQ1 or RQ2, do not implement it by default.

Keep scope, scientific decisions and acceptance with the primary reviewer. If work is delegated, limit it to one bounded task and review its diff and validation evidence.
