# 05 — Quantum exposure and cryptographic agility

Research pass dated 11 Dec 2026. Tags: [spec] protocol/standard rule, [meas] measurement, [demo] demonstration, [target], [press] press report, [est] analyst estimate. Source class: (PR) peer-reviewed, (PP) preprint, (STD) standards body, (CO) company or advocate. Source keys refer to the list at the end.

## 1. Which outputs expose public keys, and how many coins

Exposure rules [spec]: P2PK and bare multisig put the key in the output; P2TR puts a tweaked key in the output (BIP-341); P2PKH/P2WPKH/P2SH/P2WSH show only a hash until first spend, so they are exposed at rest only after address reuse, and in the mempool for roughly one block interval when spent.

| Estimate | Date of data | Who / method | Class |
|---|---|---|---|
| ~2.0M BTC P2PK + ~2.5M reused P2PKH = "over 4M", ~25% | page undated; widely cited as 2020 | Deloitte NL (Barmes, Bosch, Haalstra), full-chain scan [S1] | [est] (CO) |
| P2PK 1,720,747 BTC (8.68% of value); P2MS 57 BTC; P2TR 146,715 BTC (0.74% of value, 32.5% of UTXOs) | 2023 UTXO snapshot (Erhardt), quoted May 2025 | Chaincode Labs, Milton & Shikhelman [S2] | [meas] via secondary |
| 6.26M BTC (~30%) with exposed keys across ~11.1M funded addresses | Jan 2025 (report prints "2015", evident typo) | Project Eleven, quoted in [S2] | [est] (CO) |
| ~6.5M BTC long-range exposed; ~4.5M of that is address reuse, concentrated in a few custodians; P2PK 1.72M BTC in ~36,000 outputs | block 900,000 (6 Jun 2025) | Presidio Bitcoin report v1, Apr 2026 [S3] | [est] (CO) |
| 6.51M total; 1.72M "burn or steal", 4.49M migratable (parts sum to 6.21M, not 6.51M) | published 31 Oct 2025; data date not given | Human Rights Foundation [S4] | [est] (CO) |
| P2PK ~1.6M BTC; only ~10,200 BTC in outputs large enough to move markets; rest in >32,000 UTXOs of ~50 BTC | Feb 2026 | CoinShares (Bendiksen), via The Block [S5] | [est] (CO), [press] |
| "over 34%" of all bitcoin has a revealed key | 1 Mar 2026 | BIP-361 text [S6] | [est] (advocate) |
| ~6.0M exposed (Glassnode 6.04M, May 2026); ~2.3M "irreducible" (dormant across all script types); ~3.7M migratable | May 2026 | Gershteyn & Alber, arXiv:2606.14484 [S7] | [est] (PP) |

Disagreement: totals range 25% to 34%+ depending on date, whether Taproot and exchange reuse are counted, and how "at risk" is defined. CoinShares disputes the 6M+ framing as conflating permanent exposure with fixable reuse. No peer-reviewed on-chain census was found.

## 2. Shor resource estimates for 256-bit ECDLP

