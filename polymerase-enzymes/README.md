# Polymerase enzymes (polymerase-enzymen)

Polymerases build a new nucleic-acid strand complementary to a template.
The key properties for lab use are **proofreading** (a 3'→5' exonuclease
that removes wrongly incorporated bases), **fidelity** (error rate),
**product ends** (blunt or A-tailed), **speed/processivity** and the
**template** they accept (DNA or RNA).

Fidelity figures below are base-substitution rates per base per doubling
from one side-by-side single-molecule sequencing study (Potapov & Ong,
2017), so they are directly comparable; absolute values depend on assay
conditions.

| Enzyme | Type / source | Proofreading | Fidelity (errors/base/doubling) | Product ends | Working temp. | Typical applications |
| --- | --- | --- | --- | --- | --- | --- |
| **Taq** | DNA polymerase, *Thermus aquaticus* (family A) | No (has 5'→3' exonuclease instead) | ~1.5 × 10⁻⁴ | 3'-A overhang | Extension 72 °C | Routine PCR, colony screening, TA cloning (the A-overhang fits T-vector overhangs, e.g. pGEM-T Easy), TaqMan qPCR via its 5' nuclease activity. |
| **Pfu** | DNA polymerase, *Pyrococcus furiosus* (family B) | Yes | ~5.1 × 10⁻⁶ | Blunt | Extension 72-75 °C | High-fidelity cloning and site-directed mutagenesis; slower than modern fusion enzymes (~2 min/kb). |
| **Phusion** | Engineered fusion: *Pyrococcus*-like polymerase + Sso7d DNA-binding domain | Yes | ~3.9 × 10⁻⁶ (~50× Taq) | Blunt | Extension 72 °C, denature 98 °C | Fast high-fidelity PCR, GC-rich and long templates, NGS library prep. Needs higher primer annealing temperatures than Taq. |
| **Q5** | Engineered fusion polymerase + Sso7d domain (NEB) | Yes | ~5.3 × 10⁻⁷ (~280× Taq, highest in the comparison) | Blunt | Extension 72 °C, denature 98 °C | Sequence-critical cloning, mutagenesis, NGS; long amplicons (up to ~20 kb plasmid, ~10 kb genomic). |
| **KOD** | DNA polymerase, *Thermococcus kodakaraensis* KOD1 (family B) | Yes | ~1.2 × 10⁻⁵ | Blunt | Extension 68-72 °C | Very fast elongation (~100-130 nt/s, several times Pfu) with proofreading; long and GC-rich PCR. |
| **Deep Vent** | DNA polymerase, *Pyrococcus* strain GB-D (family B) | Yes | ~4.0 × 10⁻⁶ | Mostly blunt | Extension 72-75 °C | High-fidelity PCR with extreme thermostability; removing its proofreading raises the error rate ~125-fold, showing what the exonuclease contributes. |
| **Klenow fragment** | *E. coli* DNA polymerase I without its 5'→3' exonuclease domain | Yes (3'→5') | Moderate; not used for PCR | Fills in to blunt | 37 °C (not thermostable) | Fill-in of sticky ends to blunt ends, second-strand synthesis, DNA labelling, Sanger sequencing (historically). |
| **M-MLV reverse transcriptase** | RNA-dependent DNA polymerase, Moloney murine leukaemia virus | No | ~10⁻⁵ (no proofreading) | cDNA, ends vary | 37-42 °C (engineered versions up to ~50-55 °C) | First step of RT-PCR and RT-qPCR: converts RNA to cDNA. Engineered RNase H-minus versions give longer cDNA (up to ~7-10 kb). |
| **T7 RNA polymerase** | DNA-dependent RNA polymerase, bacteriophage T7 | No | ~10⁻⁴-10⁻⁵ per base, diluted over many transcripts | RNA transcript | 37 °C | In vitro transcription from a T7 promoter: mRNA production, riboprobes, CRISPR guide RNA. Extremely promoter-specific and processive. |
| **SP6 RNA polymerase** | DNA-dependent RNA polymerase, bacteriophage SP6 | No | Similar to T7 | RNA transcript | 37 °C | In vitro transcription from an SP6 promoter; often paired with T7 on opposite sides of a cloning site (e.g. pGEM-T Easy) to transcribe either strand. |

## Choosing a polymerase

- **Screening or TA cloning:** Taq — cheap, robust, and its A-overhang is a
  feature, not a bug, with T-vectors.
- **Cloning where the sequence must be exact:** a proofreading fusion enzyme
  (Q5 or Phusion); blunt ends need a blunt vector or added restriction sites
  via the primers.
- **Long or GC-rich templates:** Phusion, Q5 or KOD, with 98 °C denaturation
  and short extension times (15-30 s/kb).
- **RNA as starting material:** reverse transcriptase first (M-MLV type),
  then PCR — or a one-step RT-qPCR mix.
- **Making RNA:** T7 (or SP6) RNA polymerase on a template carrying the
  matching promoter; no thermocycling, just one incubation at 37 °C.
- **Repairing ends:** Klenow fragment fills in 5' overhangs to blunt ends
  before blunt-end ligation.

## Sources

- [Potapov & Ong 2017, polymerase error rates by single-molecule sequencing](https://pmc.ncbi.nlm.nih.gov/articles/PMC5218489/)
- [Fidelity in DNA/RNA amplification: polymerase choice](https://www.zeygene.com/articles/fidelity-in-dna-rna-amplification/)
- [Reverse transcriptases: from discovery and applications to xenobiology](https://chemistry-europe.onlinelibrary.wiley.com/doi/10.1002/cbic.202200521)

*Educational reference. Fidelity, speed and amplicon limits depend on the
commercial formulation (hot-start, buffer, enhancers) — check the datasheet
of your enzyme before experimental use.*
