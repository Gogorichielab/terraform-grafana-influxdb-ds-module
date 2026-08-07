# AGENTS.md — Grafana InfluxDB Datasource Module

Tool-agnostic project brief for AI coding agents (Claude Code, Codex, Cursor,
Copilot, and anything else that reads `AGENTS.md`) working in this repository.

## Project overview

A small Terraform module that provisions a Grafana InfluxDB datasource
(`grafana_data_source`) as code. It's a thin, focused wrapper around one
resource, published for consumption the way a Terraform Registry module is:

```terraform
module "influxdb-ds-module" {
  source        = "gogorichie/influxdb-ds-module/grafana"
  grafana_url   = "https://grafana.example.com"
  grafana_auth  = "your-auth-token"
  ds_name       = "my-influxdb"
  database_name = "influxdb"
  url           = "http://influxdb.example.net:8086/"
}
```

## Repo structure

```
.
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   ├── dependabot.yml           # GitHub Actions updates, monthly
│   ├── release-drafter.yml      # release-drafter config — currently unused, see below
│   ├── stale.yml                # stale-bot config — currently inert, see below
│   ├── version-drafter.yml      # semver-label config — currently unused, see below
│   └── workflows/
│       ├── Auto-Close-PR.yml         # intended to auto-close PRs — currently broken, see below
│       ├── dependabot-automerge.yml  # approves + squash-merges non-major Dependabot PRs
│       ├── release.yml               # on push to main: `npm test` then `npx semantic-release`
│       ├── tflint.yml                # on PR: TFLints only the changed dirs listed in tflint-enabled-directories
│       └── version-updater.yml       # on release published: re-tags floating vN GitHub Action refs
├── .gitignore                   # excludes .terraform/, *.tfstate, *.tfvars, lockfiles, etc.
├── .pre-commit-config.yaml      # terraform fmt/tflint/validate/checkov/docs + detect-secrets
├── .tflint.hcl                  # enables the tflint "terraform" recommended ruleset
├── README.md
├── main.tf                      # the module: grafana provider + grafana_data_source resource + id output
├── provider.tf                  # required_providers: grafana/grafana ~> 4.0; terraform >= 1.0
├── tflint-enabled-directories   # directories tflint.yml should lint — currently just "."
└── variables.tf                 # inputs: grafana_url, grafana_auth, ds_name, ds_url, basic_auth_*, database_name, json_data_encoded, secure_json_data_encoded
```

There is no `LICENSE` file in this repo. Don't assume one, invent license
text, or state a specific license when discussing distribution — it's an
open gap, not a decision that's already been made.

## Non-negotiables

- **This repo's version and changelog are driven by commit messages, not
  manual tagging.** `release.yml` runs `npx semantic-release` on every push
  to `main`. semantic-release's default commit-analyzer expects Conventional
  Commits: `fix:` → patch, `feat:` → minor, `!`/`BREAKING CHANGE:` → major,
  anything else contributes nothing to the version bump. A non-conventional
  commit message on `main` doesn't just violate style — it's invisible to
  the release pipeline.
- **Keep the module's resource surface to one thing.** `main.tf` /
  `variables.tf` / `provider.tf` wrap a single `grafana_data_source`
  resource. Don't fold in unrelated Grafana resources (dashboards, alerts,
  folders, org settings) without discussing scope first — that's a
  different module.
- **Every variable needs a `description`** (the existing convention in
  `variables.tf`) — `terraform_docs`, wired into `.pre-commit-config.yaml`,
  generates documentation from it.
- **Run `pre-commit run --all-files` before pushing**, if you have it
  installed. It covers `terraform fmt`, `tflint`, `terraform validate`,
  `checkov`, `terraform_docs`, and `detect-secrets` — the same ground
  `tflint.yml` in CI otherwise partially covers, plus more that isn't
  enforced in CI at all.
- **`tflint.yml` only lints directories listed in `tflint-enabled-directories`
  that actually changed in the PR diff** — currently just `.` (repo root).
  Adding a subdirectory with its own `.tf` files means adding it to that
  file too, or CI will silently skip it.
- **Never commit real state, tfvars, or credentials** — `.gitignore` already
  excludes `.terraform/`, `*.tfstate*`, `*.tfvars`, and lockfiles; don't
  work around it.

## Known automation quirks (as of this writing)

Several `.github/` files exist but aren't currently doing anything — worth
knowing before assuming they enforce a policy:

- **`.github/release-drafter.yml`** and **`.github/version-drafter.yml`**
  are config for the `release-drafter` GitHub Action, but no workflow in
  this repo references either via `config-name` or invokes
  `release-drafter/release-drafter`. They're orphaned config with no
  consumer — release notes here actually come from `semantic-release`
  in `release.yml`, not from these files.
- **`.github/stale.yml`** sits in `.github/`, not `.github/workflows/`.
  GitHub Actions only executes files under `.github/workflows/`, so despite
  looking like a valid stale-bot workflow (correct `on:`/`jobs:` shape), it
  never runs. There is currently no active stale-issue policy in this repo.
- **`.github/workflows/Auto-Close-PR.yml`** mixes PR-template content and
  workflow YAML in one file (its first two lines are a comment header and an
  HTML comment copied from a `PULL_REQUEST_TEMPLATE.md`), and the job's
  condition — `if: github.repository == '<user>/<repo>'` — still has the
  literal placeholder unfilled, so the condition is always false and the
  job never actually runs. Don't rely on it to auto-close anything.

If you're asked to fix any of the three items above, treat that as a
deliberate CI change worth calling out in the PR description — it's outside
what a typical content or module change touches.

## Commit conventions

**Every commit must follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) —
this isn't just style here, `semantic-release` parses these on every push to
`main` to decide the next version and changelog.**

```
<type>(<optional scope>): <imperative description>

<optional body explaining why>

<optional footers — BREAKING CHANGE: ...>
```

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`,
  `ci`, `chore`, `revert`.
- Scopes used here: `module`, `variables`, `provider`, `ci`, `deps`, `docs`.
- Imperative mood, no trailing period, subject ≤ 72 chars.
- Breaking = a changed/removed variable name, a changed resource address, or
  a changed output — anything an existing caller's `module` block would need
  to update for. Use `type(scope)!:` and/or a `BREAKING CHANGE:` footer; this
  is what triggers semantic-release's major-version bump.
- One logical change per commit; PR titles use the same format.

```
feat(module): support additional influxdb auth fields
fix(variables): correct default for basic_auth_enabled
docs: add a multi-datasource usage example
ci(deps): bump terraform-linters/setup-tflint
```

## CI / automation (active)

- **`dependabot.yml`**: `github-actions` ecosystem, monthly.
- **`dependabot-automerge.yml`**: approves and squash-merges Dependabot PRs
  automatically, except major-version bumps.
- **`tflint.yml`**: on PR, lints only changed directories listed in
  `tflint-enabled-directories`.
- **`release.yml`**: on push to `main`, runs `npm test` then
  `npx semantic-release` — this is what actually cuts releases and writes
  the changelog, driven entirely by commit messages since the last release.
- **`version-updater.yml`**: on release published, re-tags floating
  major/minor Git tags (e.g. `v1`, `v2`) via `actions-tagger`. This pattern
  is normally used by repos that publish a reusable GitHub Action so
  consumers can pin `uses: owner/repo@v1`; this repo is a Terraform module
  (registry consumers pin via `version` constraints, not Action-style tags),
  so treat this workflow as inherited boilerplate rather than something
  downstream consumers of this module actually depend on.
