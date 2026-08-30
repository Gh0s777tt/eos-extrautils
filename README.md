# eos-extrautils

Read-only vendored mirror of [`extrautils`](https://gitlab.redox-os.org/redox-os/extrautils.git) for **E-OS**.

## What this repository is

A **type-B mirror**. It carries upstream Redox code and **no E-OS code of its own**. That distinction
is enforced, not merely stated: `scripts/eos-mirror-drift.sh` in the orchestrator measures which files
differ from upstream, and anything outside the wrapper set — `README*`, `LICENSE*`, `COPYING*`,
`.gitlab-ci.yml`, `.github/*`, `.gitignore` — reclassifies this repository as a type-C fork and fails
the check.

The reason is not bookkeeping. Code living in a repository described as a mirror is code nobody
audits or tests, because everyone assumes it came from upstream.

## How E-OS uses it

| | |
|---|---|
| Upstream | [`extrautils`](https://gitlab.redox-os.org/redox-os/extrautils.git) |
| Branch built by E-OS | `master` |
| Pinned revision | `afbac08e38e87102e06e0f0b90668e29cf72bf6f` |
| Recipe | [`recipes/core/extrautils`](https://gitlab.com/e-os/e-os/-/blob/main/recipes/core/extrautils/recipe.toml) |

The pinned revision above is **generated from the orchestrator's `repos.toml`**, which is the single
source of truth. It is regenerated rather than typed, because the previous hand-written READMEs across
these mirrors had drifted: on 2026-08-30 an audit found **fifteen of them stating a revision that no
longer matched the pin**, some by a single commit, all of them publicly wrong.

Verify the pin yourself, from the orchestrator:

```bash
bash scripts/eos-repos.sh pins --strict
```

## Do not edit this repository by hand

Synchronise with upstream through `scripts/sync-forks.sh` in the orchestrator. A manual change here is
divergence that must be re-applied at **every** subsequent sync — and nobody notices until it hurts.

If you need to change the code, the change belongs **upstream**:
<https://gitlab.redox-os.org/redox-os>.

## Reporting problems

| What | Where |
|---|---|
| A defect in this code | [upstream Redox](https://gitlab.redox-os.org/redox-os/extrautils.git) |
| A defect that only appears because of how **E-OS configures or builds** it | [E-OS](https://gitlab.com/e-os/e-os/-/blob/main/SECURITY.md) |
| A security issue, either way | **privately** — never a public issue. See [SECURITY](https://gitlab.com/e-os/e-os/-/blob/main/SECURITY.md) |

If you are unsure which applies, report it to E-OS. Sorting it out is our job, not yours.

## License

**This repository carries no `LICENSE` file, and neither does upstream** — verified 2026-08-30:
`https://gitlab.redox-os.org/redox-os/extrautils.git` returns HTTP 404 for `LICENSE`. The gap is inherited, not introduced here.

Redox OS is an MIT-licensed project and this content is part of it. A `LICENSE` file is not added
unilaterally, because inventing one upstream never wrote would misstate the copyright holder's
terms. Raising it with upstream is the correct fix; it is recorded in the E-OS
[pre-restructure analysis](https://gitlab.com/e-os/e-os/-/blob/main/docs/audit/05-restructure-analysis-2026-08-30.md) §3.

## Related

[`e-os/e-os`](https://gitlab.com/e-os/e-os) (orchestrator) ·
[CLAUDE.md §11–12](https://gitlab.com/e-os/e-os/-/blob/main/CLAUDE.md) (repository types and the rules for each)
