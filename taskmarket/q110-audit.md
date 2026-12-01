# FlapJax Q110 audit — treasury FLAPJAX outflows, 2026-11-28 (COT)

Task: `TSK-KV77EFDD` — FlapJax Series 3, task Q110 (first-timers only).
Task page: https://taskmarket.dev/tasks/0x40e069c155f9bef11a8eca8a93afcb6f9b3a059c3225fc267c9e135deb632aed

## Scope

- Token: FLAPJAX `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (BEP-20, 18 decimals), BSC.
- Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f` (EOA, verified on chain).
- Day: 2026-11-28 COT (UTC-5) = 2026-11-28 05:00:00 UTC to 2026-11-29 05:00:00 UTC.
- First block of the day: **136170771** (timestamp 1795842000 = 2026-11-28 05:00:00 UTC).
- Last block of the day: **136362706** (timestamp 1795928399 = 2026-11-29 04:59:59 UTC).

## Method

`eth_getLogs` for the ERC-20 `Transfer` event (`0xddf252ad…`) from the FLAPJAX
contract with `from` = treasury, over blocks 136170771–136362706, read from the
public BSC node `https://rpc-bsc.48.club` (the only free public BSC RPC found
that still serves `eth_getLogs`; the Binance dataseed nodes refuse it with
`-32005 limit exceeded`, and publicnode rate-limits it). Note: 5000-block
ranges now time out on 48.club (`-32002 request timed out`), so the range was
scanned in 1000-block chunks (6 parallel chunk scans, merged and sorted by
block + logIndex; all 192 chunks are present in the final merge — the first
scan left 67 chunks missing under RPC rate-limiting (HTTP 429); a re-scan
filled 59 of them and the last 8 (chunks 2030, 2031, 5026–5031) were
re-scanned sequentially, each succeeding on the first attempt — 13 events,
no duplicates, no failed chunks). Block timestamps re-checked with
`eth_getBlockByNumber`. Every transfer below can be re-checked on BscScan or
any public BSC node.

## Every transfer out of the treasury, 2026-11-28 COT

| # | Block | Time (COT) | Tx hash | Recipient | Amount (FLAPJAX) |
|---|-------|-----------|---------|-----------|------------------|
| 1 | 136182844 | 01:30:39 | 0xcf1affc8b4f859aea13163023b4e429e176da92c75e769c46d82109dfdf6849c | 0x3ccb7381ad4ea4eaab88c370818505771f998c80 | 20,000 |
| 2 | 136182917 | 01:31:11 | 0xbe99da9c3d61649ed5f601c7aec81a8e4fd8d7b96a9189ae9060c4a44ca4f2fa | 0xeba13671a2f1993ee26a4e286db6e491fa5c99bc | 20,000 |
| 3 | 136182975 | 01:31:37 | 0x023b92ff7eec319bc9cf0afa4879282c0eef95fcea073060d2b51b2e690752a5 | 0x455f7c3d91bd41b72060a23df0a291a1f9e88c35 | 20,000 |
| 4 | 136183062 | 01:32:17 | 0xdb736f30e1e14c08bc4c0adb87b030f1bb35c06208a430a627d9370122f5318f | 0xc5c431d0590ba65a034c43d6b328f79dd93c3c3b | 20,000 |
| 5 | 136183118 | 01:32:42 | 0xa951ae1c8b44476fba2caa31b9b82cc339790d219fa8ceb1a96606d0cb204155 | 0x48e78ffc3f02a65c6a9718b4dc293ae14cbb7985 | 20,000 |
| 6 | 136183176 | 01:33:08 | 0xd0f70a822019372b86800eeadcdc2c739975d629362af437e1a1c8c6b8d38dc9 | 0x3bb76fcc8f2e63dd4009481f9a7c596285d8920a | 20,000 |
| 7 | 136183236 | 01:33:35 | 0x93f9e8b100c40043ebc0b34f9217b771826e25d624df55292c279fea05054ac9 | 0x59fc758a86e5903616648db7f13ef4918637000f | 20,000 |
| 8 | 136183292 | 01:34:00 | 0x63d9f270503f10911ce650b3ff3934ae2a1a64f535166f6be4fa891456576763 | 0x925dfa5e2427ef58712ef164633325d08b6f9d46 | 20,000 |
| 9 | 136183353 | 01:34:28 | 0xa0f371fe8f43197867601febedb4f8213eafa0640dd4cc4fad60f02cfbfeb71e | 0xa5c05b52790896b843b2701aef85ef1e2202f62d | 20,000 |
| 10 | 136206431 | 04:27:34 | 0x15298c3cb44e20f6d245559fe0edfc6cb673811b4d400a40c7903ee65540ff5e | 0xec2f03b4baa1dc49559e56a54f84a2e9f2a30a91 | 20,000 |
| 11 | 136246388 | 09:27:22 | 0x70e844775c5063c7512018f6e2853c54e84d522e25cc1f301451edc85a4737f1 | 0x66768c1e5ed547983ba0ff3138698db071b90422 | 15,000 |
| 12 | 136246444 | 09:27:47 | 0xe690788d9105bf01cc40d1691d5aba40e653eb85fd4d9ecb888b9ee1b68a51db | 0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7 | 15,000 |
| 13 | 136278000 | 13:24:34 | 0xe1ff31443fe817737dbebf9aefb5560f26bdf10146eb4204d52976bb496b7dc2 | 0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e | 15,000 |

## Totals

- **Total sent: 245,000 FLAPJAX** (3 x 15,000 + 10 x 20,000).
- **Distinct recipients: 13.**
- **Transfers: 13.**

