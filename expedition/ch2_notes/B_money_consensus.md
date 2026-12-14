# Ch2 research pass B: paying for security and consensus parameters

Pass date: 12 Dec 2026. Tags: [spec] specification, [meas] measurement, [demo] demonstration, [target], [press], [est] estimate (mine unless attributed). "PR" = peer-reviewed; "PP" = preprint; "ADV" = advocate, project, or forum source. Every source is listed at the end with its full identity. Where I read only an abstract, a stored copy, or a summary, I say so.

## 1. Tail emission sizing

- **Monero** [spec]: 0.6 XMR per block, with a 2-minute target block time (Monero technical specs, docs.getmonero.org, read 12 Dec 2026). The main emission was to give "~18.132 million coins by the end of May 2022", and the tail began at the end of May 2022 (Moneropedia). The same specs page also gives a different "max supply ~18.293 M + tail" figure and does not reconcile it with 18.132 M. **Conflict; not resolved.** Yearly tail issuance is 0.6 × 720 × 365.25 = 157,788 XMR [spec arithmetic]. Taking the 18.132 M anchor, supply on 12 Dec 2026 is about 18.85 M, and yearly inflation is about **0.84%** [est]. A third-party tracker (arnoldnakamura.codeberg.page, ADV) gives 0.84–0.85% for March 2026. Its two supply figures disagree with each other (18.5 M and 18.76 M). Monero's difficulty is recomputed every block over the last 720 blocks, with 20% of timestamp outliers dropped [spec]. Monero's block reward can come in under 0.6 XMR because of the block-size penalty [spec], so fees and block size are coupled.
- **Dogecoin** [spec]: a fixed 10,000 DOGE per 1-minute block, so about 5.26 B DOGE a year. A press explainer (Analytics Insight, 5 Apr 2026) gives a supply of about 154.9 B and inflation of about 3.2% in 2026 [press]. 5.26/155 ≈ 3.4% [est]. The small gap may come from blocks arriving slower than one a minute; I have not checked this.
- **Grin** [spec]: 1 grin per second, forever (docs.grin.mw). The docs say dilution falls below 10%/yr after 10 years and below 5% after 20. The emission page does not state Grin's 60 s block time, and I did not verify it.
- **Zcash**: ZEC keeps Bitcoin-style halvings. A coinholder poll that closed about 14 Sep 2026 backed several items [press, KuCoin]:
  - a 25 s block target (ZIP 218);
  - keeping halvings rather than a smooth issuance curve (about 98.9% in favour);
  - delaying reissuance of NSM funds to Feb 2031.

  Under the Network Sustainability Mechanism (ZIP 233/234), at least 60% of fees go to a reserve that is later re-issued as block rewards. That makes it a fee-smoothing design in practice. The press says the poll does not change consensus rules, and no activation date had been set [press]. Zcash's own ZIPs were not read in full.
- **Peter Todd's argument** (petertodd.org, 9 Jul 2022; ADV, not peer-reviewed). The model is dN/dt = k − λN, with constant issuance k and a constant fractional loss rate λ. Its solution converges to N∞ = k/λ, whatever the starting supply. Todd puts Monero's apparent inflation at about 0.9% at launch. The weak point is that λ has never been measured. The claim is a statement about a model, not about the world. A rebuttal (Medium/Coinmonks, "Not Surprisingly, Tail Emission is Inflationary"; ADV) and the bitcoin-dev replies, including Eric Voskuil's, dispute it. I did not find a peer-reviewed formal treatment. The result is a textbook first-order linear ODE.
- **Bitcoin tail-emission proposals**: Delving Bitcoin thread 2640, "Addressing the Diminishing Block Subsidy" (opened 23 Jun 2026 by user show1225; ADV).
  - The proposal is 0.25 BTC per block from block 1,680,000 (about 2040), offset by an EIP-1559-style burn. That is about 13,140 BTC/yr gross, or about 0.06% [spec of proposal].
  - Pieter Wuille (sipa) called it a non-starter.
  - ajtowns noted that the subsidy has risen in USD terms.
  - Others argued that miner consolidation is the bigger threat.
