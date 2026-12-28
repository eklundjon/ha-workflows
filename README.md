# ha-workflows

Shared GitHub Actions workflows for my Home Assistant custom integrations
(ha-ecowitt-hp2550 and friends). Each integration repo used to carry its own copy
of the release and test workflows, and the copies drifted: one was missing the
pre-release handling the others had. These are the one place to change them now.

Two reusable workflows (`on: workflow_call`):

- **release.yml** - opens a draft release when `manifest.json`'s version
  changes. See the comments at the top of the file for why it drafts instead of
  tagging.
- **test.yml** - ruff, then pytest against the declared minimum Home Assistant
  and the latest, with a coverage gate.

The HACS and hassfest checks stay in each repo: they're already thin wrappers
around the vendors' actions, so sharing them would mostly add indirection.

## Release

The caller keeps the trigger and grants `contents: write`:

```yaml
name: Release

on:
  push:
    branches: [main]
    paths: ["custom_components/<domain>/manifest.json"]
  workflow_dispatch:

jobs:
  release:
    uses: eklundjon/ha-workflows/.github/workflows/release.yml@v1.0.0
    permissions:
      contents: write
```

Bump the version in `manifest.json` in its own PR. The bump commit's subject
`Release <version>: <Name>` titles the draft `<Name>`, and its body becomes the
notes, above GitHub's generated "What's Changed" list. Trailing trailers git and
our tooling add (Co-Authored-By, Signed-off-by, Claude-Session and the like) are
stripped; any other closing `Key: value` line, such as "Upgrade: restart Home
Assistant", stays in the notes. Commit with `git commit -F <file>` so `#` headings
survive. The title deliberately carries no version: HACS shows a release as
`<tag> - <title>`. Any other subject gives an untitled draft, which GitHub shows
as the tag. A version that isn't plain `X.Y.Z` is drafted as a pre-release.

The manifest is found automatically when the repo has exactly one
`custom_components/*/manifest.json`; otherwise pass `with: manifest: <path>`.

## Test

```yaml
name: Tests

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    uses: eklundjon/ha-workflows/.github/workflows/test.yml@v1.0.0
    # with:
    #   coverage: 80
    #   min-name: "HA 2025.4 (minimum)"
    #   min-python: "3.13"
    #   min-phacc: "pytest-homeassistant-custom-component==0.13.236"
    #   latest-python: "3.14"
    #   check-min-version: true
```

It expects `requirements_test.txt` (test tools, with a pinned `ruff==` line,
which the lint job installs), `requirements_ha_latest.txt` (the PHACC pin for
"HA latest", kept current by the repo's Dependabot) and a single
`custom_components/<domain>/` package. Repo-specific jobs, such as a card's JS
tests, go in the caller next to the `test:` job.

Both pytest jobs install the HA test package a second time under
`package_constraints.txt`, the file the installed Home Assistant ships with. HA
pins its transitive dependencies there rather than in its package metadata, so a
plain `pip install` ignores those pins and takes the newest of everything. That
works until it doesn't: habluetooth 10.0.0 removed a function the test plugin
patches, and every "HA latest" job without its own habluetooth pin broke at
once, Bluetooth or not. The constraints aren't applied to
`requirements_test.txt`, so a caller can still pin its own requirement to an
older version. A local venv needs the same step:

```bash
pip install -r requirements_ha_latest.txt
pip install -r requirements_ha_latest.txt -c "$(python -c 'from importlib.util import find_spec; print(find_spec("homeassistant").submodule_search_locations[0])')/package_constraints.txt"
pip install -r requirements_test.txt
```

The minimum job fails unless the Home Assistant that `min-phacc` installs
matches `hacs.json`'s `homeassistant` to the year.month, since the two are
edited separately and the job is only worth having if it tests what users are
told they need. Set `check-min-version: false` to skip it; it also skips itself
when there's no `hacs.json` or no `homeassistant` key in it.

Jobs run with a read-only token and time out after 10 (lint) or 30 (pytest)
minutes, rather than GitHub's default of six hours.

Note that checks from a reusable workflow are named `<caller job> / <job>`, so
with the caller above the required status checks are `test / ruff`,
`test / HA 2025.4 (minimum)` and `test / HA latest`. Update the branch
protection when a repo moves over, or PRs wait forever on checks that never
report.

## Versions

Callers pin an immutable tag (`@v1.0.0`), and their Dependabot (github-actions
ecosystem) proposes the bump when a new tag appears. Tags here are never moved.
A change to either workflow ships as a new tag: patch for fixes, minor for new
optional inputs, major for anything a caller has to change.
