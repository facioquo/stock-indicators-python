# REVIEW.md

## Direction

- **Purpose:** the `stock-indicators` PyPI package, giving Python users the .NET library's indicators with matching results.
- **Now:** maintenance only: dependency, CI, and security fixes.
- **Not here:** new indicators or features while the package is in maintenance.
- **Source:** [open Issues](https://github.com/facioquo/stock-indicators-python/issues)

## Always check

- Are the diff and pull request materials free of private personal information and, in this public repository, of sensitive organizational information, including confidential or proprietary material?
- Does a change that moves a test's expected value say why the result now differs from the .NET reference, or why the reference moved?
- Does a change outside dependency, CI, and security fixes say why it cannot wait?

## Do not report

- Formatting and lint findings; CI enforces them.
- That a change to `.github/zizmor.yml` does not trigger the workflow lint: only workflow file changes trigger it, by design.
- That linter installs are unpinned, by design: actionlint is built from `main`, not a pinned commit or `@latest`, and rebuilt on every setup.

## Org review preferences

These are defaults a reviewer weighs, never a checklist in place of its own review.

- The change solves the stated problem at its cause, with the simplest change that does.
- The premise the change rests on holds; a convention copied without its reason is worth questioning.
- Weigh deleting over adding: unused code and speculative options are usually worth raising.
