# expedition/ — provenance, not the paper

These files are the raw material Chapter 1 was written from. They are kept so a reader can see where each
number came from and what was left out. They are **not** the dossier. Nothing here carries a verification
label, and several statements in the notes were later found to be wrong or unsupported (list below). The
paper is `editions/index.source.html`; the claims and their labels are in `claim_ledger.csv`.

- `research_notes/01`–`06` — six parallel research passes by AI sub-sessions on 11 December 2026, one per
  subtopic. Each dates its numbers, lists its sources and ends with a "Could not verify" section.
- `CH1_RESEARCH_REPORT.md` — the synthesis the chapter was drafted from, written after a second automated
  pass re-read sixteen sources for the figures the argument rests on. It predates the hostile-referee
  pass; where it and the chapter differ, the chapter and the audit trail are right.

- `ch2_notes/A`–`D` — four research passes for Chapter 2 (12 December 2026): signatures and quantum readiness;
  money and consensus; node cost, script and fixes; governance and dormant coins. Errors the chapter-2 referee
  found are on the audit page (C1–C20), not repeated here.

No person has opened any source. Many pages were read as stored copies with a retrieval date.

## Errors and unsupported statements found in the notes

Found by the second pass and by the hostile-referee pass. The chapter does not repeat them.

1. Notes 01 and 02 quote Qubic's hashrate shares on Monero (22% average, 28% in attack windows) from Lee
   and Kim (AFT 2026). The second pass read only the abstract, which has no such numbers, and took them for
   unsupported. They are in the paper's body. The chapter uses the paper's six-hour statement instead.
2. An earlier draft of the chapter, following a reading of the abstract alone, claimed that Lee and Kim and
   CCAF disagree on whether Qubic reached a majority. They do not: both report brief majorities. The
   hostile referee caught this. Notes 01 and 02 also record an 18-block reorganisation in September 2025
   from press; the chapter does not use it.
3. Note 01 gives the hardware cost of a majority of hashrate as 1.41% of market value "(CCAF)". The dollar
   figure is in the readable text; the percentage is not.
4. Notes 03 and 06 state that the BIP 110 chain split at block 961,632. The mailing-list thread gives no
   split height; 961,632 is the first block of mandatory signalling in the BIP text.
5. Note 04 gives a block height (3,428,143) and a date (28 July 2026) for Zcash's Ironwood activation, citing
   a Galaxy note that states neither a height nor a year.
6. Note 02 gives the top-three pool share as 62.2% while its three rounded shares add to 62.1%. The block
   counts (2,639 of 4,243) give 62.2%.
7. Note 02 reports CCAF's Ethereum figures (105 W, 8,522 nodes, 7.87 GWh a year) without noting that the
   product of the first two over a year is 7.84 GWh.
8. Several journal details in the notes are marked by their own authors as "from memory" (venues and DOIs
   for Biryukov et al., Meiklejohn et al., Ferreira et al., Gervais et al., Dembo et al.). Of these the
   chapter cites only Meiklejohn et al. and Gervais et al., and the audit trail flags the DOI as unresolved.
