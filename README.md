# workflows

Reusable GitHub Actions workflows shared by the digicrewllc and david-mrai
repositories.

## Security scan

`.github/workflows/security-scan.yml` runs two jobs against the calling
repository:

- **Secrets (gitleaks):** scans only the commits being pushed or proposed, so
  history from before the scan was added does not fail it.
- **Dependencies (osv-scanner):** checks every lockfile against osv.dev. Put
  reviewed false positives in `osv-scanner.toml` at the calling repository's
  root, each with a reason and an `ignoreUntil` date.

Each repository keeps a short caller that owns the triggers and concurrency:

```yaml
name: Security scan

on:
  push:
    branches: [main, dev]
  pull_request:
  schedule:
    - cron: '23 11 * * 1'
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: security-scan-${{ github.ref }}
  cancel-in-progress: true

jobs:
  scan:
    uses: digicrewllc/workflows/.github/workflows/security-scan.yml@<commit-sha> # v1.0.0
```

Pin callers to a full commit SHA with the tag in a comment, the same as other
actions. Dependabot's `github-actions` ecosystem updates the pin when a new tag
is released.

The check names in a calling repository are `scan / Secrets (gitleaks)` and
`scan / Dependencies (osv-scanner)`.

## Releasing a change

1. Change the workflow on a branch and open a pull request. `self-scan.yml`
   runs this repository's own scan through the changed workflow.
2. Merge, then tag the merge commit (`v1.0.1`, `v1.1.0`, ...) and push the tag.
3. Callers move to the new tag through Dependabot, or by updating the pin.
