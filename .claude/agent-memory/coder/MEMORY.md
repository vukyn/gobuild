# Memory Index

## Project state
- [DI container leak rollout](project_di_container_leak_rollout.md) — per-repo fix status; tomatime still carries the bug

## Verification workflows
- [gobuild golden + scaffold gate](reference_gobuild_golden_workflow.md) — `go test . -update` plus an end-to-end scaffold-and-build outside the platform root
- [Verification = exit codes](feedback_verification_exit_codes.md) — never `| tail` a build/test; the filter has shown green for a red run
- [Prove tests fail without the fix](feedback_prove_tests_fail_without_fix.md) — revert experiment, and keep the revert compilable

## Multi-file mechanical sweeps
- [Verify sweeps with numstat, not grep](feedback_verify_sweep_counts_not_greps.md) — rtk hook breaks `grep -lZ | xargs -0`; glob loops + `git diff --numstat`
- [No git checkout during an uncommitted sweep](feedback_uncommitted_sweep_no_git_checkout.md) — it restores the lines the sweep removed; `cp` aside instead

## Generator + pin hygiene (2026-09-13)
- [Rejection test masked by an earlier check](rejection-test-masked-by-earlier-check.md) — the poisoned name tripped module.CheckPath first; deleting the name regex left the test GREEN in 4/6 cases
- [Pruned-tag pin rot](pruned-tag-pin-rot.md) — kuery keeps 10 tags (5 until 2026-12-28), kuino 5; proxy.golang.org 404s pruned versions (platform CLAUDE.md claims otherwise)
- [Makefile include of a gitignored .env](makefile-include-gitignored-env.md) — bare `include ./.env` kills EVERY target on a fresh clone; sgo still has it
- [di.Container is a struct, not an interface](di-container-is-a-struct-not-interface.md) — ⚠️ copy of tomatime's note, kept here because the platform-service preset ships the recover-inside-DI ordering this note questions
