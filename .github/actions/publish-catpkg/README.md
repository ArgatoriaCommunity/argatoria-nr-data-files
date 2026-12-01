# publish-catpkg
GitHub Action to publish (compile and upload to a release)
all catpkg assets: indexes and datafiles.

It compiles all repository's cat/gst files into catz/gstz zipped format,
indexes them and saves the indexes in various formats: `bsi`,`bsr`,`catpkg.json`.

Those assets are then uploaded to the specified release upload URL. Old
duplicate assets are deleted if they exist.

## Usage

```yml
on:
  release:
    types: [created, edited]
jobs:
  publish-catpkg:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - uses: ./.github/actions/publish-catpkg
        with:
        # GitHub OAuth token to authorize API requests for upload of assets
        # (and deletion of existing duplicates)
        # Default: github.token
        token: ''
        
        # Path to a 'staging' folder where assets will be saved before upload
        # Default: runner.temp/assets
        staging-path: ''

        # Hypermedia URL to upload assets to, as retrieved from releases API
        # Default: github.event.release.upload_url
        upload-url: ''
```

## Credits

The action was built based on https://github.com/ebekker/pwsh-github-action-base

GitHubActionsCore.psm1 taken from https://github.com/Amadevus/pwsh-script

## Provenance

Recovered copy of the MIT-licensed `BSData/publish-catpkg` GitHub Action (the BSData
organization is no longer available on GitHub), restored from the
[Software Heritage](https://archive.softwareheritage.org/browse/origin/?origin_url=https://github.com/BSData/publish-catpkg)
archive and vendored here as a local action. Original license: see `LICENSE.md`.

### Local changes vs. the original

- `reportBugUrl` in the generated `catpkg.json` points to the repository's
  GitHub issues instead of the defunct `battlescribedata.appspot.com` site.
- `$schema` in the generated `catpkg.json` points to a vendored copy of the
  (MIT-licensed) `BSData/schemas` `catpkg.schema.json`, kept in `schemas/`,
  because `BSData/schemas` no longer exists.
