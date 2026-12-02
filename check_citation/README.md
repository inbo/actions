# check_citation

Check the citation information of a repository with [`citeme::update_citations()`](https://github.com/inbo/citeme).
The action fails when `update_citations()` returns an error, e.g. when citation files are out of date or the metadata has problems.

The action installs only citeme and its dependencies, never the packages of the project itself.
When `renv.lock` lists citeme, that version is used.
Otherwise the `devel` branch of [inbo/citeme](https://github.com/inbo/citeme) is installed.

## Minimal example

```yaml
name: check citation

on: push

jobs:
  check-citation:
    runs-on: ubuntu-latest
    steps:
      - uses: inbo/actions/check_citation@main
```

## Inputs

| Input | Default | Description |
|-------|---------|-------------|
| `path` | `"."` | Folder to check, relative to the root of the repository. |
| `extra_repositories` | `"https://cranhaven.r-universe.dev https://inbo.r-universe.dev"` | Space separated list of extra package repositories. |
| `fail` | `"note"` | Fail on at least one `"error"`, `"warning"` or `"note"`. |
| `ignore` | `""` | Paths to ignore, relative to `path`, one per line. Accepts glob patterns (`*` also matches `/`). Ignoring a folder also ignores its subfolders. Needs a recent citeme version. |

## Full example

```yaml
name: check citation

on: push

jobs:
  check-citation:
    runs-on: ubuntu-latest
    steps:
      - uses: inbo/actions/check_citation@main
        with:
          path: "source"
          extra_repositories: "https://inbo.r-universe.dev"
          fail: "warning"
          ignore: |
            archive/*
            */README.md
```
