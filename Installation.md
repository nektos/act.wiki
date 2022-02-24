## Necessary prerequisites for running `act`

`act` depends on `docker` to run workflows.

If you are using macOS, please be sure to follow the steps outlined in [Docker Docs for how to install Docker Desktop for Mac](https://docs.docker.com/docker-for-mac/install/).

If you are using Windows, please follow steps for [installing Docker Desktop on Windows](https://docs.docker.com/docker-for-windows/install/).

If you are using Linux, you will need to [install Docker Engine](https://docs.docker.com/engine/install/).

`act` is currently not supported with `podman` or other container backends (it might work, but it's not guaranteed). Please see [#303](https://github.com/nektos/act/issues/303) for updates.

## Installation through package managers

### Packaging status

[![Packaging status](https://repology.org/badge/vertical-allrepos/act-run-github-actions.svg)](https://repology.org/project/act-run-github-actions/versions)

### [Homebrew](https://brew.sh/) (Linux/macOS)

[![Homebrew package](https://repology.org/badge/version-for-repo/homebrew/act-run-github-actions.svg)](https://repology.org/project/act-run-github-actions/versions)

```shell

brew install act

```

or if you want to install version based on latest commit, you can run below (it requires compiler to be installed but Homebrew will suggest you how to install it, if you don't have it):

```shell

brew install act --HEAD

```

### [MacPorts](https://www.macports.org) (macOS)

[![MacPorts package](https://repology.org/badge/version-for-repo/macports/act-run-github-actions.svg)](https://repology.org/project/act-run-github-actions/versions)

```shell

sudo port install act

```

### [Chocolatey](https://chocolatey.org/) (Windows)

[![Chocolatey package](https://repology.org/badge/version-for-repo/chocolatey/act-run-github-actions.svg)](https://repology.org/project/act-run-github-actions/versions)

```shell

choco install act-cli

```

### [Scoop](https://scoop.sh/) (Windows)

[![Scoop package](https://repology.org/badge/version-for-repo/scoop/act-run-github-actions.svg)](https://repology.org/project/act-run-github-actions/versions)

```shell

scoop install act

```

### [AUR](https://aur.archlinux.org/packages/act/) (Linux)

[![AUR package](https://repology.org/badge/version-for-repo/aur/act-run-github-actions.svg)](https://repology.org/project/act-run-github-actions/versions)

```shell

yay -S act

```

### [COPR](https://copr.fedorainfracloud.org/coprs/rubemlrm/act-cli/) (Linux)

```shell
dnf copr enable rubemlrm/act-cli
dnf install act-cli
```

### [Nix](https://nixos.org) (Linux/macOS)

[![nixpkgs stable 21.05 package](https://repology.org/badge/version-for-repo/nix_stable/act-run-github-actions.svg)](https://repology.org/project/act-run-github-actions/versions)
[![nixpkgs stable 21.11 package](https://repology.org/badge/version-for-repo/nix_stable_21_11/act-run-github-actions.svg)](https://repology.org/project/act-run-github-actions/versions)
[![nixpkgs unstable package](https://repology.org/badge/version-for-repo/nix_unstable/act-run-github-actions.svg)](https://repology.org/project/act-run-github-actions/versions)


Global install:

```sh

nix-env -iA nixpkgs.act

```

or through `nix-shell`:

```sh

nix-shell -p act

```

### [Go](https://golang.org) (multiple platforms)

If you have Go 1.16+, you can install latest released version of `act` directly from source by running:  
*This will use Go toolchain to build `act` from source!*

```sh

go install github.com/nektos/act@latest

```

or if you want to install latest unreleased version:

```sh

go install github.com/nektos/act@master

```

If you want a smaller binary size, run above commands with `-ldflags="-s -w"`

```sh

go install -ldflags="-s -w" github.com/nektos/act@...

```

## Other install options

### Bash script (Linux/macOS)

Run this command in your terminal to install **latest released version**:

```shell

curl https://raw.githubusercontent.com/nektos/act/master/install.sh | sudo bash

```

⚠ *Script can't install non-released versions* ⚠

### Manual download of prebuilt executable (multiple platforms)

Prebuilt executables for multiple platforms are available via [latest release](https://github.com/nektos/act/releases/latest) page.
You can unpack and run them in terminal specifying full path or add them to one of the paths included in `PATH` environment variable.

### Build from source (All platforms)

Requires Go toolchain 1.16+

```shell
git clone https://github.com/nektos/act.git
cd act/
make build
# OR
go build -ldflags "-X main.version=$(git describe --tags --dirty --always | sed -e 's/^v//')" -o dist/local/act main.go 
```