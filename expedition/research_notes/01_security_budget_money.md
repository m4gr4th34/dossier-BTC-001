# 01 — Security budget and monetary policy (research notes)

Pass date: 11 Dec 2026. Tags: [spec] protocol rule, [meas] measurement, [demo] demonstration, [target], [press] press report, [est] analyst estimate, [calc] my arithmetic from a cited input. "PR" = independent peer-reviewed; "ADV" = project team, vendor or advocate; "WP" = working paper or preprint.

## 1. Subsidy schedule and fee share

- [spec] Subsidy halves every 210,000 blocks: 50 BTC at launch, 3.125 BTC since block 840,000 (April 2024), 1.5625 BTC from block 1,050,000, 0.78125 BTC from 2032, zero around 2140; cap just under 21 million. (Bitcoin consensus rules; restated in S1.)
- [meas] Chain tip was near block 979,653 on 11 Dec 2026 (mempool.space API, S2). [calc] Nominal issuance to that height is about 20.124 million BTC, 95.8% of the cap. [calc] 70,347 blocks remain to the halving; at 10 minutes each that lands around 12–13 April 2028 (estimate, drifts with hashrate).
- Fee share of miner revenue, Bitcoin mainnet (different windows, not in conflict):
  - [meas] 0.82% over blocks 975,334–979,653, roughly the 30 days to 11 Dec 2026: 111.43 BTC fees out of 13,611.43 BTC total reward (mempool.space, S2; ratio is [calc]).
  - [meas] 0.67% over the 90 days to 4 Oct 2026; 0.64% over 30 days; rolling 90-day share has mostly stayed under 5% across Bitcoin's history (CCAF, S1).
  - [press] 0.69% on about 12 Aug 2026 and a low of 0.52% in April 2026, below 1% for nearly a year (Glassnode via Cointelegraph, S3).
  - [press] 0.63% on 17 Nov 2026 (CoinGlass via KuCoin blog, S4).
  - [press] Total fees: 15,178 BTC in 2024; 1,720 BTC in 2025; 912 BTC from 1 Jan to 17 Nov 2026 (Coin Metrics as relayed by S4; not checked at Coin Metrics).
- [meas] Annualised miner revenue about US$12.0bn for 2026 (1 Jan–4 Oct), of which about US$11.93bn subsidy; 2025 total US$17.04bn. Miner revenue was 0.69% of market cap on 4 Oct 2026 (S1).
- [est] Cost to buy new hardware for a majority of hashrate: about US$24.6bn on 4 Oct 2026, 1.41% of market cap (CCAF benchmark, S1); an earlier Coin Metrics range was US$5–20bn (cited in S1). Hardware only; excludes power, sites, lead time.
- [meas] Daily fee income was 11.7 times as volatile as price over 90 days to 4 Oct 2026 (10.2 times over a year) (S1).
- [meas] Pools, 30 days to 4 Oct 2026: Foundry 25.3%, AntPool 20.3%, F2Pool 15.2%; top three 60.8%, top six 83% (S1).
- [est] Holding the subsidy's dollar value flat across halvings needs price to double each four years, about 19% a year. At the 2026 average price (US$73,180) subsidy income would be about US$5.96bn a year after 2028, US$2.98bn after 2032 (S1 illustration, not forecast).

## 2. The case that fee-only is unstable or under-secured

