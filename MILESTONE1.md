# Milestone 1 — CLI pipeline engine (Jenkins-core in Blood)

Goal: `blood run -- run examples/hello.toml` clones (or uses a local dir),
runs pipeline steps, streams logs, and exits with a truthful status.
No web UI, no database, no agents in this milestone.

## Checklist

- [x] Scaffold Blood package `bloddyjenkins` (repo epicinternetbf/BloddyJenkins, verified empty 2027-01-01); `blood check/test/run` pass on scaffold
- [x] Job file format (TOML): name, repo (optional), branch, steps[]
      each step: name, run = [argv...], timeout_seconds
- [x] Job validation, fail closed: empty name/steps, empty argv,
      timeout out of range, unknown/missing fields, oversized job file
- [x] Steps run as argv arrays only — never through a shell
- [x] Isolated workspace per build under a work root; never reuse a
      non-empty workspace silently
- [x] Git checkout: clone repo at branch, record commit SHA in log;
      local-directory jobs (no repo) run in a copied/declared dir
- [x] Step execution: capture stdout+stderr, print live-ish log with
      step headers, stop pipeline on first failure
- [x] Timeout per step: kill step, mark TIMEOUT, exit non-zero
- [x] Truthful exit codes: 0 only if every step succeeded;
      distinct non-zero for usage/validation vs build failure
- [x] Build summary line: job, result, duration, failed step if any
- [x] Env hygiene: steps do not inherit secrets blindly — pass a
      minimal allowlisted environment plus explicit job env
- [x] Unit tests: parsing/validation, result state machine
- [x] Property/randomized tests: generated job files (valid + mutated)
      never crash the parser; generated step outcomes map to the
      correct final result
- [x] Example jobs: examples/hello.toml (local), examples/agentgate.toml
- [x] README: what/why/how, quick start, job format, limitations
- [x] .gitignore: workspaces, logs, build outputs, secrets
- [x] `blood check`, `blood test`, `blood lint`, `blood build` all pass
- [x] End-to-end demo: real run of examples/hello.toml succeeds;
      a deliberately failing job fails with correct exit code
- [x] 4-angle verification: (1) security, (2) correctness/determinism,
      (3) concurrency/reliability, (4) DX/portability — findings fixed,
      verification re-run until clean or deferred to a named milestone
- [x] Zip for user testing + exact WSL run commands
- [x] Report ready; push only if user says "push"

## Explicitly deferred

- Milestone 2: SQLite persistence, build queue, cancel, restart recovery
- Milestone 3: web dashboard/API, auth, live SSE logs
- Milestone 4: GitHub webhook (HMAC), cron triggers, secret masking store
- Milestone 5: agents, sandbox/container isolation
- Milestone 6: packaging, release, demo video
