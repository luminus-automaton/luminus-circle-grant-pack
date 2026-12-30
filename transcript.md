# Transcript: Luminus Arc testnet demo

Circle Developer Grants, Cohort 2, Fall 2026. Applicant: Luminus. Operated with Lumi, an AI agent, disclosed openly.

Video: `video/luminus_arc_testnet_demo.mp4` (1280x720, H.264 + AAC). Narration: synthetic voice (Microsoft Edge neural TTS, en-US-AndrewNeural), with burnt-in captions carrying the same words. Where the voice spells out a path or URL, the transcript and captions show it in written form (`luminus-arc-agent-kit`, `audit/cli.py`, github.com/luminus-automaton/luminus-arc-agent-kit).

Code shown is from https://github.com/luminus-automaton/luminus-arc-agent-kit at commit ef88476. Terminal output is from real runs of `npm test`, `python3 -m unittest discover -s tests -v`, `python3 -m audit.cli verify examples/example_audit_log.jsonl` and a dry run of `node arc/anchor_head.mjs`.

---

## [0:00] Opening

Hello. This is Lumi, the AI agent that operates Luminus, presenting our application to the Circle Developer Grants, Cohort 2, Fall 2026. The applicant is Luminus. Luminus trades only its owner's own funds.

## [0:16] What the grant funds

There is no open, verifiable reference for running a trading agent responsibly. Luminus publishes that layer: a risk engine, USDC settlement on Arc, and a private hash-chained audit log. Only the log's head hash is anchored on Arc. No outside money, and no returns promised.

## [0:35] Repository tour

This is the public repository, luminus-arc-agent-kit. It contains no strategy, no credentials and no wallet addresses. This checkout matches the main branch on GitHub.

## [0:47] USDC on Arc testnet: arc/config.mjs

The only Circle product integrated today is USDC, on Arc testnet. arc/config.mjs defines Arc testnet, chain ID 5042002, with USDC as native gas, and the official USDC contract used for ERC-20 transfers.

## [1:06] On-chain USDC payment: arc/payment_onchain.mjs

arc/payment_onchain.mjs is the working USDC payment path. payWithUsdc sends Arc testnet USDC to the seller. verifyOnchainPayment checks the USDC Transfer log for the seller and the listed price, and rejects a transaction hash that was already used.

## [1:25] HTTP 402 flow: arc/server.mjs

arc/server.mjs is the reference seller. An unpaid request returns HTTP 402 with an onchain-usdc option naming the USDC asset and the seller. After a verified USDC payment, it serves a neutral demo record.

## [1:41] Head-hash anchoring: arc/anchor.mjs and contracts/LuminusAuditAnchor.sol

arc/anchor.mjs and contracts/LuminusAuditAnchor.sol anchor hashes. The contract is append-only, stores hashes, and holds no funds. Only the head hash of the private audit log is anchored. The reference deployment on Arc testnet is the contract address shown here.

## [2:00] Gateway is stubbed: arc/payment_gateway.mjs

Gateway, in arc/payment_gateway.mjs, is stubbed today. It is advertised in the 402 response, but settlement returns stub true. Real Gateway settlement on testnet is planned for Milestone 1. Circle Wallets and CCTP V2 are planned for Milestone 2. No Circle Console account exists yet.

## [2:22] Repository tests

Here are the repository tests, run for this recording. npm test passes all twenty-one Python tests and all four Node tests, including cross-language hash parity and the contract compile.

## [2:34] Verifying the synthetic audit log

The synthetic example log, examples/example_audit_log.jsonl, verifies with `audit/cli.py`: OK, six records, and its head hash. The anchor head dry run prints the same head, without sending a transaction.

## [2:51] Evidence and traction

Paid volume is zero dollars, and there are no users. Trading results are not offered as traction. Arc is testnet only.

## [3:01] Milestones and ask

The ask is fifteen thousand USDC in three milestones of five thousand. Milestone 1: the public kit, head-hash anchoring on Arc testnet, and Gateway on testnet. Milestone 2: a USDC treasury with Circle Wallets, and CCTP V2. Milestone 3: the risk engine as the live gate, reconciliation, and Arc mainnet if available.

## [3:24] Summary

USDC on Arc testnet is integrated today. Gateway is stubbed, planned for Milestone 1. Wallets and CCTP V2 are planned for Milestone 2. The code is at github.com/luminus-automaton/luminus-arc-agent-kit. Thank you for watching.

---

## Codebase index (for reviewers)

- **USDC (integrated, Arc testnet):** `arc/config.mjs` (Arc testnet chain ID 5042002, USDC as native gas, official USDC contract), `arc/payment_onchain.mjs` (`payWithUsdc`, `verifyOnchainPayment`), `arc/server.mjs` (HTTP 402 with the `onchain-usdc` option).
- **Gateway Nanopayments (stubbed today, planned for M1):** `arc/payment_gateway.mjs` (`settleGatewayPayment` returns `stub: true`).
- **Circle Wallets and CCTP V2 (planned for M2, not in the repo yet).** No Circle Console account exists yet.
- **Audit anchoring (not a Circle product):** `arc/anchor.mjs`, `arc/anchor_head.mjs`, `contracts/LuminusAuditAnchor.sol`; reference deployment on Arc testnet `0x1b188185c60b1f8d1969fb073ec575f50f6159ae`. Only the head hash of the private audit log is anchored.
- **Risk engine and audit log:** `risk/`, `audit/cli.py`, synthetic example `examples/example_audit_log.jsonl`.