PR results:
- Carlsten, Kalodner, Weinberg, Narayanan (S5, CCS 2016). Model: fees accrue at a constant rate, blocks can hold everything pending, zero miner cost. Findings [demo, theory plus simulation]: block value becomes time-varying, so (a) "undercutting" (forking a rich block and leaving fees to bribe the next miner) is an equilibrium; it stays profitable while up to two-thirds of hashrate mines by default rules; (b) selfish mining pays at any hashrate share; at one-third share an improved strategy earns about 0.38 of rewards, a 13.6% gain; (c) miners idle when the mempool is empty. Authors call these lower bounds on deviation, not forecasts, and recommend a permanent block reward.
- Tsabary and Eyal (S6, CCS 2018): mining gaps appear well before the subsidy reaches zero and reward large coalitions.
- Budish (S7, QJE 2025). Three conditions (free entry, no-attack incentive, combined) imply the recurring payment to miners must be large relative to the one-off prize from an attack, so cost scales linearly with value at risk. Draft examples [est]: securing against a US$1bn attack costs about US$2.6tn a year in the base case (figures from the NBER conference draft, S7b; not rechecked against the journal text). Escape hatches: attacker capital that loses value (ASICs), which lowers required cost by three to four orders of magnitude but relies on collapse or outside law.
- Budish, Lewis-Pye, Roughgarden (S8, WP 2024): no permissionless protocol of Bitcoin's type can make attacks costly without collapse once the adversary holds half the resources; proof of stake with slashing can, below two-thirds of stake, under synchrony.
- Auer (S9, BIS WP 765, 2019): fees are under-provided because users free-ride; with no subsidy, finality could take months [est].
- Pagnotta (S10, RFS 2022): price and security are jointly determined, giving multiple equilibria and amplification of shocks.

Newer work (2025–2026):
- CCAF (S1, Oct 2026, institutional report, not journal-reviewed): [meas] after the April 2024 halving fees exceeded the subsidy for 104 consecutive blocks and none of the predicted behaviours (fee sniping, undercutting, systematic gaps) appeared on mainnet; mean daily fees then fell about 73% on 21 April 2024. Selfish mining has been detected on smaller chains, not Bitcoin.
- Lee (S11, WP June 2026): no structural deviation around the 2024 halving; model says deviation can begin once the subsidy is gone even at small fee levels; base fee plus fee floor plus adaptive block size raise the threshold.
- Kılıç and Akar (S12, WP Oct 2026): capital cost caps equilibrium hashrate and stops the mining gap swallowing the whole round.

Counter-arguments:
- Carlsten's results hold strictly only at zero subsidy and without a backlog (S1; authors concede effects shrink with full blocks).
- Gong, Minaei, Sun, Kate (S13, WP 2020–22): with real Bitcoin and Monero data, omitted transactions often do not fit the next block, so undercutting is less profitable; a transaction-selection defence is an equilibrium.
- Moroz, Aronoff, Narula, Parkes (S14, WP 2020): victims can counter-attack, giving a no-attack equilibrium.
- Hasu, Prestwich, Curtis (S15, ADV-leaning industry paper, 2019): sunk ASIC investment commits miners; a 60% attacker would need about 21,000 BTC of extractable value to profit [est]; fee-only works only with a persistent paying backlog.
- No fee-only test exists: the subsidy is still above 99% of revenue.

## 3. Proposed fixes in practice

