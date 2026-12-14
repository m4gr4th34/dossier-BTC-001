# 02 — Consensus mechanism, energy use and mining centralisation

Research pass dated 11 Dec 2026. Figure tags: [S] specification, [M] measurement, [D] demonstration, [T] target, [P] press report, [A] analyst estimate. Source class: (PR) peer-reviewed, (AC) academic report or preprint, not journal-reviewed, (V) vendor / project team / advocate, (P) press. Source keys in brackets refer to the list at the end.

## 1. Bitcoin electricity, emissions, hashrate

- CCAF survey report, published 28 Apr 2025: annualised Bitcoin electricity use 138 TWh, about 0.5% of world consumption [A, model anchored on survey]; fleet efficiency 28.2 J/TH at June 2024 [M, survey]; sample 49 firms, about 48% of implied network hashrate; mix 52.4% sustainable (42.6% renewables, 9.8% nuclear), gas 38.2%, coal 8.9%; emissions 39.8 MtCO2e [A]. A location-based model in the same report gave 69.6 Mt, per a press summary [P]. (AC) [C1]
- CCAF preliminary second-edition data, presented by A. Neumueller in Dallas, reported 26 Jul 2026: about 190 TWh annualised at Dec 2025 (a rate, not calendar-year use), +38% on June 2024; low-carbon share 59.4%; emissions about 48 Mt; respondents just over half of hashrate. Preliminary; full report not yet seen. [P of A] [C2]
- CBECI method: hashrate times weighted efficiency of the hardware set that is profitable at 0.05 USD/kWh; PUE 1.10 best guess, 1.01 lower, 1.20 upper; bounds are hypothetical extremes [S of the model]. Changelog v1.9.0 (26 Nov 2026) added Bitdeer hardware and moved hashrate/fee inputs to HashPower. (AC) [C3]
- Width of the CBECI band: for 2023, EIA quoted it as 67 to 240 TWh, point 120 TWh [A]; EIA put US crypto mining at 0.6 to 2.3% of US electricity (25 to 91 TWh), 137 facilities identified, 1 Feb 2024 [A]. [E1]
- Digiconomist index, page modified 10 Dec 2026: 148.01 TWh/yr and 82.56 MtCO2 [A; economic/revenue approach; single-author advocate-run index]. [D1]
- DISAGREEMENT: electricity 148 TWh (Digiconomist, Dec 2026) versus about 190 TWh (CCAF, Dec 2025 rate); emissions about 48 Mt (CCAF survey mix) versus about 70 Mt (CCAF location-based, 2024) versus 82.6 Mt (Digiconomist). The emissions gap is mostly the assumed power mix, not the TWh.
- Hashrate [M, estimated from block intervals]: mempool.space on 11 Dec 2026 gave 953 EH/s (1-week), 920 (3-day), 865 (latest) [M1]; Hashrate Index 30-day average about 941 EH/s, early Oct 2026 [H1]; Glassnode via press: 8% below a year earlier on 24 Nov 2026, the first annual fall since 2021, attributed to record-low hashprice and capacity moving to AI/HPC [P] [K1]. Difficulty 145.09 T on 6 Dec 2026 [P] [P1].

## 2. Ethereum's Merge (15 Sep 2022): shown versus traded

Energy (demonstration at production scale, consistent across three sources):
- De Vries, Patterns 2023 (PR): power fell from 2.44 GW (range 0.42 to 8.88 GW) to 36–675 kW, a 99.84% to 99.9996% cut; method is hashrate times hardware efficiency before, node count times per-node watts after. Notes former GPUs cannot be tracked, so the global net saving is uncertain. [V1]
- CCRI report commissioned by ConsenSys, 15 Sep 2022 (V-commissioned): about 23 million MWh/yr down to about 2,600 (unit ambiguous on the press page), over 99.988%; CO2 over 11 Mt down to under 870 t. [R1]
- CCAF "Ethereum After the Merge", 10 Jul 2026 (AC): wall-plug audit of 20 client pairs; about 105 W per node, 8,522 discoverable nodes, 7.87 GWh/yr, 2.37 ktCO2e, over 99.9% below pre-Merge 2.4 GW; 64% of nodes in cloud/enterprise data centres; US 31%, Germany 16%. [C4]
- DISAGREEMENT: post-Merge absolute use 2.6 GWh (CCRI 2022) versus 7.87 GWh (CCAF 2026); both agree on the order of the reduction.

