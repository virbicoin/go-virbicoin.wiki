# JSON-RPC Server

As a developer you will usually want to interact with a Gvbc node from your own
programs rather than through the console. Gvbc exposes a JSON-RPC API over three
transports: IPC, HTTP and WebSocket.

For the specification of individual JSON-RPC methods (`eth_*`, `net_*`,
`web3_*`), see the protocol reference on the VirBiCoin website:
https://virbicoin.com/docs/json-rpc

## Transports

| Transport | Default state | Notes |
| --- | --- | --- |
| IPC | Enabled | Exposes all APIs. Socket at `<datadir>/gvbc.ipc` (named pipe on Windows). |
| HTTP | Disabled | Enable with `--http`. Exposes a configurable subset of APIs. |
| WebSocket | Disabled | Enable with `--ws`. Exposes a configurable subset of APIs. |

## Enabling HTTP-RPC

```shell
gvbc --http --http.addr 127.0.0.1 --http.port 8329 --http.api eth,net,web3 console
```

| Flag | Description | Default |
| --- | --- | --- |
| `--http` | Enable the HTTP-RPC server | disabled |
| `--http.addr` | Listening interface | `localhost` |
| `--http.port` | Listening port | `8329` |
| `--http.api` | Comma-separated API modules | `eth,net,web3` |
| `--http.corsdomain` | Accepted cross-origin domains (browser enforced) | — |

## Enabling WS-RPC

```shell
gvbc --ws --ws.addr 127.0.0.1 --ws.port 8330 --ws.api eth,net,web3 console
```

| Flag | Description | Default |
| --- | --- | --- |
| `--ws` | Enable the WS-RPC server | disabled |
| `--ws.addr` | Listening interface | `localhost` |
| `--ws.port` | Listening port | `8330` |
| `--ws.api` | Comma-separated API modules | `eth,net,web3` |
| `--ws.origins` | Accepted origins | — |

## Example request

```shell
curl -X POST -H "Content-Type: application/json" \
  --data '{"jsonrpc":"2.0","method":"eth_blockNumber","params":[],"id":1}' \
  http://127.0.0.1:8329
```

## Security

> **Warning:** Anyone who can reach an exposed HTTP/WS endpoint can call every
> API enabled on it. Never expose `personal`, `admin`, `debug` or `miner` to an
> untrusted network. Bind to `localhost` whenever possible and place a node
> behind a reverse proxy with authentication if remote access is required.

## See also

- [Command-Line Options](https://github.com/virbicoin/go-virbicoin/wiki/Command-Line-Options)
- [Native Bindings](https://github.com/virbicoin/go-virbicoin/wiki/Native-Bindings)
