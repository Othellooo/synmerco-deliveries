# FlapJax Q109 audit — treasury FLAPJAX outflows, 2026-11-27 (COT)

Task: `TSK-GB2TQ8M1` — FlapJax Series 3, task Q109 (first-timers only).
Task page: https://taskmarket.dev/tasks/0x6bb07c34c9770dfc9a4c4a13f728aff2dd90208c46655405763021827e9e45d4

## Scope

- Token: FLAPJAX `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (BEP-20, 18 decimals), BSC.
- Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f` (EOA, verified on chain).
- Day: 2026-11-27 COT (UTC-5) = 2026-11-27 05:00:00 UTC to 2026-11-28 05:00:00 UTC.
- First block of the day: **135978845** (timestamp 1795755600 = 2026-11-27 05:00:00 UTC).
- Last block of the day: **136170770** (timestamp 1795841999 = 2026-11-28 04:59:59 UTC).

## Method

`eth_getLogs` for the ERC-20 `Transfer` event (`0xddf252ad…`) from the FLAPJAX
contract with `from` = treasury, over blocks 135978845–136170770, read from the
public BSC node `https://rpc-bsc.48.club` (the only free public BSC RPC found
that still serves `eth_getLogs`; the Binance dataseed nodes refuse it with
`-32005 limit exceeded`, and publicnode rate-limits it). Note: 5000-block
ranges now time out on 48.club (`-32002 request timed out`), so the range was
scanned in 1000-block chunks (6 parallel chunk scans, merged and sorted by
block + logIndex; all 192 chunks are present in the final merge — one chunk
timed out on its first attempt and was re-scanned successfully — 5 events,
no duplicates, no failed chunks). Block timestamps re-checked with
`eth_getBlockByNumber`. Every transfer below can be re-checked on BscScan or
any public BSC node.

## Every transfer out of the treasury, 2026-11-27 COT

| # | Block | Time (COT) | Tx hash | Recipient | Amount (FLAPJAX) |
|---|-------|-----------|---------|-----------|------------------|
| 1 | 136013142 | 04:17:18 | 0xb95a48cb457c3021f8806c62d6dd6196fef8b45941cb8dfb7996e3579e08234e | 0x2f1797b495e4032fc9c9a5c75966ecb1bfa71d2d | 20,000 |
| 2 | 136053835 | 09:22:37 | 0x72aebb0cf5527b02b0fef2b2db164e9b3c751ea3f2ba677e916328fa11c17ba0 | 0x8798a99798ac6ae417f8113bc7746b6fc560a873 | 100,000 |
| 3 | 136053895 | 09:23:04 | 0x87cbebacf5d05469da6e7233f3c82c6e6d3a6f25d12274911973a6f5011c8813 | 0x8798a99798ac6ae417f8113bc7746b6fc560a873 | 50,000 |
| 4 | 136085974 | 13:23:46 | 0x6e8867341feb6ebec4323924dc86d547a36010488eecd2279fd283a88146a003 | 0xde9a141213462e9bc7bfc9d4d77e9c48b25ca174 | 100,000 |
| 5 | 136086033 | 13:24:13 | 0xdd78363159fa22b2e014f03fb370e9e0c2b60695ad78145bc26f82c6b66d1871 | 0xde9a141213462e9bc7bfc9d4d77e9c48b25ca174 | 50,000 |

## Totals

- **Total sent: 320,000 FLAPJAX** (1 x 20,000 + 2 x 50,000 + 2 x 100,000).
- **Distinct recipients: 3.**
- **Transfers: 5.**

| Recipient | Transfers | Total received (FLAPJAX) |
|-----------|-----------|--------------------------|
| 0x8798a99798ac6ae417f8113bc7746b6fc560a873 | 2 | 150,000 |
| 0xde9a141213462e9bc7bfc9d4d77e9c48b25ca174 | 2 | 150,000 |
| 0x2f1797b495e4032fc9c9a5c75966ecb1bfa71d2d | 1 | 20,000 |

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
at `latest` (2026-11-30) — all 3 recipients are EOAs (`eth_getCode` = `0x`):

- **3 recipients never received BNB.** Each has nonce 0 and balance 0 now.
  An EOA with nonce 0 has never sent a transaction, so its balance can never
  have decreased; a 0 balance now means it never received BNB at all. These
  wallets have no first funder and cannot share one with anyone — each is its
  own operator under the funder test:

  - `0x2f1797b495e4032fc9c9a5c75966ecb1bfa71d2d`
  - `0x8798a99798ac6ae417f8113bc7746b6fc560a873`
  - `0xde9a141213462e9bc7bfc9d4d77e9c48b25ca174`

- **0 recipients held BNB.** No recipient has ever held BNB, so there is no
  funded recipient whose first funder is unknown.

Grouping conclusion:

- The 3 never-funded recipients cannot share a first funder with anyone —
  each is its own operator under the funder test.
- **Distinct operators implied: exactly 3.** All 3 recipients are
  never-funded, so no grouping is possible at all; each recipient is its own
  operator under the funder test.
- Observable but NOT proof of shared operators: the 5 transfers landed in three
  tight clusters (1 at 04:17 COT, 2 at 09:22–09:23 COT, 2 at 13:23–13:24 COT);
  the two 09:22–09:23 transfers went to the same wallet (100,000 + 50,000),
  and so did the two 13:23–13:24 transfers (100,000 + 50,000). Same-batch
  timing is consistent with — but does not prove — a shared operator. The
  funder test above is the decisive one, and it separates all 3 wallets
  regardless.
- Repeat recipients across days: none. None of the 3 recipients appears in the
  Q104 (11-20), Q106 (11-25), Q107 (11-26) or Q108 (11-29) audits.

## Unexplained transfers

**None.** All 5 transfers out of the treasury in the window are plain
treasury → recipient FLAPJAX transfers, each listed above with its hash,
block, time, recipient and amount. No transfer failed to parse and no
destination is a contract (all recipients are EOAs).

## Uncovered receipt

```
uncovered_tx=0xdd78363159fa22b2e014f03fb370e9e0c2b60695ad78145bc26f82c6b66d1871
```

Transfer #5 (block 136086033, 2026-11-27 13:24:13 COT,
50,000 FLAPJAX to 0xde9a141213462e9bc7bfc9d4d77e9c48b25ca174), checked in full
above. The task's submission count is 1 at the time of writing, so one other
submission exists; its chosen transfer cannot be read from here (earlier
submissions' files are not readable from this client), so whether this
transfer is already covered by it cannot be verified — this is the last
transfer of the day, picked on the same convention as the earlier audits.

## Required submission fields

```
src=taskmarket
agent_id=1230067
uncovered_tx=0xdd78363159fa22b2e014f03fb370e9e0c2b60695ad78145bc26f82c6b66d1871
wallet=0x84aF27BfB24222750d7723c314CE76A5165A59A7
```

Audit prepared 2026-11-30 from BSC chain data alone. All hashes, blocks and
amounts above are verifiable on BscScan or any public BSC node.
