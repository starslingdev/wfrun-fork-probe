# wfrun-fork-probe

Internal test for StarSling Disks. It checks that a `workflow_run` job reads this repository's disks only when
the run that started it came from this repository, and never when it came from a fork's pull request.

- `publish.yml` publishes a small disk named `probe` from `main`.
- `trigger.yml` runs on every pull request.
- `child.yml` runs after `trigger.yml` (`workflow_run`) and reports whether `~/probe` was mounted.
- same-repo probe 2026-12-08T01:20:24Z
