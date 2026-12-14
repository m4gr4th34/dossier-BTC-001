# Ch2 research pass A — Signatures and quantum readiness (compiled 12 Dec 2026)

Tags: [SPEC] specification, [MEAS] measurement, [DEMO] demonstration/prototype, [TGT] target, [PRESS] press/company claim, [EST] estimate (incl. my arithmetic). Peer-review status given per source in the source list. Everything here was read via web fetch summaries; no PDF full text was read (see "Could not verify").

## 1. Comparable table of candidate schemes

All sizes in bytes. Security "L1" = NIST category 1 (~128-bit classical; hash-based schemes quote ~64-bit against Grover-type quantum search).

| Scheme / parameter set | PK | Sig | Verify time (CPU) | Level | Tag, date, source |
|---|---|---|---|---|---|
| BIP-340 Schnorr (secp256k1) | 32 | 64 | ~27–34 µs single core, CPU not named | ~128 classical; broken by Shor | [MEAS] 30 Nov 2026, Darky prototype [S1] |
| ML-DSA-44 (FIPS 204) | 1,312 | 2,420 | ~67–73 µs, same build | L2 | sizes [SPEC] FIPS 204 (Aug 2024) as tabulated in [S11]; time [MEAS] [S1] |
| ML-DSA-65 | 1,952 | 3,309 | n/a | L3 | [SPEC] via [S11] |
| SLH-DSA-SHA2-128s (FIPS 205) | 32 | 7,856 | ~476–514 µs | L1 | [SPEC]/[MEAS] [S1],[S11] |
| SLH-DSA-128f | 32 | 17,088 | n/a | L1 | [SPEC] via [S11] |
| Falcon-512 (round-3; FN-DSA/FIPS 206 not published) | 897 | 666 (padded) | ~34–37 µs | L1 | [MEAS] [S1]; Falcon team's own figure ~27,900 verifies/s on an unnamed 2.3 GHz core [PRESS, relayed by S13] |
| Kudinov–Nick SPHINCS+ variants, ≤2^40 sigs per key | ~16–32 | 4,036 | "verification cost per byte comparable to Schnorr" (claim) | L1 | [SPEC of proposal] 8 Dec 2025 [S2],[S3] |
| — same, ≤2^30 / ≤2^20 | — | 3,440 / 3,128 | — | L1 | [S3] |
| — alternative 2^40 set optimised for verification | — | 4,480 | verify-cost-to-size ~9x better than Schnorr (claim) | L1 | [S3], Kudinov 9 Dec 2025 |
| SHRINCS (stateful XMSS-like + SLH-DSA fallback), blog version | 16 (stateless part) | 324 at first sig, +16 per further sig, capped at the stateless size | not stated | L1 | [SPEC of proposal] Nick, 20 Dec 2025 [S4] |
| SHRINCS BIP draft (WG, conduition) | 48 | ≥548 stateful; 5,777 stateless (one example uses 5,857) | worst case 2,792 SHA-256 compressions; claimed 4–16x faster per byte than BIP-340 | L1; WG analysis ~121–123-bit classical, unreviewed | [SPEC draft] 26 Aug–10 Dec 2026, bips PR #2407 [S5] |
| "shrincspl-us" stateless (Blockstream, per poster) | n/a | 2,854, budget 2^40 | n/a | n/a | [PRESS-level relay] 6 Dec 2026 [S6] |
| XMSS-SHA2_10_256 (RFC 8391 / SP 800-208) | 64 | 2,500 | n/a | L5-ish (256-bit hash) | [EST] my arithmetic from RFC 8391 formula: 4+32+67·32+10·32 |
| LMS SHA-256/M32, W8, H10 (SP 800-208) | 56 (60 in HSS) | ~1,452 | n/a | — | [EST] my arithmetic from RFC 8554; n=24 variants in SP 800-208 would be ~900 [EST, p-value not checked] |
| Ethereum leanSig (generalised XMSS, Poseidon over 31-bit field) | 50 | 3,072 | no benchmark | L1 | [SPEC-research] lifetime 2^32 slots (~8 years); Project Eleven registry [S9], based on ePrint 2025/055, 2025/1332 [S8] |