Traded away or introduced:
- Stake concentration: Lido 32% of staked ETH in Dec 2023 and 29.57% on 4 Apr 2024 (Dune dashboard via press) [P of M] [L1]; 21.18% on 30 Jun 2026 with Coinbase 10.9%, Binance 7.9%, 43.1 M ETH staked (Lido's own H1 2026 report via press) [V] [L2].
- Censorship: Wahrstätter et al., WWW 2024 (PR): 46% of post-Merge blocks (abstract; body says at least 56% to Feb 2024) came from OFAC-complying actors; Tornado Cash inclusion delay rose from 15.8 s (Aug 2022) to 29.3 s (Nov 2022) against 8.7 s for other transactions [M]. The paper's two percentages are not reconciled. [W1] Press, using mevwatch.info: OFAC-compliant blocks peaked near 80% in Nov 2022 and were 27% on 10 May 2023 [P] [T1]. Delay, not permanent exclusion, is what was measured. FOCIL (EIP-7805) was proposed as Hegota headliner on 28 Jan 2026 [T]; not confirmed shipped. [T2]
- Weak subjectivity: new or long-offline nodes need a recent checkpoint from a trusted source because withdrawn validators could sign an old alternative history (long-range attack); ethereum.org rates the added trust as comparable to trusting client developers (project team claim) [S] [F1]. Proof of work has no such requirement.

## 3. Bitcoin mining concentration

- Pool shares, blocks found, month to 11 Dec 2026 (mempool.space, 4,243 blocks) [M]: Foundry 24.1%, AntPool 21.4%, F2Pool 16.6%, ViaBTC 8.8%, SpiderPool 7.7%, MARA 5.8%, Luxor 5.4%, OCEAN 3.5%, SECPOOL 3.3%. Top two 45.6%, top three 62.2%. [M1]
- DISAGREEMENT over time and provider: Hashrate Index via CoinDesk, 11 May 2026: Foundry 34.2%, AntPool 14.2%, F2Pool 11.3%, SpiderPool 10.5% [P of M] [X1]; b10c, 15 Apr 2025: Foundry 30%, AntPool 19%, ViaBTC 14.5%, F2Pool 10% [M] [B1]. Shares move by 10 points within a year.
- Template building: b10c (independent developer, not peer-reviewed) infers from near-identical templates that AntPool plus about ten smaller pools (Poolin, Binance Pool, Braiins, Luxor, SecPool and others) work from one template source, about 40% of hashrate in 2024; with Foundry, two template producers covered 60–70% and six pools mined 96–99% of blocks. Inference, flagged as such by the author. [B1]
- Visible effect: two-block reorg at height 941,881 on 23 Mar 2026, Foundry's branch beating AntPool/ViaBTC [P, block data]. [X2]
- Hardware: Bitmain 82%, top three (with MicroBT, Canaan) over 99% (CCAF survey, June 2024) [M, survey] [C1]. Ferreira, Li, Nikolowa (RFS, PR) document Bitmain at 74.5% of ASIC sales (2018 prospectus) and Bitmain-linked pools at or above 30% of hashrate since Oct 2016, arguing that vertically integrated makers can steer governance. [G1] Press, 21 Nov 2026: Canaan, Bitdeer and Auradine (renamed Velaura) cut external sales, leaving Bitmain and MicroBT for new rigs [P] [N1].
- Geography: Hashrate Index (Luxor, a pool vendor), 5 Oct 2026: US 35.6%, Russia 18.1%, China 11.7%, Paraguay 4.8%; top three 65.4% [A] [H1]. CCAF's survey showed US 75.4%, which CCAF says overstates the US because of who responded [C1].
- Fixes: Stratum V2 lets miners build templates [S]. Seven pools near 75% of hashrate joined the working group 7–11 May 2026; joining is not deployment [P] [X1]. Miner-built templates under 3% of blocks, OCEAN/DATUM about 2% (vendor blog, mid-2026) [A, V] [S1]; OCEAN found 3.5% of blocks in the month to 11 Dec 2026 [M] [M1]. FPPS puts variance on the pool, which rewards balance-sheet size; most large-pool hashrate uses it (vendor blog, no hard figure) [A, V] [S2].

## 4. ASIC-resistant and alternative proof of work

- Monero RandomX (CPU-targeted since Nov 2019): MineXMR reached about 44% in Feb 2022 [P] [T3]. In Aug–Sep 2025 Qubic ran a selfish-mining campaign; Lee and Kim (AFT 2026, PR) measured 23–34% share in attack windows, brief six-hour spikes near 50%, no sustained majority, and revenue below the honest baseline (25.29% of rewards on 28.02% of hashrate) [M] [Q1]. An 18-block reorg on 14 Sep 2025 undid about 117–118 transactions, exceeding the 10-block lock; attribution unproven [P] [T4]. Bitmain has announced a RandomX machine (X9, 1 MH/s at 2,472 W claimed) [V claim] [O1].
- Kaspa (GHOSTDAG, kHeavyHash): undated 2026 pool tracker shows F2Pool 25.4%, HumPool 22.8%, ViaBTC 9.0%; top three 57% [M, single tracker] [KB].
- Useful work: Ball et al. (ePrint 2017/203) and Ofelimos (CRYPTO 2022, PR) are constructions [D on paper]; Merlina et al. (arXiv 2024) survey open prerequisites. No large deployment found. [U1–U3]
- Pattern: algorithm choice has not prevented pooling; it shifts who supplies hardware and widens the pool of rentable or redirectable hashrate.

## 5. Observed majority attacks

- Ethereum Classic, 31 Jul–1 Aug 2020: 807,260 ETC (5.6 M USD) double-spent, about 3,600 blocks replaced, hash power rented on NiceHash for about 17.5 BTC (192,000 USD) [A, Bitquery forensic] [BQ].
- Bitcoin Gold: May 2018 about 17.5–18 M USD; 23–24 Jan 2020 two reorgs of 14–15 blocks, about 72,000 USD double-spent at an estimated 1,700 USD each, roughly repaid by block rewards [A] [J1, MO].
- Moroz, Aronoff, Narula, Parkes (arXiv 2020, AC): table also lists ETC Jan 2019 (about 1.1 M USD), Vertcoin 2018, Zencash 2018, Litecoin Cash 2019; 18 double-spends on four coins Jul 2019–Feb 2020; rentable hashrate was about 0.5% of Bitcoin's but about 70 times Expanse's. Units in their table are inconsistent. [MO]
- Reading: cost scales with rentable hashrate relative to the chain's own, so a minority chain sharing an algorithm with a larger market is the exposed case (Budish's flow-cost argument [BU]).

