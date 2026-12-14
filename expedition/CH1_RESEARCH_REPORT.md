# Chapter 1 research report — a better Bitcoin

Synthesis of six research passes (`research_notes/01`–`06`) and a second pass on the load-bearing numbers,
11 December 2026. Written by an AI system before the hostile-referee pass. Not reviewed by the author.
Provenance, not the paper: where this report and the chapter differ, the chapter and the audit trail are right.

## The question

With hindsight, what would a redesign of Bitcoin change, and which changes hold up against the record of
Bitcoin itself and of the chains that tried the alternatives?

## What the passes found, by candidate change

**Paying for security.** Fees are under 1% of miner revenue (0.82% over the 30 days to 11 Dec 2026,
mempool.space; 0.67% over the 90 days to 4 Oct 2026, CCAF). 95.8% of the cap is issued; the next halving is
about April 2028. Peer-reviewed theory says a fee-only chain is unstable (Carlsten et al. 2016) and that
security cost must scale with value at risk (Budish 2025). The one long observation of high fees (104 blocks
in April 2024) showed none of the predicted behaviour. Monero's permanent subsidy did not prevent the 2025
Qubic campaign (CCAF's remark; Lee and Kim, who studied the campaign, do not discuss the subsidy). Ethereum's fee burn is not used in the chapter (press-relayed figures only).

**Capacity.** The 2015 network could carry about 4 MB blocks (Croman et al. 2016). Demand does not fill
today's blocks. Public Lightning capacity is small and fell in 2026. Bridges are the weak point: Liquid lost
its backing for a day in September 2026 through a verification bug (operator's account). BitVM2 lowers
bridge trust to one honest party.

**Consensus engine.** Bitcoin uses on the order of 140–190 TWh a year depending on the estimate. Ethereum's
switch to proof of stake cut power demand by at least 99.84% (peer-reviewed) and brought measured delays to
sanctioned transactions, a checkpoint requirement for new nodes, and stake concentration (press-relayed, not
used). Three pools found 62% of Bitcoin's blocks in the month to 11 Dec 2026; one firm made 82% of surveyed
hardware. CPU-friendly mining did not keep Monero safe. Rented hashrate made the 2020 Ethereum Classic attack
cheap (one firm's estimate).

**Privacy.** Tracing of the public ledger is established and has improved. Default privacy cost market access
(exchange delistings) and auditability: four hidden-inflation flaws are on record (Monero 2017, Zcash 2019,
Zcash 2026, Litecoin's privacy layer 2026), against two Bitcoin inflation bugs that were checkable by counting.

**Quantum exposure.** Estimates of coins with exposed keys run from about 30% to over 34%; none is
peer-reviewed. The estimated attack fell from about 317 million physical qubits (2022, peer-reviewed) to
under half a million (2026, a Google-affiliated preprint, reproduced at the logical level by a second
preprint). The best-documented demonstration holds one logical qubit on 101 physical qubits. Standardised
replacement signatures are 39 to 82 times larger. Bitcoin's most advanced proposal (BIP 360) is a draft with
no signature scheme and no activation plan. NIST deprecates the current signature family in federal systems
after 2030.

**Governance and custody.** No consensus change has activated since Taproot (14 Nov 2021). BIP 110 drew
about 2.5% and split off on 8 Aug 2026. The cleanup fixes (BIP 54) are complete and unscheduled. Ethereum
ships about two upgrades a year and has the 2016 reversal as precedent. Custody is concentrated (press and
aggregator figures).

## Conflicts the chapter states and does not resolve

- Bitcoin's electricity use (138 TWh, CCAF 2025; 148 TWh, Digiconomist Dec 2026; a press account of
  preliminary Cambridge data gives about 190 TWh and is not used).
- BIP 110's signalling share (just under 2.5% per a proposal editor; 51 of 2,016 blocks, 2.53%, per a press
  monitor).
- Exposed-key share (30% to over 34%, by date and definition).

## What stayed unread

See finding O3 on the audit page and the "Could not verify" section of each note. In short: several papers
were read as abstracts only, both Cambridge PDFs were read to 100,000 characters, mempool.space was read as
stored copies, and press relays stand in for the Bitwise, River, Chainalysis and Orchard originals.

## The thesis the chapter tests

The retrofit conjecture (ledger `T1`): the changes that survive are few and, for Bitcoin, mostly had to be
made at the start. After the referee pass it was split into a judgement and a dated prediction. Its rival, of
at least equal standing: rigidity is what makes Bitcoin credible.