- Tail emission, Monero. [spec] 0.6 XMR per 2-minute block after main emission of about 18.13 million XMR (S16). [calc] 157,680 XMR a year, about 0.85% of supply in 2022, falling slowly. Start date: docs say end of May 2022 (S16); a press report projected block 2,641,623 on 9 June 2022 (S17). Sources disagree by about ten days. Outcome: [meas] in 2025 the Qubic pool averaged 22% of hashrate, 28% (range 23–34%) during ten selfish-mining episodes, with short six-hour windows near or above half; it earned less than honest mining (25.3% of rewards on 28.0% hashrate) and never held a stable majority (Lee and Kim, S18, AFT 2026, PR). CCAF (S1) describes the same event as a brief majority with a six-block reorganisation. The sources differ on wording; both show tail emission did not prevent it. Lesson: a small perpetual subsidy on a small chain does not buy safety.
- Tail emission for Bitcoin. Todd (S19, ADV, bitcoin-dev, July 2022): with a constant loss rate, fixed emission converges to a finite supply; Tromp objects that the cap is identity. No BIP exists; CCAF rates feasibility low (S1). [spec] Dogecoin pays a perpetual 10,000 DOGE per block (S1).
- Demurrage. Freicoin [spec]: holding charge paid to miners (S20); negligible adoption. CCAF judges it harder to pass than tail emission (S1).
- Fee burn plus issuance, Ethereum. [spec] EIP-1559 (S21): protocol-set base fee, burned; adjusts at most 12.5% a block; tips go to the proposer. [meas] Liu et al. (S22, CCS 2022, PR): smoother fees and shorter waits, little change in fee level or consensus security. [meas] Cumulative burn 4,643,511 ETH from 5 Aug 2021 to 8 Nov 2026, but only 2,694 ETH in the prior 30 days (ultrasound.money via S23). [press] Supply about 122.1 million ETH on 5 Oct 2026 against 120.5 million at the Merge; issuance near 2,600 ETH a day, about 0.8% a year (S24). [meas] 122.29 million ETH on 11 Dec 2026 (S25). So the "deflationary" claim failed once activity moved to rollups; security is paid by issuance, not burn. Burning on Bitcoin would cut miner income (S1).
- Merged mining. Judmayer et al. (S26, PR workshop, 2017): merge-mined chains ran for long periods at or past safe pool-concentration limits. [est] Auxiliary chains give Bitcoin miners under 1% of revenue (S1).

## 4. The 21 million cap as monetary design

- Volatility. [meas] Baur and Dimpfl (S27, PR, 2021): nearly ten times major exchange rates. [press] 90-day realised volatility about 22 Oct 2026: bitcoin 38%, gold 23.5%, S&P 500 11%, EUR/USD 4.6%; bitcoin average since Jan 2020 about 58%, low 27.5% in Sept 2025 (CoinDesk calculation, S28). Falling, still far from currency-like. Causal link to the fixed supply is argued (Pagnotta), not measured.
- Lost coins. [est] 3.7 million BTC unmoved for five years or more (Chainalysis, June 2020, via S29); [est] 2.3–3.7 million "as of early 2025" (Chainalysis via Ledger, S30); [est] 1.5–2 million from dormant-key analysis (Chainalysis and River, 2025, via S30). The loss rate is unobservable (S1). Estimates rely on dormancy, which cannot separate lost from held.
- Concentration. [meas] End 2020: top 1,000 individual holders about 3 million BTC, top 10,000 about 5 million (a quarter of supply); intermediaries 5.5 million; about 50 miners held half of capacity (Makarov and Schoar, S31, WP). [est] October 2026: about 9.0 million BTC attributed to known entities, 11.1 million unattributed; Patoshi-pattern coins 1,123,658 BTC (Galaxy Research via KuCoin, S32).

## 5. What a redesign would change, and the cost

| Change | Buys | Costs |
|---|---|---|
| Perpetual small issuance (0.5–1%) | Predictable floor under miner income; removes time-varying block value | Breaks the cap and the credibility of fixed rules; hard fork; Monero shows it does not protect a small chain |
| Smoothed or pooled fees (base fee, fee floor, fee averaging) | Dampens undercutting incentive | New parameters; burn variants reduce miner income; off-chain payments can bypass |
| Demurrage or lost-coin recycling | Funds security from idle balances | Direct tax on holders; defining "lost" is contestable |
| Proof of stake with slashing | Attack cost tied to stock, not flow | Different trust model; needs synchrony assumptions and social recovery |
| Larger or adaptive blocks | More fee volume | Node cost; fee per transaction may fall faster than volume rises |
| Do nothing | Keeps cap and rule stability | Bets on 19% yearly price growth or a fee market that has not appeared |

## Sources

