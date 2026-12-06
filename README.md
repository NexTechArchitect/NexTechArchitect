# Amit Kumar

**Smart Contract Engineer | DeFi & RWA Protocol Architecture**  
India (IST) · Open to Remote

[Portfolio](https://nex-tech-architect-portfolio.vercel.app/) · [LinkedIn](https://linkedin.com/in/nextech-amit) · [nextech.amit@gmail.com](mailto:nextech.amit@gmail.com)

---

I design, test, and ship full-stack DeFi and RWA protocols end to end: threat model, Solidity/Yul architecture, stateful Foundry invariant suites, EVM Mainnet deployment, and the Next.js/Wagmi interface on top.

Six multi-contract protocols shipped to EVM Mainnet with zero critical or high-severity Slither findings, and 20% to 35% gas reductions via packed storage layouts and inline Yul assembly.

My focus is the security-critical layer. Instead of bolting on runtime guards after an incident, I structure state transitions, accounting invariants, and token transfer hooks so entire attack classes cannot execute.

---

## Production Protocols

| Protocol | Core Architecture & Security Guarantees | Stack | Links |
| :--- | :--- | :--- | :--- |
| **Nexus RWA Protocol** | Six-contract institutional RWA system enforcing KYC expiry, hardcoded OFAC sanctions, accreditation tiers, and per-asset supply caps inside the ERC-20 `_update()` hook. Includes a 15% 24h NAV drawdown circuit breaker with manual guardian reset and constant-gas Merkle yield distribution. | Solidity 0.8.24, ERC-3643 (RWA), Chainlink Automation & Price Feeds | [Live](https://nexus-rwa-protocol.vercel.app/) · [Code](https://github.com/NexTechArchitect/Nexus-RWA-Protocol) |
| **On-Chain Automation Protocol** | Permissionless keeper network where ETH-bonded operators compete to execute registered jobs. Faulty runs trigger automatic slashing, with autonomous permanent jailing after 3 slashes. Fault-isolated `try/catch` router and `O(1)` swap-and-pop active job queue. | Solidity 0.8.24, Pull-Payment Escrow, ETH Slashing | [Live](https://on-chain-automation-protocol.vercel.app/) · [Code](https://github.com/NexTechArchitect/OnChain-Automation-Protocol) |
| **Sentinel Insurance Protocol** | ERC-4626 underwriting vault routing idle USDC into Aave V3 for continuous LP yield. Claims settle through a 7-day governance window using prior-block snapshot voting to eliminate flash-loan capture. Policies mint as live on-chain SVG NFTs directly from storage. | Solidity 0.8.24, ERC-4626, Aave V3, On-Chain SVG | [Live](https://sentinel-insurance-protocol.vercel.app/) · [Code](https://github.com/NexTechArchitect/Sentinel-Insurance-Protocol) |
| **Nexus Perpetuals DEX** | Fully on-chain 50x leverage perpetuals engine covering pricing, execution, liquidations, and settlement. Custom ERC-4337 paymaster sponsors trader gas; Chainlink CCIP handles cross-chain margin with per-trader nonces. Vault solvency is proven via stateful fuzz invariants. | Solidity 0.8.24, ERC-4337 (AA), Chainlink CCIP, Foundry Fuzz | [Live](https://nexus-protocol-os.vercel.app/) · [Code](https://github.com/NexTechArchitect/Nexus-Protocol) |
| **Sentinel DAO** | Attack-resistant modular governance with a 48-hour TimelockController, minority RageQuit treasury exits, prior-block snapshot voting (zero weight for flash-borrowed tokens), and automated Aave V3 idle treasury yield. | Solidity 0.8.24, OpenZeppelin Governor, Aave V3, ERC-4337 | [Live](https://sentinel-dao-brown.vercel.app/) · [Code](https://github.com/NexTechArchitect/Web3-FullStack-Sentinal-DAO) |
| **Nexus Perpetuals v2 (Polkadot)** | Full perpetuals execution and vault solvency engine ported and deployed on Polkadot Hub for the Polkadot Solidity Hackathon 2026. | Solidity 0.8.24, Polkadot Hub, EVM | [Live](https://nexus-protocol-v2.vercel.app/) · [Code](https://github.com/NexTechArchitect/nexus-protocol-v2) |

---

## Technical Stack

| Layer | Technologies & Standards |
| :--- | :--- |
| **Languages** | Solidity 0.8.24, Yul, EVM Assembly, TypeScript, JavaScript |
| **Standards Shipped** | ERC-20, ERC-721, ERC-1155, ERC-4626 (Vaults), **ERC-3643 (RWA)**, ERC-4337 (Account Abstraction), ERC-5484 (Soulbound), EIP-712, ERC-1967 (UUPS Proxies) |
| **Security & Verification** | Threat Modeling, Foundry (Unit, Fuzz, Stateful Invariant Testing), Slither, Echidna, CEI Pattern, ReentrancyGuard, SafeERC20 |
| **Protocols & Infra** | Chainlink (Price Feeds, Automation, CCIP, VRF), Aave V3, OpenZeppelin v5, EVM Mainnet, Ethereum Sepolia, Polkadot Hub, Anvil, IPFS |
| **Frontend & Indexing** | Next.js 14/15, React, Wagmi v2, Viem, RainbowKit, TanStack Query v5, Tailwind CSS |

---

## Engineering Principles

**1. Close attack vectors structurally, not with patches.**  
Sentinel DAO and Sentinel Insurance read voting weight from prior-block snapshots. A flash loan borrowed and repaid in a single transaction carries zero voting power by construction.

**2. Enforce compliance inside the token transfer hook.**  
Off-chain approval gates can be bypassed or taken offline. Running KYC expiry, OFAC sanctions, and supply-cap rules directly inside ERC-20 `_update()` makes non-compliant transfers impossible at the EVM level.

**3. Treat vault solvency as a fuzz-proven invariant.**  
Every core accounting engine runs stateful Foundry invariant suites throwing randomized deposit, trade, yield, and liquidation sequences at storage state before deployment. If accounting drifts by a single wei, the suite fails.

**4. Never let automation fail silently.**  
Nexus RWA's NAV oracle trips an autonomous circuit breaker on any 15% drawdown within 24 hours and requires a manual guardian reset so automated jobs cannot resume blindly during a market crash.

---

**Available for:** Remote Smart Contract Engineer, DeFi/RWA Protocol Architect, and Smart Contract Security roles.
