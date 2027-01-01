# BloddyJenkins

A Jenkins-core CI pipeline engine written in
[Blood](https://github.com/anomalyco/blood), the agent-first programming
language. Milestone 1 is a CLI: give it a TOML job file, it checks out
your repo into an isolated workspace, runs each pipeline step, streams
the log, and exits with a truthful status.

> Blood is early pre-alpha with no backward compatibility before 1.0.
> BloddyJenkins is a learning/portfolio project, not production CI yet.
> Do not expose it to untrusted job authors: a CI engine runs arbitrary
> code by design, and sandboxing arrives in Milestone 5.

## Why

Jenkins is two decades of Java plus thousands of plugins. Nobody clones
all of that. BloddyJenkins builds the core that matters — jobs, steps,
workspaces, logs, timeouts, exit codes — in a language designed for AI
coding agents, with fail-closed validation everywhere:

- Steps run as **argv arrays, never through a shell**, so a job file
  cannot smuggle shell syntax into a step.
- Job files are strictly validated: unknown fields, duplicate step
  names, duplicate env keys, out-of-range timeouts, option-like repo
  URLs (`--upload-pack=...`), and loader env keys (`LD_PRELOAD`, ...)
  are all rejected before anything runs.
- Steps get a **minimal allowlisted environment** (`PATH`, `HOME`,
  `LANG`, ...), never the controller's whole environment, so tokens in
  your shell do not leak into builds.
- Every build gets a fresh workspace and a `build.log`; output is
  truncated at 1 MiB per stream so a runaway step cannot fill the disk
  through the log.

## Quick start

You need Blood 0.0.30+ and Clang 16+. On Windows, use WSL2 Ubuntu —
native Windows Blood support is experimental.

```bash
curl -fsSL https://blood-lang.org/install.sh -o install.sh
less install.sh        # inspect before running
sh install.sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version

git clone https://github.com/epicinternetbf/BloddyJenkins.git
cd BloddyJenkins
blood check
blood test
blood run -- validate examples/hello.toml
blood run -- run examples/hello.toml
```

Expected output ends with:

```text
== hello: SUCCESS in 54 ms ==
```

Try the deliberately failing job — step 2 must never run, and the exit
code must be 1:

```bash
blood run -- run examples/failing.toml; echo "exit=$?"
```

Build a standalone binary:

```bash
blood build -o bloddyjenkins
./bloddyjenkins run examples/hello.toml
```

## Job format

```toml
name = "agentgate"                                   # required, [A-Za-z0-9._-]
repo = "https://github.com/epicinternetbf/agentgate.git"  # optional
branch = "main"                                      # optional, needs repo
# dir = "../my-project"                              # alternative to repo:
                                                     # run steps in a local dir
env = ["MODE=test"]                                  # optional KEY=VALUE list

[[steps]]
name = "test"                                        # required, unique
run = ["python3", "-m", "pytest", "-q"]              # required argv array
timeout_seconds = 900                                # optional, 1..86400
```

Rules enforced by `validate` and `run`:

- Exactly one of `repo` / `dir`, or neither (steps run in a fresh
  empty workspace).
- `repo` must start with `https://`, `ssh://`, `git@`, `/`, `./`, or
  `../`, and is passed to `git clone --depth 1 --branch <branch> --`.
- 1..100 steps, 1..64 argv entries per step, job file at most 256 KiB.
- Env keys are uppercase `KEY=VALUE`; `LD_*`, `DYLD_*`, and `BLOOD_*`
  keys are rejected.

Steps also receive `CI=true`, `BLODDYJENKINS_JOB`, and
`BLODDYJENKINS_WORKSPACE`.

## Commands and exit codes

```text
bloddyjenkins run <job.toml> [--work-root DIR]
bloddyjenkins validate <job.toml>
bloddyjenkins --help
bloddyjenkins --version
```

| Exit | Meaning |
|---|---|
| 0 | Build succeeded / job is valid |
| 1 | Build failed, timed out, or checkout failed |
| 2 | Usage or job validation error |

Builds land in `.bloddyjenkins/work/<job>/<build-id>/` with
`workspace/` and `build.log` inside.

## Roadmap

- **Milestone 1 (this):** CLI pipeline engine, validation, workspaces,
  timeouts, logs, exit codes.
- **Milestone 2:** SQLite persistence, build queue, cancel, restart
  recovery.
- **Milestone 3:** Web dashboard/API on 127.0.0.1:8080, auth, live
  SSE logs.
- **Milestone 4:** GitHub webhooks with HMAC verification, cron
  triggers, secret masking.
- **Milestone 5:** Separate agents, sandbox/container isolation.
- **Milestone 6:** Packaging, release, demo.

## Known limitations

- No persistence, queue, dashboard, or agents yet (see roadmap).
- Step output is captured and printed when the step finishes, not
  streamed line-by-line; live streaming arrives with the dashboard.
- No sandbox: steps run as your user. Only run job files you trust.
- A step timeout kills the step process; grandchildren it spawned may
  survive. Process-group/container isolation arrives in Milestone 5.
- Step output is captured in memory and truncated to 1 MiB per stream
  for the log; a step printing gigabytes can still use memory before
  truncation. Streaming with a hard cap arrives in Milestone 3.
- `dir` jobs run in that directory directly; nothing is copied.
- Blood itself is pre-alpha; syntax and packages may change before 1.0.

## Development

```bash
blood check
blood test
blood test --seeds 0:200   # randomized property tests, 200 cases each
blood lint
blood build -o bloddyjenkins
```

## Issues and security

Open a GitHub issue for bugs and ideas. For security problems, please
do not include real tokens or private job files in the report; a
minimal job TOML that reproduces the issue is enough.

## License

MIT. See [LICENSE](LICENSE).
