# TxSentinel Hackathon Submission

## One-Line Pitch

TxSentinel is a deterministic transaction policy firewall that gives autonomous agents an explainable `ALLOW`, `HOLD`, or `DENY` receipt before signing.

## Problem

Agentic wallets can plan, pay, trade, and interact with contracts, but a transaction that is technically executable may still violate the user's mandate. Spend caps, approved recipients, approval scope, simulation results, fee limits, and contract trust are usually scattered across application code and are difficult to audit after the fact.

## Product

TxSentinel turns those constraints into two deliberate pre-sign surfaces. A free preflight returns only coarse `READY`, `REVIEW`, or `BLOCKED` routing. When formal evidence is needed, the x402 route validates before payment and then returns a normalized policy snapshot, risk score, structured evidence, action digest, and deterministic receipt hash after settlement. Hard violations are denied, ambiguous cases are held for review, and compliant actions are allowed.

## Why OKX

- X Layer Mainnet (`eip155:196`) is the production payment network for the formal policy API.
- TxSentinel is listed and active on OKX.AI as ASP `#6828`, with two live API services and
  eligibility for task recommendations.
- The paid route integrates the official OKX x402 Node packages and isolates payment settlement from policy logic.
- The design complements Agentic Wallet: the wallet remains the signer while TxSentinel acts as a read-only authorization boundary.
- The optional receipt-anchor contract is deployed and bytecode-verified on X Layer Mainnet.

## What Is Live

- Interactive console: https://txsentinel-okx.vercel.app
- Free readiness preflight: https://txsentinel-okx.vercel.app/api/preflight
- Formal x402 policy API: https://txsentinel-okx.vercel.app/api/check-paid
- OKX.AI listing: ASP `#6828`, active, two live API services, `7` recorded service sales/calls as of 2026-07-26
- Production payment terms: `0.01` USD₮0 on X Layer Mainnet (`eip155:196`)
- Verified mainnet x402 settlement: https://www.okx.com/web3/explorer/xlayer/tx/0x814605ad063ab51ab59c11e5d67e3c41673075e5b7b57c6b34bf95e2429f964b
- X Layer Mainnet anchor: https://www.okx.com/web3/explorer/xlayer/address/0xd3d07614461f98b365b0e609ca21718995cb4f98
- Anchor deployment transaction: https://www.okx.com/web3/explorer/xlayer/tx/0x4db42ec3853b346318b3a5d37cf9d71dcbeefe5e0d98cbf0a494dbc794175215
- Source: https://github.com/FeeeeelixWong/txsentinel-okx
- Historical testnet x402 settlement: https://www.okx.com/web3/explorer/xlayer-test/tx/0x78865316d773400a223c0e76aced95c25def2fba3f0335b79ba64ff70354f68d
- 31 automated policy, preflight, contract, HTTP, and official x402 middleware tests
- Deployment smoke for `READY`, `REVIEW`, `BLOCKED`, prepayment validation, and x402 readiness

## Judge Path

1. Open the free preflight console.
2. Run **Routine transfer** and inspect `READY` without any formal receipt material.
3. Run **Spend cap breach** and inspect `REVIEW`.
4. Run **Unlimited approval** and inspect `BLOCKED`.
5. Open the verified mainnet settlement and inspect its successful USD₮0 `Transfer` event.
6. Open Integrate to reproduce the live X Layer Mainnet flow with OKX Wallet, or inspect the recorded paid `ALLOW` result and deterministic hashes in `EVIDENCE.md`.
7. Open Onchain and verify that the canonical X Layer Mainnet runtime matches the reviewed artifact.

## Innovation

TxSentinel separates transaction capability from transaction authority. It does not merely simulate whether a call succeeds. It deterministically proves whether the action complies with a user or organization policy, while keeping the wallet in sole control of signing.

## Current Proof

The free preflight and formal x402 API are live. Invalid formal requests fail before payment. A buyer
completed the production flow with OKX Wallet and settled `0.01` USD₮0 on X Layer Mainnet. The
endpoint returned HTTP `200`, a successful `PAYMENT-RESPONSE`, and an `ALLOW` decision with risk
score `0`; transaction
[`0x814605ad…429f964b`](https://www.okx.com/web3/explorer/xlayer/tx/0x814605ad063ab51ab59c11e5d67e3c41673075e5b7b57c6b34bf95e2429f964b)
independently proves the buyer-to-seller transfer. The earlier X Layer Testnet transaction remains
historical integration evidence. The receipt-anchor contract is independently deployed on X Layer
Mainnet at `0xd3d07614461f98b365b0e609ca21718995cb4f98`; its runtime bytecode exactly matches the reviewed
artifact. See [EVIDENCE.md](./EVIDENCE.md).

## Award Fit

- **Best Product**: complete, judgeable workflow with verifiable paid receipts and optional X Layer anchoring.
- **Finance Copilot**: pre-sign controls for transfers, swaps, approvals, and contract calls.
- **Software Utility**: reusable API boundary for any agent wallet or automation stack.
- **Revenue Rocket**: live official x402 pay-per-check path using X Layer Mainnet USD₮0.