| Source | Logical qubits | Toffoli (or T) | Physical qubits / runtime | Assumptions | Class |
|---|---|---|---|---|---|
| Roetteler, Naehrig, Svore, Lauter 2017 [S8] | 9n+2⌈log2 n⌉+10 = 2,330 (n=256) | upper bound ≈1.29×10^11 from formula | none given | logical level only | (PR) |
| Häner et al. 2020, as cited in [S12] | 2,124 | ~2^30 | none | low-width variant | (PR), secondary |
| Webber, Elfving, Weidt, Hensinger 2022 [S9] | — | — | ~317M for 1 hour; ~13M for 1 day | surface code, 1 µs cycle, 10 µs reaction, 10^-3 gate error | (PR) |
| Litinski 2023 [S10] | — | 50M per key (title); up to 5x fewer than prior | 6,000 modules × 1,152 = 6.9M qubits, one key per 10 min; 2D-local variant one key per 38 h | photonic active-volume architecture, 10 µs cycle, physical error at one-tenth of threshold | (PP), author at PsiQuantum |
| Gidney 2025 [S11] (RSA-2048, not ECC) | not in abstract | above his 2019 count | <1M qubits, <1 week (2019: 20M, 8 h) | square grid, 0.1% gate error, 1 µs cycle, 10 µs reaction | (PP), Google |
| Chevignard, Fouque, Schrottenloher, EUROCRYPT 2026 [S12] | 1,193 (ePrint revision) | ~2^38.98 per run × 22 runs | none | trades qubits for Õ(n^4) gates | (PR) |
| Babbush, Zalcman, Gidney, Broughton, Khattar, Neven, Bergamaschi, Drake, Boneh, Mar 2026 [S13] | ≤1,200 or ≤1,450 | ≤90M or ≤70M | <500,000, "minutes" | secp256k1; superconducting, 10^-3 error, planar; circuits withheld, zero-knowledge proof published (v2 patched a soundness bug) | (PP), Google/EF/Stanford |
| Cain et al., Mar 2026 [S14] | uses [S13] compilations | — | ~26,000 atoms, ~10 days (abstract says "a few days"); ~9,700–12,000 atoms at ~264 days | P-256; qLDPC lifted-product codes, 0.07–0.093% circuit noise, 1 ms cycle (not yet achieved); authors call it preliminary | (PP), Oratomic/Caltech |
| Schrottenloher, Jun 2026 [S15] | ~1.5% above [S13] | 6.5–10% below [S13] | none | open circuits, secp256k1; independent reproduction of [S13] at logical level | (PP) |
| Luo et al., Jul–Sep 2026 [S16] | 835 | 1056 n^3/log2 n | none | mid-circuit measurement | (PP) |

Trend: physical-qubit estimates fell from ~10^7–10^8 (2022) to <5×10^5 (superconducting, 2026) and ~10^4 slow-clock atoms (2026). Only [S8], [S9], [S12] are peer-reviewed. Conflict: [S16] quotes [S12] as 1,098 qubits while the ePrint abstract gives 1,193; [S7] quotes Roetteler as 2.3×10^11 Toffolis while the formula gives ~1.29×10^11.

Demonstrated hardware (the gap):
- Google Willow: one distance-7 surface-code memory on 101 qubits, 0.143% logical error per cycle, Λ=2.14, Nature 2024/25 [S17] [demo] (PR).
- Harvard/MIT/QuEra: 448 atoms, d=3 and d=5 surface codes, transversal and lattice-surgery gates, ~4.5 ms cycle, Nature Nov 2025 [S18] [demo] (PR, read via secondary).
- Quantinuum Helios (98 ions): 48 error-corrected (distance 4) and 94 error-detected logical qubits with heavy postselection, arXiv:2602.22211 [S19] [demo] (PP, CO).
- Quantinuum, Oct 2026: distance-7 colour-code memory, 5×10^-6 logical error per cycle, Λ=12 [S20] [demo] (CO technical report, press).
- Largest ECDLP run on hardware: 15-bit key, Project Eleven prize, Apr 2026 [S21] [press].
Gap: best demos hold tens of logical qubits at 10^-4 to 10^-6 error; [S13] needs ~1,200 logical qubits surviving ~10^8 Toffolis.

## 3. Grover against SHA-256 mining

- Quadratic speedup only: ~2^40 iterations at difficulty ~2^79 (2026). Each iteration is a fault-tolerant double-SHA-256 oracle (474,168 T gates) [S7] [est].
- Aggarwal et al. 2018 [S22] (PR): ASIC clock speeds outpace foreseeable quantum gate speeds; signatures are the weak point.
- [S7]: one machine at an optimistic 100 GHz logical rate ≈ 21 TH/s, about a tenth of one ASIC; K machines give √K, so majority hashrate needs ~7×10^13 machines [est] (PP).
- Dallaire-Demers and BTQ, arXiv:2603.25519 [S23]: at Jan 2025 difficulty, ~10^23 physical qubits and ~10^25 W [est] (PP, CO).
- Conclusion: not a practical concern; difficulty retargeting absorbs any gradual advantage. Collision resistance of SHA-256 falls only to ~2^85 (BHT), not verified here.

## 4. Standardised post-quantum signatures and block capacity