- S1 Wu, Neumueller, Wang. Funding Bitcoin's Future: Paying for Security as the Block Subsidy Fades. Cambridge Centre for Alternative Finance with Fii, Oct 2026. https://www.jbs.cam.ac.uk/wp-content/uploads/2026/10/ccaf-2026-funding-bitcoins-future.pdf
- S2 mempool.space API, reward-stats/4320, read 11 Dec 2026. https://mempool.space/api/v1/mining/reward-stats/4320
- S3 Suberg. Cointelegraph, 12 Aug 2026. https://cointelegraph.com/news/bitcoin-miners-earn-under-07-of-revenue-from-fees-in-new-10-year-low
- S4 KuCoin blog, 22 Nov 2026. https://www.kucoin.com/blog/bitcoin-miner-transaction-fees-912-btc-2026-network-security
- S5 Carlsten, Kalodner, Weinberg, Narayanan. On the Instability of Bitcoin Without the Block Reward. ACM CCS 2016, 154–167. DOI 10.1145/2976749.2978408. https://www.cs.princeton.edu/~arvindn/publications/mining_CCS.pdf
- S6 Tsabary, Eyal. The Gap Game. ACM CCS 2018. DOI 10.1145/3243734.3243737
- S7 Budish. Trust at Scale: The Economic Limits of Cryptocurrencies and Blockchains. Quarterly Journal of Economics 140(1), 1–62, 2025. DOI 10.1093/qje/qjae033. S7b draft: https://conference.nber.org/conf_papers/f204074/f204074.pdf
- S8 Budish, Lewis-Pye, Roughgarden. The Economic Limits of Permissionless Consensus. arXiv:2405.09173, 2024.
- S9 Auer. Beyond the doomsday economics of "proof-of-work" in cryptocurrencies. BIS Working Paper 765, Jan 2019. https://www.bis.org/publ/work765.htm
- S10 Pagnotta. Decentralizing Money: Bitcoin Prices and Blockchain Security. Review of Financial Studies 35(2), 866–907, 2022. DOI 10.1093/rfs/hhaa149
- S11 Lee, J. Bitcoin After Block Rewards. arXiv:2606.05503, June 2026.
- S12 Kılıç, Akar. Capital Costs Protect the Network. arXiv:2610.22451, Oct 2026.
- S13 Gong, Minaei, Sun, Kate. Towards Overcoming the Undercutting Problem. arXiv:2007.11480.
- S14 Moroz, Aronoff, Narula, Parkes. Double-Spend Counterattacks. arXiv:2002.10736, 2020.
- S15 Hasu, Prestwich, Curtis. A model for Bitcoin's security and the declining block subsidy. Oct 2019. https://uncommoncore.co/research-paper-a-model-for-bitcoins-security-and-the-declining-block-subsidy
- S16 Monero technical specs. https://docs.getmonero.org/technical-specs/ ; Moneropedia, tail emission. https://www.getmonero.org/resources/moneropedia/tail-emission.html
- S17 Trajcevski. FX Empire via Yahoo Finance, 8 June 2022. https://finance.yahoo.com/news/monero-xmr-tail-emission-upgrade-123734186.html
- S18 Lee, S., Kim. Inside Qubic's Selfish Mining Campaign on Monero. AFT 2026; arXiv:2512.01437.
- S19 Todd, bitcoin-dev, 9 July 2022. https://gnusha.org/pi/bitcoindev/YsmbKPrsM0wKXAYQ@petertodd.org
- S20 Bitcoin Wiki, Freicoin. https://en.bitcoin.it/wiki/Freicoin
- S21 Buterin, Conner, Dudley, Slipper, Norden, Bakhta. EIP-1559, created 2019, Final. https://eips.ethereum.org/EIPS/eip-1559
- S22 Liu, Lu, Nayak, Zhang, Zhang, Zhao. Empirical Analysis of EIP-1559. ACM CCS 2022. DOI 10.1145/3548606.3559341
- S23 CoinStats news (data dated 8 Nov 2026). https://coinstats.app/news/fe55feb904ffddf0374b8522becd2922420f5b6a42989cbf7b37c3c409a5d421_Ethereum-Burned-2694-ETH-in-30-Days-Its-FeeBurn-Floor-Needs-489-Million-a-Year/
- S24 Daodu. 24/7 Wall St., 5 Oct 2026. https://247wallst.com/investing/cryptocurrency/2026/10/05/ethereums-supply-are-we-seeing-inflation-again-at-2700/
- S25 ultrasound.money, read 11 Dec 2026. https://ultrasound.money/
- S26 Judmayer, Zamyatin, Stifter, Voyiatzis, Weippl. Merged Mining: Curse or Cure? CBT 2017; ePrint 2017/791. https://eprint.iacr.org/2017/791
- S27 Baur, Dimpfl. The volatility of Bitcoin and its role as a medium of exchange and a store of value. Empirical Economics 61(5), 2663–2683, 2021. DOI 10.1007/s00181-020-01990-5
- S28 CoinDesk analysis via FXStreet, 23 Oct 2026. https://www.fxstreet.com/cryptocurrencies/news/bitcoins-price-is-as-jumpy-as-nvidias-and-eight-times-more-turbulent-than-the-euro-202610231219
- S29 Phillips. Decrypt, 3 Jan 2021. https://decrypt.co/37171/lost-bitcoin-3-7-million-bitcoin-are-probably-forever
- S30 Ledger Academy, updated 19 Oct 2026. https://ledger.com/academy/topics/economics-and-regulation/how-many-bitcoin-are-lost-ledger
- S31 Makarov, Schoar. Blockchain Analysis of the Bitcoin Market. NBER WP 29396, 2021. DOI 10.3386/w29396
- S32 KuCoin blog, 27 Oct 2026. https://www.kucoin.com/blog/october-2026-bitcoin-ownership-report-unattributed-btc