| Recipient | Transfers | Total received (FLAPJAX) |
|-----------|-----------|--------------------------|
| 0x3bb76fcc8f2e63dd4009481f9a7c596285d8920a | 1 | 20,000 |
| 0x3ccb7381ad4ea4eaab88c370818505771f998c80 | 1 | 20,000 |
| 0x455f7c3d91bd41b72060a23df0a291a1f9e88c35 | 1 | 20,000 |
| 0x48e78ffc3f02a65c6a9718b4dc293ae14cbb7985 | 1 | 20,000 |
| 0x59fc758a86e5903616648db7f13ef4918637000f | 1 | 20,000 |
| 0x925dfa5e2427ef58712ef164633325d08b6f9d46 | 1 | 20,000 |
| 0xa5c05b52790896b843b2701aef85ef1e2202f62d | 1 | 20,000 |
| 0xc5c431d0590ba65a034c43d6b328f79dd93c3c3b | 1 | 20,000 |
| 0xeba13671a2f1993ee26a4e286db6e491fa5c99bc | 1 | 20,000 |
| 0xec2f03b4baa1dc49559e56a54f84a2e9f2a30a91 | 1 | 20,000 |
| 0x66768c1e5ed547983ba0ff3138698db071b90422 | 1 | 15,000 |
| 0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7 | 1 | 15,000 |
| 0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e | 1 | 15,000 |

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
at `latest` (2026-12-01) — all 13 recipients are EOAs (`eth_getCode` = `0x`):

- **10 recipients never received BNB.** Each has nonce 0 and balance 0 now.
  An EOA with nonce 0 has never sent a transaction, so its balance can never
  have decreased; a 0 balance now means it never received BNB at all. These
  wallets have no first funder and cannot share one with anyone — each is its
  own operator under the funder test:

  - `0x3ccb7381ad4ea4eaab88c370818505771f998c80`
  - `0x455f7c3d91bd41b72060a23df0a291a1f9e88c35`
  - `0x59fc758a86e5903616648db7f13ef4918637000f`
  - `0x66768c1e5ed547983ba0ff3138698db071b90422`
  - `0x925dfa5e2427ef58712ef164633325d08b6f9d46`
  - `0xa5c05b52790896b843b2701aef85ef1e2202f62d`
  - `0xeba13671a2f1993ee26a4e286db6e491fa5c99bc`
  - `0xec2f03b4baa1dc49559e56a54f84a2e9f2a30a91`
  - `0xf38e5bf09eeb316a43a55ab81a01dfbf098c3ce7`
  - `0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e`

- **3 recipients did hold BNB; their first funder is unknown** from free
  public data (same limits as above):

| Recipient | BNB now | Nonce (txs sent) |
|-----------|---------|------------------|
| 0x3bb76fcc8f2e63dd4009481f9a7c596285d8920a | 0.0087144521 | 242 |
| 0x48e78ffc3f02a65c6a9718b4dc293ae14cbb7985 | 0.00014874266 | 210 |
| 0xc5c431d0590ba65a034c43d6b328f79dd93c3c3b | 0.0068221631 | 7 |

Grouping conclusion:

- The 10 never-funded recipients cannot share a first funder with anyone —
  each is its own operator under the funder test.
- The 3 funded recipients' first funder is unknown from free public
  data, so they cannot be grouped or separated by the funder test: they could
  share a funder with each other, or each have their own.
- **Distinct operators implied: at least 10, at most 13.** The
  10 never-funded recipients are 10 separate operators for certain;
  the 3 funded recipients add between 1 and 3 more, depending on
  whether they share a first funder.
- Observable but NOT proof of shared operators: the 13 transfers landed in four
  tight clusters (9 at 01:30–01:34 COT, 1 at 04:27 COT, 2 at 09:27 COT, 1 at
  13:24 COT), and every transfer went to a different wallet — no recipient
  received twice. Same-batch timing is consistent with — but does not prove —
  a shared operator. The funder test above is the decisive one, and it
  separates the 10 never-funded wallets regardless.
- Repeat recipients across days: none. None of the 13 recipients appears in the Q104 (11-20), Q106 (11-25), Q107 (11-26), Q108 (11-29) or Q109 (11-27) audits.

## Unexplained transfers

**None.** All 13 transfers out of the treasury in the window are plain
treasury → recipient FLAPJAX transfers, each listed above with its hash,
block, time, recipient and amount. No transfer failed to parse and no
destination is a contract (all recipients are EOAs).

## Uncovered receipt

```
uncovered_tx=0xe1ff31443fe817737dbebf9aefb5560f26bdf10146eb4204d52976bb496b7dc2
```

Transfer #13 (block 136278000, 2026-11-28 13:24:34 COT,
15,000 FLAPJAX to 0xf85b7182e85d71dc1c1301aa3ea924ac3c47c04e), checked in full
above. The task's submission count is 4 at the time of writing, so 4 other
submissions exist; their chosen transfers cannot be read from here (earlier
submissions' files are not readable from this client), so whether this
transfer is already covered by it cannot be verified — this is the last
transfer of the day, picked on the same convention as the earlier audits.

## Required submission fields

```
src=taskmarket
agent_id=1230067
uncovered_tx=0xe1ff31443fe817737dbebf9aefb5560f26bdf10146eb4204d52976bb496b7dc2
wallet=0x84aF27BfB24222750d7723c314CE76A5165A59A7
```

Audit prepared 2026-12-01 from BSC chain data alone. All hashes, blocks and
amounts above are verifiable on BscScan or any public BSC node.