| Scheme | Public key (B) | Signature (B) | Status |
|---|---|---|---|
| ECDSA secp256k1 | 33 | 70–72 | in use [spec] |
| Schnorr BIP-340 | 32 | 64 | in use [spec] |
| ML-DSA-44 / 65 / 87 | 1,312 / 1,952 / 2,592 | 2,420 / 3,309 / 4,627 | FIPS 204, 13 Aug 2024 [S24] [spec] (STD) |
| SLH-DSA-128s / 128f / 256s | 32 / 32 / 64 | 7,856 / 17,088 / 29,792 | FIPS 205, 13 Aug 2024 [S25] [spec] (STD) |
| Falcon-512 (FN-DSA) | 897 | 666 | FIPS 206 not yet released even as a draft; in clearance Dec 2025–Apr 2026; Sep 2026 NIST plan moves to fixed-point signing, which commenters expect to add delay [S26] |
| SHRINCS (Blockstream) | hash | 324 at first stateful signature; 3–8 kB stateless fallback | research proposal, Dec 2025 [S27] (CO) |

Key+signature per input vs Schnorr's 96 B: ML-DSA-44 3,732 B (39x); Falcon-512 1,563 B (16x); SLH-DSA-128s 7,888 B (82x) [own arithmetic].

Capacity: an unaudited regtest prototype (bitcoindev, 4 Dec 2026) [S28] measured 1-in/1-out weights of 444 WU (P2TR key path), 1,986 (Falcon-512), 4,156 (ML-DSA-44), 8,307 (SLH-DSA-128s). At 4M WU per block that is ~9,000 vs ~2,000, ~960 and ~480 transactions [own arithmetic, with witness discount]. BIP-360 alone adds 37+32m witness bytes over a key-path spend [S29].

## 5. Migration proposals and deadlines (late 2026)

- BIP-360 [S29]: Draft, v0.12.1 (24 Jul 2026). Authors Hunter Beast, Ethan Heilman, Isabel Foxen Duke. Numbered 18 Dec 2024 as P2QRH; renamed P2TSH (Sep 2025), then Pay-to-Merkle-Root (Feb 2026). SegWit v2, `bc1z`, Taproot script tree without the key path. Contains no post-quantum signature and no activation parameters. Protects against at-rest exposure only.
- BIP-361 [S6]: Draft, Informational, numbered 11 Feb 2026. Lopp, Papathanasiou, Smith, Ross, Vaile, Dallaire-Demers. Phase A (~3 years after activation) bars sends to legacy outputs; Phase B (2 years later) blocks ECDSA/Schnorr spends except through a rescue protocol. Depends on a "TBD" signature BIP. The text is internally inconsistent on Phase B timing.
- No post-quantum signature scheme has a BIP number as of 1 Dec 2026 [S30] [press].
- Commit-reveal: Dryja, bitcoindev 28 May 2025 [S31]; covers only never-exposed keys; reorg and commitment-storage problems.
- Hash-based: Kudinov & Nick, ePrint 2025/2203 [S32]; SHRINCS verifier on Liquid, Mar 2026 [S3]. Hourglass: one P2PK spend per block [S3].
- No-fork route: Levy's QSB, Apr 2026, ~$75–150 of GPU work per transaction [S33] [press].
- NIST IR 8547 final, 27 Oct 2026 [S34]: ECDSA, EdDSA and RSA deprecated after 2030, disallowed after 2035 [spec] (STD).
- NSA CNSA 2.0, FAQ v2.1 Dec 2024 [S35]: ML-DSA-87 and ML-KEM-1024; new NSS acquisitions from 1 Jan 2027; mandatory by end-2031; SLH-DSA and Falcon excluded [spec], read via secondary.
- Google cites a 2029 internal migration target [S13b] [target].

## 6. Other chains

- QRL: XMSS (stateful hash-based) since June 2018 mainnet; QRL 2.0 uses ML-DSA-87, still in audit June 2026 [S36] (CO).
- Algorand: Falcon-signed state proofs every 256 rounds [S37]; native Falcon-1024 accounts live Aug 2026; consensus votes and VRF still Ed25519/ECC [S38] (CO).
- Ethereum: hash-based leanXMSS for validators with SNARK aggregation, leanSPHINCS in frame transactions (EIP-8141); devnets live Nov–Dec 2026; site targets H1 2027, Foundation deadline reported as Dec 2029 [S39][S30] [target]. EOA migration unsettled.

## 7. What a redesign would change, and cost