## Could not verify

- Bitcoin spot price on 11 Dec 2026. Sources conflict or are indirect: S3 implies about US$63,600 on 11 Aug 2026 (production cost US$78,254 said to be 23% above spot); S1 uses US$86,521 on 4 Oct 2026; a page ticker near US$46,600 appeared on a stored copy of S3 with no date. No dollar security-budget figure is given for December for this reason.
- Exact date and height of the chain tip: S2 came from a stored copy stamped 11 Dec 2026 06:31 UTC; direct API access was blocked from this workspace.
- Coin Metrics yearly fee totals (912, 1,720, 15,178 BTC) and the CoinGlass and Glassnode fee-share readings: seen only through secondary articles.
- Budish's dollar examples: taken from an NBER conference draft, not the published QJE text; the journal's own discussion of a fee-only regime was not reached (text truncated).
- Chainalysis primary reports on lost coins (2017, 2020, 2025) and the River report: not opened; figures are second-hand and definitions vary.
- Galaxy Research ownership report (Oct 2026): not opened; seen through S32. No current ETF, corporate or government holdings total was verified.
- Monero tail-emission start: docs (end of May 2022) and press (9 June 2022, projected) not reconciled against a block explorer. Six-block reorganisation depth is from S1 only; S18's abstract pages gave no maximum depth.
- Ethereum: staked share (a 12 Aug 2026 headline in The Block gives 34%, article not opened); exact Merge-date supply; ultrasound.money burn and issuance fields did not load.
- Judmayer et al. pool-share numbers; Tsabary and Eyal gap sizes; Lee (S11) and Kılıç and Akar (S12) numerical results: abstracts only.
- Freicoin's demurrage rate (commonly quoted near 5% a year) and current status: the wiki page read is from 2013 and gives neither.
- Published journal version of Makarov and Schoar, and any holdings-concentration measure (Gini, entity-adjusted) newer than end 2020.
- Whether Gong et al. (S13) and Moroz et al. (S14) later appeared in peer-reviewed venues.
- Any peer-reviewed study that isolates the fixed supply as the cause of bitcoin's volatility: none found.