## 6. What a redesign would change, and the price

Synthesis by this pass from the evidence above, not a sourced finding.

| Change | Gain | Cost |
|---|---|---|
| Proof of stake | Electricity down by over 99.8% (shown on Ethereum) | Weak subjectivity; stake pools and exchanges as gatekeepers; insiders hold initial stake; sanctions-style filtering observed |
| Miner-side templates in the base design (Stratum V2/DATUM style) | Removes pool control of transaction selection | Miners need a node and bandwidth; does not disperse hashrate or payouts |
| Non-custodial, auditable payouts (TIDES/PPLNS) | Less dependence on pool balance sheets | Miners carry variance; FPPS preferred when margins are thin |
| CPU/GPU-friendly algorithm | Wider hardware supply at launch | Rentable and botnet hashrate lower attack cost; ASICs still arrive (Ethash, RandomX X9 claim); Monero 2025 |
| Useful work | Offsets waste | Unproven at scale; usefulness can subsidise attackers |
| Fast DAG ordering (GHOSTDAG) | Lower variance, weaker pooling pressure in theory | Kaspa pools still concentrated |

## Could not verify

- Full text of the CCAF 2025 PDF beyond the first 100,000 characters: survey dates, how the 82% Bitmain share was computed, the 32.9–37.6 Mt alternative emissions figure's basis.
- Live CBECI point estimate and bounds for Dec 2026 (dashboard did not render); 2026 full second-edition report (only a press account of a talk).
- Digiconomist data date and stated method on the page itself.
- mempool.space direct API (blocked from shell; read through the fetch tool's stored copy, 11 Dec 2026).
- Bitcoin hashrate all-time high value and date (Oct 2025 implied, not confirmed).
- CCRI original report PDF and whether "2,600" is MWh; Lido's all-time peak share; original Dune and mevwatch data (press accounts only).
- Why Wahrstätter et al. give both 46% and 56%.
- Journal details for Ferreira et al. (RFS 36(4), 2023, doi:10.1093/rfs/hhac051) and Budish (QJE 2025) taken from memory; only working-paper versions opened.
- Ethash ASIC history (Bitmain E3, 2018) and pre-Merge Ethereum pool shares; Gencer et al. FC 2018 top-miner figures (abstract only).
- RandomX activation date (Nov 2019) from memory. Lovejoy thesis counts (abstract has none); Kaspa tracker date; Kaspa ASIC maker shares; RandomX X9 shipping status; Stratum V2 working group's own post; FOCIL shipping status; Monero's post-Qubic protocol response.
- Any peer-reviewed measurement of the share of Bitcoin hashrate paid under FPPS.

## Sources

- [C1] Neumueller A., Pieters G., Mohaddes K., Rousseau V., Zhang B. Cambridge Digital Mining Industry Report: Global Operations, Sentiment, and Energy Use. Cambridge Centre for Alternative Finance, Apr 2025. https://www.jbs.cam.ac.uk/wp-content/uploads/2025/04/2025-04-cambridge-digital-mining-industry-report.pdf ; summary https://www.jbs.cam.ac.uk/2025/cambridge-study-sustainable-energy-rising-in-bitcoin-mining/
- [C2] Stephanie O. "Hydropower overtakes gas as bitcoin mining power use jumps 38%". crypto.news, 26 Jul 2026. https://crypto.news/hydropower-overtakes-gas-as-bitcoin-mining-power-use-jumps-38/
- [C3] CCAF. CBECI methodology and change log. https://ccaf.io/cbnsi/cbeci/methodology ; https://ccaf.io/cbeci/change_log
- [C4] CCAF. Ethereum After the Merge – A Change in Power. 2026; press note by P. Coney, 10 Jul 2026. https://www.jbs.cam.ac.uk/2026/new-report-maps-ethereums-climate-footprint-with-new-precision/
- [E1] US EIA. Today in Energy, 1 Feb 2024. https://www.eia.gov/todayinenergy/detail.php?id=61364
- [D1] de Vries A. Bitcoin Energy Consumption Index. Digiconomist. https://digiconomist.net/bitcoin-energy-consumption
- [M1] mempool.space mining API, 1-month window. https://mempool.space/api/v1/mining/pools/1m
- [H1] Philpot I. Global Hashrate Heatmap Update: Q4 2026. Hashrate Index (Luxor), 5 Oct 2026. https://hashrateindex.com/blog/global-hashrate-heatmap-update-q4-2026-c/
- [K1] KuCoin news flash on Glassnode data, Nov 2026. https://www.kucoin.com/news/flash/bitcoin-hash-rate-drops-8-year-over-year-first-decline-since-2021-china-mining-ban
- [P1] Pickaxe, 6 Dec 2026. https://www.pickaxe.io/resources/news/bitcoin-mining-sees-hashrate-stability-on-dec-6-2026
- [V1] de Vries A. Cryptocurrencies on the road to sustainability: Ethereum paving the way for Bitcoin. Patterns 4(1):100633, 2023. doi:10.1016/j.patter.2022.100633
- [R1] ConsenSys press release on the CCRI Merge report, 15 Sep 2022. https://consensys.com/blog/ethereum-blockchain-eliminates-99-99-of-its-carbon-footprint-overnight-after-a-successful-merge-according-to-new-report
- [L1] Cointelegraph, 4 Apr 2024. https://cointelegraph.com/news/lido-ethereum-staking-market-share-below-30
- [L2] CryptoSlate, 9 Sep 2026. https://cryptoslate.com/ethereums-institutional-staking-boom-is-growing-but-lidos-share-is-shrinking/
- [W1] Wahrstätter A., Ernstberger J., Yaish A., Zhou L., Qin K., Tsuchiya T., Steinhorst S., Svetinovic D., Christin N., Barczentewicz M., Gervais A. Blockchain Censorship. WWW '24. doi:10.1145/3589334.3645431
- [T1] The Block, 10 May 2023. https://www.theblock.co/post/230179/ethereums-ofac-compliant-blocks-fall-to-27-marking-a-drop-in-protocol-level-censorship
- [T2] The Block, 28 Jan 2026. https://www.theblock.co/news/ecosystems/2026-01-28-ethereum-researchers-propose-focil-as-censorship-resistance-headliner-for-hegota-upgrade-387368
- [F1] ethereum.org. Weak subjectivity (page updated 26 Feb 2026). https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/weak-subjectivity/
- [B1] 0xB10C. Bitcoin Mining Centralization in 2025. 15 Apr 2025. https://b10c.me/blog/015-bitcoin-mining-centralization/
- [X1] CoinDesk, 11 May 2026. https://www.coindesk.com/markets/2026/05/11/bitcoin-mining-pools-with-75-of-btc-hashrate-join-open-standard-for-block-construction
- [X2] CoinDesk, 24 Mar 2026. https://www.coindesk.com/tech/2026/03/24/bitcoin-s-mining-concentration-just-showed-up-in-a-rare-2-block-reorg
- [G1] Ferreira D., Li J., Nikolowa R. Corporate Capture of Blockchain Governance. Working paper, Mar 2022 (later Review of Financial Studies). https://researchonline.lse.ac.uk/id/eprint/115618/1/Capture_RFS_revision3.pdf
- [N1] Kmieliauskas L. Bitcoin.com News, 21 Nov 2026. https://news.bitcoin.com/opinion-and-analysis/bitcoin-miners-fewer-hardware-sellers-2026-btc-tanked-ai-grew/
- [S1] Spark research blog, 15 Jul 2026. https://www.spark.money/research/bitcoin-block-template-mining-centralization
- [S2] Spark research blog, 31 Aug 2026. https://www.spark.money/research/bitcoin-mining-pool-payout-method-comparison
- [T3] The Block, 14 Feb 2022. https://www.theblock.co/linked/134117/concerns-grow-over-monero-mining-pool-that-has-44-of-the-networks-hash-rate
- [Q1] Lee S., Kim H. Inside Qubic's Selfish Mining Campaign on Monero: Evidence, Tactics, and Limits. AFT 2026, LIPIcs. doi:10.4230/LIPIcs.AFT.2026.28 ; arXiv:2512.01437
- [T4] The Block, 15 Sep 2025. https://www.theblock.co/post/370628
- [O1] monero-project/monero issue 10270 (Antminer X9). https://github.com/monero-project/monero/issues/10270
- [KB] MiningBoard Kaspa pool statistics (undated, 2026). https://miningboard.com/pool-stats/kaspa
- [U1] Ball M., Rosen A., Sabin M., Vasudevan P. N. Proofs of Useful Work. IACR ePrint 2017/203. https://ia.cr/2017/203
- [U2] Fitzi M., Kiayias A., Panagiotakos G., Russell A. Ofelimos: Combinatorial Optimization via Proof-of-Useful-Work. CRYPTO 2022. doi:10.1007/978-3-031-15979-4_12
- [U3] Merlina A., Garrett T., Vitenberg R. On Replacing Cryptopuzzles with Useful Computation in Blockchain Proof-of-Work Protocols. arXiv:2404.15735, 2024.
- [BQ] Studnev A. Attacker Stole 807K ETC in Ethereum Classic 51% Attack. Bitquery, Aug 2020. https://bitquery.io/blog/attacker-stole-807k-etc-in-ethereum-classic-51-attack
- [J1] metalicjames (GitHub user). "Bitcoin Gold (BTG) was 51% attacked". GitHub Gist, Jan 2020. https://gist.github.com/metalicjames/71321570a105940529e709651d0a9765
- [MO] Moroz D. J., Aronoff D. J., Narula N., Parkes D. C. Double-Spend Counterattacks: Threat of Retaliation in Proof-of-Work Systems. arXiv:2002.10736, 2020.
- [BU] Budish E. The Economic Limits of Bitcoin and the Blockchain. NBER Working Paper 24717, 2018. https://www.nber.org/papers/w24717
