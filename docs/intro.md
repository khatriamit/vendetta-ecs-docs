---
sidebar_position: 1
---

# Vendetta ECS

Let's discover **Vendetta in less than 5 minutes**.

## Getting Started

Get started by **following the docs**.

Or **get into the game immediately** with **[vendettagame.xyz](https://vendettagame.xyz)**.

### What you'll need

#### 1. Node environment
- [Node.js](https://nodejs.org/en/download/) version 22.0 or above:
  - When installing Node.js, you are recommended to check all checkboxes related to dependencies.

#### 2. Move Environment
- Install binary [Sui](https://docs.sui.io/guides/developer/getting-started/sui-install#quick-install/) version 1.60 or above:
- [Upgrade Sui](https://docs.sui.io/guides/developer/getting-started/install-binaries#upgrade-from-cargo)

#### 3. Verify Sui version
```bash
sui --version
```

#### 4. Sui configuration
After installing the Sui CLI, you need to configure the client environments. Run the following commands to add different network environments:

```bash
sui client new-env --alias localnet --rpc http://127.0.0.1:9000
sui client new-env --alias devnet --rpc https://fullnode.devnet.sui.io:443/
sui client new-env --alias testnet --rpc https://fullnode.testnet.sui.io:443/
sui client new-env --alias mainnet --rpc https://fullnode.mainnet.sui.io:443/
```
