# 🏗 Scaffold-ETH 2

<h4 align="center">
  <a href="https://docs.scaffoldeth.io">Documentation</a> |
  <a href="https://scaffoldeth.io">Website</a>
</h4>

🧪 An open-source, up-to-date toolkit for building decentralized applications (dapps) on the Ethereum blockchain. It's designed to make it easier for developers to create and deploy smart contracts and build user interfaces that interact with those contracts.

> [!NOTE]
> 🤖 Scaffold-ETH 2 is AI-ready! It has everything agents need to build on Ethereum. Check `.agents/`, `.claude/`, `.opencode` or `.cursor/` for more info.

⚙️ Built using NextJS, RainbowKit, Hardhat, Wagmi, Viem, and Typescript.

- ✅ **Contract Hot Reload**: Your frontend auto-adapts to your smart contract as you edit it.
- 🪝 **[Custom hooks](https://docs.scaffoldeth.io/hooks/)**: Collection of React hooks wrapper around [wagmi](https://wagmi.sh/) to simplify interactions with smart contracts with typescript autocompletion.
- 🧱 [**Components**](https://docs.scaffoldeth.io/components/): Collection of common web3 components to quickly build your frontend.
- 🔥 **Burner Wallet & Local Faucet**: Quickly test your application with a burner wallet and local faucet.
- 🔐 **Integration with Wallet Providers**: Connect to different wallet providers and interact with the Ethereum network.

![Debug Contracts tab](https://github.com/scaffold-eth/scaffold-eth-2/assets/55535804/b237af0c-5027-4849-a5c1-2e31495cccb1)

## Requirements

Before you begin, you need to install the following tools:

- [Node (>= v20.18.3)](https://nodejs.org/en/download/)
- Yarn ([v1](https://classic.yarnpkg.com/en/docs/install/) or [v2+](https://yarnpkg.com/getting-started/install))
- [Git](https://git-scm.com/downloads)

## Quickstart

To get started with Scaffold-ETH 2, follow the steps below:

1. Install dependencies if it was skipped in CLI:

```
cd my-dapp-example
yarn install
```

2. Run a local network in the first terminal:

```
yarn chain
```

This command starts a local Ethereum network using Hardhat. The network runs on your local machine and can be used for testing and development. You can customize the network configuration in `packages/hardhat/hardhat.config.ts`.

3. On a second terminal, deploy the test contract:

```
yarn deploy
```

This command deploys a test smart contract to the local network. The contract is located in `packages/hardhat/contracts` and can be modified to suit your needs. The `yarn deploy` command uses the deploy script located in `packages/hardhat/deploy` to deploy the contract to the network. You can also customize the deploy script.

4. On a third terminal, start your NextJS app:

```
yarn start
```

Visit your app on: `http://localhost:3000`. You can interact with your smart contract using the `Debug Contracts` page. You can tweak the app config in `packages/nextjs/scaffold.config.ts`.

Run smart contract test with `yarn hardhat:test`

- Edit your smart contracts in `packages/hardhat/contracts`
- Edit your frontend homepage at `packages/nextjs/app/page.tsx`. For guidance on [routing](https://nextjs.org/docs/app/building-your-application/routing/defining-routes) and configuring [pages/layouts](https://nextjs.org/docs/app/building-your-application/routing/pages-and-layouts) checkout the Next.js documentation.
- Edit your deployment scripts in `packages/hardhat/deploy`


## Documentation

Visit our [docs](https://docs.scaffoldeth.io) to learn how to start building with Scaffold-ETH 2.

To know more about its features, check out our [website](https://scaffoldeth.io).

## Contributing to Scaffold-ETH 2

We welcome contributions to Scaffold-ETH 2!

Please see [CONTRIBUTING.MD](https://github.com/scaffold-eth/scaffold-eth-2/blob/main/CONTRIBUTING.md) for more information and guidelines for contributing to Scaffold-ETH 2.


# 🛡️ Monad Shield

**Real-time Anti-money laundering monitoring and dynamic reputation system on Monad blockchain**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Built with Scaffold-ETH 2](https://img.shields.io/badge/Built%20with-Scaffold--ETH%202-blue)](https://scaffoldeth.io)
[![Solidity ^0.8.20](https://img.shields.io/badge/Solidity-^0.8.20-363636.svg)](https://soliditylang.org)

---

## 📌 Overview

Monad Shield is a decentralized application (dApp) that leverages Monad's blazing-fast 0.4s block time to provide **real-time transaction monitoring** and **dynamic reputation management** on the blockchain.

### Key Features

- 🚨 **Real-time AML Detection**: Automatically analyze transactions and flag suspicious activity
- ❄️ **Asset Freezing**: Instantly freeze high-risk accounts to prevent fund transfers
- 📊 **Batch Analysis**: Process multiple transactions simultaneously for comprehensive auditing
- 🏆 **Soul-bound Reputation**: Non-transferable NFT badges that track user behavior and achievements
- 📈 **Dynamic Scoring**: Time-weighted reputation system with decay mechanisms

---

## 🎯 Use Cases

### For Compliance Teams
- Monitor large transactions in real-time
- Automatically freeze suspicious accounts
- Generate audit trails for regulatory reporting

### For DAOs & Communities
- Issue soul-bound badges to active contributors
- Track reputation based on governance participation
- Gate access to exclusive features based on reputation scores

### For Security Researchers
- Analyze transaction patterns for suspicious behavior
- Report malicious activities and earn reputation
- Build on-chain credit history

---

## 🏗️ Architecture

### Smart Contracts

#### 1. `AMLAgent.sol`
Anti-money laundering monitoring contract with:
- 4-tier risk classification (Low/Medium/High/Critical)
- Automatic account freezing for high-risk transactions
- Batch transaction analysis
- Risk score tracking and threshold management

**Risk Thresholds:**
| Amount | Risk Level | Action |
|--------|-----------|--------|
| < 10 ETH | Low | Pass |
| 10-100 ETH | Medium | Log only |
| 100-500 ETH | High | Auto-freeze |
| > 500 ETH | Critical | Freeze + Alert |

#### 2. `ReputationBadge.sol`
Soul-bound token (SBT) reputation system with:
- Non-transferable NFT badges (ERC721)
- Dynamic reputation scoring
- Batch badge minting
- Time-based reputation decay (5% per 30 days)
- Metadata support for badge attributes

---

## 🚀 Quick Start

### Prerequisites
- Node.js >= 20.18.3
- Yarn package manager

### Installation

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/monad-shield.git
cd monad-shield

# Install dependencies
yarn install
