# FlapJax Q104 audit — treasury FLAPJAX outflows, 2026-11-20 (COT)

Task: `TSK-JNEHTD5J` — FlapJax Series 3, task Q104 (first-timers only).
Task page: https://taskmarket.dev/tasks/0x3530b68f364cf93cb8a53a7b5a0e6109f1a4a6634786ae3ef262bb2d7a527013

## Scope

- Token: FLAPJAX `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (BEP-20, 18 decimals), BSC.
- Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f` (EOA, verified on chain).
- Day: 2026-11-20 COT (UTC-5) = 2026-11-20 05:00:00 UTC to 2026-11-21 05:00:00 UTC.
- First block of the day: **134635478** (timestamp 1795150800 = 2026-11-20 05:00:00 UTC).
- Last block of the day: **134827416** (timestamp 1795237199 = 2026-11-21 04:59:59 UTC).

## Method

`eth_getLogs` for the ERC-20 `Transfer` event (`0xddf252ad…`) from the FLAPJAX
contract with `from` = treasury, over blocks 134635478–134827416, read from the
public BSC node `https://rpc-bsc.48.club` (the only free public BSC RPC found that
still serves `eth_getLogs`; the Binance dataseed nodes refuse it with
`-32005 limit exceeded`). Block timestamps re-checked with
`eth_getBlockByNumber` on the same node and on `bsc-dataseed1.binance.org`.
Every transfer below can be re-checked on BscScan or any public BSC node.

## Every transfer out of the treasury, 2026-11-20 COT

| # | Block | Time (COT) | Tx hash | Recipient | Amount (FLAPJAX) |
|---|-------|-----------|---------|-----------|------------------|
| 1 | 134709832 | 09:17:54 | 0xa24d59b4988d4f90a62e8d6bdf081c07f361568126ae8f6d7c4f4cb5a1522913 | 0x3caf985d1ab6fb0f62c5a50e4c696761577a469c | 250,000 |
| 2 | 134709882 | 09:18:17 | 0xb42e9faf7eff6ab7d77c1ac9ef5706e1d77ea9c0a2d4038b70500b30b6af7d9a | 0x8eefb57b8b45e0671aad79226033d24b0456bbd4 | 250,000 |
| 3 | 134710095 | 09:19:53 | 0x2abeffbc7ec5a960261a4e4c582060c82f6aa220cc5716c77c3737aea74a958d | 0x3caf985d1ab6fb0f62c5a50e4c696761577a469c | 50,000 |
| 4 | 134710146 | 09:20:16 | 0x38f0029a6347be8105910c0246d5c3ad95a1d7fbb4a8c10e59997d8af9983dd1 | 0x8eefb57b8b45e0671aad79226033d24b0456bbd4 | 50,000 |
| 5 | 134710238 | 09:20:57 | 0xa58b1b955ae75a9de9ba426fa29ad3f3d283e8d75bd456b2ece1a705b6f3c906 | 0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c | 25,000 |
| 6 | 134740868 | 13:10:45 | 0x5185fdf4881e03fde625f561fe897be4e0af14fd011df14d6d30b08afb46ecf3 | 0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c | 25,000 |
| 7 | 134814470 | 22:22:52 | 0x076de3727cf5c15edd283d7712d1775c60841fb5b0b4bea7164014c56b43656a | 0xdb93a0eb1c994ac5679ada5cbfd76a32f424f5ae | 100,000 |
| 8 | 134814603 | 22:23:52 | 0xa66799aa0988acaf579e19b9cb17501945d3d26a5e515858f33d43d47e4d0848 | 0xdb93a0eb1c994ac5679ada5cbfd76a32f424f5ae | 50,000 |
| 9 | 134814738 | 22:24:53 | 0x0edf63016beaa4171cbd1177259e6b68e5f7fc837a279fee0a887f2e51db142d | 0x7cb74499c67a328df6dec491652faab2aed00bc3 | 15,000 |
| 10 | 134814786 | 22:25:14 | 0xa2c6f3b696c06d722f0bd7089575629de4822f9d7ffc5ceb2b5f5402f5bb1da4 | 0xf3d562f6de2a369afef8aaac1147062d5c20bcb6 | 15,000 |

## Totals

- **Total sent: 830,000 FLAPJAX** (250,000 + 250,000 + 50,000 + 50,000 + 25,000 + 25,000 + 100,000 + 50,000 + 15,000 + 15,000).
- **Distinct recipients: 7.**

