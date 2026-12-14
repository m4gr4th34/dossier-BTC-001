# 03 — Scaling and programmability (research notes)

Pass date: 11 Dec 2026. Tags: **[spec]** protocol rule, **[meas]** measurement, **[demo]** demonstration, **[target]**, **[press]**, **[est]** analyst estimate. Provenance: **(P)** independent peer-reviewed, **(Pre)** preprint, **(T)** project team / vendor / advocate, **(N)** news. Source keys refer to the list at the end. Several pages were served as stored copies; retrieval dates are noted where they matter.

## 1. Base-layer capacity and measured use

- [spec] Block weight = 3 x base size + total size, capped at 4,000,000 WU; sigop budget 80,000; witness bytes cost 1 WU, other bytes 4 (BIP-141) [S1]. Target interval 10 min.
- [est, own arithmetic] 1,000,000 vB per ~600 s = ~1,667 vB/s: about 12 tx/s at 140 vB per tx, 6.7 at 250 vB, 4.2 at 400 vB. Pre-SegWit ceiling was put at 3.3 to 7 tx/s, with a realised 1.57 tx/s in Oct 2015 [S2] (P).
- [meas] 7-day mean of ~317,000 tx/day on 6 Jun 2025 (The Block data), lowest since Oct 2023; 256,000 on 1 Jun 2025 (YCharts) [S3] (N). That is ~3.7 tx/s.
- [meas] Aug 2025, Galaxy's own node: ~15% of daily blocks were "free" (mean fee rate at or under 1 sat/vB); share of blocks under 3.9M WU touched nearly 50% at times; OP_RETURN share of transactions fell from 40-60% (Q2-Q3 2024) to ~20% [S4] (T, analyst).
- [spec/policy] Bitcoin Core PR #33106 cut the default relay floor from 1 to 0.1 sat/vB (Optech, 22 Aug 2025) [S5].
- [meas] 2026: daily counts above 800,000 at times (CryptoQuant, via CryptoSlate 19 Jun 2026), ~80% of them under 0.01 BTC; mempool ~128,000 unconfirmed; total fees 3.458 BTC on 18 Jun 2026; mean fee ~US$0.27 (BitInfoCharts) [S6] (N). So counts rose while fee revenue fell.
- [meas] Fees were 0.69% of miner revenue in Aug 2026, 0.52% in Apr 2026 (ten-year low), under 1% for nearly a year (Glassnode via Cointelegraph, 12 Aug 2026) [S7] (N).
- [meas] Fee extreme: mean fee US$128.45 on 20 Apr 2024 (halving day, Runes launch), US$34.8 next day (YCharts) [S8] (N). Congestion is episodic, not chronic.

## 2. Block-size dispute and the big-block forks

