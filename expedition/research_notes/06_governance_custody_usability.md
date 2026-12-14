# 06 - Governance, upgradability, custody and usability

Research pass of 11 Dec 2026. Figure tags: [SPEC] protocol rule, [MEAS] measurement, [DEMO] demonstration, [TARGET], [PRESS] press report, [EST] analyst estimate. "Team claim" marks statements by project teams, vendors or advocates. Source numbers [Sn] refer to the list at the end.

## 1. How Bitcoin changes its rules

Soft-fork record (heights and dates from S1, a secondary compilation; parameters cross-checked against the BIP texts S2-S5):

| Change | Method | Activated |
|---|---|---|
| P2SH, BIP16 | Flag day after advisory miner polls; a 1 Mar 2012 date was abandoned for lack of support | 1 Apr 2012, block 173,805 |
| BIP34 / BIP66 / BIP65 | IsSuperMajority, 75% then 95% of last 1,000 blocks | 25 Mar 2013 / 4 Jul 2015 (363,725) / 14 Dec 2015 (388,381) |
| CSV, BIP68/112/113 | First BIP9 versionbits use, 95% of 2,016 blocks | 4 Jul 2016, block 419,328 |
| SegWit, BIP141 | BIP9 at 95%, window 15 Nov 2016 to 15 Nov 2017 [SPEC, S3]; stalled until BIP148 (UASF, mandatory signalling from 1 Aug 2017 [SPEC, S4]) and BIP91 (80%, 336-block periods, locked in 21 Jul 2017) | Locked in 9 Aug 2017; active 24 Aug 2017, block 481,824 |
| Taproot, BIP340-342 | Speedy Trial: 90% (1,815/2,016), window 24 Apr to 11 Aug 2021, min activation height 709,632 [SPEC, S5] | Threshold met 12 Jun 2021 (block 687,284); active 14 Nov 2021 |

- Gap: no consensus change has activated since 14 Nov 2021, a little over five years at the time of writing.
- Ossification evidence. A 9 Jun 2025 open letter posted by James O'Beirne asked Core contributors to prioritise review of CTV (BIP119) and CSFS (BIP348) within six months; replies from Poinsot, Sanders and others disputed the deadline and the lack of a flagship use case [S6]. Signatory count: roughly 50 on the mailing-list page [S6] vs 66 in press [PRESS, S7]; the two disagree. Nothing activated. Paul Sztorc (Sep 2026) argues that every post-Taproot soft-fork attempt has failed; he is an interested party as the Drivechain author [PRESS, advocate, S8].
- BIP54 itself has no activation parameters; Antoine Riard (2 Oct 2026) suggested beginning the activation conversation in the second half of 2027 [S9].

## 2. The 2025-26 data-carrier dispute