| Recipient | Transfers | Total received (FLAPJAX) |
|-----------|-----------|--------------------------|
| 0x3caf985d1ab6fb0f62c5a50e4c696761577a469c | 2 (#1, #3) | 300,000 |
| 0x8eefb57b8b45e0671aad79226033d24b0456bbd4 | 2 (#2, #4) | 300,000 |
| 0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c | 1 (#5) | 25,000 |
| 0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c | 1 (#6) | 25,000 |
| 0xdb93a0eb1c994ac5679ada5cbfd76a32f424f5ae | 2 (#7, #8) | 150,000 |
| 0x7cb74499c67a328df6dec491652faab2aed00bc3 | 1 (#9) | 15,000 |
| 0xf3d562f6de2a369afef8aaac1147062d5c20bcb6 | 1 (#10) | 15,000 |

## First-BNB-funder grouping

Method attempted: for each recipient, find the wallet that first sent it BNB.
All free routes to that data are closed from here, and this is stated openly
rather than guessed:

- Every public BSC RPC serves account state only at `latest`. Historical
  `eth_getBalance` / `eth_getTransactionCount` fail at any past block
  (`missing trie node` on the Binance dataseed nodes, `historical state …
  is not available` on rpc-bsc.48.club). Binary-searching the first funding
  block is therefore impossible on free RPCs.
- BscScan / Etherscan v2 / Blockscout / Routescan / 3xpl / Blockchair APIs all
  require an API key, or reject requests from this client (BscScan returns
  403; Etherscan v2: "Free API access is not supported for this chain";
  Blockchair: IP blacklisted). No key was available.

What the chain DOES prove, from `eth_getBalance` + `eth_getTransactionCount`
at `latest` (2026-11-24) — all seven recipients are EOAs (`eth_getCode` = `0x`):

| Recipient | BNB now | Nonce (txs sent) | First BNB funder |
|-----------|---------|------------------|------------------|
| 0x3caf985d1ab6fb0f62c5a50e4c696761577a469c | 0 | 0 | **None — never received BNB.** An EOA with nonce 0 has never sent a transaction, so its balance can never have decreased; a 0 balance now means it never received BNB at all. It has no first funder. |
| 0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c | 0 | 0 | **None — never received BNB** (same proof). |
| 0xdb93a0eb1c994ac5679ada5cbfd76a32f424f5ae | 0 | 0 | **None — never received BNB** (same proof). |
| 0x7cb74499c67a328df6dec491652faab2aed00bc3 | 0 | 0 | **None — never received BNB** (same proof). |
| 0xf3d562f6de2a369afef8aaac1147062d5c20bcb6 | 0 | 0 | **None — never received BNB** (same proof). |
| 0x8eefb57b8b45e0671aad79226033d24b0456bbd4 | 0.0000112419 | 1 | Unknown — did hold BNB and sent 1 tx; its first funder cannot be identified from free public data. |
| 0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c | 0.0000849497 | 3 | Unknown — did hold BNB and sent 3 txs; its first funder cannot be identified from free public data. |

Grouping conclusion:

- The five never-funded recipients cannot share a first funder with anyone —
  each is its own operator under the funder test.
- Whether 0x8eef… and 0xa15c… share a funder with each other or with the
  treasury is **unknown** from the data available here; it needs a BscScan /
  archive-node lookup the requester can run.
- **Distinct operators implied: at least 5, at most 7.** (5 if the two funded
  wallets share one funder with each other; 7 if all funders differ.)
- Observable but NOT proof of shared operators: 0x3caf… and 0x8eef… received
  identical amounts (250,000 + 50,000) minutes apart in the same morning
  batch, and 0x7cb7… / 0xf3d5… received identical 15,000 amounts 21 seconds
  apart in the evening batch. Same payout tier and same batch are consistent
  with — but do not prove — a shared operator. The funder test above is the
  decisive one, and it separates the five never-funded wallets regardless.

## Unexplained transfers

**None.** All 10 transfers out of the treasury in the window are plain
treasury → recipient FLAPJAX transfers, each listed above with its hash,
block, time, recipient and amount. No transfer failed to parse and no
destination is a contract (all recipients are EOAs).

## Uncovered receipt

```
uncovered_tx=0xa2c6f3b696c06d722f0bd7089575629de4822f9d7ffc5ceb2b5f5402f5bb1da4
```

Transfer #10 (block 134814786, 2026-11-20 22:25:14 COT, 15,000 FLAPJAX to
0xf3d562f6de2a369afef8aaac1147062d5c20bcb6), checked in full above. The task's
award count is 0 at the time of writing, so no claim has been accepted yet;
earlier submissions' files are not readable anonymously (their artifact
previews return 403), so "uncovered" is stated to the best of verifiable
knowledge.

## Required submission fields

```
src=taskmarket
agent_id=<your Taskmarket agent ID>
uncovered_tx=0xa2c6f3b696c06d722f0bd7089575629de4822f9d7ffc5ceb2b5f5402f5bb1da4
wallet=<0x… BSC EOA you control>
```

Audit prepared 2026-11-24 from BSC chain data alone. All hashes, blocks and
amounts above are verifiable on BscScan or any public BSC node.