Signing: SLH-DSA-128s took ~75 s on a Trezor Model T per conduition, 9 Dec 2025 [MEAS, mailing-list claim, S3]; a general MPC (threshold) SPHINCS+ signature estimated ~85 min by Kudinov [EST, S3]. Other signers not found with named CPU.

FIPS 206 status: no initial public draft on NIST's site as of 4 Nov 2026 (Vaile) and 10 Dec 2026 (brandefense) [PRESS secondary; NIST primary page not reachable here]. NIST IR 8547 (final, 27 Oct 2026, per [S12]) says a Falcon-derived FIPS is in development. So Falcon-512 today means round-3 Falcon, as the prototype notes.

Disagreement: Maxwell (8 Dec 2025) disputes that "cost per byte" is the right metric: signature+pk+hash must be counted together and ~40x larger signatures need matching capacity; conduition agreed verification is hard to parallelise [S3]. Nick disputes that most users would choose ML-DSA, noting optimised SPHINCS+ is about ML-DSA's size [S3]. Nick (6 Dec 2026) declined to swap SHRINCS's SLH-DSA-compatible fallback for a newer, smaller stateless scheme because SLH-DSA's security is better understood [S6].

## 2. Aggregation / compression

- LaBRADOR aggregation of Falcon-512 (ePrint 2024/311, Aardal, Aranha, Boudgoust, Kolby, Takahashi): Nevado, Kim, Stopar (ethresear.ch, 7 May 2025) measured 3,000 sigs → 77.8 KB proof, 1.69 s prove, 0.77 s verify; 10,000 sigs → 74.1 KB, 5.96 s, 2.65 s; single thread on Intel i5-11400H [MEAS]. They call implementations immature and verification time the main obstacle. Note 2.65 s to verify 10,000 aggregated sigs is ~10x slower than verifying them one by one at ~35 µs each [EST] — aggregation buys bytes, not CPU.
- Lie & Marsh (arXiv 2609.24689, Jul 2026, preprint): approximate certificate sizes LaBRADOR-Falcon ~60 KB, Squirrel ~36 KB, Chipmunk ~20 KB; leanSig votes 2–5 KB each, aggregates "tens of KB"; their conclusion is that no current NIST scheme is a drop-in blockchain replacement [EST, preprint].
- Ethereum lean consensus: hash-based XMSS-variant multi-signatures aggregated by hash-based SNARKs (Drake, Khovratovich, Kudinov, Wagner, CIC 2025 / ePrint 2025/055, peer-reviewed). Status Dec 2026 per pq.ethereum.org: leanVM zkVM for aggregation in development (Ethlabs, 30 Nov 2026); PQTS #19 (25 Nov) put leanSPHINCS into the next execution-layer devnet *without* aggregation; PQ-CL #8 (8 Dec) heard a proposal to ship the first PQ fork without leanVM aggregation [PRESS/project notes]. So: aggregation is research/devnet, not production, anywhere.
- Bitcoin-specific: cross-input aggregation of PQ signatures — nothing concrete found. Kudinov–Nick list multi-sig/threshold as open limitations [S2].

## 3. Hybrid outputs and switching off the classical path

Hybrid container: BIP-360 P2MR (Hunter Beast, Ethan Heilman, Isabel Foxen Duke; Draft v0.13.0; segwit v2, `bc1z`). Script-tree only, no key path, so a leaf can hold a Schnorr check and another leaf a PQ check. It adds no PQ opcode itself. Cost: depth-0 witness 103 B vs 66 B for a P2TR key-path spend; 32 B smaller than an equivalent P2TR script-path spend [SPEC, S7]. Weakness: spending reveals the tree path (privacy loss vs key-path).