1. Hash-only outputs by default (no P2PK, no key-in-output Taproot). Removes at-rest exposure. Cost: 37+32m extra witness bytes vs key path [S29]; loses key-path privacy and cheap key aggregation; does nothing for the mempool window, which [S13]'s "minutes" estimate makes relevant.
2. Signature agility (versioned verification, schemes added by soft fork). Cost: larger consensus surface, more wallet and hardware-signer work, risk of weak-scheme downgrade; NIST's Falcon delay shows standards themselves move.
3. Post-quantum scheme available early. Cost: 4.5x to 19x transaction weight today [S28]; stateful schemes shrink this but shift risk to state handling.
4. Dormant-coin rule fixed at genesis (expiry or mandatory re-keying). Avoids the freeze-or-steal dispute over ~1.7M P2PK BTC. Cost: weakens the unconditional-ownership property and requires periodic on-chain action.
5. One-time addresses enforced by consensus. Removes the reuse class (~4.5M BTC [S3]). Cost: breaks static donation addresses and complicates custody.

## Could not verify

- Webber et al. figure for a 10-minute break (commonly quoted as ~1.9 billion qubits): not in the abstract or press release read.
- Roetteler et al. venue (ASIACRYPT 2017) and the paper's own simulated Toffoli count: only the arXiv abstract was read.
- Chevignard et al. qubit count: 1,193 (ePrint) vs 1,098 (as cited by Luo et al.).
- Harvard/QuEra logical-qubit count: "up to 96" in [S7] vs "dozens" in the secondary summary; Nature page and Willow Nature page failed to open (arXiv abstract used for Willow).
- Litinski's absolute physical-qubit and Toffoli totals beyond the abstract; Gidney 2025 logical-qubit and Toffoli counts.
- Whether FIPS 206 draft appeared after 21 Nov 2026; csrc.nist.gov/pubs/fips/206/ipd failed to open.
- Changes between the 2024 draft and 2026 final of IR 8547; CNSA 2.0 primary PDF not opened; the 2035 NSM-10 date not confirmed.
- Project Eleven, Glassnode and Erhardt primary data and methods; a current (late 2026) Taproot balance.
- Start date of Algorand state proofs (believed 2022) and of its first Falcon transaction.
- Quantinuum Oct 2026 colour-code result: press coverage only, no arXiv id found.
- Deloitte article date; Kudinov & Nick size tables (PDF not read); BHT collision bound.

## Sources

