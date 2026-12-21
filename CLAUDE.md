# Notes for Claude

- Follow [CONTRIBUTING.md](CONTRIBUTING.md): its rules apply to every change.
- The release is a GitHub Actions workflow, started by hand (`workflow_dispatch` only), so merging a pull request
  doesn't release it.
- Fill in the pull request template's release checklist (`.github/pull_request_template.md`), as CONTRIBUTING.md's
  "Write documentation" section describes:
  - A user-facing pull request adds a `CHANGELOG.md` entry under the next version.
  - A pull request that triggers a release (we release as soon as it merges) also updates `docs/MANUAL.md`'s
    version number and "last updated" date. Whether a pull request triggers a release is the maintainer's call:
    when it isn't clear, ask rather than guess.