- **CCAF** (Wu, Neumueller, Wang, *Funding Bitcoin's Future*, Oct 2026; REPORTED): fees 0.67% of miner revenue (90 d to 4 Oct 2026) [meas]; daily fee volatility 11.7x price [meas]; 51%-acquisition benchmark $24.58 B at ~943 EH/s [est]; tail emission rated moderate-feasibility, low-adoption. Partly read.

## 2. Fee smoothing and the undercutting problem

- **Carlsten, Kalodner, Weinberg, Narayanan (CCS 2016, PR)**. Without a block reward, fee income varies because blocks arrive at random times. That rewards forking a "wealthy" block, undercutting (leaving fees unclaimed so the next miner builds on your block), and a worse form of selfish mining. Their mitigations are informal: full blocks reduce the variance but are not enough. They also raise keeping a permanent block reward, so that fees act only as a reason to include transactions. They did not specify a mechanism. (Read via the CITP blog summary.)
- **Tsabary & Eyal, "The Gap Game" (CCS 2018, PR)**. Miners stop mining when the fees available do not cover their costs. These "gaps" form well before fees become the only income, and they push miners toward large coalitions. The paper gives conditions for avoiding this, such as keeping block rewards and limiting the block size (abstract only).
- **Kılıç & Akar (arXiv:2610.22451, Oct 2026, PP)**. The model has a stochastic two-tier mempool and free entry. Capital cost caps equilibrium hashpower and stops the gap from filling the whole round. The authors' rough 2026 estimates show no gap today, with one forming around **2044–2056**, depending on assumptions [est]. Cheaper hardware (a higher ratio of operating to capital cost) brings the gap forward and can destabilise the difficulty adjustment. The model assumes no forks, no propagation delay and no large pools. Read from a stored copy, truncated before its scope section.
- **Lee, "Bitcoin After Block Rewards" (arXiv:2606.05503, 3 Jun 2026, PP; single author, Junhyuk Lee)**. Defines a deviation threshold G_t. With no block reward, deviation can pay even when fees are a small share of revenue. Mining around the 2024 halving shows no large-scale deviation [meas]. The paper proposes a base fee, a fee floor and an adaptive maximum block size, and claims the combination raises the threshold. Abstract only. Also posted to bitcoin-dev and Delving Bitcoin.
- **Budinský, Homoliak, Stančíková (arXiv:2302.04910, 2023, PP)**. Fee-redistribution smart contracts in consensus: each block's miner takes part of its fees immediately, and the rest pays out over a window. The share of miners needed to stay "default-compliant" (never undercutting) falls from 66% to 30% [demo, simulation]. Abstract only.
- **Roughgarden, "Transaction Fee Mechanism Design" (EC 2021, PR; arXiv:2106.01340)** and his EIP-1559 report (arXiv:2012.00854, 3 Dec 2020, report). The base fee must be "burned or otherwise withheld" from the block's miner. Otherwise miners and users can collude off-chain to rebuild a first-price auction, and a history-dependent base fee "has no teeth". A fee smoothed to *future* miners is a form of withholding, so the same logic applies: it is safe only if the current miner cannot be paid more off-chain. The arXiv abstract page for 2106.01340 was blocked in this session, so its theorem statements were not read.
- **Chung & Shi, "Foundations of TFM Design" (arXiv:2111.03151; listed as SODA 2023, venue unverified)**. With a finite block size, no non-trivial mechanism has both user incentive compatibility and resistance to a side contract between a miner and one user. With an infinite block size, any mechanism with both properties pays the miner **nothing**. A "burning second-price auction" works under a relaxed utility model, at a cost in efficiency.
- **Shared weakness** (my synthesis, no single theorem): out-of-band payments to the current miner bypass any pool; the larger the deferred share, the stronger the pull. No proof that smoothing survives side payments.

## 3. Fee burn on a PoW chain

EIP-1559 burns the base fee mainly to rule out off-chain collusion (Roughgarden 2020). The report sets aside how the burn affects security; footnote 21 says the block reward affects security but is outside its scope. On a PoW chain whose security budget comes from miner revenue, a burn removes the fee income that is meant to replace the subsidy. Ethereum adopted EIP-1559 in Aug 2021, while it was still PoW, over the objection of some pools (The Block, Feb 2021, press). It moved to PoS a year later, so it never tested a fee-only burn regime under PoW. **Design tension:** burn to stop collusion, or pay miners to fund security. A tail emission with a burn (the Delving 2640 proposal) or a smoothing pool (Zcash NSM) tries to do both.

## 4. Difficulty adjustment

- **Bitcoin** [spec, from general knowledge of the consensus code; not fetched this session]: retargets every 2016 blocks, with the change clamped to a factor of 4. An off-by-one bug measures 2015 intervals, and periods are not linked to each other. That allows the **timewarp** attack: a majority of hashrate can speed up block production. **BIP 54 (Consensus Cleanup)** limits the timestamp of the first block in each period and requires each period to have a non-negative length. Optech's entries run up to 4 Dec 2026, including an Oct 2026 proof that the two timestamp rules bound chain length for a given amount of work. As of Optech it is **not activated**.
- **BCH ASERT (aserti3-2d)** [spec]: activated 15 Nov 2020. The target is set exponentially from a fixed anchor block, with a half-life of 172,800 s (2 days). Authors: freetrader, Toomim, Culianu and Lundeberg; ASERT was developed by Lundeberg. It was chosen over other algorithms in simulation [demo]. It replaced the 2017 moving-average DAA, which oscillated. Ilie, Werner, Stewart, Knottenbelt (arXiv:2006.03044, 2020, PP) measured the cyclical solve times and coin-hopping under the old DAA and recommended an exponential filter. **Measured post-ASERT performance: not found in quantitative form.** A BCH Research forum thread (freetrader, Feb 2021) reports only a qualitative "bit of improvement".
- **Ethereum PoW** (EIP-2 / EIP-100): per-block adjustment that takes uncles into account. The EIP-100 page was blocked in this session, so it is not verified here.
- **Kaspa**: moved to 10 blocks/s at the Crescendo hard fork on 5 May 2025 (coderofstuff, Medium; ADV). That source simulates the spread of mining rewards narrowing from 47–142% to 83–111% of expected [demo]. It gives no measured orphan ("red") rate. Consensus is GHOSTDAG (Sompolinsky, Wyborski, Zohar, eprint 2018/104; published version listed at AFT 2021, unverified).
- Academic: Fullmer & Morse (CDC 2018) model Bitcoin block times under retargeting (abstract only).

## 5. Block interval and stale rates

- **Decker & Wattenhofer (IEEE P2P 2013, PR)** [meas], heights 180k–190k:
  - median block propagation 6.5 s, mean 12.6 s;
  - about 80 ms extra per kB above 20 kB;
  - fork rate **1.69%** (169 forks in 10,000 blocks).
- **Gervais et al. (CCS 2016, PR; eprint 2016/555)**, Table 1 [meas], last 10,000 blocks per chain:

  | Chain | Block interval | Block size | Stale rate |
  |---|---|---|---|
  | Bitcoin | 10 min | 534.8 kB | **0.41%** |
  | Litecoin | 2.5 min | 6.11 kB | 0.273% |
  | Dogecoin | 1 min | 8 kB | 0.619% |
  | Ethereum | 10–20 s | — | 6.8% (uncle rate) |

  Their simulation concludes that 1 MB blocks every 1 minute would not significantly hurt security [demo]. The fall from 1.69% (2013) to 0.41% (2016) reflects better block relay over time.
- No current (2026) measurements of stale rates were found in this pass.

## 6. Securing a new PoW chain

- **Rented hashrate**: crypto51.app [est, method] prices one hour of NiceHash rental at full network hashrate. It ignores the block rewards an attacker would earn, which it says can cut the cost by up to 80%.
- **ETC, Jul–Aug 2020** [press]:
  - first attack 31 Jul–1 Aug, with about $5.6 M double-spent;
  - Bitquery estimated about $192k of hashpower rented through a NiceHash broker;
  - a second attack about 4,000 blocks deep on 6 Aug;
  - a third reported 29 Aug.
- **BTG** (Lovejoy, Moroz, Narula, MIT DCI, 2020; research blog) [meas]:
  - 8 reorgs between 23 Jan and 5 Feb 2020;
  - 4 with double-spends, about 12,858 BTG (about $150k);
  - apparent counter-attacks in February, the last one 23 blocks deep.
- **Merged mining**:
  - Judmayer et al., "Merged Mining: Curse or Cure?" (CBT 2017, PR; eprint 2017/791): pools in merge-mined coins have for long periods operated at or beyond the safety bounds of Nakamoto consensus. In other words, merged mining imports Bitcoin's pool concentration.
  - Rootstock [ADV, project report]: **83.96%** of Bitcoin hashrate merge-mined RSK in Q2 2026. Foundry USA accounted for 32.35% and AntPool for 21.41%. Press says 84% in Q1 2026, with little fee upside for miners.
- **Babylon** [ADV via Spark]: timelocked BTC, EOTS slashing on double-sign, M-of-N covenant-committee multisig; ~57k BTC staked Dec 2024; **slashing never triggered in production**.
- **Drivechains (BIP 300)**: not activated as of 2026, per press. Primary sources were not read.

## 7. Proof-of-stake option

**Budish, Lewis-Pye, Roughgarden, "The Economic Limits of Permissionless Consensus"** (arXiv:2405.09173; an LSE repository copy exists; venue unverified). The authors call a protocol EAAC, "expensive to attack in the absence of collapse", when every consistency violation costs the attacker without costing honest participants.

| Setting | Result |
|---|---|
| Dynamically available, synchronous, longest-chain (PoW or PoS), adversary up to 1/2 | **No** live protocol is EAAC (Thm 4.1) |
| Partially synchronous, adversary ≥ 1/3 | No protocol is EAAC (Thm 4.2) |
| Quasi-permissionless PoS with slashing, synchronous, adversary < 2/3 | EAAC is achievable, if message delays are bounded (Thm 5.1, a Tendermint variant) |

Implication: only stake that is identifiable and slashable gives recurring "expensive attack" protection. PoW security is a flow cost, not a stock. The authors present that point as a framing, not as a theorem.

Finality gadgets, slashing parameters and weak subjectivity were **not researched in depth in this pass**.

## Disagreements recorded
Tail emission (Todd vs Voskuil/Coinmonks; sipa vs CubicEarth on Delving 2640); Monero supply anchor (18.132 M vs 18.293 M); timing of undercutting/gaps (Lee: none at 2024 halving; Kilic-Akar: 2044-56; Carlsten, Tsabary-Eyal: before fees are sole income); burn (anti-collusion) vs miner pay (security).

## Could not verify
Monero and Dogecoin Dec-2026 supply (computed/press only); Grin block time; Zcash ZIP texts; Roughgarden EC 2021 and EIP-100 (pages blocked); quantitative post-ASERT data; Kaspa red-block rate and DAA; any 2026 Bitcoin stale-rate measurement; a peer-reviewed formal treatment of Todd's equilibrium; venues of Chung-Shi, BLR 2024, GHOSTDAG; Babylon primary docs; Namecoin hashrate history; Rootstock miner fee revenue; PoS finality gadgets and weak subjectivity; full texts of Lee 2026, Budinsky 2023, Tsabary-Eyal (abstracts only).

## Sources

PR = peer-reviewed; PP = preprint; ADV = advocate/project/forum; PRESS.

- [PR] Carlsten M., Kalodner H., Weinberg S.M., Narayanan A. "On the Instability of Bitcoin Without the Block Reward." ACM CCS 2016. DOI 10.1145/2976749.2978408. Summary: https://blog.citp.princeton.edu/2016/10/21/bitcoin-is-unstable-without-the-block-reward/
- [PR] Tsabary I., Eyal I. "The Gap Game." ACM CCS 2018. DOI 10.1145/3243734.3243737. arXiv:1805.05288.
- [PR] Roughgarden T. "Transaction Fee Mechanism Design." EC 2021. arXiv:2106.01340 (abstract not read).
- [Report] Roughgarden T. "Transaction Fee Mechanism Design for the Ethereum Blockchain: An Economic Analysis of EIP-1559." 3 Dec 2020. arXiv:2012.00854.
- [PP; venue unverified] Chung H., Shi E. "Foundations of Transaction Fee Mechanism Design." arXiv:2111.03151; IACR ePrint 2021/1474.
- [PP] Lee J. "Bitcoin After Block Rewards." arXiv:2606.05503, 3 Jun 2026.
- [PP] Kılıç H.S., Akar N. "Capital Costs Protect the Network: Mining Gap Dynamics in Proof-of-Work Blockchains Under a Stochastic Mempool." arXiv:2610.22451, Oct 2026.
- [PP] Budinský R., Homoliak I., Stančíková I. "Fee-Redistribution Smart Contracts for Transaction-Fee-Based Regime of Blockchains with the Longest Chain Rule." arXiv:2302.04910, 2023.
- [PP; venue unverified] Budish E., Lewis-Pye A., Roughgarden T. "The Economic Limits of Permissionless Consensus." arXiv:2405.09173 (v2).
- [PR] Decker C., Wattenhofer R. "Information Propagation in the Bitcoin Network." IEEE P2P 2013. https://cdecker.github.io/btcresearch/2013/decker2013propagation.html
- [PR] Gervais A., Karame G., Wüst K., Glykantzis V., Ritzdorf H., Capkun S. "On the Security and Performance of Proof of Work Blockchains." ACM CCS 2016. DOI 10.1145/2976749.2978341. IACR ePrint 2016/555.
- [PR] Judmayer A., Zamyatin A., Stifter N., Voyiatzis A.G., Weippl E. "Merged Mining: Curse or Cure?" CBT 2017. IACR ePrint 2017/791.
- [PR] Fullmer D., Morse A.S. "Analysis of Difficulty Control in Bitcoin and Proof-of-Work Blockchains." IEEE CDC 2018. DOI 10.1109/CDC.2018.8619082. arXiv:1812.10792.
- [PP] Ilie D.I., Werner S.M., Stewart I., Knottenbelt W.J. "Unstable Throughput: When the Difficulty Algorithm Breaks." arXiv:2006.03044, 2020.
- [PP/PR?] Sompolinsky Y., Wyborski S., Zohar A. "PHANTOM GHOSTDAG." IACR ePrint 2018/104.
- [Spec] freetrader, Toomim J., Culianu C., Lundeberg M. "ASERT difficulty adjustment algorithm (aserti3-2d)." BCH upgrade spec, 2020. https://upgradespecs.bitcoincashnode.org/2020-11-15-asert
- [ADV] freetrader. "ASERT: Before and After." BCH Research forum, 24 Feb 2021. https://bitcoincashresearch.org/t/asert-before-and-after/312
- [Spec] BIP 54 Consensus Cleanup; Bitcoin Optech topic page (entries to 4 Dec 2026). https://bitcoinops.org/en/topics/consensus-cleanup-soft-fork/
- [Spec] Monero technical specs. https://docs.getmonero.org/technical-specs/ ; Moneropedia "Tail emission." https://www.getmonero.org/resources/moneropedia/tail-emission.html
- [ADV] Monero inflation tracker. https://arnoldnakamura.codeberg.page/monero-inflation-rate/
- [Spec] Grin emission. https://docs.grin.mw/about-grin/emission/
- [PRESS] Analytics Insight. "How Many Dogecoins Exist in 2026?" 5 Apr 2026.
- [PRESS] KuCoin blog. "Zcash Votes for 25-Second Blocks in NU7, Delays NSM Reissuance to 2031," Sep 2026.
- [ADV] Todd P. "Surprisingly, Tail Emission Is Not Inflationary." 9 Jul 2022. https://petertodd.org/2022/surprisingly-tail-emission-is-not-inflationary (and bitcoin-dev thread).
- [ADV] "Not Surprisingly, Tail Emission is Inflationary." Medium/Coinmonks.
- [ADV] show1225 et al. "Addressing the Diminishing Block Subsidy." Delving Bitcoin, from 23 Jun 2026. https://delvingbitcoin.org/t/addressing-the-diminishing-block-subsidy/2640
- [Report, REPORTED] Wu W., Neumueller A., Wang C. (CCAF and Fii). *Funding Bitcoin's Future.* Oct 2026. https://www.jbs.cam.ac.uk/wp-content/uploads/2026/10/ccaf-2026-funding-bitcoins-future.pdf
- [ADV] Rootstock. "Merged Mining Insights Report Q2 2026." 27 Aug 2026. https://rootstock.io/blog/rootstock-x-bitcoin-merged-mining-insights-report-q2-2026/
- [ADV] coderofstuff. "Post-Crescendo Mining Observations." Medium, 2025.
- [Research blog] Lovejoy J. (with Moroz D., Narula N.). "Reorgs on Bitcoin Gold: Counterattacks in the Wild." MIT DCI, 2020.
- [PRESS] Cointelegraph Magazine. "Two attacks on ETC network...," Aug 2020. The Block, 31 Aug 2020 (third attack).
- [ADV] crypto51.app methodology. https://www.crypto51.app/about.html
- [ADV] Spark. "Bitcoin Restaking Explained: How Babylon and Lombard Dominate BTCFi."
- [PRESS] The Block. "Ethereum's biggest mining pools take opposing stances on EIP-1559 plan." 26 Feb 2021.