Trigger mechanisms for switching off EC (who / where / weakness):
1. **Flag day — BIP-361** (Lopp, Papathanasiou, Smith, Ross, Vaile, Dallaire-Demers; Draft, assigned 11 Feb 2026). Phase A ~160,000 blocks (~3 yr) after activation: no sends *to* vulnerable outputs. Phase B: legacy ECDSA/Schnorr spends invalid at a fixed height (text inconsistent: 2 yr after A vs "five years" in abstract). Rescue via proof of BIP-32 seed knowledge, possibly STARK. Weaknesses: confiscatory to unmigrated coins; P2PK has no rescue path; acts whether or not a CRQC exists. Lopp's earlier 2025 three-phase mailing-list version is the ancestor [S10].
2. **Tripwire (-T) and Miner Lockdown (-ML)** — Pieter Wuille, bitcoindev, 25 Jun 2026. A NUMS point is fixed in the soft fork; a valid `<NUMS> OP_CHECKSIG` spend disables EC in the new output type from the next block; -ML lets a hashrate threshold trigger it. Weaknesses raised: miners colluding with a CRQC can reorg out the tripwire transaction (Riard, 28 Jun/5 Jul); miners could trip it early for fees (conduition); -ML could fire after a large *classical* theft (Nagaev Boris); a lab can simply not trip it (general). Wuille: proof must be on-chain; a multi-day enforce delay mitigates [S14].
3. **Canary bounty address with conditional freeze** — BitMEX Research blog (undated in fetch; written the day after BIP-361 merged). NUMS-keyed canary funded by donations (1-of-2 so donors can reclaim); vulnerable spends allowed but locked for ~50,000 blocks; a canary spend in that window triggers the freeze. Self-acknowledged weaknesses: bounty may be too small vs stealing other coins; a lab can wait; window length arbitrary [S15].
4. **QCAP** — Keshavarzkalhori, Sala-Mimó, Herrera-Joancomartí, Pérez-Solà (ePrint 2026/618, Mar–Apr 2026, preprint): trustless distributed generation of canary addresses with adjustable difficulty, framed as early warning, not as a consensus trigger [S16]. Graded difficulty (smaller keys) addresses the "leave it alone" problem only partly: it shows progress, not intent.
5. **Proof-of-quantum-computer + commit/reveal** — Tadge Dryja, bitcoindev, 28 May 2025: a confirmed `OP_SHA256 OP_CHECKSIG`-style forged-signature spend activates a rule that hashed-key outputs may only be spent after an earlier 48-byte OP_RETURN commitment. Weaknesses (Dryja and repliers): reorg theft, getting commitments mined without PQ sigs, commitment spam, unprunable store, multisig/Lightning poorly handled, ordering blocks aggregation (conduition) [S17].
6. **Hourglass** — Hunter Beast, bitcoindev, 29 Apr 2025: rate-limit P2PK spends (reportedly ~1 per block) rather than freeze. Weaknesses: Lopp — "half measure", attacker takes high-value coins first; Pouliot — Concept NACK on price-management grounds [S18].
7. Public bounty as evidence: Project Eleven Q-Day Prize (1 BTC) awarded 24 Apr 2026 to Giancarlo Lelli for a 15-bit ECC key on unnamed cloud quantum hardware [PRESS, organiser-sourced] — a signal of progress, not a consensus trigger.

Context: nine Bitcoin Core-adjacent developers (Poinsot, Fields, Sanders, Nick, Corallo, Ford, Murch, Wuille, Ruffing), statement 3 Dec 2026, made PQ signatures their top priority, proposals by end of January 2027; hash-based scheme under consideration per Murch [PRESS, Bitcoin Magazine].

## 4. Block capacity at 4,000,000 WU (1-input, 1-output)

Measured weights from the regtest prototype [MEAS, 30 Nov 2026, S1]; others [EST] = 376 WU non-witness + (sig + pk + ~48 B witness overhead derived from the prototype). "No discount" = every byte at 4 WU (equivalent to a 1,000,000-byte block). Ignores coinbase/header.

| Scheme | Tx weight | Tx/block (discount) | Tx/block (no discount) |
|---|---|---|---|
| P2TR key-path | 444 [MEAS] | 9,009 | 6,172 |
| SHRINCS stateful, 324 B sig [EST] | ~796 | ~5,025 | ~1,945 |
| SHRINCS stateful, 548 B sig (BIP draft) [EST] | ~1,020 | ~3,921 | ~1,355 |
| Falcon-512 | 1,986 [MEAS] | 2,014 | 586 |
| ML-DSA-44 | 4,156 [MEAS] | 962 | 258 |
| Kudinov–Nick 2^40, 4,036 B [EST] | ~4,492 | ~890 | ~237 |
| ML-DSA-65 [EST] | ~5,685 | ~703 | ~185 |
| SHRINCS stateless fallback 5,777 B [EST] | ~6,249 | ~640 | ~167 |
| SLH-DSA-128s | 8,307 [MEAS] | 481 | 124 |
| SLH-DSA-128f [EST] | ~17,544 | ~227 | ~57 |

