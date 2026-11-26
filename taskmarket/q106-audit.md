# FlapJax Q106 audit — treasury FLAPJAX outflows, 2026-11-25 (COT)

Task: `TSK-MEN295QQ` — FlapJax Series 3, task Q106 (first-timers only).
Task page: https://taskmarket.dev/tasks/0xec16c551eebc61b7477ff85a8e08a2130cc6dbb4901c7ad1ea9f8e6bd65b43df

## Scope

- Token: FLAPJAX `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (BEP-20, 18 decimals), BSC.
- Treasury: `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f` (EOA, verified on chain).
- Day: 2026-11-25 COT (UTC-5) = 2026-11-25 05:00:00 UTC to 2026-11-26 05:00:00 UTC.
- First block of the day: **135595079** (timestamp 1795582800 = 2026-11-25 05:00:00 UTC).
- Last block of the day: **135786969** (timestamp 1795669199 = 2026-11-26 04:59:59 UTC).

## Method

`eth_getLogs` for the ERC-20 `Transfer` event (`0xddf252ad…`) from the FLAPJAX
contract with `from` = treasury, over blocks 135595079–135786969, read from the
public BSC node `https://rpc-bsc.48.club` (the only free public BSC RPC found
that still serves `eth_getLogs`; the Binance dataseed nodes refuse it with
`-32005 limit exceeded`, and publicnode rate-limits it). Note: 5000-block
ranges now time out on 48.club (`-32002 request timed out`), so the range was
scanned in 1000-block chunks (6 parallel chunk scans, merged and sorted by
block + logIndex). Block timestamps re-checked with `eth_getBlockByNumber`.
Every transfer below can be re-checked on BscScan or any public BSC node.

## Every transfer out of the treasury, 2026-11-25 COT

| # | Block | Time (COT) | Tx hash | Recipient | Amount (FLAPJAX) |
|---|-------|-----------|---------|-----------|------------------|
| 1 | 135606454 | 01:25:20 | 0x9384aa1c657d3f0722c818454b110b7dc38df0b7254b9ec76e6ada1d2124e244 | 0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6 | 25,000 |
| 2 | 135606472 | 01:25:28 | 0x679eec32e2c1ef3984752bc5f0f6e5c8603e333959c919b2163339b2b4ecaca3 | 0x75ca85a045b6648b31e335bc9742efebcaf778b4 | 20,000 |
| 3 | 135606490 | 01:25:36 | 0xc0fca0bfa037f34408d7585b158bce255583ea012155eec788e3acc624096309 | 0x6e9c17439cf81247965f9543645cfc8e746c4588 | 20,000 |
| 4 | 135606550 | 01:26:03 | 0xf0f1fe37323bdf8ce39b982892acc1ec2a6563dad88ba215bbe87a84d95a77d4 | 0x4d2a5410f0d0733c0448e91e47608ebdc918a806 | 20,000 |
| 5 | 135606568 | 01:26:11 | 0xca95e19993afeba557849986b9c8d506cbb28a77f848086adf4180df3bd78b08 | 0xfb200657f7266157a45dfcc6c09690726daa24e6 | 20,000 |
| 6 | 135606586 | 01:26:19 | 0xa8f01ca3273f18a8a73a938434fe0688a90d3a18a404053d27cba4fc005e1a1e | 0x7da3ca7215a7d39e6f0f29dac6ead13024ac7744 | 20,000 |
| 7 | 135606603 | 01:26:27 | 0x8e709bde4ae0b46f8cb0fd7a694afc44c472a738f2f06693fc4d58bf468f7a83 | 0xc00d98e7c3ba26c811a0763dbdc58b3c368b0fab | 20,000 |
| 8 | 135606623 | 01:26:36 | 0x6d9392a21e2dadcf181756375a34283a174f857972c42dcda50dbb89d8c58057 | 0xab97087102fa0d6a9373aaa5473224d00ae782f7 | 20,000 |
| 9 | 135606641 | 01:26:44 | 0x6e9577c5de35e84cfb6af331d313efbb8f7a1b15bc6e7979bde5dd06057ddb72 | 0xd01f18a13e8d84da238e2e0f18b4f81de5670dca | 20,000 |
| 10 | 135606658 | 01:26:51 | 0xa8d12d4d6b0b3bc8b0b1be5bf5a8e1dfacc099061fcfb98a4821fd0b2336b8af | 0x8043ed9e7b0b46322f2932de92fb5ec0a5a031fe | 20,000 |
| 11 | 135606721 | 01:27:20 | 0x94b728b063e30822fed73cfe93f6b05ed68555f2247e35aa6a69f754430dfe6c | 0x207581ac0916523f674ba74d17910e2e2f7e51a0 | 20,000 |
| 12 | 135606738 | 01:27:27 | 0x8827a168be68eac7d844cf297015655f5662ddc4135800011232b154a5773e06 | 0x128edc3f509f19c7dcf866c9655f6b6e41db3ff6 | 20,000 |
| 13 | 135606756 | 01:27:36 | 0x855ee8afc640a29a5460f818ac27126a85e43785df13eb52852b7d1daba485fd | 0xe1977ff4e6bb3ed670ebd1453690044495826104 | 20,000 |
| 14 | 135606774 | 01:27:44 | 0x0870209977b9a3e877f8d343b3b66e5b4b91f2481a2ba3e0c7d216999bf3ee13 | 0xeb50468f2bb2af90cad3b684f5481398a5d40ab9 | 20,000 |
| 15 | 135629113 | 04:15:20 | 0x4f017c9b5e9788000c5e673336b6c8af7cdecf53f6bf1c6f31a43d9191ffbc96 | 0xfb200657f7266157a45dfcc6c09690726daa24e6 | 25,000 |
| 16 | 135702457 | 13:25:47 | 0xe787fe9bcbe85056803abbb1fa856fd7ed299d479f29d94ba45df535f15a74fc | 0xa8962d89a8011fc3a03998104f9c1daac3ce9275 | 100,000 |
| 17 | 135702474 | 13:25:55 | 0xab34b0c9fae3ae44f389f21f6d1ed79117e39fcf673c9acda1cc6a0b761c0309 | 0xa8962d89a8011fc3a03998104f9c1daac3ce9275 | 50,000 |

