# Ch2 research pass C: node cost, scaling plumbing, script, known-bug fixes

Pass date: 2026-12-12. Tags: SPEC = specification text; MEAS = measurement; DEMO = demonstration/release; TARGET = design goal; PRESS = press/secondary; EST = estimate. "Background" = from prior knowledge, not re-fetched this session; treat as OPEN-UNVERIFIED until checked.

## 1. Running a full node in 2026

- **Chain size.** 707 GB at block 928,000 (Dec 2025), up 34% from 530 GB at block 819,000 (2023). [MEAS, Lopp 2025]. bitcoin.org's requirements page for Core 31.0 says there's a one-time download of about 740 GB [SPEC/advisory, fetched 2026-12-12].
- **Core 31.0 minimums** (bitcoin.org) [SPEC]:
  - Default bare minimum: 750 GB disk, 512 MB RAM, 250 MB/day down (8 GB/month), 5 GB/day up (150 GB/month).
  - Minimum recommended: 2 GB RAM, 500 MB/day down (15 GB/month).
  - Pruned/custom: 7 GB disk, 256 MB RAM, 5 GB/month down, 300 MB/month up.
  - The page has no x86 CPU figure.
- **UTXO set.** On 2025-04-14 (block 892,385) there were 173,190,861 UTXOs, about 11 GB on disk [MEAS, mempool research report]:
  - 49.1% were under 1,000 sats.
  - 29.6% were inscription-related.
  - The count peaked at about 189.3M in Dec 2024 and was 164.08M on 2026-11-22 [MEAS via PRESS: CryptoSlate citing Blockchain.com and Firsthand Bitcoin]. I found no dated 2026 chainstate byte figure from a primary source.
- **IBD.** Bitcoin Core 30.0 did a full-validation sync to block 928,000 in **12 h 7 m** [MEAS, Lopp, published 2025-12-30]:
  - Settings: assumevalid=0, dbcache=24000, i7-8700, 32 GB RAM, NVMe, LAN peer.
  - Resources: 18.1 GB RAM peak, 690 GB downloaded, 1.2 TB disk writes.
  - Other clients: btcd 3 d 11 h, libbitcoin 20 h 51 m, Mako 1 d 18 h, Gocoin crashed (projected 13 h).
  - This is high-end, tuned hardware. Default settings on a Raspberry-Pi-class machine take far longer, and I found no 2026 measurement for that.
- **Core memory defaults.** In 31.0 the default dbcache rose from 450 to 1,024 MiB on hosts with ≥4 GiB RAM [SPEC, release notes]. In 29.0 the 16 GiB dbcache cap was dropped, and the release notes cite "recent UTXO set growth" [SPEC].
- **Design takeaway.** Sync is bound by UTXO-set I/O and memory, not bandwidth. A redesign should limit state growth, and it should commit the UTXO set so snapshots can be verified (see 2).

## 2. Utreexo, assumeUTXO, SwiftSync

- **Utreexo.** Source: Dryja, ePrint 2019/611. This is a preprint, not peer-reviewed. I couldn't fetch the ePrint page (blocked), so the figures below come from MIT DCI's summary.
  - Design: a forest of Merkle trees that supports deletions. A node keeps only the roots, and the spender supplies an inclusion proof.
  - Size of the stored roots: at most ~log2(N) hashes. With N ≈ 1.64e8 that's ≤28 × 32 B ≈ 0.9 KB [EST, my arithmetic].
  - 2019 simulation: proofs added about 25% to IBD download with a 500 MB cache [MEAS, per DCI post].
