# Restriction enzymes (knipenzymen)

Type II restriction endonucleases scan double-stranded DNA for a short,
usually palindromic recognition sequence and cut both strands at a defined
position inside it. They need Mg2+ as cofactor. Offset cuts leave sticky
(cohesive) ends with a single-stranded overhang; cuts at the same position
on both strands leave blunt ends.

In the recognition sites below, `^` marks the cut on the top strand.

| Enzyme | Source organism | Recognition site (5'→3') | Ends | Incubation | Methylation sensitivity | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| **EcoRI** | *Escherichia coli* RY13 | G^AATTC | 5' overhang AATT | 37 °C | Not sensitive to dam/dcm | The classic cloning enzyme; single-enzyme cloning inserts in both orientations. Star activity possible in wrong buffers. |
| **BamHI** | *Bacillus amyloliquefaciens* H | G^GATCC | 5' overhang GATC | 37 °C | Blocked by overlapping dam methylation | GATC overhang is compatible with BglII and Sau3AI ends. Site sits inside the tetracycline gene of pBR322. |
| **HindIII** | *Haemophilus influenzae* Rd | A^AGCTT | 5' overhang AGCT | 37 °C | Not sensitive to dam/dcm/CpG | Buffer choice matters more than for most enzymes; needs 80 °C for heat inactivation, not 65 °C. |
| **XhoI** | *Xanthomonas holcicola* | C^TCGAG | 5' overhang TCGA | 37 °C | Sensitive to overlapping CpG methylation | TCGA overhang is compatible with SalI ends (ligation destroys both sites). Common at the end of expression-vector MCSs, before a His tag. |
| **XbaI** | *Xanthomonas badrii* | T^CTAGA | 5' overhang CTAG | 37 °C | Blocked by dam methylation | CTAG overhang is compatible with SpeI and NheI ends (BioBrick-style assembly). Use dam- DNA or a dam-insensitive isoschizomer if cutting fails. |
| **NdeI** | *Neisseria denitrificans* | CA^TATG | 5' overhang TA (2 nt) | 37 °C | Not sensitive | The site contains an ATG start codon, so it is the classic choice to place a gene exactly at the start of translation in pET vectors. Short 2-nt overhang ligates less efficiently. |
| **PstI** | *Providencia stuartii* | CTGCA^G | 3' overhang TGCA | 37 °C | Check datasheet for overlapping methylation | One of the few common 3'-overhang enzymes. Site sits inside the ampicillin gene of pBR322 (insertional inactivation). |
| **KpnI** | *Klebsiella pneumoniae* | GGTAC^C | 3' overhang GTAC | 37 °C | Check datasheet for overlapping methylation | 3'-overhang enzyme; its isoschizomer Acc65I cuts the same site leaving a 5' overhang instead. |
| **NotI** | *Nocardia otitidis-caviarum* | GC^GGCCGC | 5' overhang GGCC | 37 °C | Blocked by CpG methylation | 8-base recognition site, so it cuts rarely — ideal for excising large inserts and for genomic mapping. |
| **SmaI** | *Serratia marcescens* | CCC^GGG | Blunt | 25 °C | Blocked by CpG methylation | Blunt ends ligate to any blunt end, but with lower efficiency and no directionality. Its isoschizomer XmaI cuts the same site leaving a 5' CCGG overhang. Note the 25 °C incubation. |

## Reading the table

- **Sticky vs blunt:** sticky ends anneal before ligation, so they clone
  more efficiently and, with two different enzymes, directionally. Blunt
  ends (SmaI) accept any blunt partner but in both orientations.
- **Compatible overhangs:** ends ligate when overhangs match, even if the
  recognition sites differ — BamHI/BglII (GATC), XhoI/SalI (TCGA) and
  XbaI/SpeI/NheI (CTAG) are the classic pairs. The hybrid site is usually
  not cut again by either enzyme.
- **Methylation:** DNA from dam+ *E. coli* strains (most cloning strains)
  carries dam (GATC) and dcm (CCWGG) methylation. XbaI and overlapping
  BamHI sites can be blocked; use a dam- strain or PCR product if a digest
  unexpectedly fails.
- **Star activity:** in wrong buffers, high glycerol or long incubations,
  some enzymes (EcoRI, BamHI, HindIII) cut near-cognate sites. HF versions
  and the recommended buffer minimise this.

## Sources

- [NEB enzyme data, summarised per enzyme](https://xook.uk/reference)
- [Restriction enzyme recognition sites and cut table](https://seqbench.com/restriction-enzymes)
- [Restriction digest planner with source organisms and methylation notes](https://nrtechstudio.com/tools/restriction-digest/)

*Educational reference. Buffer, heat-inactivation and methylation details
differ between suppliers and HF/non-HF versions — always check the
datasheet of your enzyme lot before experimental use.*
