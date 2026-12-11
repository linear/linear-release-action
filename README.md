<p align="center">
  <a href="https://linear.app" target="_blank" rel="noopener noreferrer">
    <img width="64" src="https://raw.githubusercontent.com/linear/linear/master/docs/logo.svg" alt="Linear logo">
  </a>
</p>
<h1 align="center">
  @linear/release-action
</h1>
<h3 align="center">
  GitHub Action for syncing deployments with Linear releases
</h3>
<p align="center">
  Connect your deployments to Linear releases.<br/>
  Automatically link issues to releases.
</p>
<p align="center">
  <a href="https://github.com/linear/linear-release-action/actions/workflows/ci.yml"><img src="https://github.com/linear/linear-release-action/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://github.com/linear/linear-release-action/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="Linear Release Action is released under the MIT license."></a>
</p>

## Overview

This action wraps the [Linear Release CLI](https://github.com/linear/linear-release) to integrate your CI/CD pipeline with [Linear's release management](https://linear.app/docs/releases). It automatically scans commits for Linear issue identifiers, detects pull request references, and creates or updates releases in Linear.

For full documentation on pipeline types, how commit scanning works, path filtering details, and troubleshooting, see the [Linear Release CLI README](https://github.com/linear/linear-release#readme). This README covers the GitHub Action-specific configuration.

## Quick Start

```yaml
permissions:
  contents: read

steps:
  - uses: actions/checkout@v4
    with:
      fetch-depth: 0 # Required for commit history
      filter: blob:none # Fetch file contents on demand

  - uses: linear/linear-release-action@v0
    with:
      access_key: ${{ secrets.LINEAR_ACCESS_KEY }}
```

`fetch-depth: 0` with `filter: blob:none` makes a blobless clone: it keeps the full commit history the action scans, while Git fetches file contents only when they're needed. This keeps checkouts fast on large repositories.

### AI-assisted setup

Use the Linear Release setup skill to generate CI configuration tailored to your project. It walks you through continuous vs. scheduled pipelines, monorepo path filtering, and more.

Copy the [SKILL.md](https://github.com/linear/linear-release/blob/main/skills/linear-release-setup/SKILL.md) into your project, or install it with [skills.sh](https://skills.sh):

```bash
npx skills add linear/linear-release
```

Once installed, run it from your AI agent with `/linear-release-setup` (or just ask the agent to set up Linear Release — it will pick up the skill automatically).

## Inputs

| Input           | Required | Default  | Description                                                                                                                                                                                                                   |
| --------------- | -------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `access_key`    | Yes      |          | Linear pipeline access key for authentication                                                                                                                                                                                 |
| `command`       | No       | `sync`   | Command to run: `sync`, `complete`, or `update`                                                                                                                                                                               |
| `name`          | No       |          | Custom release name. For `sync`, the value is applied to the targeted release — both newly created releases and existing ones get the provided name. For `complete` and `update`, sets the name on the targeted release.                                          |
| `description`   | No       |          | Release description for `sync`, `complete`, and `update`. Supports multiline text. Forwarded as CLI `--description` only when non-empty. |
| `version`       | No       |          | Release version identifier (alias: `release_version`)                                                                                                                                                                         |
| `stage`         | No       |          | Deployment stage such as `staging` or `production` (required for `update`)                                                                                                                                                    |
| `include_paths` | No       |          | Filter commits by file paths (comma-separated globs for monorepos)                                                                                                                                                            |
| `include_subjects` | No    |          | Filter commits whose subject (first line) matches a regular expression. Composes with `include_paths`.                                                                                                                        |
| `issue_pattern` | No       |          | Extract issue identifiers captured by group 1 of a regular expression from commit subjects. Additive to the built-in detection.                                                                                                |
| `no_branch_ref_detection` | No | `false` | Disable issue detection from git branch refs during `sync`. Maps to CLI `--no-branch-ref-detection`. |
| `base_ref`      | No       |          | Override the `sync` scan base. Exclusive: scans `<base_ref>..HEAD`                                                                                                                                                            |
| `links`         | No       |          | Links to attach to the targeted release, one per line. Each value must be either an absolute URL or `Label=URL`.                                                                                                              |
| `documents`     | No       |          | Documents to attach to the targeted release, one per line as `[Title=]path/to/file.md` (title inferred from the filename if omitted). Existing documents with the same title are updated.                                       |
| `release_notes` | No       |          | Path to a markdown file used as the release notes for this release.                                                                                                                                                            |
| `dry_run`       | No       | `false`  | When `true`, scan commits and call read-only Linear APIs but skip the create/update mutations. Logs the action that would have been taken; no release is created or modified.                                                  |
| `log_level`     | No       |          | Log verbosity: `quiet` or `verbose`. Omit for default output.                                                                                                                                                                 |
| `timeout`       | No       | `60`     | Maximum time in seconds to wait for the command to complete                                                                                                                                                                   |
| `cli_version`   | No       | `v0.18.2` | Linear Release CLI version to install                                                                                                                                                                                         |
| `github_token`  | No       | `${{ github.token }}` on github.com | github.com token used to authenticate the CLI download. Authenticating avoids the low anonymous rate limit that can fail on busy or shared runners. Defaults to the workflow's automatic token; pass your own token to use a higher rate limit. On GitHub Enterprise the automatic token isn't valid for github.com, so the download is anonymous unless you pass a github.com token. If anonymous requests hit the rate limit, pass a fine-grained personal access token with no permissions. |

## Outputs

| Output            | Description                |
| ----------------- | -------------------------- |
| `release-id`      | The Linear release ID      |
| `release-name`    | The Linear release name    |
| `release-version` | The Linear release version |
| `release-url`     | URL to the Linear release  |

Outputs are empty when no release is created (e.g. no matching commits found).

### Using outputs

```yaml
steps:
  - uses: actions/checkout@v4
    with:
      fetch-depth: 0

  - uses: linear/linear-release-action@v0
    id: release
    with:
      access_key: ${{ secrets.LINEAR_ACCESS_KEY }}

  - name: Use release outputs
    if: steps.release.outputs.release-url
    run: echo "Release URL is ${{ steps.release.outputs.release-url }}"
```

## Commands

### sync

Creates or updates a release by scanning commits for Linear issue identifiers.

```yaml
- uses: linear/linear-release-action@v0
  with:
    access_key: ${{ secrets.LINEAR_ACCESS_KEY }}
```

### complete

Marks the current release as complete. Only applicable to scheduled pipelines, as continuous pipelines create releases in the completed stage automatically.

```yaml
- uses: linear/linear-release-action@v0
  with:
    access_key: ${{ secrets.LINEAR_ACCESS_KEY }}
    command: complete
```

### update

Updates the deployment stage of the current release. Only applicable to scheduled pipelines, as continuous pipelines create releases in the completed stage automatically.

```yaml
- uses: linear/linear-release-action@v0
  with:
    access_key: ${{ secrets.LINEAR_ACCESS_KEY }}
    command: update
    stage: staging
```

### Command targeting

| Command    | With `version`                                   | Without `version`                                                                                                        |
| ---------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `sync`     | Uses the release with that version. For scheduled pipelines, if the current release has no version, assigns the version to it; otherwise creates a release. | Continuous pipelines create a release with short SHA name/version. Scheduled pipelines use current started/planned flow. |
| `update`   | Updates that exact release version               | Updates latest started release, or latest planned release if no started release exists                                   |
| `complete` | Completes that exact release version             | Completes latest started release                                                                                         |

For scheduled pipelines, prefer always passing `version` in CI, especially when releases overlap.

If the version is only known when you publish, run `sync` again with the version, then run `complete` with the same version. The second `sync` sets the version on the existing release; `complete` can only mark a release complete if that version is already set.

### Path filtering

Filter commits by file paths to track releases for specific packages, useful for monorepos:

```yaml
- uses: linear/linear-release-action@v0
  with:
    access_key: ${{ secrets.LINEAR_ACCESS_KEY }}
    include_paths: apps/web/**,packages/shared/**
```

### Subject filtering

Use `include_subjects` to only scan commits whose subject (first line) matches a regular expression. Useful when the default commit range pulls in noise — direct pushes without issue links, bot commits, or merge commits you don't want appearing in releases. It composes with `include_paths`: a commit must pass both filters to be scanned.

```yaml
- uses: linear/linear-release-action@v0
  with:
    access_key: ${{ secrets.LINEAR_ACCESS_KEY }}
    include_subjects: "[A-Z]{2,}-[0-9]+"
```

### Custom issue patterns

Use `issue_pattern` when commit subjects reference issues in a convention the built-in detection doesn't cover. The regex is matched case-insensitively anywhere in the subject (first line), with the identifier in capture group 1. Additive to the built-in branch-name, magic-word, and subject-pattern detection.

```yaml
- uses: linear/linear-release-action@v0
  with:
    access_key: ${{ secrets.LINEAR_ACCESS_KEY }}
    issue_pattern: '\[([A-Z]+-\d+)\]'
```

### Disable branch ref detection

Set `no_branch_ref_detection: true` for `sync` to ignore git branch refs when detecting issues. This prevents an unrelated branch that points at a released commit from contributing its issue identifier.

Commit-message issue detection, source branches recorded in merge messages, PR/MR references, and custom `issue_pattern` matching remain enabled. This also disables legitimate issue attribution that relies only on branch refs, such as fast-forward commits with no issue reference in their messages. The default is `false`.

```yaml
- uses: linear/linear-release-action@v0
  with:
    access_key: ${{ secrets.LINEAR_ACCESS_KEY }}
    no_branch_ref_detection: true
```

### Scan base override

Use `base_ref` to explicitly choose the exclusive lower bound for `sync`'s commit scan. This is useful when the automatically selected release baseline is not the range you want for a custom branching workflow, first-time onboarding, or migration.

```yaml
- uses: linear/linear-release-action@v0
  with:
    access_key: ${{ secrets.LINEAR_ACCESS_KEY }}
    base_ref: last-released-ref
    include_paths: apps/api/**
```

The base ref is exclusive: Linear Release scans `<base_ref>..HEAD`, matching Git range syntax, and still applies any configured path filters. Pass the last commit, tag, or ref that should be treated as already released, not the first commit you want included.

When `base_ref` is provided, it overrides automatic base selection for that run. After sync, current `HEAD` is stored as the future release baseline. Choosing an older or newer base can reattach or skip commits, so use this only when you intentionally want to own the scan range.

### Release description

Use `description` to set the targeted release's description with `sync`, `complete`, or `update`. Empty or omitted values are not forwarded to the CLI. Use a YAML block scalar for multiline text:

```yaml
- uses: linear/linear-release-action@v0
  with:
    access_key: ${{ secrets.LINEAR_ACCESS_KEY }}
    description: |
      Release highlights:
      - Improved deployment tracking
      - Fixed release notifications
```

### Release links

`links` attaches external URLs to the release — a GitHub release page, a CI run, a deployment dashboard. One link per line, as either an absolute URL or `Label=URL`. When the label is omitted, Linear derives it from the URL (e.g. `https://github.com/...` → "GitHub").

```yaml
- uses: linear/linear-release-action@v0
  with:
    access_key: ${{ secrets.LINEAR_ACCESS_KEY }}
    links: |
      https://github.com/acme/app/releases/tag/v1.2.0
      Deploy dashboard=https://deploys.example.com/v1.2.0
```

### Documents and release notes

Attach release notes and supporting documents generated by your workflow. `release_notes` is a single file (last set wins if the action runs more than once for the same release). `documents` is repeatable and keyed by title — re-running the action with the same title updates the existing document in place.

```yaml
- name: Build release artifacts
  run: |
    ./scripts/generate-changelog.sh > CHANGELOG.md
    ./scripts/deploy.sh | tee deploy.log

- uses: linear/linear-release-action@v0
  with:
    access_key: ${{ secrets.LINEAR_ACCESS_KEY }}
    release_notes: CHANGELOG.md
    documents: |
      Deploy log=deploy.log
      docs/CHANGELOG.md
```

File paths are relative to the workflow's working directory. Omit `Title=` to infer the title from the filename (e.g. `docs/CHANGELOG.md` → `CHANGELOG`).

### Dry run

Set `dry_run: true` to preview what the action would do without touching Linear. It scans commits and calls read-only Linear APIs (recent releases, pipeline settings), logs the release it would have created or updated, then stops before any mutation. No release is created or modified, and the action outputs are empty. Works with `sync`, `complete`, and `update`.

```yaml
- uses: linear/linear-release-action@v0
  with:
    access_key: ${{ secrets.LINEAR_ACCESS_KEY }}
    dry_run: true
```

## Versioning

Each release of this action defaults to a specific [Linear Release CLI](https://github.com/linear/linear-release) version. Pinning the action — whether by tag (`@v0`) or commit SHA — also pins the CLI. Set `cli_version` to override.

CLI releases through `v0.16.0` predate artifact verification and remain available through a legacy compatibility path. For newer releases, the action requires an immutable GitHub release and verifies the downloaded executable against the release's `checksums.txt` before making it executable. Missing, malformed, or mismatched integrity metadata causes installation to fail.

## Troubleshooting

**"Unsupported OS" or "Unsupported arch" error**

The action supports Linux (x86_64, aarch64) and macOS (x86_64, arm64) runners. Windows is not supported.

**"access_key input is required" error**

Ensure you've set the `access_key` input with your Linear pipeline access key stored in GitHub Secrets.

**Issues not being linked**

Make sure your commits contain Linear issue identifiers (e.g., `ENG-123`) and that `actions/checkout` uses `fetch-depth: 0`.

**`name` is ignored on non-sync commands**

If `name` is provided with `command: update` or `command: complete`, the action prints a warning and continues. Use `name` with `command: sync` only.

## License

MIT - see [LICENSE](LICENSE)