- S1 Barmes, Bosch, Haalstra, "Quantum computers and the Bitcoin blockchain", Deloitte NL. https://www.deloitte.com/nl/en/services/consulting-risk/perspectives/quantum-computers-and-the-bitcoin-blockchain.html
- S2 Milton, Shikhelman, "Bitcoin and Quantum Computing: Current Status and Future Directions", Chaincode Labs, May 2025. https://chaincode.com/bitcoin-post-quantum.pdf
- S3 Presidio Bitcoin, "Bitcoin's Quantum Readiness", v1, Apr 2026. https://presidiobtc.github.io/bitcoin-quantum/presidio-bitcoin-quantum-readiness-v1-apr-2026.pdf
- S4 Human Rights Foundation, "The Quantum Threat to Bitcoin", 31 Oct 2025. https://hrf.org/latest/the-quantum-threat-to-bitcoin
- S5 The Block, 8 Feb 2026, on CoinShares report. https://www.theblock.co/post/388969/
- S6 Lopp et al., BIP-361. https://raw.githubusercontent.com/bitcoin/bips/master/bip-0361.mediawiki
- S7 Gershteyn, Alber, "Quantum Horizon", arXiv:2606.14484, Jun 2026.
- S8 Roetteler, Naehrig, Svore, Lauter, "Quantum resource estimates for computing elliptic curve discrete logarithms", arXiv:1706.06752, 2017.
- S9 Webber, Elfving, Weidt, Hensinger, AVS Quantum Science 4, 013801 (2022), DOI 10.1116/5.0073075, arXiv:2108.12371.
- S10 Litinski, "How to compute a 256-bit elliptic curve private key with only 50 million Toffoli gates", arXiv:2306.08585, 2023.
- S11 Gidney, "How to factor 2048 bit RSA integers with less than a million noisy qubits", arXiv:2505.15917, 2025.
- S12 Chevignard, Fouque, Schrottenloher, "Reducing the Number of Qubits in Quantum Discrete Logarithms on Elliptic Curves", EUROCRYPT 2026, ePrint 2026/280.
- S13 Babbush et al., "Securing Elliptic Curve Cryptocurrencies against Quantum Vulnerabilities", arXiv:2603.28846, ePrint 2026/625. S13b Google Research blog, 31 Mar 2026. https://research.google/blog/safeguarding-cryptocurrency-by-disclosing-quantum-vulnerabilities-responsibly/
- S14 Cain, Xu, King, Picard, Levine, Endres, Preskill, Huang, Bluvstein, "Shor's algorithm is possible with as few as 10,000 reconfigurable atomic qubits", arXiv:2603.28627, 2026.
- S15 Schrottenloher, "Optimized Point Addition Circuits for Elliptic Curve Discrete Logarithms", arXiv:2606.02235, 2026.
- S16 Luo et al., arXiv:2607.13816 (v3 Sep 2026); earlier arXiv:2604.02311 (1,333 qubits).
- S17 Google Quantum AI, "Quantum error correction below the surface code threshold", Nature, DOI 10.1038/s41586-024-08449-y, arXiv:2408.13687.
- S18 Bluvstein et al., Nature, Nov 2025, DOI likely 10.1038/s41586-025-09848-5; via https://postquantum.com/quantum-research/harvard-fault-tolerant/
- S19 Quantinuum, arXiv:2602.22211; via https://postquantum.com/quantum-research/quantinuum-94-logical-qubits/
- S20 Quantum Computing Report, 19 Oct 2026. https://quantumcomputingreport.com/quantinuum-demonstrates-99-9995-logical-memory-fidelity-on-helios-trapped-ion-processor/
- S21 CoinDesk, 24 Apr 2026. https://www.coindesk.com/tech/2026/04/24/researcher-wins-1-bitcoin-bounty-for-largest-quantum-attack-on-underlying-tech
- S22 Aggarwal, Brennen, Lee, Santha, Tomamichel, Ledger 3 (2018), DOI 10.5195/ledger.2018.127, arXiv:1710.10377.
- S23 Dallaire-Demers, BTQ Technologies, arXiv:2603.25519, 2026.
- S24 NIST FIPS 204, DOI 10.6028/NIST.FIPS.204. S25 NIST FIPS 205, DOI 10.6028/NIST.FIPS.205.
- S26 NIST pqc-forum threads "FIPS 206 Status Update" (Oct 2025–Apr 2026) and "New plan for FN-DSA" (Sep–Nov 2026). Falcon sizes from [S2] Table 1.
- S27 Nick, Blockstream blog, 20 Dec 2025. https://blog.blockstream.com/shrincs-324-byte-stateful-post-quantum-signatures-with-static-backups/
- S28 bitcoindev list, 4 and 9 Dec 2026. https://groups.google.com/g/bitcoindev/c/Zq8d4cpe_-k
- S29 BIP-360. https://raw.githubusercontent.com/bitcoin/bips/master/bip-0360.mediawiki
- S30 Ivezic, postquantum.com, 1 Dec 2026. https://postquantum.com/security-pqc/ethereum-bitcoin-post-quantum-deadlines/
- S31 Dryja, bitcoindev, 28 May 2025. https://groups.google.com/g/bitcoindev/c/LpWOcXMcvk8
- S32 Kudinov, Nick, "Hash-based Signature Schemes for Bitcoin", ePrint 2025/2203.
- S33 The Block, 10 Apr 2026. https://www.theblock.co/news/ecosystems/2026-04-10-starkware-quantum-safe-bitcoin-396987
- S34 Moody, Perlner, Regenscheid, Robinson, Cooper, NIST IR 8547 (final, 27 Oct 2026). https://nvlpubs.nist.gov/nistpubs/ir/2026/NIST.IR.8547.pdf
- S35 NSA CNSA 2.0 FAQ v2.1, via https://postquantum.com/security-pqc/nsa-cnsa-2-0-faq-v2-1-update/
- S36 QRL blog, 26 Jun 2026. https://www.theqrl.org/blog/celebrating-8-years/
- S37 Algorand docs. https://dev.algorand.co/concepts/protocol/state-proofs
- S38 Algorand blog, 18 Jun 2026 (updated 4 Sep 2026). https://algorand.co/blog/algorand-post-quantum-cryptography-roadmap
- S39 Ethereum Foundation. https://pq.ethereum.org/ and https://pq.ethereum.org/plan/
