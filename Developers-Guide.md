# Developers' Guide

This guide covers building go-virbicoin from source, managing dependencies and
running the test suite. It is intended for contributors and integrators working
on the client itself.

## Prerequisites

- **Go** 1.24 or later
- A **C compiler** (CGO is required for secp256k1, leveldb, etc.)
- `make`

## Building

```shell
# Build the gvbc client into ./build/bin/gvbc
make gvbc

# Build the full suite of tools (gvbc, bootnode, clef, evm, abigen, ...)
make all
```

The resulting binaries are standalone and can be copied elsewhere on your
`PATH`.

## Running the tests

```shell
# Run the entire test suite
go test ./...

# Run the tests for a single package
go test ./core/...

# Vet a package
go vet ./rpc/...
```

## Linting

```shell
make lint
```

## Project layout

| Directory | Contents |
| --- | --- |
| `cmd/` | Command-line entry points (`cmd/gvbc` is the node binary) |
| `core/` | Block processing, state, EVM and transaction pool |
| `consensus/` | Consensus engines (`ethash`, `clique`) |
| `eth/`, `les/` | Full and light protocol implementations |
| `p2p/` | Peer-to-peer networking and discovery |
| `params/` | Network parameters, version and bootnode list |
| `rpc/` | JSON-RPC server |
| `accounts/` | Account management, keystore and hardware wallets |

## Contribution workflow

- Fork the repository and create a topic branch.
- Pull requests should be opened against the `main` branch.
- Commit messages should be written in English and prefixed with the package(s)
  they modify, e.g. `eth, rpc: make trace configs optional`.
- Code must be `gofmt`-formatted and pass `make lint`.

See [CONTRIBUTING.md](https://github.com/virbicoin/go-virbicoin/blob/main/.github/CONTRIBUTING.md)
for the full contribution guidelines.

## See also

- [Installing Gvbc](https://github.com/virbicoin/go-virbicoin/wiki/Installing-Gvbc)
- [Native Bindings](https://github.com/virbicoin/go-virbicoin/wiki/Native-Bindings)