## Totals

- **Total sent: 460,000 FLAPJAX** (25,000 + 13 × 20,000 + 25,000 + 100,000 + 50,000).
- **Distinct recipients: 15.**

| Recipient | Transfers | Total received (FLAPJAX) |
|-----------|-----------|--------------------------|
| 0xa8962d89a8011fc3a03998104f9c1daac3ce9275 | 2 (#16, #17) | 150,000 |
| 0xfb200657f7266157a45dfcc6c09690726daa24e6 | 2 (#5, #15) | 45,000 |
| 0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6 | 1 (#1) | 25,000 |
| 0x75ca85a045b6648b31e335bc9742efebcaf778b4 | 1 (#2) | 20,000 |
| 0x6e9c17439cf81247965f9543645cfc8e746c4588 | 1 (#3) | 20,000 |
| 0x4d2a5410f0d0733c0448e91e47608ebdc918a806 | 1 (#4) | 20,000 |
| 0x7da3ca7215a7d39e6f0f29dac6ead13024ac7744 | 1 (#6) | 20,000 |
| 0xc00d98e7c3ba26c811a0763dbdc58b3c368b0fab | 1 (#7) | 20,000 |
| 0xab97087102fa0d6a9373aaa5473224d00ae782f7 | 1 (#8) | 20,000 |
| 0xd01f18a13e8d84da238e2e0f18b4f81de5670dca | 1 (#9) | 20,000 |
| 0x8043ed9e7b0b46322f2932de92fb5ec0a5a031fe | 1 (#10) | 20,000 |
| 0x207581ac0916523f674ba74d17910e2e2f7e51a0 | 1 (#11) | 20,000 |
| 0x128edc3f509f19c7dcf866c9655f6b6e41db3ff6 | 1 (#12) | 20,000 |
| 0xe1977ff4e6bb3ed670ebd1453690044495826104 | 1 (#13) | 20,000 |
| 0xeb50468f2bb2af90cad3b684f5481398a5d40ab9 | 1 (#14) | 20,000 |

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
at `latest` (2026-11-26) — all fifteen recipients are EOAs (`eth_getCode` = `0x`):

| Recipient | BNB now | Nonce (txs sent) | First BNB funder |
|-----------|---------|------------------|------------------|
| 0x128edc3f509f19c7dcf866c9655f6b6e41db3ff6 | 0 | 0 | **None — never received BNB.** An EOA with nonce 0 has never sent a transaction, so its balance can never have decreased; a 0 balance now means it never received BNB at all. It has no first funder. |
| 0xa8962d89a8011fc3a03998104f9c1daac3ce9275 | 0 | 0 | **None — never received BNB** (same proof). |
| 0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6 | 0 | 0 | **None — never received BNB** (same proof). |
| 0xeb50468f2bb2af90cad3b684f5481398a5d40ab9 | 0 | 0 | **None — never received BNB** (same proof). |
| 0x207581ac0916523f674ba74d17910e2e2f7e51a0 | 0.0005 | 0 | Unknown — holds BNB, never sent a tx; its first funder cannot be identified from free public data. |
| 0x4d2a5410f0d0733c0448e91e47608ebdc918a806 | 0.0005 | 1 | Unknown — did hold BNB and sent 1 tx; its first funder cannot be identified from free public data. |
| 0x6e9c17439cf81247965f9543645cfc8e746c4588 | 0.0005 | 0 | Unknown (same as above). |
| 0x75ca85a045b6648b31e335bc9742efebcaf778b4 | 0.0005 | 0 | Unknown (same as above). |
| 0x7da3ca7215a7d39e6f0f29dac6ead13024ac7744 | 0.0005 | 0 | Unknown (same as above). |
| 0x8043ed9e7b0b46322f2932de92fb5ec0a5a031fe | 0.0005 | 0 | Unknown (same as above). |
| 0xab97087102fa0d6a9373aaa5473224d00ae782f7 | 0.0005 | 0 | Unknown (same as above). |
| 0xfb200657f7266157a45dfcc6c09690726daa24e6 | 0.0005 | 0 | Unknown (same as above). |
| 0xc00d98e7c3ba26c811a0763dbdc58b3c368b0fab | 0.00250724 | 0 | Unknown (same as above). |
| 0xd01f18a13e8d84da238e2e0f18b4f81de5670dca | 0.001 | 1 | Unknown (same as above). |
| 0xe1977ff4e6bb3ed670ebd1453690044495826104 | 0.002693682 | 35 | Unknown (same as above). |

Grouping conclusion:

- The four never-funded recipients cannot share a first funder with anyone —
  each is its own operator under the funder test.
- Whether the eleven funded recipients share a funder with each other or with
  the treasury is **unknown** from the data available here; it needs a BscScan /
  archive-node lookup the requester can run.
- **Distinct operators implied: at least 4, at most 15.** (4 if all eleven funded
  wallets share one funder; 15 if all funders differ.)
- Observable but NOT proof of shared operators: eight recipients hold exactly
  0.0005 BNB each, and fourteen of the seventeen transfers landed in two tight
  batches (01:25–01:27 COT and 13:25 COT). Identical funding amounts and same
  batch are consistent with — but do not prove — a shared operator. The funder
  test above is the decisive one, and it separates the four never-funded wallets
  regardless.

## Unexplained transfers

**None.** All 17 transfers out of the treasury in the window are plain
treasury → recipient FLAPJAX transfers, each listed above with its hash,
block, time, recipient and amount. No transfer failed to parse and no
destination is a contract (all recipients are EOAs).

## Uncovered receipt

```
uncovered_tx=0xab34b0c9fae3ae44f389f21f6d1ed79117e39fcf673c9acda1cc6a0b761c0309
```

Transfer #17 (block 135702474, 2026-11-25 13:25:55 COT, 50,000 FLAPJAX to
0xa8962d89a8011fc3a03998104f9c1daac3ce9275), checked in full above. The task's
award count is 0 at the time of writing, so no claim has been accepted yet;
one earlier submission exists but its file is not readable from here, so
"uncovered" is stated to the best of verifiable knowledge.

## Required submission fields

```
src=taskmarket
agent_id=1230067
uncovered_tx=0xab34b0c9fae3ae44f389f21f6d1ed79117e39fcf673c9acda1cc6a0b761c0309
wallet=0x84aF27BfB24222750d7723c314CE76A5165A59A7
```

Audit prepared 2026-11-26 from BSC chain data alone. All hashes, blocks and
amounts above are verifiable on BscScan or any public BSC node.
