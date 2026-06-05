# Installing Gvbc

`gvbc` is the command-line client for the VirBiCoin network. This page explains
how to install it from a pre-built release or by building from source on the
major operating systems.

It is important to run a recent version of `gvbc`: every release includes
bugfixes and improvements over previous versions. Stable releases are
recommended for most users because they have been fully tested. A list of
releases is available on the
[releases page](https://github.com/virbicoin/go-virbicoin/releases).

## Prerequisites

Building from source requires:

- **Go** 1.24 or newer ([download](https://go.dev/dl/)).
- A **C compiler** (CGO is used by `secp256k1`, `leveldb` and others) — `gcc`
  or `clang` on Linux/Mac, MinGW on Windows.
- **git**.

## Pre-built releases (recommended)

Pre-built archives are published for Linux, macOS and Windows
(`amd64`, `arm64` and `386` where applicable) on the
[releases page](https://github.com/virbicoin/go-virbicoin/releases/latest).

1. Download the archive that matches your operating system and CPU
   architecture.
2. Extract it. Each archive contains a single self-contained `gvbc` binary
   (`gvbc.exe` on Windows).
3. Move the binary somewhere on your `PATH` (e.g. `/usr/local/bin` on
   Linux/Mac), then verify the installation:

```shell
gvbc version
```

To update, download the newer release and replace the existing binary.

## Build from source

### Linux and macOS

Clone the repository and run `make gvbc`. This configures everything for a
build and cleans up afterwards.

```shell
git clone https://github.com/virbicoin/go-virbicoin.git
cd go-virbicoin
make gvbc
```

This creates a `gvbc` executable in `build/bin/`. The binary is standalone and
can be moved and run from any directory.

To update an existing source installation, stop the node, then pull the latest
changes and rebuild:

```shell
cd go-virbicoin
git pull
make gvbc
```

To build a specific stable release, check it out before building — for example:

```shell
git checkout v1.9.38
make gvbc
```

All developer tools (`clef`, `devp2p`, `abigen`, `bootnode`, `evm` and
`rlpdump`) can be built at once with `make all`.

### Windows

Install the build tools with the [Chocolatey](https://chocolatey.org/) package
manager. In an Administrator command prompt:

```shell
choco install git
choco install golang
choco install mingw
```

Open a new command prompt so the updated `PATH` takes effect, then clone and
build. `go-virbicoin` uses Go modules, so it does not need to live inside a
`GOPATH` workspace:

```shell
git clone https://github.com/virbicoin/go-virbicoin.git
cd go-virbicoin
go run build/ci.go install ./cmd/gvbc
```

The resulting `gvbc.exe` is placed in `build\bin\`.

### FreeBSD

Install Go and clone the repository:

```shell
pkg install go
git clone https://github.com/virbicoin/go-virbicoin.git
cd go-virbicoin
make gvbc
```

If a packaged Go toolchain ships an older default compiler, you can force
`clang` instead:

```shell
CC=clang make gvbc
```

Start the node with:

```shell
build/bin/gvbc
```

## Docker

Build a container image directly from the repository:

```shell
git clone https://github.com/virbicoin/go-virbicoin.git
cd go-virbicoin
docker build -t go-virbicoin .
```

Run a node, exposing the HTTP-RPC (`8329`), WS-RPC (`8330`) and P2P (`28329`)
ports and persisting the data directory on the host:

```shell
docker run -d --name gvbc-node \
  -p 8329:8329 -p 8330:8330 -p 28329:28329 \
  -v gvbc-data:/root/.virbicoin \
  go-virbicoin
```

## Verify the installation

After installing, confirm `gvbc` runs and reports the expected version:

```shell
gvbc version
```

Then start a node:

```shell
gvbc
```

## Next steps

- [Command-Line Options](https://github.com/virbicoin/go-virbicoin/wiki/Command-Line-Options)
- [JavaScript Console](https://github.com/virbicoin/go-virbicoin/wiki/JavaScript-Console)
- [JSON-RPC Server](https://github.com/virbicoin/go-virbicoin/wiki/JSON-RPC-Server)
