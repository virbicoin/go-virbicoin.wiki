# Gvbc Wiki

Welcome to the documentation for **Gvbc**, the official Go implementation of the
VirBiCoin protocol. Gvbc is the main client and entry point into the VirBiCoin
network, and is the upstream-equivalent of go-ethereum's `geth`.

## Network at a glance

| Parameter | Value |
| --- | --- |
| Chain ID / Network ID | `329` |
| Default HTTP-RPC port | `8329` |
| Default WS-RPC port | `8330` |
| Default P2P (devp2p) port | `28329` |
| Default data directory (Linux) | `~/.virbicoin` |

## Getting started

- [Installing Gvbc](https://github.com/virbicoin/go-virbicoin/wiki/Installing-Gvbc)
- [Command-Line Options](https://github.com/virbicoin/go-virbicoin/wiki/Command-Line-Options)
- [JavaScript Console](https://github.com/virbicoin/go-virbicoin/wiki/JavaScript-Console)

## Developer references

- [JSON-RPC Server](https://github.com/virbicoin/go-virbicoin/wiki/JSON-RPC-Server) — enabling and configuring the HTTP/WS/IPC APIs
- [Native Bindings](https://github.com/virbicoin/go-virbicoin/wiki/Native-Bindings) — generating type-safe Go bindings with `abigen`
- [Developers' Guide](https://github.com/virbicoin/go-virbicoin/wiki/Developers-Guide) — building, dependencies and testing

## Protocol references

Protocol-level documentation (JSON-RPC method specification, RLP encoding and
`enode` URL format) is published on the VirBiCoin website:

- https://virbicoin.com/docs

## Resources

- Source code: https://github.com/virbicoin/go-virbicoin
- Website: https://virbicoin.com
- Block explorer: https://explorer.virbicoin.com
