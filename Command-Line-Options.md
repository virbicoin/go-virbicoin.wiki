# Command-Line Options

Gvbc is configured primarily through command-line flags. This page lists the
options most commonly used when running a VirBiCoin node. For the full,
authoritative list run:

```shell
gvbc --help
```

Flags can also be supplied through a configuration file (see
[Configuration](#configuration) below).

## Networking

| Flag | Description | Default |
| --- | --- | --- |
| `--networkid <id>` | Explicitly set the network id | `329` (VirBiCoin mainnet) |
| `--port <port>` | devp2p listening port | `28329` |
| `--bootnodes <enodes>` | Comma-separated `enode://` URLs for P2P discovery bootstrapping | built-in mainnet bootnodes |
| `--nat <method>` | NAT port-mapping mechanism (`any`, `none`, `upnp`, `pmp`, `extip:<IP>`) | `any` |
| `--maxpeers <n>` | Maximum number of network peers | `50` |

## Data directory and accounts

| Flag | Description | Default |
| --- | --- | --- |
| `--datadir <path>` | Data directory for the databases and keystore | `~/.virbicoin` |
| `--keystore <path>` | Directory for the keystore | `<datadir>/keystore` |
| `--unlock <address>` | Comma-separated list of accounts to unlock | — |

## HTTP / WebSocket / IPC RPC

| Flag | Description | Default |
| --- | --- | --- |
| `--http` | Enable the HTTP-RPC server | disabled |
| `--http.addr <interface>` | HTTP-RPC listening interface | `localhost` |
| `--http.port <port>` | HTTP-RPC listening port | `8329` |
| `--http.api <modules>` | APIs offered over HTTP-RPC | `eth,net,web3` |
| `--ws` | Enable the WS-RPC server | disabled |
| `--ws.port <port>` | WS-RPC listening port | `8330` |
| `--ipcdisable` | Disable the IPC-RPC server | — |

> **Security note:** Only expose HTTP/WS interfaces on trusted networks. See
> [JSON-RPC Server](https://github.com/virbicoin/go-virbicoin/wiki/JSON-RPC-Server)
> for details.

## Mining

| Flag | Description | Default |
| --- | --- | --- |
| `--mine` | Enable mining | disabled |
| `--miner.threads <n>` | Number of CPU threads used for mining | `1` |
| `--miner.etherbase <address>` | Account to credit mining rewards to | first account |

## Sync and performance

| Flag | Description | Default |
| --- | --- | --- |
| `--syncmode <mode>` | Blockchain sync mode (`fast`, `full`, `light`) | `fast` |
| `--cache <MB>` | Megabytes of memory allocated to internal caching | `1024` |

## Configuration

Instead of passing many flags, you can use a TOML configuration file:

```shell
# Export your current configuration
gvbc --your-favourite-flags dumpconfig > config.toml

# Run using the configuration file
gvbc --config config.toml
```

## See also

- [JavaScript Console](https://github.com/virbicoin/go-virbicoin/wiki/JavaScript-Console)
- [JSON-RPC Server](https://github.com/virbicoin/go-virbicoin/wiki/JSON-RPC-Server)
