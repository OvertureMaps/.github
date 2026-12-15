# Pull Request Checks <!-- omit in toc -->

Standard automated PR checks run across all OvertureMaps repositories to keep contributions consistent, linked to tracked work, and free from indefinitely stale PRs. Each check posts a clear failure message with instructions.

In addition to the workflow checks below, all PRs also require a passing [DCO check](#developer-certificate-of-origin-sign-off) enforced by the CNCF DCO GitHub App.

- [How-to](#how-to)
- [Reference](#reference)
- [Explanation](#explanation)

## How-to

### Fix a failing PR title check

Edit the PR title to match the `type: description` format in [PR title format](#pr-title-format) below, using one of the eleven accepted types. Pick the type whose [contract](#pr-type-contracts) your PR actually keeps; if it fits none, split the PR. Fixed the title? The check does not pick up an edit automatically, so re-run it from the Checks tab (or the button in the failure comment). The comment posted on the PR clears once the title passes.

To skip the check for automated or exceptional PRs, add a `bot` or `ignore-semantic-pull-request` label.

### Link an issue to a PR

- Same repo: add `Fixes #123`, `Closes #123`, or `Resolves #123` to the PR body, or use the Development panel in the PR sidebar
- Cross-repo: use `Fixes OvertureMaps/schema#123` in the PR body, or link from the Development panel on the issue itself (the PR sidebar only supports same-repo links)

After linking, re-run the check manually from the Checks tab if it does not trigger automatically.

### Reset a stale PR

Leave a comment, push a commit, or remove the `stale` label. Any of these reset the inactivity clock.

## Reference

### PR title format

```text
type: Short description of the change
type(scope): Short description of the change
type(scope)!: Short description of the change
```

The optional `(scope)` narrows the area of the codebase affected (e.g. `refactor(schema): consolidate validation logic`). A `!` before the colon marks a breaking change (e.g. `feat(api)!: remove deprecated endpoint`).

| Type | Use for |
|---|---|
| `fix` | Fixing a defect (including security fixes, e.g. `fix(security): sanitize user input`) |
| `feat` | Adding new functionality or improving existing functionality |
| `docs` | Documentation-only changes |
| `style` | Formatting-only changes that do not alter meaning |
| `refactor` | Code restructuring without behavior change |
| `test` | Adding or updating tests |
| `chore` | Repository housekeeping with no effect on runtime behavior, build output or docs |
| `perf` | Performance improvements |
| `build` | Build system, packaging and dependency changes, including dependency updates |
| `ci` | CI/CD configuration and automation changes |
| `revert` | Undoing a previous change |

Overture PR Checks (v2) is the title workflow required across the organization. It accepts these eleven types in the `type:` syntax only. `INVESTIGATION` has no Conventional Commits equivalent and isn't accepted. Exploratory or spike work shouldn't typically result in PRs.

The original **Overture PR Checks** workflow has been retired. It also accepted the bracket syntax (`[TYPE] Short description`, `[BREAKING][TYPE] Short description`) and these legacy type words, which map to the types above: `BUG` and `SECURITY` to `fix`, `FEATURE` and `ENHANCEMENT` to `feat`, `DOCS` to `docs`, `REFACTOR` to `refactor`, `TEST` to `test`, `CHORE` to `chore`, and `PERFORMANCE` to `perf`. It never accepted `style`, `build`, `ci` or `revert`, so those four types have no legacy equivalent.

Since this check runs as an org-required workflow, individual repos have no toggleable input to control it. See the [maintainer guide](https://github.com/OvertureMaps/operating-procedures/blob/main/development/github-usage.md#maintainer-adopting-omf-pr-checks) for how it is set up.

### PR type contracts

The type in a PR title is a promise about what the PR contains. Reviewers use it to decide how much scrutiny a PR needs, so a PR must keep the contract of its type.

- **One PR, one type.** If a change needs two types, such as a refactor that also fixes a bug or a docs PR that carries a code change, split it into separate PRs.
- Changes that are a necessary part of the stated type don't count as mixing. A `feat` includes its tests and docs, and a `fix` includes its regression test.
- If review shows that a PR breaks its contract, retitle it to the type that fits or split it.
- Pick the most specific type that fits. Use `chore` only when no other type does.

#### `fix`

- **Promises:** Corrects behavior that differs from what the code, documentation or schema intends, and addresses the cause rather than only the symptom.
- **Must not contain:** New functionality, or refactoring and cleanup unrelated to the defect.
- **Reviewers can skip:** Review of broader design and new public surface, since none is added.
- **Reviewers must check:** The root cause is addressed, and a regression test fails without the fix.

#### `feat`

- **Promises:** Adds new capability or extends existing capability, with tests and documentation for the new behavior.
- **Must not contain:** Unrelated bug fixes or refactors. Behavior that existing users rely on stays the same unless the title carries `!`.
- **Reviewers can skip:** Nothing by default. `feat` gets the fullest review.
- **Reviewers must check:** The design, any new public interface or schema, backward compatibility, and test and documentation coverage.

#### `docs`

- **Promises:** Changes documentation only. No executable behavior, configuration or schema changes.
- **Must not contain:** Logic, configuration or schema changes. In source files, only comments and docstrings may change.
- **Reviewers can skip:** Behavior and test review.
- **Reviewers must check:** The text matches current behavior, links resolve, and the diff touches no executable code.

#### `style`

- **Promises:** Changes formatting only, such as whitespace, line wrapping or import order, with no change in meaning. Ideally the diff is formatter output.
- **Must not contain:** Renames, logic changes, or any edit a formatter would not make.
- **Reviewers can skip:** Logic and design review.
- **Reviewers must check:** The diff is mechanical. Re-running the formatter produces no further changes, and nothing semantic is hidden in the noise.

#### `refactor`

- **Promises:** Restructures code without changing externally observable behavior, output or schema.
- **Must not contain:** Bug fixes, new features, performance work, or changes to behavior or output. If behavior changes, it is not a refactor.
- **Reviewers can skip:** Re-verifying requirements and new behavior.
- **Reviewers must check:** Existing tests pass unmodified (test edits are limited to following moved or renamed code), and nothing outside the stated scope changed.

#### `test`

- **Promises:** Adds or updates tests, fixtures or test tooling only.
- **Must not contain:** Changes to non-test code. If testing needs a code change, make that change in a `fix` or `refactor` PR.
- **Reviewers can skip:** Production-code review.
- **Reviewers must check:** The tests assert meaningful behavior and would fail if it broke, are not flaky or slow, and fixtures contain no sensitive data.

#### `chore`

- **Promises:** Routine housekeeping with no effect on runtime behavior, build output or documentation, such as ownership files, ignore lists or removing unused files.
- **Must not contain:** Dependency updates (use `build`), CI changes (use `ci`), or anything that changes runtime behavior.
- **Reviewers can skip:** Behavior review.
- **Reviewers must check:** The change really has no runtime effect, and anything removed is no longer referenced.

#### `perf`

- **Promises:** Measurably improves speed or resource use with no change to functional output.
- **Must not contain:** Behavior changes or unrelated refactors.
- **Reviewers can skip:** Feature design review.
- **Reviewers must check:** The description includes before and after measurements, output is identical, and correctness is not traded for speed.

#### `build`

- **Promises:** Changes the build system, packaging, container images or dependencies, including dependency version bumps.
- **Must not contain:** Source changes beyond what the build or dependency change requires, or CI workflow changes (use `ci`).
- **Reviewers can skip:** Line-by-line review of lockfile or vendored content.
- **Reviewers must check:** Manifest and lockfile agree, the release notes of bumped dependencies for breaking changes, the license of any new dependency, and that the build still succeeds.

#### `ci`

- **Promises:** Changes CI/CD configuration and automation, such as workflows and pipelines.
- **Must not contain:** Application code, or dependency changes (use `build`).
- **Reviewers can skip:** Application behavior review.
- **Reviewers must check:** Permissions are least privilege, actions are pinned, secrets are handled safely, no workflow triggered with elevated permissions runs untrusted PR code, and the workflow has run successfully.

#### `revert`

- **Promises:** Undoes a previous change in full and restores the prior behavior. The description links the reverted PR and states why.
- **Must not contain:** Anything beyond the revert, such as a partial revert or a new fix mixed in.
- **Reviewers can skip:** Re-reviewing the design of the original change.
- **Reviewers must check:** The diff is the inverse of the original change, the reason is documented, nothing merged since depends on the reverted change, and any data or schema effects are undone safely.

### Staleness thresholds

| Stage | Default |
|---|---|
| `stale` label applied | 30 days of inactivity |
| PR closed | 14 days after stale label |

Closing a stale PR does not delete the branch. Branch deletion only fires on merges, via Settings -> General -> "Automatically delete head branches".

## Explanation

### Why these checks exist

Overture has contributors across many repos and organizations. Without consistent standards, PR titles become opaque to reviewers, contributions lose their link to tracked work, and long-open PRs accumulate without anyone knowing their status. These checks enforce a small set of conventions at the point of contribution, where the cost of correction is lowest.

### Why title format matters

A consistent title format makes changelogs, release notes, and search useful without manual categorization. The `type` prefix is machine-readable and gives reviewers immediate context when triaging a queue of open PRs. Each type also carries a contract (see [PR type contracts](#pr-type-contracts)), so the prefix tells a reviewer how much scrutiny the PR needs and keeps unrelated kinds of change out of the same PR.

### Why linked issues are required

A PR without a linked issue leaves reviewers without the "why". Issues are where intent, discussion, and acceptance criteria live. Requiring a link ensures that even if a contributor is familiar with the work, the connection is explicit for anyone who encounters the PR later.

### Why issues are not subject to staleness

Issue staleness is a product and triage concern, not a contribution hygiene concern. Automatically closing issues would risk losing valid long-lived feature requests or bug reports. The staleness policy is scoped to PRs only, where an unmerged and unattended contribution represents concrete pending review work.

### Developer Certificate of Origin sign-off

Every commit must include a `Signed-off-by` line certifying that you have the right to submit the contribution under the project's license. Add it with:

```
git commit -s
```

or manually append to your commit message:

```
Signed-off-by: Your Name <your@email.com>
```

The name and email must match your git `user.name` and `user.email` configuration. If a commit is missing the sign-off, the DCO check will fail and block merging.

See [dco-guidelines.md](https://github.com/OvertureMaps/.github/blob/main/docs/dco-guidelines.md) for background on the DCO.

---

Repo maintainers: see the [PR checks maintainer guide](https://github.com/OvertureMaps/operating-procedures/blob/main/development/github-usage.md#maintainer-adopting-omf-pr-checks) for setup, configuration, and customization.
