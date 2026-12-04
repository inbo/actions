# check_pkg

This Github action runs [`checklist::check_package()`](https://inbo.github.io/checklist/reference/check_package.html) and fails when it encounters linters or other problems in the code.

Activate the `checklist` machinery by running [`checklist::setup_package()`](https://inbo.github.io/checklist/reference/setup_package.html).

## Minimal `checklist_pkg.yml`

```yaml
on:
  push:
    branches-ignore:
      - ghpages

name: "check package with checklist"

jobs:
  check-package:
    runs-on: ubuntu-24.04
    name: check-package
    env:
      CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }}
      RSPM: "https://packagemanager.posit.co/cran/__linux__/noble/latest"
    permissions:
      contents: read
    steps:
      - name: "Check package with checklist"
        uses: inbo/actions/check_pkg@main
```


## Notes

- **`RSPM`** must be set in the calling workflow, not in this action, because the correct URL depends on the Ubuntu version the workflow runs on.
  Use the matching Posit Package Manager URL for your runner:
  - `ubuntu-24.04` → `https://packagemanager.posit.co/cran/__linux__/noble/latest`
  - `ubuntu-22.04` → `https://packagemanager.posit.co/cran/__linux__/jammy/latest`
- **`path`** is optional and defaults to `"."`.
- **`extra_repositories`** is optional and defaults to `"https://cranhaven.r-universe.dev https://inbo.r-universe.dev"`.
- **`cmd`** is optional and defaults to `""`.
  When non-empty, the commands are run in a bash shell before the package check.
  The action uses `pak::local_install_dev_deps()` and `pak::local_install(dependencies = TRUE, upgrade = TRUE, ask = FALSE)` to install dependencies.
  In case installing the dependencies fails, install them via this `cmd` input.
  E.g. `Rscript -e 'pak::pkg_install("jeroen/sodium")'` to install the `sodium` package from `https://github.com/jeroen`.
  Or `sudo apt-get install -y libsodium-dev` to install a missing Linux library.
- **`inbo-branch`** allows the user to select a different branch for the `citeme` and `checklist` packages.
  Defaults to the `main` branch.
  The other relevant option is `devel`.
  Note that the same branch is used for both packages.
  Using a non-existing branch will result in a failure.
- **extra-packages** lists one or more extra package references to install.
  Separate each reference by newlines or commas for more than one package.
  This will be passed to `pkg` argument of [pak::pkg_install()](https://pak.r-lib.org/reference/pkg_install.html).
  You will need to use this for packages (or versions) which are not available via a CRAN-like repository.
  Other required packages should be installed automatically.

## `checklist_pkg.yml` with options set.

```yaml
on:
  push:
    branches-ignore:
      - ghpages

name: "check package with checklist"

jobs:
  check-package:
    runs-on: ubuntu-24.04
    name: check-package
    env:
      CODECOV_TOKEN: ${{ secrets.CODECOV_TOKEN }}
      RSPM: "https://packagemanager.posit.co/cran/__linux__/noble/latest"
    permissions:
      contents: read
    steps:
      - name: "Check package with checklist"
        uses: inbo/actions/check_pkg@main
        with:
          path: "."
          extra_repositories: |
            https://cranhaven.r-universe.dev
            https://inbo.r-universe.dev
          extra-packages: |
            inbo/INBOtheme
          cmd: |
            sudo apt-get install -y libsodium-dev
            Rscript -e 'pak::pkg_install("jeroen/sodium")'
          inbo-branch: devel
```
