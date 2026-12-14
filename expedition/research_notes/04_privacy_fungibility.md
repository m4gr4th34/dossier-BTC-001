# 04 Privacy and fungibility: research notes

Pass date: 11 Dec 2026. Design-evaluation notes only; no operational guidance.

Figure tags: [SPEC] protocol rule, [MEAS] measurement, [DEMO] demonstration, [TARGET], [PRESS] press report, [EST] analyst estimate.
Source tags: (PR) independent peer-reviewed, (PP) preprint, not peer-reviewed, (GOV) court or regulator document, (TEAM) project team, vendor or advocate, (NEWS) press.
Source keys in brackets refer to the list in section 7.

## 1. What the transparent ledger reveals

- Bitcoin publishes every input, output, amount and script [SPEC]. Privacy rests only on pseudonymous addresses.
- Meiklejohn et al. 2013 [S1] (PR): the authors made 344 of their own transactions with services to obtain ground truth [DEMO]. The co-spend heuristic merged 12,056,684 public keys into 5,577,481 clusters; the change-address heuristic flagged 3,540,831 change addresses; 2,197 clusters were named, covering over 1.8 million addresses [MEAS, Bitcoin chain as of the 2013 study]. Conclusion: exchanges act as identification chokepoints.
- Kappos et al. 2022 [S2] (PR), ground truth supplied by Chainalysis (a vendor; 60 true and 60 false clusters): refined peel-chain heuristic has a 0.02% false discovery rate; earlier change heuristics scored 12.7% (Ermilov) to 64.19% (Androulaki), with Meiklejohn's at 51.64% [MEAS]. Clustering became more accurate over time, not less.
- Network layer: Biryukov, Khovratovich, Pustogarov 2014 [S3] (PR): linking transactions to originating IP addresses succeeded for about 11% of transactions in a conservative setting and about 60% on testnet, at an estimated cost under EUR 1,500 per month [DEMO, 2014 network]. The authors also showed Tor use could be cut off through the anti-DoS mechanism.

## 2. Privacy tools on Bitcoin: adoption and limits

