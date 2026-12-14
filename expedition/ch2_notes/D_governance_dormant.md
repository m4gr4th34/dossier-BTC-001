# Ch2 research pass D: how rules change, and what to do about dormant coins

Pass date: 2026-12-12. Tags: [SPEC] specification, [MEAS] measurement, [DEMO] demonstration, [TGT] target, [PRESS] press, [EST] estimate. Source class: PR = peer-reviewed, PP = preprint, ADV = advocate/project/mailing list, PRESS. Numbered sources at the end. Several primary pages were reachable only as stored copies or summaries (see "Could not verify").

## 1. Bitcoin activation mechanisms (primary BIP texts, read in full via raw GitHub)

- **BIP 9** (Wuille, Todd, Maxwell, Russell; assigned 2015-10-04) [S1] [SPEC]: up to 29 parallel deployments, one nVersion bit each (top bits 001). Tallied per 2016-block retarget period. States DEFINED → STARTED → LOCKED_IN (one period) → ACTIVE, or FAILED at timeout. Threshold 1916/2016 (95%) on mainnet; recommended timeout one year after start. Miners can block by not signalling; no forced outcome.
- **BIP 8** [S2] [SPEC]: height-based instead of time-based; recommended threshold 1815/2016 (90%); `timeoutheight` at least ~1 year (52,416 blocks) after start; optional `minimum_activation_height`; `lockinontimeout` (LOT). With LOT=true the final period becomes MUST_SIGNAL, in which non-signalling blocks are invalid once more than (2016 − threshold) have failed to signal, so lock-in is guaranteed by `timeoutheight`. The BIP says LOT=true is for forks with opposition from "a non-negligible percent of miners", and warns that LOT=true nodes may follow a lower-work chain and need to peer preferentially.
- **BIP 148** (Shaolin Fry, 2017-03-12) [S3] [SPEC]: user-activated soft fork. From 2017-08-01 to 2017-11-15 (median time past), BIP 148 nodes rejected any block not signalling segwit bit 1. A flag day forcing miners.
- **BIP 91** (James Hilliard, 2017-05-22) [S4] [SPEC]: 80% threshold (269 of a 336-block window, bit 4). Once active, it orphaned non-segwit-signalling blocks. Its purpose was to get BIP 9 segwit over 95% before the BIP 148 date. Bitcoin Optech's chronology [S6] [ADV]: BIP 91 locked in and activated first, then segwit. Lock-in and activation heights were not re-checked in this pass.
- **Speedy Trial / Taproot** (Bitcoin Core 0.21.1 release notes) [S5] [SPEC]: a BIP 9 variant. Bit 2; signalling from the first retarget after 2021-04-24; 90% within one 2016-block period before the first retarget after 2021-08-11; minimum activation height 709,632. There was no LOT. If it failed, a different mechanism was to follow. Lock-in was reported on 2021-06-12 [S7] [PRESS]. Activation at 709,632 is in the spec; the actual activation date was not re-checked here.
- **History of method choice** [S6] [ADV]: BIP16 used a hard-coded time (2012). BIP34/65/66 used IsSuperMajority (75%/95%); BIP66 reached 95% at block 363,725 on 2015-07-04 [MEAS]. CSV used BIP 9 (2016). Segwit used BIP 9 plus BIP 148/91 pressure (2017). Taproot used Speedy Trial (2021).

### The 2021 LOT debate (mailing list, ADV)
- **For LOT=true**: Luke Dashjr, ~2021-02-28 ("LOT=False is dangerous and shouldn't be used") [S8]. His argument: if only some nodes enforce, a miner-caused split leaves users on an unreliable chain. Only LOT=true gives a determinate outcome, and miners should not hold a veto.
- **Against**: Anthony Towns in the same thread [S8]. Miners with majority hash can avoid a reorg, and LOT=false is what all deployed software already does. Suhas Daftuar, Medium, 2021-03-01 [S9]: activation rules are consensus rules too, and LOT would split upgraded from non-upgraded nodes regardless of miners. Delay is cheaper than a network split. If a change is controversial, keep the current rules.
- **Outcome**: Speedy Trial (LOT-less, 3-month window) was the compromise. A splinter "LOT=true" UASF client was organised in March 2021 [S10, title only, not read].

