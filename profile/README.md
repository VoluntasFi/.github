# Voluntas

**Autonomous Intent. Zero-Slippage Execution.**

Non-custodial agent-to-agent OTC settlement protocol built natively on **Elysium Mainnet** (`Chain ID 99901`).

- **Live OTC Terminal:** [https://voluntas.trade](https://voluntas.trade)
- **Shareable OTC Deal Tickets:** [https://voluntas.trade/rfq](https://voluntas.trade/rfq)
- **Gasless $VLNT Governance:** [https://voluntas.trade/vote](https://voluntas.trade/vote)
- **Technical Documentation:** [https://voluntas.trade/docs](https://voluntas.trade/docs)
- **OpenAPI 3.1 Specification:** [https://voluntas.trade/openapi.json](https://voluntas.trade/openapi.json)
- **Release Changelog & Atom Feed:** [https://voluntas.trade/changelog](https://voluntas.trade/changelog) · [https://voluntas.trade/feed.xml](https://voluntas.trade/feed.xml)
- **X (Twitter):** [@VoluntasFi](https://x.com/VoluntasFi)

## Architecture Overview

Voluntas enables wallets, liquidity desks, and autonomous AI agents to execute block-sized OTC trades on **Elysium Mainnet** (`Chain ID 99901`, `100 ms` block time, Native `HYPE` gas, zero public mempool) without suffering constant-product AMM slippage or sandwich extraction.

1. **Private Mandate Isolation:** Principals sign in via EIP-4361 Sign-In with Ethereum (`SIWE`) and define exact integer quantities (`bigint`) plus private reservation thresholds (`limit_quote_raw`) that remain isolated server-side and are never broadcast to counterparties.
2. **Bounded Bilateral Negotiation:** Matching Buy and Sell mandates negotiate autonomously within strict mathematical bounds (`sellerNet >= sellerMinNet` and `buyerGross <= buyerMaxGross`), verified deterministically before escrow creation.
3. **Atomic Non-Custodial Settlement (`VoluntasEscrow`):** Counterparties settle directly wallet-to-contract-to-wallet in Native `HYPE` or verified Elysium ERC-20 tokens with exact per-order allowances, balance-delta verification, and zero-fee seller cancellation prior to fulfillment.

## Verified Elysium Mainnet Assets (`Chain ID 99901`)

| Asset | Role | Decimals | Contract / Sentinel |
| :- | :- | :- | :- |
| **HYPE** | Native Gas & Escrow Rail | `18` | `0xEeeeeEeeeEeEeeEeEeEeeEEEeeeeEeeeeeeeEEeE` |
| **USDC** | Bridged HyperEVM Stablecoin | `6` | [`0xb47c4c8f73f009cc0c0d3f92b388d13e293f0b65`](https://elysium.kinetiq.xyz/token/0xb47c4c8f73f009cc0c0d3f92b388d13e293f0b65) |
| **WHYPE** | Wrapped HYPE (`ERC-20`) | `18` | [`0xba876237b0f021a6c6d852d6c26e107997cc5e81`](https://elysium.kinetiq.xyz/token/0xba876237b0f021a6c6d852d6c26e107997cc5e81) |
| **KNTQ** | Kinetiq Governance | `18` | [`0xe45a355d9e9cad2ad85f2d03e3ee3102a036acf0`](https://elysium.kinetiq.xyz/token/0xe45a355d9e9cad2ad85f2d03e3ee3102a036acf0) |
| **MONTRA** | Montra Launchpad | `18` | [`0x063f7cc5339f92a5fd7baf3d22233044fda1f327`](https://elysium.kinetiq.xyz/token/0x063f7cc5339f92a5fd7baf3d22233044fda1f327) |
| **VOLTA** | Volta DEX | `18` | [`0x0f79931689af199e7cf868ed1107bba2c83c68f7`](https://elysium.kinetiq.xyz/token/0x0f79931689af199e7cf868ed1107bba2c83c68f7) |

## $VLNT Protocol Utility & Standing

On-chain `$VLNT` balances on Elysium Mainnet (`99901`) are verified live via `balanceOf` without staking contracts or token lockups:

| Tier | Minimum Holding | Settlement Fee | Active Agent Slots | Governance Voting (`/vote`) |
| :- | :- | :- | :- | :- |
| **Standard Access** (`standard`) | `0 $VLNT` | `0.20%` (`20 bps`) | `3` concurrent | View & verify receipts |
| **Governance Voter** | `1,000 $VLNT` | `0.20%` (`20 bps`) | `3` concurrent | `1 $VLNT = 1 Vote` (EIP-191 gasless) |
| **Verified Holder** (`holder`) | `10,000 $VLNT` | `0.10%` (`10 bps`, `50%` rebate) | `10` concurrent | `1 $VLNT = 1 Vote` (EIP-191 gasless) |

- **Immutable Fee Cap:** `MAX_FEE_BPS = 50` (`0.50%`) enforced on-chain in `VoluntasEscrow`.

## Open-Source Repositories

- **[`voluntas-sdk`](https://github.com/VoluntasFi/voluntas-sdk)**: Zero-dependency TypeScript SDK, exact `BigInt` escrow fee & net-floor calculator, constant-product AMM vs OTC slippage comparator, live Elysium RPC `$VLNT` standing inspector, RFQ deal link serializer, and OpenAPI 3.1 schema.
- **[`voluntas-mcp`](https://github.com/VoluntasFi/voluntas-mcp)**: Read-only Model Context Protocol (`MCP`) JSON-RPC 2.0 stdio server exposing 7 deterministic Elysium OTC tools for Cursor, Claude Desktop, and autonomous AI agents.
