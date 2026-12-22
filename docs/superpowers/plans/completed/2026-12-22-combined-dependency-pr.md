# Combined dependency PR implementation plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** land the changes of PRs 95, 96, 97 and 98 as one pull request.

**Architecture:** branch from `main` with PR 99 in it, since its ShellCheck fix is what lets a commit pass the gate on a Mac with ShellCheck 0.12.0. Apply each Renovate commit on top without committing, add the docs the Sparkle bump needs, and make one commit.

**Tech stack:** pnpm, prettier, GitHub Actions, SwiftPM with Sparkle.

**Spec:** the four pull requests. Jason asked for one combined PR on 2026-12-22, then had PR 99 merged on its own first.

## Global constraints

- pnpm 12.29.0, prettier 3.10.3, `actions/setup-node` v7.2.0 at `8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce`, Sparkle 2.11.0 at `bef2743ccad93e1c04e70c44cd80252d90d2637f`.
- `package.json` keeps `"version": "0.16.0"`. This is not a release.
- The Renovate PRs stay open until the merge. Renovate should then close them itself, as it did for PR 86.
- Merging is Jason's call.

## Review focus

- A lockfile that two PRs edit: `pnpm install --frozen-lockfile` accepts it.
- A Sparkle that changed its bundle layout: the app still builds, signs and passes `codesign --verify --deep --strict`. CI builds the bundle on every PR but leaves it unsigned, so Task 2 signs and verifies it.
- A feed without the new `sparkle:bundleIdentifier` element: Sparkle 2.11.0 rejects it only when `SURequireFeedBundleIdentifier` is set, and `app/Info.plist.in` must not set it.

## Task 1: Apply the four changes

**Files:** `package.json`, `pnpm-lock.yaml`, `.github/workflows/check.yml`, `.github/workflows/release.yml`, `app/Package.swift`, `app/Package.resolved`.

- [x] **Step 1:** `git switch -c deps-2026-12 shellcheck-0-12`. After the commit, once PR 99 is merged, `git rebase --onto origin/main 7b49e56 deps-2026-12`, where `7b49e56` is the PR 99 commit the branch started from.
- [x] **Step 2:** `git cherry-pick -n` the heads of `origin/renovate/pnpm-12.x`, `prettier-3.x-lockfile`, `actions-setup-node-7.x` and `sparkle-project-sparkle-2.x`. Expected: no conflict.
- [x] **Step 3:** `pnpm install --frozen-lockfile`. Expected: exit 0, and `node_modules/.bin/prettier --version` prints `3.10.3`.
- [x] **Step 4:** for each Renovate branch, `git diff <branch> -- <its files>` shows only lines another of the PRs changed.

## Task 2: Docs and the app bundle

**Files:** `CLAUDE.md`, `CHANGELOG.md`.

- [x] **Step 1:** in `CLAUDE.md`, `pinned at 2.10.1` becomes `pinned at 2.11.0`. The comment in `SparkleUpdaterTests.swift` keeps 2.10.1, because it dates a measurement.
- [x] **Step 2:** in `CHANGELOG.md`, add `## Unreleased` with one line for the Sparkle update, which ships in the app.
- [x] **Step 3:** `grep -c SURequireFeedBundleIdentifier app/Info.plist.in`. Expected: 0.
- [x] **Step 4:** `MACOS_SIGN_IDENTITY=- bash scripts/build-app.sh`, then `codesign --verify --deep --strict` on the app and read the framework's `CFBundleShortVersionString`. Expected: exit 0 and `2.11.0`.

## Task 3: Commit and open the PR

- [x] **Step 1:** review the diff, then commit through the gate, which runs `pnpm check`. Expected: exit 0.
- [x] **Step 2:** push, open the PR and name the four PRs it replaces.

## After the merge

- Confirm Renovate closed PRs 95 to 98 and that `main`'s `check` run passed.
- Before the next release, offer `scripts/rehearse-update.sh`. It needs a person to open About.