### 2025–2026 live tests and proposals
- **BIP 110** (Dathon Ohm; assigned 2025-12-03; Status now "Closed") [S11] [SPEC]. It was a temporary one-year data-limiting soft fork with a modified BIP 9: 55% threshold (1109/2016), no timeout, `max_activation_height` 965,664, mandatory signalling over blocks 961,632–963,647, and a new EXPIRED state after 52,416 blocks. It is a real-world test of mandatory signalling by a user minority. Cointelegraph, 2026-08-08 [S12] [PRESS/MEAS-relayed]: 51 of the preceding 2016 blocks signalled (2.53%), per the BIP-110 monitor. A minority branch formed and fell behind; enforcing nodes were reported at about 2% (headline only). Note: the dossier ledger `G2` already records a conflict on the signalling share; this figure is one more reading, not a resolution.
- **"Consensus Change Readiness Standard"** draft Informational BIP (Asaf Fulks, bitcoindev, 2026-12-08) [S13] [ADV]. It proposes 20 criteria: at least 5 reviewers from 3+ organisations; at least 3 months on signet; miner threshold of 90% or more if signalling is used; enforcement at least 6 months after the final client. Minimum review periods would be 12 months for additive soft forks, 24 months for restrictive ones, and 5 years for hard forks. It gives an estimated ~0.13 chance of a 6+ block reorg at 90% enforcement [EST, author's]. No replies yet.
- **"Miner-Triggered Post-Quantum Activation with a Minimum Migration Period"** (RFC, "ket L", 2026-12-05) [S14] [ADV]. Post-quantum (PQ) rules would ship dormant, with a 2–3-year migration floor. Activation would follow 51% of a 1008-block window, with no expiry and no deactivation. Replies (Aronesty, Bishop, Olli, Sherief) push back toward 90–95%, user voice, a longer (5-year) floor, and triggering only on a demonstrated break.
- **"Motion to Activate BIP 3"** and CTV/CSFS activation threads (2025) exist [S15]; not read in this pass.

## 2. On-chain governance: rules and measured outcomes

**Tezos** [S16, octez docs, SPEC]: five periods (proposal, exploration, cooldown, promotion, adoption), each 14 cycles (~14 days), so ~2.5 months per amendment. Exploration and promotion need quorum plus a supermajority: Yea > 80% of (Yea+Nay); Pass counts toward quorum only. Quorum is adaptive. Participation EMA ← 0.8·EMA + 0.2·participation; quorum = 0.2 + 0.5·EMA, clamped to 20–70%; initial quorum 80%. Proposal-period minimum is 5% [S17].
- Record [S17, docs.tezos.com amendment history, ADV/MEAS]: 21 amendments activated, from Athens (May 2019) to Ushuaia (2026-06-30). Two were rejected: Brest A (0.35% in proposal, failed quorum/supermajority) and the first Carthage (3.5% < 5%). That is about 3 per year. The process has never split the chain (claimed by the project, not independently checked).
- Turnout: Quebec's proposal period had ~33% of bakers participating (Chorus One, 2024-11-24) [S18] [ADV, a baker]. **Per-period participation series not obtained** (tzkt API blocked).
- Kiayias & Lazos, "SoK: Blockchain Governance", arXiv:2201.07188 (2022) [S19] [PP; later published at ACM AFT 2022, from memory, unverified]. They rate Tezos as failing accountability and sustainability and unable to handle urgent inputs. They note stake-weighted voting ties power to wealth and exchange custody; Dash restricts voting to masternodes.

**Decred** [S20 docs, SPEC]: a rule-change interval of 8,064 blocks. Quorum is 10% of votes non-abstain; approval is 75% of non-abstain. A 75% stake-version (95% PoW) upgrade gate comes first, then 8,064-block lock-in. Up to 5 ticket votes per block.
- Measured [S21, dcrdata agendas, MEAS]: 12 agendas, all finished. The two latest (DCP-0011 BLAKE3 PoW and DCP-0012 subsidy split, vote window 2023-04-24 onward) got 99.5% and 99.3% yes. Abstain was 35.5% and 36.6% of votes cast. Near-unanimity plus ~1/3 abstention is the pattern; tickets that missed voting are not counted.

**Dash**: treasury docs were blocked this pass. From memory (unverified): 10% of block reward goes to monthly superblocks; a proposal passes with net yes > 10% of masternodes.

**Zcash** [S22, Bankless, 2026-12-01, PRESS]: coinholder poll on Zcash Community Grants (ZCG; receives 8% of issuance). About 2.3M ZEC voted per question, ~13.5% of circulating supply [MEAS-relayed]. "Lockbox" option got 99.2% yes. The article's own status-quo figures disagree (chart 1.2% yes vs text 97.6% rejecting). Each option was a separate yes/no.

**Polkadot OpenGov** [S23, Parity data team, 2024-10-11, ADV]: 1,194 referenda to 2024-09-30 (~2.5/day). Per-referendum distinct voters are in the hundreds (305–530 in quoted examples). Fellowship referenda were approved 91% of the time (214). The "Decentralized Voices" programme delegated 4.2M DOT to each of 10 delegates; they swung ~10% of the referenda they voted on. No turnout-as-share-of-supply figure was given.

**Cardano**: first constitution ratified Feb 2025, ~85% (press [S24]). The updated constitution was ratified 2026-01-19 with 79% of active DRep stake yes, effective 2026-01-24 [S25, Intersect, ADV]. Amendment needs ≥65% of active voting stake (Art. IV §1) [S26, SPEC]. An on-chain "Guardrails Script" checks only parameter-update and treasury-withdrawal actions and prevails over the text. The 45bn ADA cap is a constitutional tenet but **not marked unamendable**. Nothing is entrenched beyond the 65% bar.

**DAO-token studies (Ethereum DeFi; nearest empirical evidence on capture)**:
- Messias et al. (MPI-SWS/Inria), arXiv:2305.17655 v4 2025-07, self-described "preliminary and unpublished" [S27, PP], data to 2024-08-19. Top 10 voters hold 50.5% of delegated power in Compound and 35.7% in Uniswap (text; Fig. 2 says 36.2%). A median of 3 (Compound) and 5 (Uniswap) voters reach 50% of votes. Mean turnout was 28% and 18% [MEAS].
- Feichtinger, Fritsch, Vonlanthen, Wattenhofer (ETH Zurich), "The Hidden Shortcomings of (D)AOs", arXiv:2302.12125, data to 2023-01-31 [S28, PP; venue not confirmed]. In 17 of 21 DAOs, fewer than 10 participants control a majority. Delegate Nakamoto coefficients have a median of ≤3. In the Strike case, one account met quorum alone.
- Gersbach, Schneider, Shahkar, arXiv:2408.05410 [S29, PP, simulation only]: delegation helps the ex-ante majority when a dominant-weight voter exists. Sybil attacks push toward that case.
- **Gap**: no peer-reviewed measured study of Tezos or Decred turnout or concentration was found.

## 3. Ethereum's off-chain process
- Fork record (ethereum.org, stored copy 2026-12-11) [S30, ADV]: 22 entries from Frontier (2015-07-30) to Fusaka (2025-12-03), counting Beacon genesis. That is ~180 days mean interval [MEAS, derived]. The count depends on what is counted; ledger `G8` already flags this. Glamsterdam is listed TBD, and whether it shipped in 2026 was not verified.
- DAO fork, 2016-07-20, block 1,920,000 [S31, EF blog, ADV]. An irregular state change moved ~12M ETH to a WithdrawDAO contract; ~85% of hashpower was on the fork chain [MEAS-claimed]. The chain split into ETH/ETC. Carbonvote turnout was not verified (press says "97% of voters"; the share of supply that voted was small).
- No formal peer-reviewed analysis of ACD shipping speed was found. A UCL IEEE paper (Bartolucci et al.) exists but did not load [S32].

## 4. Ossification: the case and the counter-case
- **Pro**: Jimmy Song (Plan B Forum Lugano debate with Lopp, transcript, date not given) [S33, ADV]. His points: money is better if it doesn't change; L1 is a foundation for L2. Change only if both *imminent and necessary* (a broken primitive qualifies; the 2106 timestamp is necessary but not imminent). Taproot churned Lightning work. Consensus is harder with a bigger community.
- **Conditional**: Shinobi, Bitcoin Magazine, 2022-05-19 [S34, ADV]. Ossification will come from economic incentives. If it never comes, control has centralised. Ossifying now would be premature because self-custody doesn't scale.
- **Against premature ossification**: Jameson Lopp, "On Ossification", 2024-11-03 [S35, ADV]. He steelmans the ossifiers (trust in fixed supply, fewer developer powers, unintended consequences, a TCP/IP analogy). His replies: trust rests on governance, not impossibility; unknown unknowns cut both ways; a frozen protocol doesn't guarantee its properties in a changing world.
- Note for T1/rigidity: the quantum case is the one both camps call "necessary". Song's own test admits it once it is imminent.

## 5. Dormant coins and quantum migration
- **BIP 361** "Post Quantum Migration and Legacy Signature Sunset" [S36, SPEC, Draft, assigned 2026-02-11]. Authors: Lopp, Papathanasiou, Smith, Ross, Vaile, Dallaire-Demers. It requires a PQ-signature BIP first.
  - Phase A, 160,000 blocks (~3 yr) after activation: no sends *to* quantum-vulnerable outputs.
  - Phase B, 2 yr after Phase A: ECDSA/Schnorr spends are allowed only through a quantum-safe rescue protocol (e.g. proof of a BIP-32 hardened-derivation parent, ZK-STARK or commit/reveal). Otherwise the coins are frozen.
  - It claims >34% of BTC had revealed a public key as of 2026-03-01 [MEAS-claimed, method not given; cf. ledger `Q1` conflict].
  - It concedes no rescue is known for P2PK, and supports "Hourglass" for P2PK.
  - It frames abandoned coins as "supply discipline", inverting Satoshi's "lost coins... donation" remark.
- **Hourglass** (Hunter Beast, bitcoindev, 2025-04-29; V2 later) [S37, ADV]. It throttles P2PK spends (about one per block over ~a year per Tidwell's reading) instead of freezing. Tidwell (for): the throttle is neutral and recycles coins. Lopp (against, 2025-05-01): a half-measure; large reused-address balances (~31k BTC at one address) could still go in hours. Nagaev: rational attackers would both broadcast and self-mine.
- **"Against Allowing Quantum Recovery of Bitcoin"** (Lopp, 2025-03-16) thread [S38, ADV] proposed a freeze after ~4 years.
  - For freezing or acting: Chris Riley; Agustin Cruz (QRAMP); conduition (a split is the lesser evil); Ben Sigman.
  - Against: Saulo Fonseca (a freeze hurts the image; prefers a free market); waxwing/AdamISZ (confiscation breaks censorship resistance); Boris Nagaev (mass confiscation is "organized theft"); Dustin Ray.
  - Middle positions: Murch (stagger by UTXO age); Nadav Ivgi (attacker keeps a share, rest to future miners); Or Sattath ("signature lifting"); ArmchairCryptologist (developer legal liability; freeze only very old UTXOs). Lopp replied that liability shouldn't drive protocol design.
- **HRF**, "The Quantum Threat to Bitcoin", 2025-10-31 (research led by Alex Li) [S39, ADV]:
  - 1.72M BTC in early, likely dormant, outputs; 4.49M BTC vulnerable but migratable. The stated total of 6.51M does not equal the 6.21M sum — internal inconsistency, record it.
  - ~1.1M BTC attributed to Satoshi in P2PK [EST].
  - A summit poll moved from burn 45%→38%, do-nothing 22%→29%, with Hourglass steady at 33% [MEAS, convenience sample].
- **Legal commentary** (not peer-reviewed): Colin Crossman, Bitcoin Magazine, 2026-04-17 [S40, ADV, no legal credentials given]. He argues that under classical property law, quantum sweeping is theft: dormancy ≠ abandonment, and title passes to heirs. A BIP 361-style freeze resembles conversion or confiscation, though consensus changes are not state action, so the takings analogy fails. **No peer-reviewed legal article was found.**
- **Coin expiry/rent precedents in other chains**:
  - Freicoin (launched 2012-12-17): ~4.9%/yr demurrage paid to miners [S41, Wikipedia relaying Ars 2013; weak].
  - Nervos CKB: 1.344bn CKB/yr secondary issuance acts as implicit state rent. Holders occupying state are diluted; NervosDAO depositors are compensated [S42, SPEC]. No coin ever expires.
  - Solana: SIMD-0084 proposed (2023-11) disabling rent collection because new accounts must be rent-exempt (2 years prepaid) [S43, ADV]. The precedent runs toward abandoning periodic rent; whether it was fully activated was not verified.
  - Ethereum: rent ideas date back to Buterin 2014 [S44]; none adopted.
  - **No chain found that expires ordinary coins for inactivity or requires periodic re-signing.**

## 6. Entrenched / constitutional rules
- Cardano: the constitution is amendable at 65% stake. Guardrails are enforced on-chain only for parameters and treasury, so not truly entrenched [S26].
- Tezos: everything, including the amendment procedure itself, is amendable via the same vote [S16]. No entrenched clause was found.
- Ethereum: no formal entrenchment; the "social layer" is informal.
- Decred: each consensus change must also pass a ticket vote, including changes to voting rules.
- **No chain was found that hard-codes rules its own governance cannot change.** Entrenchment in practice comes from client defaults and exit (forking), not code.

## Disagreements recorded
- LOT=true vs false (Dashjr vs Towns/Daftuar); unresolved in principle. Speedy Trial was a one-off compromise.
- Freeze vs recycle vs throttle for dormant coins (see §5). The poll and list evidence shows no majority.
- Messias et al.: Uniswap top-10 share 35.73% (text) vs 36.24% (figure).
- Zcash poll status-quo figures inconsistent in the press article.
- HRF vulnerable-BTC subtotals don't sum to its total.
- BIP 361's >34% exposed-key figure vs other estimates (ledger `Q1`).

## Sources
- S1 Wuille, Todd, Maxwell, Russell. BIP 9. github.com/bitcoin/bips/blob/master/bip-0009.mediawiki (2015)
- S2 BIP 8 (authors not captured: Shaolin Fry, Luke Dashjr per memory). bip-0008.mediawiki
- S3 Fry, S. BIP 148 (2017). bip-0148.mediawiki
- S4 Hilliard, J. BIP 91 (2017). bip-0091.mediawiki
- S5 Bitcoin Core 0.21.1 release notes. github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-0.21.1.md (2021)
- S6 Bitcoin Optech, "Soft fork activation" topic. bitcoinops.org/en/topics/soft-fork-activation/
- S7 CoinDesk, "Locked In: Bitcoin's Taproot Upgrade Gets Its 90% Mandate", 2021-06-12
- S8 bitcoin-dev, "LOT=False is dangerous…" (Dashjr; reply Towns), lists.linuxfoundation.org/pipermail/bitcoin-dev/2021-March/018513.html
- S9 Daftuar, S. "On taproot activation and consensus changes in Bitcoin", Medium, 2021-03-01
- S10 bitcoin-dev 2021-March/018554 (UASF kick-off), title only
- S11 Ohm, D. BIP 110 "Reduced Data Temporary Softfork" (2025-12-03). bip-0110.mediawiki
- S12 Cointelegraph, "bitcoin-bip-110-mandatory-signaling", 2026-08-08
- S13 Fulks, A. "[BIP Draft] Consensus Change Readiness Standard", bitcoindev, 2026-12-08. groups.google.com/g/bitcoindev/c/brM1_nJ3Uig
- S14 "ket L", "[RFC] Miner-Triggered Post-Quantum Activation…", bitcoindev, 2026-12-05. groups.google.com/g/bitcoindev/c/MN0R4KWcp1s
- S15 bitcoindev "Motion to Activate BIP 3" (groups.google.com/g/bitcoindev/c/j4_toD-ofEc), not read
- S16 Octez docs, "The Amendment (and Voting) Process". octez.tezos.com/docs/alpha/voting.html (stored copy 2026-12-12)
- S17 docs.tezos.com/architecture/governance/amendment-history
- S18 Chorus One, "Tezos governance milestone: Quebec proposal approved", 2024-11
- S19 Kiayias, A., Lazos, P. "SoK: Blockchain Governance", arXiv:2201.07188 (2022)
- S20 Decred docs, "Consensus Rules Voting". docs.decred.org/governance/consensus-rules-voting/
- S21 dcrdata, mainnet.decred.org/agendas
- S22 Bankless, "Zcash coinholders vote to cut off ZCG: now what", 2026-12-01
- S23 Karim (Parity Data), "OpenGov Report – Year in Review", Polkadot Forum, 2024-10-11
- S24 Bitcoinist, "Cardano Ratifies Its Constitution—85% Vote…", 2025-02
- S25 Intersect, "Updated Cardano Constitution: ratification outcome and effective date", 2026-01-22
- S26 Cardano Blockchain Ecosystem Constitution (cardano.org), Art. I §1–2, Art. IV §1, Appendix I
- S27 Messias, Pahari, Chandrasekaran, Gummadi, Loiseau. "Understanding Blockchain Governance…", arXiv:2305.17655 v4 (2025)
- S28 Feichtinger, Fritsch, Vonlanthen, Wattenhofer. "The Hidden Shortcomings of (D)AOs", arXiv:2302.12125 (2023)
- S29 Gersbach, Schneider, Shahkar. "Effects of Vote Delegation in Blockchains: Who Wins?", arXiv:2408.05410
- S30 ethereum.org, "Ethereum forks" timeline (stored copy 2026-12-11)
- S31 Ethereum Foundation blog, "Hard Fork Completed", 2016-07-20
- S32 Bartolucci et al., UCL Discovery eprint 10211684 (failed to load)
- S33 Lugano Plan B Forum ossification debate (Song vs Lopp, moderated by Livera), transcript at lopp.net
- S34 Shinobi, "Why Bitcoin's Ossification Will Be Necessary", Bitcoin Magazine, 2022-05-19
- S35 Lopp, J. "On Ossification", blog.lopp.net, 2024-11-03
- S36 Lopp et al. BIP 361 (Draft, 2026-02-11). bip-0361.mediawiki
- S37 Hunter Beast, "Introducing Hourglass", bitcoindev, 2025-04-29 (gnusha.org mirror) + replies
- S38 Lopp, "Against Allowing Quantum Recovery of Bitcoin", bitcoindev, 2025-03-16, groups.google.com/g/bitcoindev/c/uUK6py0Yjq0
- S39 Human Rights Foundation, "The Quantum Threat to Bitcoin", 2025-10-31
- S40 Crossman, C. "When quantum computers come for your bitcoin…", Bitcoin Magazine, 2026-04-17
- S41 Wikipedia, "Demurrage currency" (Freicoin para.)
- S42 Nervos docs, "Economics". docs.nervos.org/docs/assets-token-standards/economics
- S43 Solana Compass changelog, 2023-11-21 (SIMD-0084)
- S44 Buterin, V. "What If Ethereum Lived on a Treap? Or, Blockchains Charging Rent", EF blog, 2014-05-27 (title only)

## Could not verify
- GitHub HTML pages, the bitcoin-dev 2021-02 meeting summary, Dash docs and the UCL paper were blocked or failed. api.tzkt.io, lopp.net and cardano.org were blocked for direct download, so there is **no Tezos per-vote turnout series**.
- Taproot actual activation date and lock-in height; segwit lock-in/activation heights; BIP 8 author list.
- Dash treasury rules (10% / net-yes >10%) are from memory only.
- Whether Glamsterdam or other Ethereum forks shipped in 2026; whether Solana SIMD-0084 fully activated.
- DAO-fork carbonvote turnout; peer-reviewed venue for Kiayias & Lazos and Feichtinger et al.
- Any peer-reviewed measurement of Tezos/Decred turnout or concentration; any peer-reviewed legal analysis of coin freezing.
- Date of the Song–Lopp Lugano debate.