- Bitcoin Core 30.0 raised the default `-datacarriersize` to 100,000 bytes, which removes the practical OP_RETURN cap because the transaction-size limit binds first, and allowed several OP_RETURN outputs per transaction; `-datacarriersize=83` restores the old policy [SPEC, relay policy not consensus, S10]. Release date: 10 Oct 2025 on bitcoincore.org [S10]; the mailing-list announcement is dated 12 Oct 2025. Minor disagreement.
- Bitcoin Knots node share (reachable nodes, Coin Dance) [MEAS via PRESS]: 394 nodes at start of 2025; 2,909 nodes, 13.24%, on 19 Jun 2025 [S11]; peak 7,110 on 14 Sep 2025; 4,806 of 23,501, just over 20%, on 22 Sep 2025 [S12]; 5,193 of 23,189, about 22%, in late Mar 2026 [S13]. A different counter that includes non-listening nodes (Smart Wicked Bitcoin, 23 Mar 2026) showed 11,997 Knots and 10,361 BIP-110-signalling nodes against 22,362 Core v30 nodes [S13]. The two methods disagree by a factor of two; Jameson Lopp argued the BIP-110 surge may be Sybil-inflated (advocate claim, unproven) [S13].
- Soft fork that followed: BIP-110, "Reduced Data Temporary Softfork" (Dathon Ohm; draft 24 Oct 2025, number assigned 3 Dec 2025). Rules [SPEC, S14]: new scriptPubKeys capped at 34 bytes (83 for OP_RETURN), pushes and witness items capped at 256 bytes, OP_IF/OP_NOTIF banned in tapscript, Taproot annex and OP_SUCCESS spending banned; one-year life (52,416 blocks). Deployment: bit 4, 55% threshold (1,109/2,016), mandatory signalling from block 961,632.
- Outcome [MEAS]: 51 of 2,016 blocks (2.53%) signalled in the last period before the deadline (BIP-110 monitor via S15; Murch says just under 2.5%, S16). On 8 Aug 2026 enforcing nodes split off at block 961,632; that branch found two blocks while the main chain added 134, then stalled [S16]. Core's BIP-110 pull request #34930 had closed unmerged on 26 Mar 2026 [PRESS, S17]. Jon Atack proposed marking the BIP Closed on 9 Aug 2026 over one objection; the BIP text now reads Closed (changelog 9 Aug 2026) [S14, S16].
- Late 2026 status: Core 30 defaults stand; BIP-110 is dead on mainnet; no successor filter fork found.
- Inscriptions as evidence. Peer-reviewed measurement (Wiedenmann and Guettler, JBBA 2026, Dune data): about 67.3 million inscriptions from Dec 2022 to Mar 2024; inscription transactions were 34.6% of all transactions, 22.7% of block space and 22.1% of fees (6,423 of 29,060 BTC) between 20 Jan 2023 and 31 Mar 2024; mean block size rose from 1.18 to 1.74 MB [MEAS, S18]. Reading: a use nobody voted for arrived through Taproot's witness rules, and the only rule-based attempt to reverse it drew under 3% of hash power.

## 3. How other chains govern upgrades