- Timeline: Bitcoin XT 2015, Classic 2016, SegWit live Aug 2017, SegWit2x hard fork called off 8 Nov 2017 [S9] (tertiary). BCH forked Aug 2017 at 8 MB, later 32 MB; BSV split Nov 2018 (128 MB, later uncapped) [S9][S10].
- [meas, weak source] Jun 2026: BCH ~11,000 tx/day, mean block ~42 KB (0.13% of its limit), ~4 EH/s against ~830-1,060 EH/s for BTC, i.e. roughly 0.4% of SHA-256 hashrate; BSV ~189 PH/s (~0.02%) [S10][S11] (T, no provider named; the two Spark pages give different BTC hashrate).
- [meas] BCH, May 2019: an exploit of a client bug produced near-empty blocks, then a 2-block reorg; a 25-transaction double spend of 3,392 BCH (~US$1.3M), per BitMEX Research as reported [S12] (N).
- [meas] BSV, 3 Aug 2021: majority-hashrate attack with one successful 14-block reorg and up to three competing chains (Coin Metrics' L. Nuzzi); an earlier attack in July; the BSV association told nodes to invalidate the attacker chain by hand; Huobi, OKEx and Bittrex had delisted after July [S13][S14] (N).
- (P) Kwon, Kim, Shin, Kim (IEEE S&P 2019): miners switch between chains sharing a PoW as difficulty moves; equilibrium leaves only a loyal faction on the lower-valued chain, weakening its security [S15].
- [demo] BSV "Teranode": 504.7 GB block, 2.83 billion tx, ~1.11M tx/s mean, on an internal test network at difficulty 1, nodes ~EUR 10,000 each (CoinGeek, 11 Nov 2026) [S16] (T, advocate; unverified).
- Reading: the forks showed capacity is not the binding constraint on adoption, and that a minority chain on shared hardware is cheap to attack.

## 3. Lightning

- [meas] Public capacity and channels, mempool.space API (stored copy, series ends 30 Aug 2026): 1 Jan 2024: 5,026 BTC / 59,232 channels; 28 Dec 2025 (series peak): 5,851.5 BTC / 41,878; 16 Jun 2026: 4,798 BTC / 40,664 channels / 17,420 nodes; 30 Aug 2026: 3,754 BTC / 32,518 [S17][S18].
- Disagreements: CryptoSlate (mempool.space) gives >5,400 BTC late 2023 and ~4,200 BTC Aug 2025 [S19]; Bitcoin Visuals via NewsBTC gives a record ~5,606 BTC (peak ~5,637) on ~17 Dec 2025 with 48,678 channels [S20]; Spark gives ~5,637 BTC as the Dec 2025 high [S21] (T). Providers differ by several hundred BTC and thousands of channels.
- [meas] (T) River, Aug 2023: 99.7% success on ~308,000 payments from its own nodes (the same report also shows a 2.63% failure figure, unreconciled); main failure cause was no path with enough liquidity. [est] 6.6M routed payments and ~2,950 BTC that month; public capacity ~5,000 BTC; 1 self-custodial user per 8 custodial [S22].
- [meas] (Pre) Waugh and Holz 2020: success falls with amount; at best about a third of destination nodes reachable [S23]. (Pre) Zabka et al. 2022: a few nodes carry a large share; Gini up more than 10% in two years [S24].
- [est] (T) River: US$1.17B over 5.22M payments in Nov 2025, below the Aug 2023 count. Custodial share: P. Sztorc claims over 80% of payments (4 Oct 2026); Amboss's CEO says it cannot be established from public data; Amboss simulation 99.66% success at US$100 [S25] (N).
- Attacks: replacement cycling (A. Riard, 16 Oct 2023; CVE-2023-40231 to -40234), where a counterparty repeatedly evicts the victim's HTLC-timeout from mempools; mitigations are rebroadcast, mempool watching and longer CLTV deltas; the discloser says it stays practical for advanced attackers [S26][S27]. Channel jamming (described Aug 2015): hold liquidity or fill the 483 HTLC slots over ~20 hops at near-zero cost; fixes (upfront fees, reputation) are experimental in 2026 [S28]; (Pre) Shikhelman and Tikhomirov 2022 propose unconditional fees plus reputation [S29].

## 4. Covenants and script upgrades (late 2026)

- No covenant opcode is active on mainnet or merged in Bitcoin Core [S30] (T).
- BIP-119 CTV: Draft. Activation client posted 9 Feb 2026: bit 5, 30 Mar 2026 to 30 Mar 2027, 90% threshold (1,815 of 2,016), minimum activation height 1,001,952 (~May 2027) [S31]. Signalling 0% in late May 2026 [S30]. Enables template-committed outputs: vaults, congestion-control batches, non-interactive Ark rounds.
- BIP-348 CSFS: in the BIPs repo since Nov 2024, inactive; with CTV gives LN-Symmetry-style rebindable updates. LNHANCE (B. Black) = CTV + CSFS + BIP-349 INTERNALKEY; no client [S30].
- BIP-347 OP_CAT (Heilman, Sabouri): status Complete; 520-byte result cap; signet only; listed uses include vaults, tree signatures, Lamport signatures and removing BitVM2's trusted setup [S32].
- Great Script Restoration (Russell, Moik): BIP-440 varops budget, BIP-441 restores 15 opcodes in tapleaf 0xC2, element limit 520 bytes to 4 MB; plus OP_TX; Draft [S33][S34].
- Counter-current: BIP-110 (temporary data limits, 55% threshold) drew 2.53% signalling; enforcing nodes split at block 961,632 on 8 Aug 2026, mined two blocks and stalled at ~0.15% of hashrate [S35][S36] (N).

## 5. BitVM, rollups, sidechains

- (P) BitVM2 (Linus Woll et al., USENIX Security 2026): setup trust drops from honest majority to 1-of-n; one rational operator for liveness; anyone can challenge; a full challenge was run on mainnet [S37]. Citrea mainnet 27 Jan 2026 with the Clementine bridge [S38] (N); Bitlayer bridge 2025 [S39] (sponsored).
- Liquid: 11-of-15 functionary multisig [S40] (T). [meas] 6 Sep 2026: a range-proof cache bug in Elements let an attacker mint ~4,000 unbacked L-BTC; signers released ~3,996 BTC about 36 minutes later; reserve fell from ~4,205 to 197 BTC; 3,400 BTC returned, ~602 BTC not; no keys compromised [S41] (T). Full backing reported restored 3 Nov 2026, shortfall reportedly covered by Blockstream [S42] (N).
- Rootstock: 83.96% of Bitcoin hashrate merge-mined it in Q2 2026 [S43] (T); a 1-of-n BitVMX bridge ("Union") is proposed [S44] (Pre, T).
- Ark: (Pre) formal model; ~200 vB per batch; unilateral exit needs O(log n) transactions of ~150 vB [S45]. Receivers of offchain payments rely on sender and operator not colluding; VTXOs expire and must be refreshed; mainnet Nov 2025 (Arkade), Jun 2026 (Bark) [S46].
- BIP-300 drivechains: Draft since 2017; withdrawals need 13,150 miner acknowledgements within 26,300 blocks, so a hashrate majority can take escrowed coins [S47][S48].

## 6. High-throughput designs elsewhere

- Solana: seven full outages Dec 2020 to Feb 2024, 4.5 to ~19 hours each [S49] (T). Validator spec: 12+ cores, 256 GB+ RAM, NVMe, 2-10 Gbit/s [S50]. 12 Aug 2026: one hosting provider's fault took ~29% of stake offline for ~30 min, no halt [S51] (T).
- Ethereum: Fusaka 3 Dec 2025 (PeerDAS; full nodes keep 1/8 of blob data) [S52]; blob target/max 10/15 on 9 Dec 2025, 14/21 on 7 Jan 2026 [S53]. MigaLabs gives BPO1 target as 12 (disagreement), and found median blobs per slot fell to 4, i.e. capacity under-used [S54]. Rollups: 13 Stage 0, 6 Stage 1, 3 Stage 2; Base ~149 user ops/s 7-day mean (ETHBEAT, retrieved 11 Dec 2026) [S55]. (Pre) L2 median fee fell from US$0.05 to US$0.0015, Jan 2024 to Mar 2026 [S56].
- Kaspa: 1 to 10 blocks/s on 5 May 2025; pool bandwidth ~10x [S57] (T); node docs recommend 8 cores, 16 GB, 40 Mbit/s [S58] (undated).

## 7. The trilemma claim

- Formal support exists for narrower statements: Nakamoto-consensus security degrades with block rate times network delay (Dembo et al.) [S59]; stale rate stays ~0.1% up to 4 MB at 10 min, and 1 MB at 1 min (~60 tx/s) costs little security if propagation is efficient (Gervais et al. 2016) [S60] (P).
- Empirical bound for the 2015 network: 4 MB at 10 min (~27 tx/s) or a ~12 s interval while 90% of nodes keep up [S2] (P).
- A general three-way impossibility: one journal proof assumes every node stores the full ledger and uniform resources [S61], which excludes sampling and rollups. A survey finds no agreed metrics [S62]. A preprint claims refutation [S63].

## 8. What a redesign would change, and the cost (synthesis, not sourced claims)

- Larger or elastic blocks: 4 MB-class blocks were within measured 2015 limits, but 2025-26 demand does not fill today's blocks and fees are under 1% of miner revenue; more space lowers fee income further.
- Malleability-free transaction IDs and introspection opcodes from genesis: would have allowed channels, vaults and non-interactive Ark early. Cost: more consensus surface; no such opcode has activated after years of review.
- A native proof-verification path for bridges: replaces federations and 1-of-n committees. Cost: new cryptographic assumptions; the Liquid incident shows one verification bug can unback a peg.
- High base throughput (Solana, Kaspa style): datacentre-class nodes or 10x relay load, and a record of halts.

## Could not verify

- Lightning capacity after 30 Aug 2026, and the cause of the fall from 4,798 to 3,754 BTC between June and August 2026 (mempool.space API returned stored copies; 1-month series empty; direct API access blocked).
- BCH/BSV transaction counts and hashrate share from a named data provider (BitInfoCharts blocked by robots rules; Spark pages name no source).
- BitMEX Research's original 2019 BCH report (URL failed); which pools coordinated the reorg.
- CryptoSlate "invisible Lightning" article on unannounced exchange channels (fetch failed); Spark's "2x or more" private-capacity estimate has no stated basis.
- Exact threshold formula in Dembo et al., its venue (recalled as ACM CCS 2020) and DOI; Gervais et al. venue (recalled as ACM CCS 2016, DOI 10.1145/2976749.2978341 seen only in a search result).
- Title and ePrint number of the Shikhelman-Tikhomirov paper (recalled as "Unjamming Lightning", 2022/1454); authorship of arXiv:2507.05809.
- CTV miner signalling after May 2026; any covenant progress in H2 2026.
- Rootstock PowPeg signer count and threshold; BTC locked in Rootstock, Citrea and Bitlayer bridges; BitVM2 on-chain challenge cost; Clementine operator set.
- Whether Liquid peg-outs are fully reopened and governance changes adopted as of Dec 2026.
- Solana Alpenglow mainnet status and the 5,000 tx/s figure; Kaspa measured throughput and orphan rates; date of Kaspa hardware guidance.
- SegWit activation block height and BCH fork height; BCH adaptive block-size algorithm (2024); origin of the term "trilemma".
- Bitcoin block fullness and median fee rate for Q4 2026.

## Sources

- S1 Lombrozo, Lau, Wuille. BIP-141 Segregated Witness (Consensus layer). Bitcoin BIPs, assigned 2015-12-21. https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki
- S2 Croman, Decker, Eyal, Gencer, Juels, Kosba, Miller, Saxena, Shi, Sirer, Song, Wattenhofer. On Scaling Decentralized Blockchains (A Position Paper). 3rd Workshop on Bitcoin and Blockchain Research, FC 2016. DOI 10.1007/978-3-662-53357-4_8
- S3 Abrams. Bitcoin network transaction activity reaches lowest level since Oct. 2023. The Block, 8 Jun 2025. https://www.theblock.co/post/357389/
- S4 Owens. Where Did All the Fees Go? Galaxy Research, 20 Aug 2025. https://www.galaxy.com/insights/research/bitcoin-onchain-fees-utxo
- S5 Bitcoin Optech. Default minimum transaction relay feerates (topic page). https://bitcoinops.org/en/topics/default-minimum-transaction-relay-feerates/
- S6 Adejumo. Bitcoin network activity has a dramatic rebound. CryptoSlate, 19 Jun 2026. https://cryptoslate.com/bitcoin-network-activity-has-a-dramatic-rebound-hits-highest-since-2024-even-as-price-struggles/
- S7 Suberg. Bitcoin miners earn under 0.7% of revenue from fees. Cointelegraph, 12 Aug 2026. https://cointelegraph.com/news/bitcoin-miners-earn-under-07-of-revenue-from-fees-in-new-10-year-low
- S8 Shen. Bitcoin's average transaction fee comes down after record high. The Block, 22 Apr 2024. https://www.theblock.co/post/290034/
- S9 Wikipedia. Bitcoin scalability problem (retrieved copy of 30 Nov 2026). https://en.wikipedia.org/wiki/Bitcoin_scalability_problem
- S10 Spark. Bitcoin vs Bitcoin Cash vs BSV: Fork Comparison (data "as of June 2026"). https://www.spark.money/tools/bitcoin-fork-comparison
- S11 Spark. Bitcoin vs Bitcoin Cash (June 2026 data). https://www.spark.money/tools/bitcoin-vs-bitcoin-cash
- S12 Cermak. Bitcoin Cash experienced a 2-block reorganization. The Block, 25 May 2019. https://www.theblock.co/post/24851/
- S13 Malwa. Bitcoin SV hit by 51% attack. CryptoSlate, 4 Aug 2021. https://cryptoslate.com/bitcoin-sv-bsv-hit-by-51-attack-three-malicious-chains-created/
- S14 Wikipedia. Bitcoin Satoshi Vision (citing Bloomberg, 4 Aug 2021). https://en.wikipedia.org/wiki/Bitcoin_Satoshi_Vision
- S15 Kwon, Kim, Shin, Kim. Bitcoin vs. Bitcoin Cash: Coexistence or Downfall of Bitcoin Cash? IEEE S&P 2019. arXiv:1902.11064
- S16 Southurst. Teranode test mines 504GB block. CoinGeek, 11 Nov 2026. https://coingeek.com/teranode-test-mines-504gb-block-with-2-8b-transactions/
- S17 mempool.space. Lightning statistics API, latest (entry dated 16 Jun 2026). https://mempool.space/api/v1/lightning/statistics/latest
- S18 mempool.space. Lightning statistics API, 3-year series (ends 30 Aug 2026). https://mempool.space/api/v1/lightning/statistics/3y
- S19 Wright. Lightning Network capacity declined 20% in 2025. CryptoSlate, 6 Aug 2025. https://cryptoslate.com/?p=492845
- S20 Encila. Bitcoin Lightning Network sets fresh capacity record. NewsBTC, 17 Dec 2025. https://www.newsbtc.com/news/bitcoin/5606-bitcoin-lightning-network-sets-fresh-capacity-record/amp
- S21 bcNeutron. State of the Lightning Network in 2026. Spark, 3 Jun 2026. https://www.spark.money/research/lightning-network-2026-state
- S22 Wouters. The Lightning Network Grew by 1212% in 2 Years. River, 2023. https://www.river.com/learn/files/river-lightning-report-2023.pdf
- S23 Waugh, Holz. An empirical study of availability and reliability properties of the Bitcoin Lightning Network. arXiv:2006.14358, 2020.
- S24 Zabka, Foerster, Schmid, Decker. A Centrality Analysis of the Lightning Network. arXiv:2201.07746, 2022.
- S25 Comben. Is Bitcoin kidding itself about the Lightning Network? Cointelegraph Magazine, 13 Oct 2026. https://cointelegraph.com/magazine/is-bitcoin-kidding-itself-about-the-lightning-network
- S26 Riard. Full Disclosure: CVE-2023-40231/40232/40233/40234. bitcoin-dev, 16 Oct 2023. https://go.mail-archive.com/bitcoin-dev@lists.linuxfoundation.org/msg13008.html
- S27 Bitcoin Optech. Replacement cycling. https://bitcoinops.org/en/topics/replacement-cycling/
- S28 Bitcoin Optech. Channel jamming attacks. https://bitcoinops.org/en/topics/channel-jamming-attacks/
- S29 Shikhelman, Tikhomirov. Jamming-mitigation paper, IACR news item 25 Oct 2022. https://iacr.org/news/item/19413
- S30 bcNeutron. Bitcoin Covenant Activation. Spark, 3 Aug 2026. https://www.spark.money/research/bitcoin-covenant-activation-path-forward
- S31 1440000bytes. BIP 119 CTV activation client. Delving Bitcoin, 9 Feb 2026. https://delvingbitcoin.org/t/bip-119-ctv-activation-client/2242
- S32 Heilman, Sabouri. BIP-347 OP_CAT in Tapscript, created 2023-12-11. https://bips.dev/347
- S33 Russell, Moik. BIP-441 Restoration of disabled script (Tapleaf 0xC2), assigned 2026-03-25. https://bips.dev/441/
- S34 Bitcoin Optech Newsletter, 3 Oct 2025. https://bitcoinops.org/en/newsletters/2025/10/03/
- S35 Abrams. BIP-110 supporters split onto minority chain. The Block, 8 Aug 2026. https://theblock.co/news/ecosystems/2026-08-08-bitcoins-bip-110-supporters-split-onto-minority-chain-as-main-network-pulls-ahead-411213
- S36 Folkler. BIP-110 fork failed. crypto.news, 10-11 Aug 2026. https://crypto.news/bip-110-bitcoin-fork-failed-governance-2026/
- S37 Linus Woll, Aumayr, Avarikioti, Maffei, Pelosi, Thyfronitis Litos, Stefo, Tse, Zamyatin. Bridging Bitcoin to Second Layers via BitVM2. USENIX Security 2026, pp. 969-988. https://eprint.iacr.org/2025/1158
- S38 Kuhn. ZK-powered Bitcoin Layer 2 Citrea launches mainnet. The Block, 27 Jan 2026. https://www.theblock.co/post/387140/
- S39 Blockworks (sponsored). BitVM enters the implementation stage. 22 Sep 2025. https://blockworks.com/news/bitvm-implementation-stage
- S40 Liquid Federation. The Truth About Liquid. 4 Aug 2022. https://blog.liquid.net/the-truth-about-liquid/
- S41 Blockstream. Liquid Network security incident assessment. 23-25 Sep 2026. https://blog.liquid.net/liquid-network-security-incident-assessment/
- S42 Hunt. Liquid Network restores full bitcoin backing. The Block, 3 Nov 2026. https://theblock.co/news/ecosystems/2026-11-03-liquid-network-restores-full-bitcoin-backing-following-exploit-432387
- S43 RootstockLabs. Merged mining insights report Q2 2026. 27 Aug 2026. https://rootstock.io/blog/rootstock-x-bitcoin-merged-mining-insights-report-q2-2026/
- S44 Amela, Mishra, Lerner, Alvarez Cid-Fuentes. Union: A Trust-minimized Bridge for Rootstock. arXiv:2501.07435, 2025.
- S45 Keer, Alexopoulos, Maffei, Argentieri, Camilleri, Avarikioti. Ark: Offchain Transaction Batching in Bitcoin. arXiv:2605.20952, 2026.
- S46 Bitcoin Optech. Ark protocol. https://bitcoinops.org/en/topics/ark/
- S47 Sztorc, CryptAxe. BIP-300 Hashrate Escrows, assigned 2017-08-14. https://bitcoin.org/bip/300/
- S48 Todd. Drivechains review (paid by LayerTwo Labs, disclosed). 13 Oct 2023. https://petertodd.org/2023/drivechains
- S49 Lostin. A Complete History of Solana Outages. Helius, 23 Feb 2025. https://www.helius.dev/blog/solana-outages-complete-history
- S50 Anza. Validator requirements. https://docs.anza.xyz/operations/requirements
- S51 Creech. Solana: building trust in public. Solana Foundation, 14 Sep 2026. https://solana.com/news/solana-building-trust-in-public
- S52 ethereum.org. Fusaka. https://ethereum.org/en/roadmap/fusaka/
- S53 Kuhn. Ethereum rolls out final planned BPO fork. The Block, 7 Jan 2026. https://www.theblock.co/post/384709/
- S54 leobago (MigaLabs). Blob analysis after Fusaka and BPO updates. ethresear.ch, 14 Jan 2026, follow-up 9 Apr 2026. https://ethresear.ch/t/blob-analysis-after-fusaka-and-bpo-updates/23853
- S55 ETHBEAT (formerly L2BEAT). Layer 2 summary. https://ethbeat.org/layer2s/summary
- S56 Ambrosia, Mizrach. Transaction Costs and Speed in the Ethereum Ecosystem. arXiv:2606.22206, 2026.
- S57 coderofstuff. Post-Crescendo mining observations. Medium, 11 May 2025. https://medium.com/@coderofstuff/post-crescendo-mining-observations-50b99f36721a
- S58 Kaspa docs. Full Node Installation. https://github.com/kaspanet/docs/blob/main/Getting%20Started/Full%20Node%20Installation.md
- S59 Dembo, Kannan, Tas, Tse, Viswanath, Wang, Zeitouni. Everything is a Race and Nakamoto Always Wins. arXiv:2005.10484, 2020.
- S60 Gervais, Karame, Wüst, Glykantzis, Ritzdorf, Capkun. On the Security and Performance of Proof of Work Blockchains. IACR ePrint 2016/555. https://eprint.iacr.org/2016/555
- S61 Mssassi, Abou El Kalam. The Blockchain Trilemma: A Formal Proof of the Inherent Trade-Offs. Applied Sciences 15(1):19, 2025. DOI 10.3390/app15010019
- S62 Aliyu, Kannengiesser, Sunyaev. From Concept to Measurement: A Survey of How the Blockchain Trilemma Can Be Analyzed. arXiv:2505.03768, 2025.
- S63 A Formal Refutation of the Blockchain Trilemma. arXiv:2507.05809, 2025 (author not confirmed).
