---
name: routine-dependency-upgrade
description: Perform routine dependency refreshes in Go, pnpm, npm, or mixed repositories. Use for requests to update dependencies to the latest eligible versions, including cooldown checks, runtime pins, golangci-lint, and GitHub Actions.
---

# Routine dependency upgrade

Work per repository. Follow the requested scope and repository instructions. Locate every first-party module, workspace and standalone app, including nested frontends and tools. Skip vendored code, generated copies and test fixtures. Record the starting manifests and lockfiles so you can distinguish existing changes from yours.

## Choose versions before editing

Target **direct dependencies only**. Use one UTC reference time and check each candidate's release timestamp against the applicable policy. Choose the highest compatible stable version old enough, even if that means upgrading partway. Never downgrade an existing version to satisfy a cooldown. If age is required but unverifiable, skip that candidate and report the gap.

- **Go** — Read the applicable `.gomod-age.json` and any flags in the repository's check target. Honor `age`, `ignore` patterns and exact `allow` module/version pairs. An allowance for one version does not exempt later releases. Use the checker's time source and matching rules. Apply a Go cooldown only where specified.
- **pnpm** — Read `pnpm-workspace.yaml` and configuration supported by the pinned pnpm version, including legacy `.npmrc` where applicable. Check `minimumReleaseAge` (minutes), `minimumReleaseAgeExclude` and strict settings.
- **npm** — Check project `.npmrc` and effective npm settings for `min-release-age` (days), `min-release-age-exclude` and any `before` cutoff.

For pnpm and npm, use **48 hours** when no age is configured, including when only exclusions are set. Respect explicit zero and apply exclusions only to matching names, scopes or versions. Check registry publication times even when selecting explicit versions. Preserve repository policy files and never add exemptions to make an upgrade pass.

Keep intentional release channels and compatibility constraints. Skip retracted versions. For untagged Go modules already on pseudo-versions, use the newest eligible compatible revision on the tracked line. Report changes requiring a migration, such as a new Go module path or breaking peer contract, separately unless requested.

## Go

1. Resolve the latest stable Go patch from [Go downloads](https://go.dev/dl/?mode=json). Use that toolchain and set the full `go` version in every owned `go.mod` and `go.work`, even if no dependency changed. Align existing `toolchain` directives and runtime pins. Dependency cooldowns do not delay Go itself.
2. In each module, use the original `go mod edit -json` requirements with `Indirect != true` as the candidate list. Preserve workspace links, replacements and excludes. Edit only selected direct requirements with `go mod edit -require=path@version`. Never run blanket updates such as `go get -u ./...` or target `// indirect` entries, even for a declared tool. Do not look up, age-check, pin or report transitive versions.
3. Run `go mod tidy` in each module, then `go work sync` in each repository workspace. Keep the indirect and checksum changes these commands produce. Recheck direct versions after sync and verify another tidy/sync pass produces no changes. If resolution violates policy, adjust the responsible direct upgrade and rerun resolution. Never repair the graph by editing indirect pins.
4. Run the repository's direct age check where available, typically `go tool gomod-age` without `-indirect`. Refresh tracked vendor output only through the repository's normal generation command.
5. Upgrade existing golangci-lint pins to the latest stable release compatible with the new Go toolchain. Check `.golangci-lint-version`, Makefiles, install scripts and CI inputs. Verify the binary version used for linting. The lint action and the linter have independent versions.

### `tailscale.com`

Choose the `tailscale.com` version only from the official [Tailscale changelog feed](https://tailscale.com/changelog/index.xml). Don't use GitHub releases or tags, `pkg.go.dev`, `go list -m -versions` or `@latest` to find it, because they include versions that aren't public stable releases.

- Consider only items titled exactly `Tailscale v<major>.<minor>.<patch>`, whose links end in `-client`. Ignore container image, Kubernetes Operator, tsrecorder, Terraform provider and service entries.
- Take the highest version with an even minor number. Odd minor numbers are unstable releases.
- The feed's `pubDate` has only a date. For cooldowns, treat the end of that day in UTC as the release time.
- Require `tailscale.com@v<version>` as usual. If the feed is unreachable or the Go module proxy doesn't have that version yet, keep the current version and report why.

## Node.js

Use the package manager and version specified by the project. Check `.node-version`, `.nvmrc`, `.tool-versions`, Volta, `engines.node` and deployment pins against the [Node.js release schedule](https://nodejs.org/en/about/previous-releases). Warn with the file, version and end-of-life date for unsupported lines. Flag inconsistent pins. Leave runtime migrations and changes to published support ranges for explicit requests.

Update external direct dependencies in `dependencies`, `devDependencies` and `optionalDependencies` across workspace members. Pin exact versions (e.g., `"1.2.3"` instead of `"^1.2.3"`), while preserving local links, overrides, patches and peer contracts. Update shared pnpm catalog entries at their source, keeping `catalog:` references intact. Check related packages together for peer compatibility.

Regenerate each affected lockfile with its own manager from the owning root. Keep resolver-required changes only. Verify actual direct resolutions against the selected versions and cooldowns, then validate with `pnpm install --frozen-lockfile` or `npm ci` in a clean environment.

## Containers and GitHub Actions

Check all Dockerfile and Containerfile variants, including build stages, build arguments and image tags supplied by CI. Align Go pins and check Node pins as above. Preserve image variants and pin precision. Verify updated tags and matching digests before changing digest-pinned images.

Inspect workflows, reusable workflows and local composite actions. Follow version-file references to their source. Check setup steps, matrices, package manager pins and directly referenced external actions. Preserve intentional compatibility test matrices.

Update compatible action releases and switch workflows to [Workflow dependency lockfiles](https://docs.github.com/en/actions/security-for-github-actions/locking-action-dependencies-in-a-repository-s-workflows/workflow-dependency-lockfiles) (`.github/workflows/actions.lock`) if they aren't already using them, regenerating and verifying the lockfile with the lock tooling (such as `gh actions-lock`). For references not covered by workflow dependency lockfiles (such as reusable workflows) or repositories where lockfiles cannot be adopted, keep the repository's pinning convention; for SHA pins, verify the upstream release commit and update the version comment. Never drop a pin or hand-edit a generated lock. If workflow permissions or tooling are missing, report the proposed updates and complete independent work without changing credentials or permissions.

## Verify and report

Run the repository's relevant lint, typecheck, test and build targets, including race tests where configured. If you update a linter or formatter (such as `golangci-lint`, `oxfmt`, `oxlint` or `biome`), run its checks and fix any failures. Avoid deployment or production migrations. Review the diff for unrelated churn and isolate incompatible upgrades so the remaining changes can ship.

Summarize changes and checks per repository, including failures, skipped checks and runtime warnings. List only direct dependencies still behind latest, with selected version, latest version, reason and, for cooldowns, publication and eligibility times in UTC. Include partial upgrades. If nothing changed, say why.