- **Specs.** BIPs 181 (P2P), 182 (validation) and 183 (accumulator) are in bitcoin/bips PR #1923. It was opened 2025-08-10 by Calvin Kim, with Dryja and Davidson Souza as authors. It is still open and isn't in the README index as of 2026-12-12 [SPEC draft]. Reviewers have questioned the choice of SHA-512/256.
- **Releases.** utreexod v0.5 and Floresta 0.9 were announced 2026-04-03 by Dryja on Delving [DEMO].
  - Node roles: bridge (stores the whole forest and builds proofs) and CSN (stores roots only).
  - New "proofless IBD" uses SwiftSync. Worst-case extra IBD data (no caching) fell from about 1.4 TB to about 200 GB [MEAS, project's own].
  - Disagreement: the 2019 figure was about +25% overhead with caching, while the 2026 worst case without caching was about +200%. The two were measured under different conditions, so they aren't directly comparable.
  - The team advises against putting all funds into these wallets yet.
- **assumeUTXO.** Mainnet parameters for height 840,000 shipped in Core 28.0 [SPEC]. Core master now carries snapshots at 840k, 880k, 910k, 935k and 965k (chainparams.cpp, fetched 2026-12-12) [SPEC].
  - You still get the snapshot out of band, and the node re-validates in the background.
  - A draft BIP for sharing UTXO snapshots over P2P appeared in Optech on 2026-05-15. Optech's 2026-12-04 issue covers a STARK proof of a UTXO snapshot [PRESS-primary].
- **SwiftSync.** Somsen; PoC on Delving, 2025-04 [DEMO].
  - Hints say which outputs end up unspent, so blocks can be validated in any order by aggregate-hash comparison.
  - The specs are BIPs 455–457 (Netzke and Somsen), bitcoin/bips PR #2152, ready for review since 2026-06-22. Merge status is unconfirmed [SPEC draft].
  - Estimated hintsfile size: about 119 MB at height 930,000 [EST].
- **Design takeaway.** A chain designed today could commit a UTXO-accumulator root in each block (consensus) and make SwiftSync-style hints and snapshots verifiable rather than trusted. Cost: proof bandwidth for CSNs, bridge-node centralization, and commitment of hash choice at genesis.

## 3. Relay

- **Compact blocks (BIP 152).** Corallo, Deployed [SPEC]. Blocks are announced as a header plus 6-byte short txids, and the receiver rebuilds the block from its mempool. High-bandwidth mode is used for a few peers. The aim is bandwidth, and latency falls as a side effect.
- **Erlay (BIP 330).** Naumenko and Wuille, status Draft [SPEC].
  - Source paper: Naumenko, Maxwell, Wuille, Fedorova, Beschastnikh, "Bandwidth-Efficient Transaction Relay in Bitcoin", arXiv:1905.10518; published at ACM CCS 2019 per the UBC-hosted PDF name (DOI not checked).
  - About half of node bandwidth goes on transaction announcements, and Erlay cuts total bandwidth by about 40% at current connectivity [MEAS, simulation].
  - Latency rises 3.15 s → 5.75 s [MEAS, simulation].
  - Optech (2025-03-14): it may save about 100 MB/day, about 20% for some nodes [EST].
  - Core status: `sendtxrcncl` negotiation (#23443) merged in 2022. **Full Erlay is not in any Core release** as of 31.x; none of the 28.0–31.0 release notes mention it.
- **FIBRE.** Could not verify its 2026 status (see end).
- **Mempool/package plumbing** (Core release notes) [SPEC]:
  - 28.0 (Oct 2024, background date): opportunistic 1-parent-1-child (1p1c) package relay, TRUC (BIP 431) standard, Pay-to-Anchor (BIP 433) standard.
  - 29.0: ephemeral dust.
  - 30.0: 2,500 legacy-sigop standardness cap; minrelay fee 0.1 sat/vB.
  - 31.0: **cluster mempool** (clusters ≤64 tx) and 1p1c with non-TRUC zero-fee parents.
  - Optech (2026-11-13) disclosed a TRUC sibling-eviction bug that could halt template building during a reorg [PRESS-primary].

## 4. Covenants and script (bitcoin/bips README index, 2026-12-12)

| Proposal | Status | What it enables |
|---|---|---|
| CTV, BIP 119 (Rubin) | Draft | Commits an output to the hash of its spending transaction's template: congestion trees, non-interactive channel opens, simple vaults. Known footgun: an underfunded 1-input template can strand coins (Stewart; Optech 2026-01-02). |
| CSFS, BIP 348 (Black, Rubin) | Draft | BIP340 signature check on an arbitrary message: delegation, oracles. With CTV/TEMPLATEHASH it gives rebindable signatures (LN-Symmetry). |
| INTERNALKEY, BIP 349 | Draft | Pushes the taproot internal key; saves bytes. |
| LNHANCE | Bundle, no single BIP | CTV + CSFS + INTERNALKEY + PAIRCOMMIT (BIP 442). |
| BIP 446 OP_TEMPLATEHASH / BIP 448 bundle (Sanders, Poinsot, Roose; 2026) | Draft | Taproot-native CTV analogue plus CSFS plus INTERNALKEY. Targets LN-Symmetry, PTLCs, Ark, DLCs. "Activation … to be determined." |
| OP_CAT, BIP 347 (Heilman, Sabouri) | Complete (spec finished), not deployed | Concatenation within the 520-byte limit. Merkle proofs in script, Lamport/post-quantum tricks, covenants via Schnorr tricks, BitVM improvements. |
| OP_VAULT, BIP 345 (O'Beirne, Sanders) | **Closed**; replacement: BIP 443 | Delayed withdrawal with a recovery path. Needs CTV. |
| OP_CHECKCONTRACTVERIFY, BIP 443 (Ingala) | Draft | Outputs carry committed data, and the script can constrain the keys/taptrees of outputs: general state machines, vaults, Ark/CoinPools. |
| Great Script Restoration, BIPs 440 varops budget / 441 tapleaf 0xC2 (Russell, Moik; 2026-03) | Draft | Brings back the pre-0.3.1 opcodes. Stack objects up to 4 MB. Cost metered per byte at weight × 10,000. |
| Simplicity | Live on Liquid mainnet (launched 2025-07-31, Blockstream) [PRESS/vendor] | A formally specified, combinator-based language. Not proposed for Bitcoin mainnet. |

- **What a vault needs from consensus:**
  1. Bind the *next* transaction (or at least its destination) without pre-signed keys being deleted.
  2. Carry an amount and destination across a timelocked "unvault" step (CSV).
  3. Allow a recovery sweep at any point before final withdrawal.
- CTV alone gives static vaults: destinations are fixed when the vault is made. BIP 345 needed CTV plus new opcodes and has been withdrawn. CCV (BIP 443) delivers the dynamic version, with amount-aware, revaulting vaults. CAT+CSFS can emulate covenants at higher byte cost.
- **Activation politics** [mailing list]:
  - CTV+CSFS letter: June 2025.
  - Activation workshops (/dev/fd0): from 2025-08-28.
  - Riard: "bored camp" (Aug 2025).
  - Activation-client meeting chose BIP9 with conservative periods (Optech 2026-01-02).
  - No covenant soft fork is active on mainnet as of 2026-12-12.

## 5. Known consensus defects a new chain fixes at genesis

**BIP 54, Consensus Cleanup** (Poinsot, Corallo). Status Complete, v1.0.0 2026-05-22, not activated [SPEC]. Exact rules:
1. **Timewarp and the Murch–Zawy attack.** At heights with N mod 2016 = 0, T_N ≥ T_{N−1} − 7200 s. At N mod 2016 = 2015, T_N ≥ T_{N−2015}.
   - Without the fix, a majority miner can push difficulty to the minimum in about 38 days.
   - The BIP's rationale: the 2-hour grace period instead of 10 minutes costs only about 3.3 s of block interval under attack.
2. **Sigops limit.** Legacy sigops per non-coinbase transaction, counted across scriptSig, scriptPubKey and P2SH redeemScript, must be ≤ 2,500.
   - Counting: CHECKSIG = 1; CHECKMULTISIG preceded by OP_1…OP_16 = n; otherwise 20; counted whether executed or not.
   - Effect: worst-case validation time falls about 40×. The worst block today can take minutes on high-end hardware and hours on low-end hardware (per the BIP).
3. **64-byte transactions are invalid** when their witness-stripped size is exactly 64 bytes. This stops a leaf being passed off as an inner Merkle node in SPV proofs. Such transactions have been non-standard since 0.16.1 and unused since 2016.
4. **Coinbase rules.** nLockTime must equal height − 1, and nSequence must not be 0xffffffff. This makes coinbases unique, so BIP 30 lookups can end. Without it, the first possible duplicate-coinbase height is block 1,983,702.

Status of BIP 54:
- Implemented in Inquisition (Optech 2026-02-13).
- Core PR #35793 implements it "without mainnet activation."
- Riard (2026-10-02, his own view) floats activation in H2 2027.
- The 64-byte rule is the most contested part; BIPs #2208 offers an alternative.

**Other defects:**
- **Value overflow** (CVE-2010-5139, block 74,638, Aug 2010). About 184 billion BTC were created in two outputs. It was fixed by a soft fork plus a chain rollback [background]. Genesis fix: range-check every amount and sum with checked arithmetic.
- **Duplicate coinbase/txids** (BIP 30, 2012; BIP 34 height-in-coinbase, 2013). Two historic duplicate pairs remain as exceptions [background]. Genesis fix: commit the height (BIP 54 style) from block 0.
- **Third-party malleability.** Fixed for segwit spends by BIP 141 (activated 2017-08-24) [background]. Genesis fix: keep witness data out of the txid from day one.
- **Quadratic sighash.** Fixed for segwit v0 (BIP 143) and taproot (BIP 341). Legacy spends are only bounded by BIP 54's sigops cap [background plus BIP 54].
- **2106 timestamp overflow** (uint32 nTime):
  - Asher Haim's thread (2025-12-10) proposed a hard fork to uint64.
  - O'Connor (2025-12-14): the chain *halts*, because median-time-past would exceed what can be represented.
  - Henry Romp's objection was timing (wait until 2060–80).
  - Doman (Optech 2026-01-02) asked whether BIP 54 could be loosened to keep a soft-fork fix possible; Maxwell argued against it.
  - Genesis fix: 64-bit timestamps, or modular time.
- **Other cleanup items** (from the BIP 54 and Optech topic lists): the CPFP carve-out was replaced by cluster mempool; OP_CODESEPARATOR/FindAndDelete were deliberately *not* disabled, because of confiscation concerns [SPEC rationale].

## 6. Silent payments (BIP 352)

- **Spec.** josibake, Somsen, Falbesoner; status Complete [SPEC]. The receiver does one ECDH per eligible transaction. The BIP puts light-client support out of scope (Appendix A).
- **BIP's own estimate.** About 33 B of tweak data per eligible transaction. The worst case is about 100 kB/block (450 MB/month). "As of today" it is about 7–12 kB/block (30–50 MB/month) [EST, using 2024 data].
- **Measured** (Rob Segers, bitcoindev, 2026-09-02; BlindBit Oracle v2 over blocks 709,656–965,089; author's own numbers, not independent) [MEAS]:
  - 187.8M tweaks, average 735 per block, 6.2 GB raw.
  - Full serving index: 109 GB.
  - BIP158 filters 22.6 KB/block; a taproot-only filter 3.7 KB/block.
  - v2 compute-index 59 KB/block.
- **Disagreement.** 735 tweaks × 33 B ≈ 24 kB/block [EST, my arithmetic], which is about 2–3× the BIP's 7–12 kB figure.
- **Wallets** (Spark research, 2026-11-12) [PRESS/vendor]:
  - Sending: Cake, Sparrow, BlueWallet, Nunchuk, Wasabi, BitBox02.
  - Receiving: Cake (scans on device) and Sparrow 2.5+ (with a Frigate server).
  - Bitcoin Core: no release supports silent payments; the secp256k1 module is merged (#1765) and the wallet PRs are still open.
- **Design option.** A redesign could commit tweak data in each block so light clients don't have to trust a server [EST/proposal].

## 7. Lightning: what base-layer features would help

- **Shipped:** TRUC, 1p1c package relay, P2A anchors, ephemeral dust, cluster mempool (Core 28–31). These mitigate pinning and fee-bumping problems. BOLTs #1228 (zero-fee commitments, Optech 2026-05-08) requires TRUC.
- **Still missing:**
  - Rebindable signatures for LN-Symmetry (eltoo), via APO (BIP 118, Draft) or CTV/TEMPLATEHASH + CSFS (BIP 448).
  - Template commitments, which would remove HTLC signature exchange and simplify PTLCs, per BIP 446/448.
  - Covenants for channel factories and Ark-style shared UTXOs; see Superscalar (Optech 2026-08-21) and "Ark as a channel factory" (Optech 2026-01-09).
- **Design takeaway:** at genesis, ship TRUC-like topology rules as policy, plus a minimal rebindable-signature or template primitive (CTV/TEMPLATEHASH + CSFS) or a general CCV, with a metered cost model (BIP 440 style).

## Sources

**Peer-reviewed**
- Naumenko, Maxwell, Wuille, Fedorova, Beschastnikh, "Bandwidth-Efficient Transaction Relay in Bitcoin," ACM CCS 2019; arXiv:1905.10518 (read via ar5iv; venue inferred from UBC file name ccs19.pdf; DOI not checked).

**Preprints**
- Dryja, "Utreexo: A dynamic hash-based accumulator optimized for the Bitcoin UTXO set," IACR ePrint 2019/611 (only MIT DCI summary read).

**Specifications** (github.com/bitcoin/bips, raw text fetched 2026-12-12)
- BIPs 54, 119, 152, 330, 345, 347, 348, 349, 352, 440, 441, 443, 446, 448, and the README index.
- PR #1923 (Utreexo BIPs 181–183) and PR #2152 (SwiftSync BIPs 455–457), via mirror.b10c.me.
- Bitcoin Core release notes 28.0, 29.0, 30.0, 31.0, 31.2 (github.com/bitcoin/bitcoin doc/release-notes).
- Bitcoin Core `src/kernel/chainparams.cpp` (master, 2026-12-12).

**Mailing lists, forums, newsletters**
- Bitcoin Optech topic pages: Erlay, assumeUTXO, v3/TRUC, consensus cleanup, channel factories; newsletter 2026-01-02.
- bitcoindev threads:
  - "Year 2106 Timestamp Overflow" (Dec 2025)
  - "Getting BIP54 past the finish line" (Riard, 2026-10-02)
  - "Workshops and Activation for CTV and CSFS" (2025-08-18)
  - "Silent payments light clients: measurements and index commitments" (Segers, 2026-09-02)
- Delving Bitcoin, "New Utreexo releases" (Dryja, 2026-04-03).

**Measurements and data sites**
- Lopp, "2025 Bitcoin Node Performance Tests," blog.lopp.net, 2025-12-30.
- mempool.space Research, "UTXO Set Report" (block 892,385).
- bitcoin.org, Bitcoin Core requirements page (31.0).

**Press and vendor**
- CryptoSlate (Wright, 2026-11-23), on the UTXO count.
- Spark research, silent-payment adoption (2026-11-12).
- Blockstream blog / The Block (2025-07-31), Simplicity on Liquid.

## Could not verify
- FIBRE's 2026 status (I believe it is largely defunct, but found no primary source).
- A 2026 primary-source UTXO-set byte size and current chain size at the tip.
- IBD time on low-end or default-config hardware in 2026.
- Full text of the Utreexo ePrint and the Erlay paper (the ePrint page and the arXiv abstract page were blocked: WebFetch permission requests for github.com/bitcoin/bips, eprint.iacr.org/2019/611, arxiv.org/abs/1905.10518 and the Spark wallet page were not answered; I used raw GitHub and ar5iv instead).
- Whether PR #2152 (SwiftSync BIPs) has merged.
- Whether a 2026 Core release beyond 31.2 exists (no 32.0 release notes in master).
- Exact dates for Core releases 29–31.
- Historical "background" items in §5 (value overflow details, BIP 30 duplicate pairs, segwit activation date) were not re-fetched.
- The IACR 2026/2037 silent-payments paper was not read.
- Optech's Erlay "100 MB/day" figure: method unknown.
