<div align="center">

# Amit Kumar

**Smart Contract Engineer · DeFi & RWA Protocols**                          
                           
India (IST) · Open to Remote      

[Portfolio](https://nex-tech-architect-portfolio.vercel.app/) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/nextech-amit) &nbsp;·&nbsp; [nextech.amit@gmail.com](mailto:nextech.amit@gmail.com)
  
</div>

---

I build and ship end-to-end DeFi and RWA protocols on **EVM Network**, covering security design, smart contracts, automated testing, deployment, and the web interface on top.

Most crypto exploits happen when security is added at the end. My focus is designing contracts so common attacks cannot happen in the first place, whether that means enforcing compliance rules directly inside a token or making flash-loan governance attacks impossible by timing.

---

## Selected Protocols

### Nexus RWA Protocol &nbsp;·&nbsp; [Live](https://nexus-rwa-protocol.vercel.app/) / [Code](https://github.com/NexTechArchitect/Nexus-RWA-Protocol)
A regulated asset tokenization system built for issuing treasury bills or bonds on-chain. KYC expiry, sanction checks, investor tiers, and supply limits run directly inside the token transfer logic, so restricted transfers are blocked automatically with no external server to bypass. Includes automated yield distribution and a 15% drawdown circuit breaker on the price oracle.  
`Solidity 0.8.24` · `ERC-3643 (RWA)` · `Chainlink Automation & Price Feeds` · `EVM Mainnet`

### On-Chain Automation Protocol &nbsp;·&nbsp; [Live](https://on-chain-automation-protocol.vercel.app/) / [Code](https://github.com/NexTechArchitect/OnChain-Automation-Protocol)
A decentralized keeper network where smart contracts can register time-sensitive jobs like liquidations or reward payouts. Operators stake ETH to run jobs and earn fees; faulty execution triggers automatic slashing, and three slashes permanently ban the operator with no admin needed. Each external call is isolated so one failing job cannot block the rest of the queue.  
`Solidity 0.8.24` · `ETH Bonding & Slashing` · `Pull-Payment Escrow` · `EVM Mainnet`

### Sentinel Insurance Protocol &nbsp;·&nbsp; [Live](https://sentinel-insurance-protocol.vercel.app/) / [Code](https://github.com/NexTechArchitect/Sentinel-Insurance-Protocol)
A DeFi coverage vault where user USDC deposits earn yield through Aave V3 while waiting for claims. Claims are decided over a 7-day voting window using previous-block snapshots, so borrowed flash-loan tokens cannot sway the outcome. Every policy is minted as an NFT whose visual status is generated directly from smart contract storage.  
`Solidity 0.8.24` · `ERC-4626` · `Aave V3` · `On-Chain SVG NFT` · `EVM Mainnet`

### Nexus Perpetuals DEX &nbsp;·&nbsp; [Live](https://nexus-protocol-os.vercel.app/) / [Code](https://github.com/NexTechArchitect/Nexus-Protocol)
An on-chain 50x leverage perpetuals exchange handling pricing, trade execution, liquidations, and settlement. Traders pay zero gas through a custom paymaster, and cross-chain margin runs via Chainlink CCIP with replay protection. Vault solvency is verified continuously through randomized fuzz testing.  
`Solidity 0.8.24` · `ERC-4337 (AA)` · `Chainlink CCIP` · `Foundry Fuzz Testing` · `EVM Mainnet`

### Sentinel DAO &nbsp;·&nbsp; [Live](https://sentinel-dao-brown.vercel.app/) / [Code](https://github.com/NexTechArchitect/Web3-FullStack-Sentinal-DAO)
An attack-resistant governance system with a 48-hour delay before approved proposals execute. If a hostile proposal passes, minority holders can exit and withdraw their fair share of the treasury before the change takes effect. Idle treasury funds automatically earn yield in Aave V3.  
`Solidity 0.8.24` · `OpenZeppelin Governor` · `Aave V3` · `ERC-4337` · `EVM Mainnet`

### Nexus Perpetuals v2 (Polkadot) &nbsp;·&nbsp; [Live](https://nexus-protocol-v2.vercel.app/) / [Code](https://github.com/NexTechArchitect/nexus-protocol-v2)
The same perpetuals execution and solvency engine ported and deployed on Polkadot Hub for the Polkadot Solidity Hackathon 2026.  
`Solidity 0.8.24` · `Polkadot Hub` · `EVM`

---

## Technical Stack

| Area | Tools & Standards |
| :--- | :--- |
| **Languages** | Solidity 0.8.24, Yul, EVM Assembly, TypeScript, JavaScript |
| **Standards** | ERC-20, ERC-721, ERC-1155, ERC-4626 (Vaults), ERC-3643 (RWA), ERC-4337 (Account Abstraction), ERC-5484 (Soulbound), EIP-712, ERC-1967 (UUPS) |
| **Testing & Security** | Threat Modeling, Foundry (Unit, Fuzz, Invariant Testing), Slither, Echidna, OpenZeppelin v5 |
| **Protocols & Infra** | EVM Mainnet, Chainlink (Price Feeds, Automation, CCIP, VRF), Aave V3, Polkadot Hub, IPFS |
| **Frontend** | Next.js, React, Wagmi v2, Viem, RainbowKit, TanStack Query, Tailwind CSS |

---

## How I Approach Security

- **Close attacks by design:** Governance contracts read voting power from the previous block, so tokens borrowed for a single transaction carry zero voting weight.
- **Keep rules inside the contract:** Off-chain checks can go offline or be bypassed. Running compliance inside the token transfer hook guarantees the rule always holds.
- **Stress-test accounting before shipping:** Automated fuzz suites simulate thousands of random deposits, trades, and liquidations to verify vault balances never break.
- **Fail safely, never silently:** If asset values drop more than 15% in 24 hours, the price oracle pauses automatically until a human guardian reviews and resets it.

---
   
<div align="center">

Open to remote **Smart Contract Engineer**, **Protocol Architect**, and **Web3 Security** roles.  
[Portfolio](https://nex-tech-architect-portfolio.vercel.app/) &nbsp;·&nbsp; [LinkedIn](https://linkedin.com/in/nextech-amit) &nbsp;·&nbsp; [nextech.amit@gmail.com](mailto:nextech.amit@gmail.com)

</div>
