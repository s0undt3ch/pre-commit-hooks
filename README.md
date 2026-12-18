# pre-commit-wrappers

Pre-commit hooks that run the **system-installed** version of each tool —
pinned with [mise](https://mise.jdx.dev) — straight from your `PATH`.

## Why

A normal pre-commit setup pins each tool **twice**: once in
`.pre-commit-config.yaml` (the hook repo's `rev:` or `additional_dependencies`)
and once in `mise.toml` for everything else (CI, local dev, `mise run` tasks).
Those two pins **drift** — bump `mise.toml` to gitleaks 8.x and the upstream
hook silently keeps gating commits with the 7.x it pulled for its own `rev:`.

Running the system binary collapses both into a **single source of truth**:
`mise.toml`. The hook carries no version of its own, so nothing drifts. Bump the
tool in `mise.toml` and the hook, CI, and local dev all move together.

- **No Docker, ever.** These hooks never use `language: docker_image` or
  compile a tool from source. They call the binary already on your `PATH`.
- **`--exit-zero` escape hatch.** Pass `--exit-zero` and a missing tool becomes
  a warning (exit 0) instead of blocking your commit — handy for contributors
  who haven't installed every tool, or for advisory CI.

## Available hooks

| id | tool (must be on PATH) | what it does |
|----|------------------------|--------------|
| `actionlint` | `actionlint` | Lint GitHub Actions workflow files |
| `jactionlint` | `jactionlint` | Lint workflows, composite actions and `dependabot.yml` (correctness + security) |
| `jactionlint-fix` | `jactionlint` | Apply jactionlint's safe fixes in place, then lint |
| `arbitre` | `arbitre` | jactionlint v3: lint workflows, composite actions and `dependabot.yml` |
| `arbitre-fix` | `arbitre` | Apply arbitre's safe fixes in place, then lint |
| `shellcheck` | `shellcheck` | Static analysis for shell scripts |
| `shfmt` | `shfmt` | Format shell scripts (write in place) |
| `gitleaks` | `gitleaks` | Scan staged changes for secrets |
| `pin-github-actions` | `gh` | Pin Action `uses:` refs to SHAs and verify existing pins |
| `ruff-check` | `ruff` | Lint Python (Ruff) |
| `ruff-format` | `ruff` | Format Python (Ruff) |
| `typos` | `typos` | Source-code spell check |
| `rumdl` | `rumdl` | Lint Markdown |
| `rumdl-fmt` | `rumdl` | Format Markdown |
| `codespell` | `codespell` | Spell check text files |
| `mypy` | `mypy` | Static type-check Python |
| `uv-lock` | `uv` | Keep uv.lock in sync with pyproject |
| `sqlfluff-lint` | `sqlfluff` | Lint SQL files |
| `sqlfluff-fix` | `sqlfluff` | Auto-fix SQL lint errors |
| `sqruff-lint` | `sqruff` | Lint SQL files (sqruff) |
| `sqruff-fix` | `sqruff` | Auto-fix SQL lint errors (sqruff) |
| `yamllint` | `yamllint` | Lint YAML files |
| `yamlfmt` | `yamlfmt` | Format YAML files |
| `taplo-lint` | `taplo` | Lint TOML files |
| `taplo-fmt` | `taplo` | Format TOML files (write in place) |
| `biome-check` | `biome` | Format, lint and sort imports, writing safe fixes (Biome) |
| `biome-ci` | `biome` | Check format, lint and imports without changing files (Biome) |
| `biome-format` | `biome` | Format files in place (Biome) |
| `biome-lint` | `biome` | Lint files, writing safe fixes (Biome) |
| `adrs-doctor` | `adrs` | Check ADR numbering, duplicates, links and required sections |
| `semgrep-ci` | `semgrep` | SAST scan of staged diff (requires `semgrep login`) |
| `semgrep-scan` | `semgrep` | SAST scan of changed files (requires `semgrep login`) |
| `auto-push` | `git` | Push each new commit to its upstream (post-commit) |
| `system-tool` | *(you choose)* | Run any PATH tool via the generic wrapper |

## 1. Install the tools with mise

Add the tools your chosen hooks need to your project's `mise.toml`:

```toml
[tools]
actionlint = "latest"
shellcheck = "latest"
gitleaks = "latest"
gh = "latest"        # only for pin-github-actions (also run `gh auth login`)
```

or per tool on the command line:

```bash
mise use actionlint@latest
mise use shellcheck@latest
mise use gitleaks@latest
mise use gh@latest
```

Then `mise install`. mise's aqua/asdf backends cover all of these.

> **PATH note:** the hooks resolve each tool from `PATH`. Make sure mise is
> activated in your shell (`mise activate`, the usual setup) — or that mise's
> shims directory is on `PATH` — so `prek`/`pre-commit` can find the
> mise-managed binaries when they run the hooks.

## 2. Use the hooks with prek (or pre-commit)

Add this repo to your `.pre-commit-config.yaml`, pinned to a release tag:

```yaml
repos:
  - repo: https://github.com/s0undt3ch/pre-commit-hooks
    rev: v1.0.0   # pin to a released tag; bump deliberately
    hooks:
      - id: actionlint
      - id: shellcheck
      - id: gitleaks
      - id: pin-github-actions
```

Install and run with [prek](https://github.com/j178/prek):

```bash
prek install
prek run --all-files
```

(`pre-commit` works identically — substitute `pre-commit` for `prek`.)

Each hook ships sensible defaults baked into its `entry` (which a consumer
**cannot** override), so they "just work". Anything you add via `args:` is
*appended* — it extends the defaults, it does not replace them.

## 3. The `--exit-zero` escape hatch

Pass `--exit-zero` to any hook and a **missing tool** degrades to a warning
instead of failing the commit. It never hides a real failure from a tool that
did run.

```yaml
      - id: gitleaks
        args: [--exit-zero]
```

## 4. The generic `system-tool` hook

Wrap any PATH tool without a dedicated hook id. You supply the tool name and its
args via `args:` (the first token is the tool name):

```yaml
      - id: system-tool
        alias: hadolint        # distinct name so you can reuse the id
        name: hadolint
        args: [hadolint]
        types: [dockerfile]
# -> runs: hadolint <staged Dockerfiles>
```

This is also the **trial path** for a new tool: prove it behaves under the
wrapper here, then open a PR promoting it to a first-class dedicated hook.

> **Limitation:** the generic hook needs at least one arg or filename. A bare,
> argument-less command (`args: [mytool]` with `pass_filenames: false`) no-ops.

## 5. jactionlint

[jactionlint](https://github.com/jdx/jactionlint) is a fork of actionlint that
adds security and policy rules. Install it with `mise use jactionlint`. Its hooks
run on workflows, composite actions (`action.yml`) and `.github/dependabot.yml`.

- **`jactionlint`** lints and fails on findings of level `error`.
- **`jactionlint-fix`** applies the safe fixes in place, then fails on what is
  left. Add `args: [--fix=unsafe]` to apply the fixes that may change behaviour.

The default profile fails on repositories that never followed it. Choose a
gentler one with `args: [--profile=correctness]`, or set `profile:` in
`.github/jactionlint.yaml`:

```yaml
      - id: jactionlint
        args: [--profile=correctness]
```

### arbitre (jactionlint v3)

jactionlint v3 is now [arbitre](https://arbitre.jdx.dev/v3-migration). The
`arbitre` and `arbitre-fix` hooks take the same options as the jactionlint
hooks. Install it with `mise use github:jdx/arbitre`. The config file is
`.github/arbitre.yaml`. v3 publishes no pre-commit hooks of its own, so use
these. The `jactionlint` hooks stay for consumers still on v2.

## 6. sqlfluff and sqruff (and the "no `additional_dependencies`" rule)

`sqlfluff-lint` / `sqlfluff-fix` run the `sqlfluff` already on your PATH. Unlike
the upstream `sqlfluff/sqlfluff` hooks, **there is no `additional_dependencies`**
— `language: script` ignores it. You provide sqlfluff and any plugins yourself,
which keeps a single source of truth:

- **Plain SQL:** `mise use sqlfluff` (mise's pipx backend).
- **dbt projects:** add `sqlfluff`, `sqlfluff-templater-dbt`, and your dbt
  adapter to the project's Python dependency group (`uv.lock`) — the same env
  you run dbt with. `uv` installs them into the venv mise activates, so the
  right `sqlfluff` is on PATH. No separate hook venv, no second pin to drift.

```yaml
      - id: sqlfluff-lint
      - id: sqlfluff-fix
```

`sqruff-lint` / `sqruff-fix` run the `sqruff` binary instead, a Rust SQL
linter modelled on sqlfluff. It reads its settings from a `.sqruff` file, or
from an existing `.sqlfluff` file. `sqruff-fix` needs sqruff 0.27.0 or later.
Older versions stop to ask for confirmation and crash when run from a hook.
sqruff is not in mise's short-name registry, so install it through aqua:

```bash
mise use aqua:quarylabs/sqruff
```

```yaml
      - id: sqruff-lint
      - id: sqruff-fix
```

The same principle applies across all hooks: `ruff`, `typos`, `rumdl`, `shfmt`,
`yamlfmt`, `taplo`, `sqruff`, `biome`, and `adrs` are binary tools managed via `mise`
(add them to your `mise.toml`), while the Python tools `codespell`, `mypy`,
`sqlfluff`, and `yamllint` come from your own dependency group (e.g. `uv.lock`)
— none of these hooks use `additional_dependencies`.

## 7. biome

The biome hooks run the `biome` binary (`mise use biome`) and read your
`biome.json`. They cover the same file types as the upstream
`biomejs/pre-commit` hooks. `--files-ignore-unknown=true` skips files biome
cannot handle, and `--no-errors-on-unmatched` stops the hook failing when
`biome.json` ignores every staged file.

Those file types include Markdown and YAML. If you already format them with
`rumdl-fmt` or `yamlfmt`, narrow the biome hook with your own `files:`.

Pick one: `biome-check` locally, or `biome-ci` where nothing may change files.
`biome-check` already does what `biome-format` and `biome-lint` do, so don't
combine them with it.

```yaml
      - id: biome-check
        files: '\.(jsx?|tsx?|jsonc?|css)$'
```

## 8. adrs doctor

`adrs-doctor` runs `adrs doctor` from
[adrs](https://github.com/joshrotenberg/adrs) to check ADR numbering,
duplicates, links and required sections. It checks the whole ADR directory
whenever a Markdown file changes. It fails in a repo with no ADR directory, so
run `adrs init` first. `adrs` isn't in mise's registry, so install it with the
`github` backend:

```bash
mise use github:joshrotenberg/adrs
```

Warnings don't fail the hook. To fail on them too, pass `--warnings-as-errors`
or set `[doctor].warnings_as_errors` in `adrs.toml`:

```yaml
      - id: adrs-doctor
        args: [--warnings-as-errors]
```

## 9. semgrep (authentication required)

The semgrep hooks use a dedicated wrapper (`hooks/run-semgrep.sh`) instead of
`run-tool.sh`. Unlike other tools, semgrep requires you to be logged in to
semgrep.dev to pull your rule config. If semgrep is missing or you are not
authenticated, the hook prints a warning and exits 0 — it never blocks a commit
from a contributor who hasn't set up a Semgrep account.

**`semgrep-ci`** scans the staged diff using your Semgrep App rule config and only
reports blocking findings. It does not accept filenames — semgrep manages its own
file selection from the diff:

```yaml
      - id: semgrep-ci
```

**`semgrep-scan`** is file-based and runs against the changed files pre-commit
passes it. You must supply `--config` to specify which rules to run:

```yaml
      - id: semgrep-scan
        args: [--config, auto]
```

Log in before running either hook:

```bash
semgrep login
```

Or set `SEMGREP_APP_TOKEN` in your environment for non-interactive / CI use.

## 10. auto-push (post-commit)

`auto-push` runs after each commit and pushes it to the current branch's
upstream. It runs at the `post-commit` stage, so git won't run it until you
install that shim as well:

```yaml
default_install_hook_types: [pre-commit, post-commit]
default_stages: [pre-commit]
repos:
  - repo: https://github.com/s0undt3ch/pre-commit-hooks
    rev: vX.Y.Z
    hooks:
      - id: auto-push
        args: [--branch=main]
```

Then run `prek install` again. `prek install -t post-commit` also works.

`default_stages: [pre-commit]` keeps your other hooks at the pre-commit stage.
Hooks that set no `stages` otherwise run at every installed stage, so each
commit prints a second block of `(no files to check) Skipped` lines from the
post-commit run. `auto-push` sets its own stage, so this doesn't affect it.

It never force-pushes. It skips the commit, with a note, when:

- HEAD is detached;
- a rebase, or a multi-commit cherry-pick or revert, is in progress (git fires
  post-commit for every replayed commit);
- the branch doesn't match any `--branch=<glob>` (repeatable; no `--branch`
  means every branch);
- the branch has no upstream, or its remote-tracking ref doesn't exist yet.
  Pass `--set-upstream` to publish new branches to `remote.pushDefault` (or
  `origin`) instead.
- `push.default` gives the branch no push destination, for example `simple`
  with an upstream of a different name.

If the branch has diverged from its remote-tracking ref, for example after you
amend a commit you already pushed, it refuses to push and fails. Sort that out
by hand.

It also fails, rather than recreate the branch, when the remote branch is no
longer where your tracking ref says, for example after it was deleted on
merge. Each push is a fast-forward guarded by `--force-with-lease`.

A multi-commit cherry-pick or revert pushes nothing, not even its last commit:
git clears its state only after the final post-commit hook runs. Run
`git push` once it finishes.

The push runs in the foreground, so `git commit` waits for it. That keeps a
failed push visible: prek reports the hook as failed. The commit is made
either way, because post-commit can't undo it. A push that hangs is killed
after 60 seconds; change that with `--timeout=<seconds>` (`0` means never). The
timeout needs `timeout` from GNU coreutils (`gtimeout` on macOS); without it
the push has no time limit.

`auto-push` isn't a tool wrapper, so `--exit-zero` doesn't apply to it.

`git commit --no-verify` does **not** skip post-commit hooks. To commit without
pushing, run `SKIP=auto-push git commit ...`.

## Development

```bash
mise install          # provision python, uv, prek, and the binary tools
uv run pytest         # run the test suite
prek run --all-files  # run this repo's hooks against itself
```

The integration tests also exercise `sqlfluff`, which is a `uv` **dev-group**
dependency (not in `mise.toml`) — `uv run pytest` installs it into the venv that
mise activates, so it is on `PATH` for the tests but never for normal hook users.