- CoinJoin. Stütz et al. 2022 [S4] (PR): 30,251 Wasabi and 223,597 Samourai CoinJoin transactions detected, 5 Jul 2018 to 28 Feb 2022; Wasabi total about USD 4.74 billion [MEAS]. Pre- and post-mix address behaviour shrank the effective anonymity set.
- Hawkins, Levett, Shahandashti 2026 [S5] (PP): detectable CoinJoin-type usage stays typically under 1% of Bitcoin transactions and falls sharply after regulatory events; no evidence of standardised stealth-address adoption [MEAS, longitudinal, preprint v3 of 20 Nov 2026].
- PayJoin (BIP-78, BIP-77): built to be indistinguishable from ordinary payments [SPEC], so adoption cannot be measured on chain. No adoption figure found.
- Taproot: P2TR transaction share about 15 to 20% in 2025 and early 2026, after a peak above 40% in 2024 driven by inscriptions and Runes [EST, Spark tracker citing transactionfee.info and Glassnode, S6] (TEAM). A claim that about 99% of Taproot transactions since 2024 are dust-sized comes from one analyst's X post [PRESS, S7]. Weak data; see gaps.
- Silent payments (BIP-352): finalised May 2024, v1.1.0 March 2026 [SPEC]. Bitcoin Core wallet send and receive pull requests still open (tracking issue #28536, last activity Feb 2026 [S8]; still "in progress" per a Nov 2026 vendor survey [S9]). Costs: receivers must do one elliptic-curve computation per eligible transaction; light-client support is described in the BIP as open research [S9].
- Lightning. Romiti et al. 2021 [S10] (PR): heuristics linked 45.97% of Lightning nodes to 29.61% of the Bitcoin addresses interacting with Lightning; five actors with 36 nodes held over 33% of capacity [MEAS, 2020 data]. Kappos et al. 2021 [S11] (PR): balance discovery and sender/recipient inference attacks using public network data [DEMO].
- Legal environment (facts):
  - Samourai Wallet: Rodriguez sentenced 6 Nov 2025 to five years, Hill 19 Nov 2025 to four years (S.D.N.Y., Judge Cote), for conspiracy to operate a money transmitting business that transmitted criminal proceeds. DOJ figures: over 80,000 BTC (over USD 2 billion) passed through Whirlpool and Ricochet; over USD 237 million was criminal proceeds; fees about USD 6.37 million forfeited [S12] (GOV). President Trump said on 15 Dec 2025 he would look at a pardon [S13] (NEWS); an advocate site reports none granted as of May/June 2026 [S14] (TEAM).
  - Tornado Cash: OFAC designation 8 Aug 2022; Fifth Circuit (Van Loon v. Treasury, Nov 2024) held immutable smart contracts are not sanctionable property; Treasury delisted 21 Mar 2025 [S15]; W.D. Tex. (Judge Pitman) on 28 Apr 2025 barred re-imposition [S16] (NEWS). Roman Storm: convicted 6 Aug 2025 of conspiracy to operate an unlicensed money transmitting business; jury hung on money-laundering and IEEPA counts [S17]; retrial set for 26 Apr 2027, acquittal motion undecided as of 26 Aug 2026 [S18] (NEWS). Alexey Pertsev: 64 months, Dutch court, 14 May 2024, appeal pending [PRESS, headlines only].
  - FinCEN proposed treating CVC mixing as a class of primary money-laundering concern, 88 FR 72701, 23 Oct 2023; proposal only [S19] (GOV).
  - zkSNACKs announced on 2 May 2024 the shutdown of its Wasabi coordinator from 1 Jun 2024 [PRESS, headlines only].

## 3. Privacy-by-default designs

Monero
- Ring size 16 [SPEC]. FCMP++ would replace rings with a proof over all outputs (about 100 million when proposed) [TARGET; Parker, 27 Apr 2024, S20] (TEAM). Not on mainnet: a beta stressnet forked on 5 Oct 2026 at height 3,102,800 and no mainnet date exists [S21] (NEWS).
- Möser et al. 2018 [S22] (PR): about 62% of inputs with one or more mixins were deducible by chain-reaction analysis and the newest-output guess was right about 80% of the time [MEAS, early Monero, largely pre-RingCT]. Hammad and Victor 2024 [S23] (PP): wallet decoy bugs and coinbase decoys were the most effective heuristics for 2019 to 2023. Kopyciok, Schmid, Victor [S24] (PR, AFT 2026 per DOI): about 14.74% of Monero peers showed non-standard behaviour (13.19% of reachable peers) over 240 hours from five vantage points [MEAS].
- Delistings: OKX removed XMR, ZEC, DASH and ZEN pairs on 5 Jan 2024 [S25]; Binance ended XMR trading 20 Feb 2024 (announced 6 Feb) [S26]; Kraken halted XMR for EEA clients 31 Oct 2024 and converted leftovers to BTC after 31 Dec 2024, citing regulation [S27].
- Regulation: EU AMLR (Regulation (EU) 2024/1624) Article 79 bars obliged entities from handling anonymity-enhancing coins; EUR-Lex metadata shows 10 Jul 2027, press reports say 1 Jul 2027 (sources disagree) [S28, S29]. Dubai's DFSA excluded privacy tokens for DIFC firms from 12 Jan 2026 [PRESS, S30].

Zcash
- Trusted setup: Sprout ceremony 2016 with six participants; Sapling ceremony 2018 with about 90 per round; Orchard (2022, Halo 2) needs none [S31] (secondary source).
- Kappos et al. 2018 [S32] (PR): with data to 21 Jan 2018, heuristics attributed about 69% of shielded-pool activity to founders and miners.
- Shielded share of supply: about 8% at the start of 2025, about 23% Nov to Dec 2025 [S33] (NEWS); about 30% (about 5 million of 16.7 million ZEC) May 2026 [S34] (NEWS, which dates the 8% to early 2024; sources disagree); 26.3% to 29.1% over Q3 2026 (4.42 to 4.94 million ZEC) [MEAS, Blockworks report via translation, S35].

Mimblewimble
- Grin: Bogatyy linked about 95.5% of roughly 8,800 transactions over five days using sniffer nodes; this reveals the transaction graph, not amounts [DEMO, S36] (individual researcher, not peer-reviewed). Formal analysis: Fuchsbauer, Orrù, Seurin 2019 [S37] (PR).
- Litecoin MWEB (opt-in, activated May 2022): about 350,000 LTC held by late 2025; cumulative peg-ins about 2.6 million LTC; activity grew roughly tenfold from mid-2024 [MEAS, Montalto et al., TNO, S38; venue unknown]. Upbit and Bithumb delisted LTC in June 2022 citing rules on high-anonymity assets [S39] (NEWS).

## 4. Auditability trade-off: bugs actually found

| Case | What | Dates | Exploited? | Source |
|---|---|---|---|---|
| Bitcoin CVE-2018-17144 | Double-spend within a block; inflation possible in Core 0.15.0 to 0.16.2 | Reported 17 Sep 2018, fixed 18 Sep, disclosed 20 Sep | None known; any node can sum the UTXO set | S40 (TEAM) |
| CryptoNote/Monero key-image bug | Unlimited undetected coin creation unless the observer knew the flaw | Found 19 Feb 2017, patched 22 Feb, disclosed 17 May 2017 | Monero chain scanned 20 Feb 2017, reported clean | S41 (TEAM) |
| Zcash Sprout (BCTV14), CVE-2019-7167 | Counterfeiting via setup-parameter flaw | Found 1 Mar 2018 (Gabizon), fixed by Sapling 28 Oct 2018, disclosed 5 Feb 2019 | Team believes not; cannot be proven | S42 (TEAM) |
| Zcash Orchard soundness bug | Circuit flaw could allow invisible counterfeit ZEC; latent about four years | Found 29 May 2026 (Hornby); pool disabled early June; Ironwood pool activated 28 Jul 2026, block 3,428,143 | No evidence; only checkable as Orchard drains through the turnstile | S43, S44 |
| Litecoin MWEB | Unvalidated input metadata let a miner peg out 85,034.47 LTC | Exploit at block 3,073,882; found 19 Mar 2026; 13-block reorg 25 Apr 2026 | Yes; funds returned less an 850 LTC bounty | S45 (TEAM) |

- The Zcash turnstile (ZIP 209, 2019) caps how much can leave a pool but cannot detect counterfeiting inside it; late withdrawers could bear a shortfall [S46] (TEAM). Cha et al. 2026 [S47] (PP) name this a verifiability discount and report the largest shielded-pool outflow around the admission that past abuse could not be excluded (directional, not causal).
- Pattern (my reading): Monero, Zcash (twice) and MWEB each had a hidden-inflation flaw; Orchard's sat undetected for about four years. No Grin inflation bug was found in this pass. The Bitcoin row's remark on summing the UTXO set is my inference from transparent amounts, not a statement in S40.

## 5. Optional and selective disclosure

- Zcash viewing keys reveal value, memo and counterparty for one shielded address without spend authority [S48] (TEAM). Disclosure is voluntary and holder-controlled.
- Monero view keys; FCMP++ is slated to add outgoing view keys [TARGET, S20].
- Privacy Pools: Buterin, Illum, Nadler, Schär, Soleimani 2023 [S49] (PR): users prove in zero knowledge that funds belong to an association set that excludes known illicit deposits.

## 6. What a redesign would change, and the cost

1. Default confidential amounts and hidden sender/receiver. Cost: loss of trivial supply audit (section 4); soundness bugs become silent; larger proofs and verification time; exchange and regulatory exclusion (section 3).
2. Opt-in shielded pool (Zcash, MWEB model). Cost: small anonymity set for years (Zcash took about nine years to reach about 30%); two transaction classes harm fungibility; delistings still occurred (LTC in Korea).
3. Protocol-level reusable private addresses (BIP-352 style). Cost: receiver scanning load; weak light-client support.
4. Network-layer privacy by default. Cost: bandwidth, latency, added DoS surface; Monero's experience shows spy peers persist.
5. Built-in viewing keys or compliance proofs. Cost: complexity; disclosure norms may become mandatory; set curation is a governance problem.
6. Per-pool turnstiles and pool rotation as damage containment. Cost: migrations leak timing and amounts; uncertainty about past exploitation remains.

## 7. Sources

- S1 Meiklejohn, Pomarole, Jordan, Levchenko, McCoy, Voelker, Savage. A Fistful of Bitcoins. ACM IMC 2013. https://smeiklej.com/files/imc13.pdf
- S2 Kappos, Yousaf, Stütz, Rollet, Haslhofer, Meiklejohn. How to Peel a Million. USENIX Security 2022, pp. 2207-2223. https://www.usenix.org/conference/usenixsecurity22/presentation/kappos
- S3 Biryukov, Khovratovich, Pustogarov. Deanonymisation of Clients in Bitcoin P2P Network. ACM CCS 2014 (venue from memory). arXiv:1405.7418
- S4 Stütz, Stockinger, Haslhofer, Moreno-Sanchez, Maffei. Adoption and Actual Privacy of Decentralized CoinJoin Implementations in Bitcoin. ACM AFT 2022. DOI 10.1145/3558535.3559782; arXiv:2109.10229
- S5 Hawkins, Levett, Shahandashti. No Country for Old Privacy. arXiv:2607.00772v3, 2026
- S6 Spark, Bitcoin SegWit and Taproot Adoption Tracker. https://www.spark.money/tools/bitcoin-segwit-adoption-tracker
- S7 ForkLog, 6 Apr 2026. https://forklog.com/en/approximately-99-of-bitcoins-taproot-transactions-are-dust/amp
- S8 Bitcoin Core issue #28536 (mirror). https://mirror.b10c.me/bitcoin-bitcoin/28536/
- S9 Spark (bcMao), Silent Payments in 2026, 12 Nov 2026. https://www.spark.money/research/bitcoin-silent-payment-adoption-wallet-support-2026
- S10 Romiti, Victor, Moreno-Sanchez, Nordholt, Haslhofer, Maffei. Cross-Layer Deanonymization Methods in the Lightning Protocol. FC 2021. DOI 10.1007/978-3-662-64322-8_9; arXiv:2007.00764
- S11 Kappos, Yousaf, Piotrowska, Kanjalkar, Delgado-Segura, Miller, Meiklejohn. An Empirical Analysis of Privacy in the Lightning Network. FC 2021. arXiv:2003.12470
- S12 US Attorney's Office SDNY press release, 19 Nov 2025. https://www.justice.gov/usao-sdny/pr/founders-samourai-wallet-cryptocurrency-mixing-service-sentenced-five-and-four-years
- S13 The Block, 15 Dec 2025. https://www.theblock.co/post/382630/trump-pardon-samourai-keonne-rodriguez
- S14 TFTC, 28 May 2026. https://www.tftc.io/keonne-rodriguez-samourai-wallet-prosecution
- S15 Bresnick and Boone, Venable LLP, 8 Apr 2025. https://www.venable.com/insights/publications/2025/04/a-legal-whirlwind-settles-treasury-lifts-sanctions
- S16 Decrypt, 29 Apr 2025. https://decrypt.co/316845/court-bars-ofac-from-reinstating-tornado-cash-sanctions
- S17 Willkie Compliance Concourse, 8 Aug 2025. https://complianceconcourse.willkie.com/articles/tornado-cash-cofounder-convicted-for-conspiring-to-operate-an-unlicensed-money-transmitting-business/
- S18 Decrypt, 26 Aug 2026. https://decrypt.co/376577/roman-storms-tornado-cash-retrial-pushed-to-april-2027
- S19 FinCEN NPRM, 88 FR 72701, 23 Oct 2023. https://www.govinfo.gov/content/pkg/FR-2023-10-23/html/2023-23449.htm
- S20 Parker, Full-Chain Membership Proofs Development, getmonero.org, 27 Apr 2024. https://getmonero.org/2024/04/27/fcmps.html
- S21 Weidner, CryptoTicker, 4 Oct 2026. https://cryptoticker.io/en/monero-fcmp-stressnet-fork-october-2026/
- S22 Möser, Soska, Heilman, Lee, Heffan, Srivastava, Hogan, Hennessey, Miller, Narayanan, Christin. An Empirical Analysis of Traceability in the Monero Blockchain. PoPETs 2018(3):143-163. DOI 10.1515/popets-2018-0025
- S23 Hammad, Victor. Monero Traceability Heuristics. arXiv:2408.05332, 2024
- S24 Kopyciok, Schmid, Victor. Friend or Foe? Identifying Anomalous Peers in Monero's P2P Network. DOI 10.4230/LIPIcs.AFT.2026.31; arXiv:2509.10214
- S25 The Block, 29 Dec 2023. https://www.theblock.co/news/markets/2023-12-29-okx-privacy-coins-delisting-269613
- S26 Binance announcement, 6 Feb 2024. https://www.binance.com/en/support/articles/f73b083ba6834771b07dbe5319917ae5
- S27 Kraken support notice. https://support.kraken.com/articles/support-for-monero-xmr-in-europe
- S28 Regulation (EU) 2024/1624, EUR-Lex (metadata only opened). https://eur-lex.europa.eu/eli/reg/2024/1624/oj/eng
- S29 Cointelegraph, EU privacy token ban 2027 (headline only). https://cointelegraph.com/news/eu-crypto-ban-anonymous-privacy-tokens-2027
- S30 Yahoo Finance, 12 Jan 2026. https://finance.yahoo.com/news/dubai-bans-privacy-tokens-under-114816483.html
- S31 BloFin Academy, Zcash trusted setup explainer. https://blofin.com/academy/education/zcash/zcash-trusted-setup-explained
- S32 Kappos, Yousaf, Maller, Meiklejohn. An Empirical Analysis of Anonymity in Zcash. USENIX Security 2018. arXiv:1805.03180; figures via https://www.benthamsgaze.org/2018/05/09/the-pools-run-dry-analyzing-anonymity-in-zcash/
- S33 Samsoedin and Wu, The Block, 26 Dec 2025. https://www.theblock.co/post/383546/zcashs-shielded-supply-holds-23-privacy-adoption-sticky
- S34 Stephanie, crypto.news, 29 May 2026. https://crypto.news/why-30-of-zcash-supply-is-now-in-the-shielded-pool/
- S35 Blockworks Zcash Q3 2026 report, translated at https://www.aicoin.com/en/article/555009
- S36 Bogatyy, grin-linkability README, 2019. https://raw.githubusercontent.com/bogatyy/grin-linkability/master/README.md
- S37 Fuchsbauer, Orrù, Seurin. Aggregate Cash Systems. EUROCRYPT 2019. DOI 10.1007/978-3-030-17653-2_22
- S38 Montalto, Barbereau, Marinissen. Riding the Hogwarts Express. TNO. https://publications.tno.nl/publication/34645825/rrvNZnZZ/Ruggero-2026-Riding.pdf
- S39 The Block, 8 Jun 2022. https://www.theblock.co/post/150799/major-korean-exchanges-delist-litecoin-due-to-its-new-privacy-features
- S40 Bitcoin Core, CVE-2018-17144 Full Disclosure, 20 Sep 2018. https://bitcoincore.org/en/2018/09/20/notice/
- S41 getmonero.org, Disclosure of a Major Bug in CryptoNote Based Currencies, 17 May 2017. https://www.getmonero.org/2017/05/17/disclosure-of-a-major-bug-in-cryptonote-based-currencies.html
- S42 Electric Coin Co., Zcash Counterfeiting Vulnerability Successfully Remediated, 5 Feb 2019. https://zodl.com/zcash-counterfeiting-vulnerability-successfully-remediated
- S43 Tcheyan, Galaxy Research, 31 Jul 2026. https://www.galaxy.com/insights/research/zcash-ironwood-upgrade
- S44 ZecHub, Ironwood. https://raw.githubusercontent.com/ZecHub/zechub/main/site/Zcash_Tech/Ironwood.md
- S45 Burkett, Litecoin MWEB Security Incident Postmortem, 28 Apr 2026. https://litecoin.com/news/litecoin-mweb-security-incident-postmortem
- S46 Electric Coin Co., Turnstile Enforcement Against Counterfeiting, 22 Mar 2019. https://zodl.com/turnstile-enforcement-against-counterfeiting
- S47 Cha, Kim, Yeo, Sung, Lee, Son, Seo, Lee. Pricing the Unprovable. arXiv:2610.21540, 2026
- S48 Electric Coin Co., Explaining Viewing Keys, 18 May 2020. https://zodl.com/explaining-viewing-keys
- S49 Buterin, Illum, Nadler, Schär, Soleimani. Blockchain Privacy and Regulatory Compliance. Blockchain: Research and Applications, 2023. DOI 10.1016/j.bcra.2023.100176

## Could not verify

- Taproot share: no primary dated measurement opened (Glassnode and transactionfee.info charts not readable). The 15 to 20% figure is a vendor estimate; whether it counts inputs, outputs or transactions is unstated.
- PayJoin adoption: no measurement exists that I could find. CoinJoin share of Bitcoin transactions rests on one preprint (S5).
- EU AMLR Article 79 and Article 90 text: EUR-Lex returned metadata only; application date (1 or 10 Jul 2027) unresolved.
- Van Loon exact date and reporter citation (I recall 26 Nov 2024, 122 F.4th 549); Fifth Circuit opinion not opened.
- Samourai arrest date (I recall 24 Apr 2024), the exact statute pleaded to, and any pardon decision after June 2026.
- Storm: outcome of the acquittal motion after Aug 2026. Pertsev: appeal outcome; judgment not opened.
- FinCEN mixing rule: whether finalised or withdrawn.
- Kappos et al. 2021 Lightning numbers (PDF fetch failed). Kappos et al. 2018 pool-share numbers taken from the authors' blog, not the paper.
- Biryukov et al. venue and DOI (CCS 2014, 10.1145/2660267.2660379) and Meiklejohn DOI (10.1145/2504730.2504747) are from memory.
- Zcash trusted-setup participant counts come from a secondary explainer; NU5 activation date (I recall 31 May 2022) not confirmed. Zcash shielded figures are from news and a translated Blockworks report, not the dashboard.
- Orchard bug: no primary ZIP or Shielded Labs disclosure opened; "found with AI-assisted tooling" is Galaxy's wording only.
- Bytecoin exploitation of the 2017 CryptoNote bug; Bitcoin's Aug 2010 value-overflow incident (not fetched).
- Grin team's rebuttal to Bogatyy; current Grin usage; Monero current effective anonymity after decoy fixes.
- Press claims of Monero tracing (Finland, Jan 2024; Japan, 2024; Chainalysis video, 2024): headlines seen only; methods undisclosed.
- Not opened: Shi et al., Eclipse Attacks on Monero's P2P Network (NDSS 2025); Deanonymizing Monero Transactions in Tor Network (arXiv:2607.07062); zkSNACKs shutdown notice; Dubai VARA 2023 rules; Bittrex 2021 and South Korea 2021 delisting sources; MWEB venue and date for S38.
- Quantitative costs of shielded designs (proof size, verification time, node resources) not gathered in this pass.
