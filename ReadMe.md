<div align="center">

# Hi, I'm Agilan 👋

### DeFi Protocol Engineer · Smart Contract Security Researcher

_Protocol engineer who audits. Security researcher who ships production DeFi._

[![Portfolio](https://img.shields.io/badge/Portfolio-agilan.space-2DD4BF?style=for-the-badge&logo=googlechrome&logoColor=white)](https://agilan.space)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-agilan--avr-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/agilan-avr)
[![AuditLab](https://img.shields.io/badge/Reports-agilan--auditlab-161C24?style=for-the-badge&logo=github&logoColor=white)](https://github.com/AgilanAVR/agilan-auditlab)

</div>

---

## 📊 Security research at a glance

<div align="center">

![Reported findings](https://img.shields.io/badge/Reported_findings-19-2DD4BF?style=for-the-badge)
![Protocols reviewed](https://img.shields.io/badge/Protocols_reviewed-5-38BDF8?style=for-the-badge)
![High severity](https://img.shields.io/badge/High_severity-2-F43F5E?style=for-the-badge)
![Systems engineered](https://img.shields.io/badge/Systems_engineered-20%2B-94A3B8?style=for-the-badge)

<br/><br/>

<img alt="Findings by severity: High 2, Medium 13, Low 3, Informational 1" width="460" src="https://quickchart.io/chart?w=460&h=260&bkg=transparent&c={type:'doughnut',data:{labels:['High','Medium','Low','Informational'],datasets:[{data:[2,13,3,1],borderWidth:0,backgroundColor:['%23F43F5E','%23F59E0B','%2338BDF8','%2364748B']}]},options:{cutoutPercentage:58,legend:{position:'right',labels:{fontColor:'%2394A3B8',fontSize:14,padding:14}},plugins:{datalabels:{color:'%23ffffff',font:{weight:'bold',size:14}}}}}" />

</div>

| Protocol                                                                                                            | Engagement          | High | Medium | Low | Info | Total |
| :------------------------------------------------------------------------------------------------------------------ | :------------------ | :--: | :----: | :-: | :--: | :---: |
| [USX Protocol](https://github.com/AgilanAVR/agilan-auditlab/tree/main/reports/USX)                                  | Sherlock            |  2   |   4    |  1  |  1   | **8** |
| [DRE Protocol (dreUSD)](https://github.com/AgilanAVR/agilan-auditlab/tree/main/reports/DRE)                         | Sherlock · Apr 2026 |  0   |   7    |  2  |  0   | **9** |
| [Superfluid ClearMacro](https://github.com/AgilanAVR/agilan-auditlab/tree/main/reports/Superfluid)                  | Sherlock            |  0   |   2    |  0  |  0   | **2** |
| [NFT Lottery Platform](https://github.com/AgilanAVR/agilan-auditlab/tree/main/reports/Private-Research/NFT-Lottery) | Private review      |  —   |   —    |  —  |  —   | Scope |
| [AMM DEX](https://github.com/AgilanAVR/agilan-auditlab/tree/main/reports/Private-Research/AMM-DEX)                  | Private review      |  —   |   —    |  —  |  —   | Scope |

### 🔍 Notable findings

- **[High] USX:** un-overridden ERC-4626 `redeem()` / `withdraw()` bypass the 15-day withdrawal queue and 100% of fees. [Read →](https://github.com/AgilanAVR/agilan-auditlab/blob/main/reports/USX/findings/H-02.md)
- **[High] USX:** missing `requestWithdrawal()` leaves the entire withdrawal queue unreachable. [Read →](https://github.com/AgilanAVR/agilan-auditlab/blob/main/reports/USX/findings/H-01.md)
- **[Medium] DRE:** unauthenticated `performUpkeep()` enables queue jumping and strands earlier withdrawals. [Read →](https://github.com/AgilanAVR/agilan-auditlab/blob/main/reports/DRE/findings/M-06.md)
- **[Medium] DRE:** Aave V3 1-wei ray rounding halts automated batch withdrawals. [Read →](https://github.com/AgilanAVR/agilan-auditlab/blob/main/reports/DRE/findings/M-04.md)
- **[Medium] Superfluid:** the Host forwards excess native ETH to arbitrary target contracts. [Read →](https://github.com/AgilanAVR/agilan-auditlab/blob/main/reports/Superfluid/findings/M-01.md)

<details>
<summary><b>Findings by vulnerability category</b></summary>

<br/>

<img alt="Findings by vulnerability category" width="620" src="https://quickchart.io/chart?w=620&h=340&bkg=transparent&c={type:'horizontalBar',data:{labels:['Denial of service','Logic error','Accounting','Rounding %26 precision','Access control','External dependency','Front-running %26 MEV','Input validation','Share inflation','Token compatibility','Upgrade safety'],datasets:[{data:[7,7,4,4,3,3,2,2,2,2,2],backgroundColor:'%232DD4BF'}]},options:{legend:{display:false},scales:{xAxes:[{ticks:{beginAtZero:true,stepSize:1,fontColor:'%2394A3B8'},gridLines:{color:'rgba(148,163,184,0.15)'}}],yAxes:[{ticks:{fontColor:'%2394A3B8'},gridLines:{display:false}}]},plugins:{datalabels:{display:false}}}}" />

</details>

---

## 🛡️ What I offer

| Security                                                        | Protocol engineering                                        |
| :-------------------------------------------------------------- | :---------------------------------------------------------- |
| Smart contract security reviews (EVM & Solana)                  | Lending & money markets: indexes, rate models, liquidations |
| Invariant-driven audits for vaults, stablecoins, lending & AMMs | Constant-product AMMs on EVM and Solana (Anchor)            |
| Pre-audit readiness reviews                                     | ERC-4626 vaults & RWA tokenization                          |
| Fix verification & re-review                                    | Token distribution: presales, vesting, staking, airdrops    |
| Upgrade & proxy safety (EIP-1967, EIP-2535)                     | ZK systems: Groth16 circuits for verifiable data            |
| Foundry fuzz & invariant test suites                            | Exchange custody infrastructure & AI threat detection       |

---

## 🏗️ Engineering case studies

| System                                                                                                                                | Highlights                                                                                                         |
| :------------------------------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------- |
| [Energy-backed DePIN + DeFi](https://github.com/AgilanAVR/agilan-auditlab/tree/main/engineering/Energy-DePIN-RWA-DeFi) ★              | Gnark / Groth16 circuit (546,412 constraints, in-circuit ECDSA) · index-based lending · AMM · fractional RWA yield |
| [RWA ERC-4626 Vault](https://github.com/AgilanAVR/agilan-auditlab/tree/main/engineering/RWA-ERC4626-Vault) ★                          | NAV-based share appreciation · Merkle-committed backing · Hyperledger Besu                                         |
| [GameFi Ecosystem](https://github.com/AgilanAVR/agilan-auditlab/tree/main/engineering/GameFi-Ecosystem) ★                             | 17-token economy · presale + vesting · constant-product DEX · NFT marketplace                                      |
| [Solana AMM (Anchor)](https://github.com/AgilanAVR/agilan-auditlab/tree/main/engineering/Solana-AMM)                                  | PDA-owned vaults · `invoke_signed` CPIs · checked u128 math                                                        |
| [Exchange Custody Infrastructure](https://github.com/AgilanAVR/agilan-auditlab/tree/main/engineering/Exchange-Custody-Infrastructure) | Reorg-aware indexers · multi-RPC failover · sweep engine · gas station                                             |
| [AI Transaction Security Agent](https://github.com/AgilanAVR/agilan-auditlab/tree/main/engineering/AI-Transaction-Security-Agent)     | Event decoding · wallet profiling · RAG over exploit patterns · LLM investigation                                  |
| [Cross-Exchange Hedging Bot](https://github.com/AgilanAVR/agilan-auditlab/tree/main/engineering/Cross-Exchange-Hedging-Bot)           | Delta-hedged perps across EdgeX and Hyperliquid                                                                    |
| [Staking & Airdrop Protocol](https://github.com/AgilanAVR/agilan-auditlab/tree/main/engineering/Staking-Airdrop-Protocol)             | Position ledger · stake-gated eligibility                                                                          |

---

## 🧰 Stack

**Languages**

![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)

**Smart Contracts & Blockchain**

![Foundry](https://img.shields.io/badge/Foundry-1C1C1C?style=flat-square&logo=ethereum&logoColor=white)
![Hardhat](https://img.shields.io/badge/Hardhat-F7DF1E?style=flat-square&logo=hardhat&logoColor=black)
![OpenZeppelin](https://img.shields.io/badge/OpenZeppelin-4E5EE4?style=flat-square&logo=openzeppelin&logoColor=white)
![Anchor](https://img.shields.io/badge/Anchor-512DA8?style=flat-square&logo=solana&logoColor=white)
![Ethers.js](https://img.shields.io/badge/Ethers.js-2535A0?style=flat-square&logo=ethereum&logoColor=white)
![Web3.js](https://img.shields.io/badge/Web3.js-F16822?style=flat-square&logo=web3dotjs&logoColor=white)
![Chainlink](https://img.shields.io/badge/Chainlink-375BD2?style=flat-square&logo=chainlink&logoColor=white)
![LayerZero](https://img.shields.io/badge/LayerZero-000000?style=flat-square)

**Security Research & Testing**

![Slither](https://img.shields.io/badge/Slither-64748B?style=flat-square)
![Echidna](https://img.shields.io/badge/Echidna-7C3AED?style=flat-square)
![Mythril](https://img.shields.io/badge/Mythril-334155?style=flat-square)
![Medusa](https://img.shields.io/badge/Medusa-DC2626?style=flat-square)
![Invariant Testing](https://img.shields.io/badge/Invariant_Testing-0F766E?style=flat-square)
![Fuzz Testing](https://img.shields.io/badge/Fuzz_Testing-0F766E?style=flat-square)

**Zero-Knowledge & Cryptography**

![Gnark](https://img.shields.io/badge/Gnark-2DD4BF?style=flat-square&logoColor=black)
![Groth16](https://img.shields.io/badge/Groth16-0D9488?style=flat-square)
![IPFS](https://img.shields.io/badge/IPFS-65C2CB?style=flat-square&logo=ipfs&logoColor=black)

**Backend & Frontend**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)
![Redux](https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white)

**Databases & Infrastructure**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)

---

<div align="center">

**Open to security reviews, protocol builds and audit collaborations.**

[agilan.space](https://agilan.space) · [LinkedIn](https://www.linkedin.com/in/agilan-avr) · [Full reports →](https://github.com/AgilanAVR/agilan-auditlab)

</div>