- Ethereum: 21 named mainnet upgrades from Frontier (30 Jul 2015) to Fusaka (3 Dec 2025), all hard forks coordinated off-chain; Pectra 7 May 2025; Glamsterdam listed as next, undated [S19]. DAO fork: 20 Jul 2016, block 1,920,000, moved over 3.6 million ETH out of the drained contract after a transaction-weighted poll gave over 85% in favour; dissenting miners continued as Ethereum Classic [S19, foundation's own account].
- Tezos: on-chain stake-weighted amendment process; Tallinn was the 20th upgrade (Jan 2026) and Ushuaia the 21st (30 Jun 2026), with no chain split claimed [team claim, S20].
- Decred: 12 stakeholder consensus votes from Apr 2017 to Jun 2023; Yes shares 54% to 86%, No never above 1.81%, abstention 12% to 46% [MEAS, project documentation, S21]. Votes pass but are rarely contested, and a third or more of tickets often abstain.
- Zcash: funding and features decided by off-chain polls. On 7 Jan 2026 the whole Electric Coin Company staff resigned in a dispute with the Bootstrap board [PRESS, S22]. A Dec 2026 coin-weighted poll (about 1.63 million ZEC cast) backed post-quantum signatures and closing the Sapling pool with over 99.5% support [PRESS, S23].
- Pattern: faster cadence comes with identifiable decision-makers (core-dev calls, foundations, bakers), one bailout precedent (2016) and organisational failure modes.

## 4. Custody concentration

- US spot ETFs: about 1.27 to 1.32 million BTC, stated as 6.29% of supply, Sep 2026; IBIT alone 693,000 to 786,000 BTC [PRESS, no provider named, S24].
- Single custodian: Coinbase is custodian for 9 of the 11 US spot bitcoin ETFs, roughly 80% to 84% of assets (about $74bn of $91.7bn), attributed to Bitwise, article of 4 Aug 2026 with no as-of date [PRESS relaying an issuer statement, S25].
- BitcoinTreasuries.net, retrieved 11 Dec 2026 [MEAS, aggregator]: "ETFs and exchanges" 1,589,940 BTC; public companies 1,239,004 (Strategy 853,000); governments 645,654; DeFi and other 373,158; private companies 201,884 [S26]. My arithmetic: 4,049,640 BTC, 19.3% of 21 million; Strategy alone 4.1%.
- Exchanges: about 2.84 million BTC in exchange reserves, down from about 3.25 million at the 2024 peak (CryptoQuant, 23 Nov 2026) [MEAS, S27]. This set overlaps only partly with S26.
- Earlier baseline: Gemini with Glassnode (June 2025) put 30.9% of circulating supply with 216 centralised entities: exchanges over 3 million BTC, funds about 1.3 million, 101 public companies 765,300 [EST, S28].
- Governments: US estimates range from 198,109 BTC to about 324,000 (Arkham, Jul 2026) and 328,372 (Bitcoin Treasuries); no official inventory exists. The gap is mostly about 127,271 BTC under a civil forfeiture complaint from Oct 2025 [PRESS, S29].

## 5. Key loss and usability

- Lost-coin estimates [all EST]: Chainalysis, Nov 2017: 2.78 to 3.79 million BTC, coin-age segmentation with assumed loss rates, method confidential, treats Satoshi's roughly 1 million as lost [S30]. Chainalysis, Jun 2020: about 20% of 18.6 million mined, defined as unmoved for five years or more [S31]. River, Jan 2025: about 1.6 million BTC lost through self-custody plus about 1.2 million through exchange failures, using inactivity bands with probability weights [S32]. Ledger (2025, vendor) repeats 2.3 to 3.7 million [S33]. All infer loss from dormancy; none can separate lost from held.
- Peer-reviewed user studies. Krombholz et al., FC 2016: 990 Bitcoin users; about 22% had lost bitcoin through breaches or their own mistakes; about 46% used web-hosted wallets [MEAS, self-report, S34]. Abramova et al., CHI 2021: 395 users in three clusters (cypherpunks 36.7%, rookies 34.7%, hodlers 28.6%); conclusion that no single key-management model fits all [S35]. Ambati et al., SOUPS 2026: randomised lab trial, N=92, 12-word BIP-39 phrases against graphical keys, with an advantage reported for graphical keys [S36]. Zhou et al. (arXiv): six of eight blind participants failed wallet import in a pilot [S37].
- Inheritance: Cremation Institute survey, 1,150 holders, Oct 2019 to Jun 2020: 89% worried, 23% had a documented plan [non-academic survey, S38].
- Protocol-level recovery. Bitcoin: OP_VAULT (BIP-345, O'Beirne and Sanders, assigned 3 Feb 2023) would enforce a delay with a claw-back path; status Closed, with BIP 443 (OP_CHECKCONTRACTVERIFY) listed as proposed replacement; never activated [S39]. Ethereum: EIP-7702 shipped in Pectra (7 May 2025); over 11,000 authorisations in the first week (Dune) [S40], but Wintermute found over 80% of early delegations pointed at one wallet-sweeping contract [vendor analysis via PRESS, S41]; a preprint counts 150,000 events across 26,000 addresses and reports criminal concentration [not peer reviewed, S42]. Programmable accounts enable recovery and new theft paths together.

## 6. Consensus bugs a redesign would simply fix

- BIP54, Consensus Cleanup (Poinsot and Corallo; assigned 11 Apr 2025; v1.0.0 on 22 May 2026; status Complete, not deployed) [SPEC, S43]: (a) timewarp: first block of a retarget period may not be dated more than 7,200 s before its predecessor; (b) 2,500 legacy sigops per transaction, claimed to cut worst-case validation time 40-fold from minutes on fast hardware and hours on slow hardware [author claim]; (c) transactions of exactly 64 bytes without witness become invalid, closing a Merkle-proof ambiguity; (d) coinbase nLockTime must equal height minus one, ending duplicate-coinbase checks. Opposition: F2Pool co-founder Wang Chun said on 10 Aug 2026 he would not signal [PRESS, S44]; the 64-byte rule remains the most contested [S9].
- Timestamps: the unsigned 32-bit header time runs out on 7 Feb 2106, 06:28:15 UTC, and the chain then halts because each block must exceed median time past; a Dec 2025 list thread on a 64-bit hard fork reached no agreement [S45]. An Oct 2021 post claims a separate 2038 issue from signed-time handling in Core (software, not consensus) and that the 2106 fix needs a hard fork [S46].
- Value overflow: 15 Aug 2010, block 74,638 created about 184.467 billion BTC; patched by soft fork within five hours; the honest chain overtook at block 74,691; CVE-2010-5139 [S47].
- CVE-2018-17144: crash bug in 0.14.x, inflation bug in 0.15.0 to 0.16.2; reported 17 Sep 2018, binaries for 0.16.3 on 18 Sep, disclosed 20 Sep; no known exploitation [S48].

## 7. What a redesign would change, and what each change costs (my synthesis)

| Change | Gain | Cost |
|---|---|---|
| Ship BIP54 rules, 64-bit time and overflow-safe arithmetic at genesis | Removes known bug classes at no ideological cost | None at genesis; today the timestamp fix is a hard fork |
| Explicit activation rule (threshold, signalling, expiry) | Ends meta-disputes such as 2017 and 2026 | Whoever is counted (miners, coins, nodes) becomes the capture point; nodes are Sybil-cheap, coins sit with custodians (section 4) |
| On-chain coin voting | Tezos-style cadence without splits | ETF custodians and exchanges would hold the largest voting blocks; Decred shows high abstention |
| Scheduled hard forks | Ethereum-style delivery | Recognised coordinators; the 2016 precedent of reversing an outcome |
| Vault and recovery covenants at base layer | Addresses theft, loss and inheritance | Larger script surface; EIP-7702 shows the same hooks serve attackers |
| Data-carrying fixed in consensus rather than relay policy | Removes the v30 class of dispute | Either permanent filter politics or accepting arbitrary data as paid block space |

## Could not verify

- BitMEX Research fork history (blog.bitmex.com) would not open; soft-fork heights rest on S1, a secondary site. P2SH block 173,805 and SegWit lock-in block 479,808 are single-source.
- NVD entry for CVE-2023-50428 (inscriptions as datacarrier bypass) returned only the NVD home page; not used.
- No dated Knots or Core node share after Mar 2026; Coin Dance and Bitnodes were not read directly, so all node figures are relayed by press.
- Total US spot ETF bitcoin as of Dec 2026 from an issuer filing or named data provider; the 6.29% figure has no stated provider. Bitwise's original statement on Coinbase's custody share was not located.
- River's own report was not opened; the CryptoSlate summary pairs 1.6 million BTC with "over $1.5 billion", which is internally inconsistent.
- Chainalysis original 2017 and 2020 reports not opened (Fortune and The Block relays only).
- Krombholz et al. authors, venue and DOI are from the search listing (Krombholz, Judmayer, Gusenbauer, Weippl; FC 2016; 10.1007/978-3-662-54970-4_33); the repository page showed only title and abstract.
- SOUPS 2026 recall rates (abstract only). Abramova et al.'s reported theft rate of almost 40% among "hodlers" was not checked against the paper's tables and is left out above.
- Not researched in this pass and stated nowhere above as fact: ERC-4337 deployment date and account counts, Zcash ZIP 1014 and 1015 vote details, Decred quorum and threshold rules, Tezos turnout, the six-block chain split of July 2015, the March 2013 BIP50 split, government holdings outside the US.
- Whether BIP-110's Closed status was formally uncontested: the thread showed one standing objection as of 10 Aug 2026.
- CTV and CSFS status after mid-2025: no activation client or signalling found, but the search was not exhaustive.

## Sources

- S1 Spark, "Bitcoin Soft Fork History" (secondary compilation). https://www.spark.money/tools/bitcoin-soft-fork-history
- S2 Bitcoin Optech, "Soft fork activation" topic page. https://bitcoinops.org/en/topics/soft-fork-activation/
- S3 Lombrozo, Lau, Wuille, BIP 141 "Segregated Witness (Consensus layer)". https://bips.dev/141/
- S4 Shaolin Fry, BIP 148 "Mandatory activation of segwit deployment", 2017. https://bips.dev/148/
- S5 Wuille, Nick, Towns, BIP 341 "Taproot: SegWit version 1 spending rules", 2020. https://bips.dev/341/
- S6 O'Beirne et al., "CTV + CSFS: a letter", bitcoindev mailing list, 9 Jun 2025. https://groups.google.com/g/bitcoindev/c/KJF6A55DPJ8
- S7 Cointelegraph, article on BIP-119 timing, 14 Jul 2025. https://cointelegraph.com/news/bitcoin-upgrade-bip119-decided-end-year
- S8 crypto.news, interview with Paul Sztorc, 16 Sep 2026. https://crypto.news/bitcoin-cannot-activate-any-soft-forks-for-now/
- S9 Antoine Riard, "Getting BIP54 past the finish line", bitcoindev, 2 Oct 2026. https://groups.google.com/g/bitcoindev/c/TBBakeBK8_E
- S10 Bitcoin Core project, "Bitcoin Core 30.0" release notes, Oct 2025. https://bitcoincore.org/en/releases/30.0/
- S11 Cointelegraph, feature on Knots growth, 21 Jun 2025 (Coin Dance data). https://cointelegraph.com/news/bitcoin-knots-chain-split-kill-btc-price
- S12 Bitcoin.com News, Knots node decline, 23 Sep 2025 (Coin Dance data). https://news.bitcoin.com/from-peak-to-plunge-bitcoin-knots-loses-nearly-a-third-of-its-nodes-since-sept-14
- S13 G. Matos, CryptoSlate, 24 Mar 2026. https://cryptoslate.com/power-struggle-hits-bitcoin-network-over-anti-spam-proposal-with-claims-of-faked-node-support/
- S14 Dathon Ohm, BIP 110 "Reduced Data Temporary Softfork", 2025, status Closed. https://bips.dev/110/
- S15 The Block, BIP-110 split report, 8 Aug 2026. https://theblock.co/news/ecosystems/2026-08-08-bitcoins-bip-110-supporters-split-onto-minority-chain-as-main-network-pulls-ahead-411213
- S16 Atack, Murch, Towns, Provoost, Tonoski et al., "BIP 110: update status to closed", bitcoindev, 9-10 Aug 2026. https://groups.google.com/g/bitcoindev/c/b_aV3JUtUqg
- S17 L. Wright, CryptoSlate, 7 Aug 2026. https://cryptoslate.com/bitcoin-has-185-blocks-left-before-bip-110-rules-begin-rejecting-blocks/
- S18 A. Wiedenmann, A. Guettler, "Bitcoin Ordinals and Inscriptions: An Analysis of Bitcoin's Evolving Network Dynamics", The JBBA 9(1), 2026, DOI 10.31585/jbba-9-1-(1)2026. https://jbba.scholasticahq.com/api/v1/articles/153840-bitcoin-ordinals-and-inscriptions-an-analysis-of-bitcoin-s-evolving-network-dynamics.pdf
- S19 ethereum.org, "Timeline of all Ethereum forks". https://ethereum.org/ethereum-forks.md
- S20 Tezos, "Ushuaia is live", 30 Jun 2026, and Tallinn release, Jan 2026. https://tezos.com/media-center/2026/ushuaia-is-live/ ; https://tezos.com/media-center/2026/tallinn-upgrade/
- S21 Decred documentation, "Consensus Vote Archive". https://docs.decred.org/governance/consensus-rule-voting/consensus-vote-archive/
- S22 The Block, Zcash developer resignations, 8 Jan 2026. https://www.theblock.co/post/384737/zcash-developers-form-new-company
- S23 The Block, Zcash coinholder poll, 8 Dec 2026. https://theblock.co/news/ecosystems/2026-12-08-zcash-holders-back-post-quantum-upgrades-shielded-pool-safeguards-near-unanimous-vote-451502
- S24 Crypto Briefing, ETF share of supply, 19 Sep 2026. https://cryptobriefing.com/bitcoin-etfs-hold-6-percent-market-cap/
- S25 Crypto Briefing, Coinbase custody share per Bitwise, 4 Aug 2026. https://cryptobriefing.com/coinbase-dominates-spot-etf-custody/
- S26 BitcoinTreasuries.net, front page, retrieved 11 Dec 2026. https://bitcointreasuries.net/
- S27 Z. Sharif, CryptoQuant Quicktake, 23 Nov 2026. https://cryptoquant.com/insights/quicktake/6b04861dc8cd9516151e2bf2-Bitcoin-Exchange-Reserves-Fall-to-284-Million-BTC-Down-12-From-2024-Peak
- S28 Blockworks, summary of Gemini and Glassnode report, 12 Jun 2025. https://blockworks.com/news/30percent-bitcoin-centralized-entities
- S29 A. Radmilac, CryptoSlate, 8 Aug 2026. https://cryptoslate.com/the-us-says-it-has-a-bitcoin-reserve-but-nobody-can-agree-on-how-much-it-owns/
- S30 J. J. Roberts, N. Rapp, Fortune, 25 Nov 2017 (Chainalysis data). https://fortune.com/crypto/2017/11/25/lost-bitcoins
- S31 S. More, The Block, 18 Jun 2020 (Chainalysis data). https://www.theblock.co/post/68902/less-than-20-of-the-current-supply-of-bitcoin-is-used-for-trading-says-chainalysis
- S32 CryptoSlate, summary of River study, 15 Jan 2025. https://cryptoslate.com/insights/river-study-suggests-over-1-5-billion-in-bitcoin-lost-to-self-custody
- S33 Ledger Academy, "How many bitcoin are lost", 7 May 2025, updated 19 Oct 2026. https://ledger.com/academy/topics/economics-and-regulation/how-many-bitcoin-are-lost-ledger
- S34 K. Krombholz, A. Judmayer, M. Gusenbauer, E. Weippl, "The Other Side of the Coin: User Experiences with Bitcoin Security and Privacy", Financial Cryptography 2016, DOI 10.1007/978-3-662-54970-4_33. https://publications.cispa.saarland/2807
- S35 S. Abramova, A. Voskobojnikov, K. Beznosov, R. Boehme, "Bits Under the Mattress", CHI 2021, DOI 10.1145/3411764.3445679. https://informationsecurity.uibk.ac.at/pdfs/CHI2021_Bits_Under_the_Mattress.pdf
- S36 S. Ambati, D. Jablonski, C. Papachristou, B. Pugliese, J. Myers, N. Ivanov, "Not All Is Lost: Partial Recovery & Memorability in Self-Sovereign Digital Identity", SOUPS 2026, pp. 61-79. https://www.usenix.org/conference/soups2026/presentation/ambati
- S37 Z. Zhou, T. Sharma, L. Emano, S. Das, Y. Wang, "Iterative Design of An Accessible Crypto Wallet for Blind Users", arXiv:2306.06261. https://arxiv.org/pdf/2306.06261.pdf
- S38 CoinDesk, report on Cremation Institute survey, Jul 2020. https://hotfix.coindesk.com/markets/2020/07/08/only-23-of-hodlers-have-a-crypto-estate-plan-survey
- S39 J. O'Beirne, G. Sanders, BIP 345 "OP_VAULT", 2023, status Closed. https://bips.dev/345/
- S40 The Block, EIP-7702 authorisations, 15 May 2025. https://www.theblock.co/post/354414/smart-wallet-adoption-surges-after-pectra-upgrade
- S41 The Block, Wintermute warning, 1 Jun 2025. https://www.theblock.co/post/356481
- S42 M. Qi, Q. Wang, R. Li, T. Zhu, S. Chen, "EIP-7702 Phishing Attack", arXiv:2512.12174, Dec 2025. https://arxiv.org/abs/2512.12174
- S43 A. Poinsot, M. Corallo, BIP 54 "Consensus Cleanup". https://bips.dev/54
- S44 Bitcoin.com News, BIP-54 outlook, 12 Aug 2026. https://news.bitcoin.com/after-bip-110-flops-bitcoins-next-soft-fork-faces-a-showdown/
- S45 A. Haim et al., "Year 2106 Timestamp Overflow - Proposal for uint64 Migration", bitcoindev, Dec 2025. https://groups.google.com/g/bitcoindev/c/PHZEIRb04RY
- S46 yanmaani, vjudeu, "Year 2038 problem and year 2106 chain halting", bitcoin-dev, Oct 2021. https://lists.linuxfoundation.org/pipermail/bitcoin-dev/2021-October/019549.html
- S47 Bitcoin Wiki, "Value overflow incident". https://en.bitcoin.it/wiki/Value_overflow_incident
- S48 Bitcoin Core project, "CVE-2018-17144 Full Disclosure", 20 Sep 2018. https://bitcoincore.org/en/2018/09/20/notice/
