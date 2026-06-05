# Native Bindings (abigen)

`abigen` is a source-code generator that converts VirBiCoin smart-contract
definitions into easy-to-use, compile-time type-safe Go packages. It is built
together with the rest of the toolsuite via `make all`.

It operates on plain contract ABIs, with expanded functionality when the
contract bytecode is also available. It can also consume Solidity source files
directly.

## Building abigen

```shell
make all
# binary is produced at ./build/bin/abigen
```

## Generating a binding

### From an ABI file

```shell
abigen --abi Token.abi --pkg main --type Token --out token.go
```

### From an ABI and bytecode (enables deployment helpers)

```shell
abigen --abi Token.abi --bin Token.bin --pkg main --type Token --out token.go
```

### From a Solidity source file

```shell
abigen --sol Token.sol --pkg main --out token.go
```

## Common flags

| Flag | Description |
| --- | --- |
| `--abi <path>` | Path to the contract ABI JSON file |
| `--bin <path>` | Path to the contract bytecode (enables `Deploy*` helpers) |
| `--sol <path>` | Solidity source file to build from |
| `--pkg <name>` | Go package name for the generated file |
| `--type <name>` | Go struct name for the generated binding |
| `--out <path>` | Output file (defaults to stdout) |

## Using the binding

The generated package can be used together with `ethclient` to deploy and call
contracts against a Gvbc node:

```go
client, err := ethclient.Dial("http://127.0.0.1:8329")
if err != nil {
    log.Fatal(err)
}
token, err := NewToken(common.HexToAddress("0x..."), client)
if err != nil {
    log.Fatal(err)
}
name, err := token.Name(nil)
```

## See also

- [JSON-RPC Server](https://github.com/virbicoin/go-virbicoin/wiki/JSON-RPC-Server)
- [Developers' Guide](https://github.com/virbicoin/go-virbicoin/wiki/Developers-Guide)