At one block per 600 s, ML-DSA-44 gives ~1.6 such payments/s vs ~15 for P2TR [EST]. The prototype also proposes "validation weight" budgets (Schnorr 50, Falcon 100, ML-DSA 150, SLH-DSA 1,100) and found a worst-case PQ block verifies in ~0.06–0.26 s single core vs ~2.3–2.9 s for a worst-case Taproot block (independent rebuild by Matt James, 9 Dec 2026, 2 vCPU, AI-assisted) [MEAS, unaudited]. Caveats: liboqs 0.16.0 unaudited; opcodes 0xd0–0xd8 collide with Liquid; x86-64 only.

## 5. PQ from genesis

Feasible in principle: a new chain can make its only output type a PQ commitment so no output ever exposes a classical-only key. Costs, from the above:
- Capacity: 2–19x the weight of a P2TR spend at equal block weight (measured range Falcon to SLH-DSA-128s); SHRINCS stateful brings it to ~1.8–2.3x but only while wallet state is intact, falling back to ~14x after a seed restore [EST].
- Lost features: BIP-32 non-hardened (xpub/watch-only) derivation, MuSig-style key aggregation, threshold and adaptor signatures have no mature PQ equivalent; Kudinov–Nick flag key derivation, multi- and threshold signatures as limitations [S2]; MPC SPHINCS+ ~85 min [S3]. This matters for Lightning-style protocols (Riard's ~90x fee-reserve objection, 31 Aug 2026 [S5]).
- Standards risk: FN-DSA not yet drafted; ML-DSA/SLH-DSA are final FIPS; hash-based schemes rest only on hash assumptions (the argument Kudinov–Nick and the joint statement lean on).
- Hybrid alternative from genesis: P2MR-style tree with PQ leaf plus classical leaf, and a pre-committed tripwire, defers the size cost to the spend that actually uses PQ but inherits the trigger weaknesses in section 3.

## Sources

- [S1] "Darky .", "Unaudited regtest prototype: P2MR + post-quantum signature opcodes (ML-DSA-44, SLH-DSA-SHA2-128s, Falcon-512)", bitcoindev mailing list, 4 Dec 2026, reply Matt James 9 Dec 2026. https://groups.google.com/g/bitcoindev/c/Zq8d4cpe_-k — unreviewed prototype.
- [S2] M. Kudinov, J. Nick, "Hash-based Signature Schemes for Bitcoin", IACR Cryptology ePrint Archive 2025/2203, Dec 2025. https://eprint.iacr.org/2025/2203 — preprint (abstract only read).
- [S3] Kudinov et al., "Hash-Based Signatures for Bitcoin's Post-Quantum Future", bitcoindev, 8 Dec 2025 – 19 Jan 2026. https://groups.google.com/g/bitcoindev/c/gOfL5ag_bDU
- [S4] J. Nick, "SHRINCS: 324-byte stateful post-quantum signatures with static backups", Blockstream blog, 20 Dec 2025. https://blog.blockstream.com/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/ — company.
- [S5] conduition (SHRINCS WG), "SHRINCS: an efficient hash-based signature scheme for Bitcoin (first draft)", bitcoindev, 26 Aug – 10 Dec 2026. https://groups.google.com/g/bitcoindev/c/HbVboXIFiG8
- [S6] "Alex"; reply J. Nick, "2854 byte stateless hash-based signature", bitcoindev, 6 Dec 2026. https://groups.google.com/g/bitcoindev/c/IE697Bd0zks
- [S7] H. Beast, E. Heilman, I. Foxen Duke, BIP-360 "Pay to Merkle Root (P2MR)", Draft v0.13.0. https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki
- [S8] J. Drake, D. Khovratovich, M. Kudinov, B. Wagner, "Hash-Based Multi-Signatures for Post-Quantum Ethereum", IACR Communications in Cryptology 2025; ePrint 2025/055. https://eprint.iacr.org/2025/055 — peer-reviewed (abstract only read). ePrint 2025/1332 (optimised instantiation) not read.
- [S9] Project Eleven PQ Crypto Registry, leanSig entry. https://registry.projecteleven.com/algorithms/leansig — company.
- [S10] J. Lopp et al., BIP-361 "Post Quantum Migration and Legacy Signature Sunset", Draft, assigned 11 Feb 2026. https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki
- [S11] M. Lie, B. Marsh, "Domain Specific Post Quantum Signatures for Blockchains", arXiv:2609.24689, Jul 2026 — preprint; used for FIPS 204/205 and Falcon size tabulation (matches NIST FIPS 204/205 values as I know them; FIPS PDFs not opened).
- [S12] S. Vaile, "FIPS 206 (FN-DSA) Status", quantumsecuritydefence.com, 4 Nov 2026 — secondary; cites NIST IR 8547 final 27 Oct 2026.
- [S13] brandefense.io, "FN-DSA (FIPS 206, Falcon): Status, Sizes and Use Cases", 12 Dec 2026 — secondary.
- [S14] P. Wuille, "Giving teeth to expected EC disabling: P2XX(-T)(-ML)", bitcoindev, 25 Jun 2026 ff. https://groups.google.com/g/bitcoindev/c/aWYtPLVPZ3U
- [S15] BitMEX Research, "Avoiding An Unnecessary Quantum Freeze", blog (2026; exact date not shown). https://www.bitmex.com/blog/Avoiding-An-Unnecessary-Quantum-Freeze — company.
- [S16] G. Keshavarzkalhori, R. Sala-Mimó, J. Herrera-Joancomartí, C. Pérez-Solà, "QCAP: A Quantum Canary Address Generation Protocol", ePrint 2026/618 — preprint.
- [S17] T. Dryja, "Post-Quantum commit / reveal Fawkescoin variant as a soft fork", bitcoindev, 28 May 2025. https://groups.google.com/g/bitcoindev/c/LpWOcXMcvk8
- [S18] H. Beast, "Introducing Hourglass", bitcoindev, 29 Apr 2025. https://groups.google.com/g/bitcoindev/c/zmg3U117aNc
- [S19] D. Nevado, D. Kim, M. Stopar, "Lattice-based signature aggregation", ethresear.ch, 7 May 2025, on Aardal et al., "Aggregating Falcon Signatures with LaBRADOR", ePrint 2024/311 (CRYPTO 2024 per my recollection — not verified). https://ethresear.ch/t/lattice-based-signature-aggregation/22282
- [S20] pq.ethereum.org blog/notes (PQTS #19 25 Nov 2026; leanVM 30 Nov 2026; PQ-CL #8 8 Dec 2026). https://pq.ethereum.org/blog/snark-aggregation/
- [S21] Bitcoin Magazine, joint statement on PQ signature prioritisation, 3 Dec 2026. https://bitcoinmagazine.com/news/bitcoin-developers-post-quantum-signatures — press.
- [S22] The Quantum Insider, Q-Day Prize, 24 Apr 2026 — press relaying Project Eleven.

## Could not verify

- Kudinov–Nick ePrint 2025/2203 full PDF and its tables: eprint.iacr.org blocked from the workspace and the fetch was not approved. The 4,036/3,440/3,128-byte figures come from the authors' mailing-list post, not the paper; public-key sizes, signing/verification hash counts and the full reduced-parameter table are missing.
- NIST primary pages (FIPS 204/205 PDFs, pqc-forum FIPS 206 thread): not fetched. Sizes come from a preprint tabulation; FIPS 206 status from two secondary sites.
- CPU model for the prototype's verify timings is not named; Falcon team benchmark CPU not named.
- SHRINCS: blog (324 B) and BIP draft (548 B min, 48 B pk) disagree; not reconciled. Draft's 5,777 vs 5,857 B internal inconsistency.
- leanSig 3,072 B / 50 B figures only from Project Eleven's registry; ePrint 2025/1332 not read. No Ethereum aggregation benchmark found.
- SP 800-208 LMS/XMSS sizes are my arithmetic from RFC formulas, not read from the document.
- BitMEX canary article date; "Satoshi canary" as a named proposal not found; Lopp's 2025 phases thread not read in detail.
- Capacity rows marked [EST] use a ~48 B witness overhead inferred from the prototype, not measured.
