# JavaScript Console

Gvbc ships with a built-in interactive JavaScript console through which you can
invoke the runtime APIs of a running node, manage accounts, inspect the chain
and send transactions.

## Starting the console

Start a node and attach a console in a single command:

```shell
gvbc console
```

This boots Gvbc (by default in fast-sync mode) and opens an interactive prompt
once the node is up.

## Attaching to a running node

If a node is already running you can attach a console to it over IPC, HTTP or
WebSocket without starting a second node:

```shell
# Attach over the default IPC endpoint (<datadir>/gvbc.ipc)
gvbc attach

# Attach to a specific IPC path
gvbc attach ~/.virbicoin/gvbc.ipc

# Attach over HTTP
gvbc attach http://127.0.0.1:8329
```

## Available objects

The console exposes the standard `web3` object together with Gvbc's management
modules. Commonly used namespaces include:

| Object | Purpose |
| --- | --- |
| `eth` | Chain state, accounts, balances and transactions |
| `net` | Network/peer information |
| `web3` | Utility helpers (unit conversion, hashing, etc.) |
| `admin` | Node administration (peers, node info) |
| `miner` | Start/stop mining and configure the miner |
| `txpool` | Inspect the pending/queued transaction pool |
| `personal` | Account creation and unlocking |

## Examples

```javascript
// Current block number
eth.blockNumber

// Balance of an account, in VBC
web3.fromWei(eth.getBalance(eth.accounts[0]), "ether")

// Create a new account
personal.newAccount()

// Connected peer count
net.peerCount

// Start mining on 1 thread
miner.start(1)
```

Exit the console with `exit` or Ctrl-D.

## See also

- [Command-Line Options](https://github.com/virbicoin/go-virbicoin/wiki/Command-Line-Options)
- [JSON-RPC Server](https://github.com/virbicoin/go-virbicoin/wiki/JSON-RPC-Server)
