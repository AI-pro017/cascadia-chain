<!--
parent:
  order: false
-->

# Cascadia Chain (Evmos v9 base)

This repo holds the Evmos v9.1 codebase that the Cascadia chain was built from. It's kept as a clean reference point next to [cascadia-evm-chain](https://github.com/AI-pro017/cascadia-evm-chain), which has the Cascadia specific changes like the CC token, the `cascadia` address prefix and the fee sharing module.

Evmos is a Proof of Stake blockchain built with the Cosmos SDK that runs Ethereum smart contracts. Ethereum tools like MetaMask, Hardhat and ethers work with it out of the box, and it connects to other Cosmos chains over IBC.

## What's in this version

- The node binary `evmosd`, with addresses starting with `evmos` and the `aevmos` denom (18 decimals)
- Evmos modules for claims, epochs, ERC20 token conversion, incentives, inflation, recovery, revenue sharing and vesting
- Upgrade handlers from v7 through v9.1

## Requirements

- Go 1.18 or newer
- make and git
- jq, for the local node script

## Building

```bash
git clone https://github.com/AI-pro017/cascadia-chain.git
cd cascadia-chain
make install
```

This installs `evmosd` into your `$GOPATH/bin`. `make build` puts it in `./build/` instead.

## Running a local node

```bash
./init.sh
```

The script resets `~/.evmosd`, creates a single validator chain with the ID `evmos_9000-1` and a funded test key, and starts the node with the Ethereum JSON-RPC on `http://localhost:8545`. There's an `init.bat` for Windows too.

## Tests

```bash
make test-unit
```

## License

LGPL-3.0, same as Evmos. See [LICENSE](LICENSE). Evmos is built by the Evmos core team.
