---
description: Build rotki from source for development or to run unreleased code, with backend, frontend, and packaging instructions.
---

# Build from Source

Building rotki from source is for contributors and for users who want to run unreleased code from git branches. If you just want to use rotki, the [packaged binaries](/requirement-and-installation/download) are easier.

> [!WARNING]
> Don't switch between unreleased git builds and official releases on the same [data directory](/usage-guides/advanced/data-directory). Unreleased code has no forward-compatibility guarantees for the database schema.

## Prerequisites

Before starting, ensure you have the following installed:

- [Git](https://git-scm.com/downloads)
- Python 3.14, which `uv` installs for you (the `develop` branch uses the free-threaded build, `3.14t`)
- [uv](https://github.com/astral-sh/uv) — Python package manager
- [Node.js](https://nodejs.org/en/) — check `frontend/package.json` `engines` for the exact supported range
- [pnpm](https://pnpm.io/) — managed via `corepack` (see [Installing pnpm](#installing-pnpm))
- [Rust / Cargo](https://www.rust-lang.org/tools/install) — needed to build the Colibri service locally

## Get the source

Fork the rotki repository on GitHub, then clone your fork locally:

```sh
git clone https://github.com/your-user/rotki.git
cd rotki
```

This guide assumes you checked out the `develop` branch, which is the default for contributors.

## Backend setup

The backend setup is the same across Linux, macOS, and Windows — install `uv`, then run `uv sync --locked` to create the development environment. OS-specific notes are below.

### Install uv

**Linux and macOS:**

```sh
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows (PowerShell):**

```sh
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Install dependencies

From the rotki repo root:

```sh
uv sync --locked --group dev --group lint
```

This creates a `.venv` and installs the backend, dev, and lint dependency groups.

### Verify the backend

Start the backend once to confirm it runs:

```sh
uv run python -m rotkehlchen
```

You should see:

```
rotki REST API server is running at: 127.0.0.1:5042
```

Stop it with `Ctrl+C` — we'll run everything together once the frontend is set up.

### OS-specific notes

::: tabs

== macOS

Install [Homebrew](https://brew.sh/) first if you don't have it. Homebrew is used as a bootstrap for Python 3.11 and other toolchain dependencies.

== Windows

You don't need to install Python yourself: `uv` downloads the version rotki uses. You do need a native toolchain and a few tools that Linux and macOS ship with. [Windows Build Machine](/contribution-guides/windows-build-machine) walks through a complete setup; in short:

1. Install the Visual Studio **Build Tools** (2026, or 2022) with only the MSVC x64 build tools and a Windows 11 SDK. The full Visual Studio IDE and the whole **Desktop development with C++** workload are not needed. See [Install the tools](/contribution-guides/windows-build-machine#install-the-tools) for the one-line `winget` command.
2. Install [Strawberry Perl](https://strawberryperl.com/) (`winget install --id StrawberryPerl.StrawberryPerl -e`). Building SQLCipher's bundled OpenSSL needs it, and the Perl that comes with Git fails on it.
3. Clone into a short path such as `C:\dev\rotki`. Enabling long paths in Windows is not enough on its own, because parts of the toolchain ignore it.
4. Before the [frontend setup](#frontend-setup), point node-gyp at uv's Python, or `pnpm install` fails with `gyp ERR! find Python` while rebuilding Electron's native modules:

   ```powershell
   [Environment]::SetEnvironmentVariable('PYTHON', (uv python find --system 3.14t), 'User')
   ```

   Run it outside the rotki directory and open a new terminal afterwards.

== Linux

No extra steps — `uv sync` handles everything.

:::

## Frontend setup

The frontend lives under `frontend/` and uses pnpm.

### Installing pnpm

The repo uses [corepack](https://nodejs.org/api/corepack.html) to manage pnpm. Enable it and corepack will automatically use the version pinned in `frontend/package.json` under `packageManager`:

```sh
corepack enable pnpm
pnpm --version
```

### Install dependencies

```sh
cd frontend
pnpm install --frozen-lockfile
```

### Run rotki in development mode

From the `frontend/` directory:

```sh
pnpm run dev
```

This starts the Electron app together with the backend, the Colibri service (if Cargo is available), and the frontend dev server. If `VITE_BACKEND_URL` is set in `frontend/app/.env.development.local`, the [development proxy](/contribution-guides/working-with-frontend#development-proxy) starts as well.

For browser-only development (no Electron), use:

```sh
pnpm run dev:web
```

See [Working with the Frontend](/contribution-guides/working-with-frontend) for environment variables, feature flags, and proxy configuration.

## Packaging

To build a distributable package for your platform:

```sh
# Install packaging dependencies
uv sync --locked --group packaging

# Run the packaging script (works on all platforms)
uv run python ./package.py --build full
```

## Nix

If you use [Nix](https://nixos.org/download), create a `flake.nix` at the repo root with the following:

```nix
{
  description = "rotki project with uv-managed virtualenv";

  inputs = {
    nixpkgs.url          = "github:NixOS/nixpkgs/nixos-24.05";
    nixpkgs-unstable.url = "github:NixOS/nixpkgs/nixpkgs-unstable";
    flake-utils.url      = "github:numtide/flake-utils";
  };

  outputs = { self, nixpkgs, flake-utils, ... }:
    flake-utils.lib.eachDefaultSystem (system:
      let
        pkgs = nixpkgs.legacyPackages.${system};

        python311         = pkgs.python311;
        nodejsWithPython  = pkgs.nodejs.override { python3 = python311; };
        nodePackages      = pkgs.nodePackages.override { nodejs = nodejsWithPython; };
        pnpmWithPython311 = nodePackages.pnpm;

        devShell = pkgs.mkShell {
          name = "rotki-dev";
          buildInputs = [
            pkgs.gcc
            pkgs.stdenv.cc.cc.lib
            pkgs.bash
            pkgs.git
            pkgs.lzma
            pnpmWithPython311
            python311
            pkgs.uv
          ];

          shellHook = ''
            uv sync
            cd frontend
            pnpm install
            cd ..
          '';
        };
      in { inherit devShell; });
}
```

Then enter the development environment with:

```sh
nix develop
cd frontend
pnpm run dev:web
```

## Building a Docker image

To build a Docker image from source using the repo's `Dockerfile`:

```sh
docker build \
    --build-arg ROTKI_VERSION=1.44.0 \
    --build-arg REVISION="$(git rev-parse HEAD)" \
    -t rotki .
```

`ROTKI_VERSION` is not optional. It becomes the backend package's fallback version, and without it the build fails late, during the PyInstaller step, with `InvalidVersion: ''`. Use the version you are building, or any valid version string if you only want an image to test with. `REVISION` is only reported by the running image and can be left out.

### Debugging a container you built

The runtime image is distroless. It has no shell, no package manager and no coreutils, so the usual moves do not work:

```sh
docker exec rotki sh
# OCI runtime exec failed: exec failed: unable to start container process:
# exec: "sh": executable file not found in $PATH
```

`ls`, `cat` and friends fail the same way. What does work:

- `docker exec rotki /opt/rotki/starling ctl status` for the state of the supervised processes.
- `docker top rotki` for the process list.
- Reading the data and log volumes from the host side of the bind mount rather than from inside the container.

If you genuinely need a shell in there, build yourself a debug image. There is no published `:debug` tag, deliberately, so layer one on top of the image you just built:

```dockerfile
FROM rotki:latest
COPY --from=busybox:1.37-uclibc /bin/busybox /bin/busybox
```

```sh
docker build -t rotki:debug -f Dockerfile.debug .
docker exec -it rotki /bin/busybox sh
```

Inside that shell the applets are not on `PATH` as separate commands, so call them through busybox: `busybox ls /opt/rotki`, `busybox cat /logs/rotkehlchen.log`. Keep this for local debugging; do not run a busybox-carrying image in production, since it hands anything that gets in the shell the image was built without.

## Troubleshooting

### Blank screen when running the dev server

If you get a blank screen on Electron when starting the dev server, check the console for a syntax-error message:

![Syntax Error](/images/requirement-and-installation/build-from-source/troubleshooting_syntax_error.webp)

If you see one, go to `Help → Clear Cache`, then `View → Force Reload`. If the issue persists, follow the frontend [troubleshooting steps](/contribution-guides/vue-typescript#troubleshooting).

### Windows build tool errors

If `uv sync` or a cargo build fails on Windows with errors like `Microsoft Visual C++ 14.0 is required` or `link.exe not found`, the Visual Studio Build Tools are missing the MSVC x64 build tools or the Windows SDK. Check what is installed and add the missing components as described in [Install the tools](/contribution-guides/windows-build-machine#install-the-tools).

If `pnpm install` fails with `gyp ERR! find Python` or `node-gyp failed to rebuild`, set the `PYTHON` variable as described in the [Windows notes](#os-specific-notes) above.
