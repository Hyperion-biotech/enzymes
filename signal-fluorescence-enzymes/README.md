# Signal / fluorescence enzymes

How does a qPCR machine "see" DNA being made? Almost never through a
fluorescent enzyme: the signal comes from **synthetic fluorophores** —
either free dyes that light up when they bind double-stranded DNA, or
reporter dyes attached to a sequence-specific probe, paired with a
quencher that keeps them dark until the probe is cleaved by Taq
polymerase's 5'→3' exonuclease activity (the TaqMan principle). True
fluorescent proteins and light-producing enzymes exist too, but they are
reporter genes for cells, not qPCR reagents; they are included at the end
for completeness.

Excitation/emission values are maxima in nm and vary slightly by supplier
and buffer.

## DNA-binding dyes (signal without a probe)

| Name | Type | Excitation / emission | Function in qPCR | Link |
| --- | --- | --- | --- | --- |
| **SYBR Green I** | dsDNA-binding dye | ~497 / ~520 | Binds the minor groove of any dsDNA; fluorescence rises up to ~1000-fold on binding, so signal tracks total product. Cheap and simple, but not sequence-specific: primer-dimers also light up, so a melt curve is mandatory. Singleplex only. | [Sigma-Aldrich detection methods](https://www.sigmaaldrich.com/FR/en/technical-documents/technical-article/genomics/qpcr/quantitative-pcr-and-digital-pcr-detection-methods) |
| **EvaGreen** | Saturating dsDNA-binding dye | ~500 / ~530 | "Release-on-demand" dye that can be used at saturating concentrations with little PCR inhibition; the standard choice for high-resolution melting (HRM) SNP and methylation screening. | [SYBR vs TaqMan chemistry](https://unicornlifescience.com/sybr-green-vs-taqman-detection-chemistry/) |

## Reporter fluorophores (probe labels, one colour per target)

In a hydrolysis (TaqMan-style) probe the reporter sits at the 5' end and a
quencher at the 3' end. While the probe is intact, FRET keeps the reporter
dark; during extension Taq cleaves the bound probe and the freed reporter
fluoresces in proportion to target accumulation. Different colours allow
multiplexing several targets in one well.

| Name | Excitation / emission | Function in qPCR | Link |
| --- | --- | --- | --- |
| **FAM** (6-carboxyfluorescein) | ~494 / ~518 | The default first channel (green); brightest, most sensitive reporter, used for the main target. | [Eurogentec dyes & quenchers](https://www.eurogentec.com/en/probes) |
| **HEX** (hexachlorofluorescein) | ~535 / ~556 | Yellow-green second channel, classic multiplex partner for FAM (e.g. internal control). | [Eurogentec dyes & quenchers](https://www.eurogentec.com/en/probes) |
| **VIC** | ~538 / ~554 | Thermo's yellow-green dye, spectrally almost identical to HEX; used as second channel on Applied Biosystems instruments. Do not combine HEX and VIC in one assay. | [IDT freedom dyes](https://sg.idtdna.com/pages/products/custom-dna-rna/oligo-modifications/fluorophores/freedom-dyes) |
| **Cy3** | ~550 / ~570 | Orange reporter, third channel; also common in microarrays and FISH. | [IDT freedom dyes](https://sg.idtdna.com/pages/products/custom-dna-rna/oligo-modifications/fluorophores/freedom-dyes) |
| **TAMRA** | ~559 / ~583 | Older rhodamine reporter; historically also used as a fluorescent quencher for FAM probes, now mostly replaced by dark quenchers. | [IDT freedom dyes](https://sg.idtdna.com/pages/products/custom-dna-rna/oligo-modifications/fluorophores/freedom-dyes) |
| **ROX** | ~575 / ~602 | Red reporter — and, on many instruments, the passive reference dye added to every well to normalise pipetting and optical variation. Check whether your cycler reserves the ROX channel before using it as a reporter. | [Eurogentec dyes & quenchers](https://www.eurogentec.com/en/probes) |
| **Texas Red** | ~597 / ~616 | Red reporter for third/fourth channel multiplexing; spectrally close to ROX, so usually one of the two. | [Eurogentec dyes & quenchers](https://www.eurogentec.com/en/probes) |
| **Cy5** | ~649 / ~670 | Far-red reporter, last channel on most cyclers; low background because few biological molecules fluoresce there. Classic fourth target in 4-plex assays (FAM/HEX/Texas Red/Cy5). | [IDT freedom dyes](https://sg.idtdna.com/pages/products/custom-dna-rna/oligo-modifications/fluorophores/freedom-dyes) |

## Quenchers (the "off" switch)

| Name | Absorption range | Function in qPCR | Link |
| --- | --- | --- | --- |
| **BHQ-1** (Black Hole Quencher 1) | ~480-580 | Dark (non-fluorescent) quencher for green/yellow reporters such as FAM, HEX and VIC; absorbs the reporter emission without emitting its own signal, giving lower background than TAMRA. | [Biolegio fluorophore & quencher guide](https://Biolegio.com/knowledge/fluorophores-and-quenchers) |
| **BHQ-2** | ~560-670 | Dark quencher for orange/red/far-red reporters: TAMRA, ROX, Texas Red and Cy5. | [Biolegio fluorophore & quencher guide](https://Biolegio.com/knowledge/fluorophores-and-quenchers) |
| **MGB** (Minor Groove Binder) | quencher + DNA binder | A small molecule at the probe's 3' end that folds into the DNA minor groove, raising probe Tm so probes can be much shorter (12-15 bases). Ideal for AT-rich targets and SNP genotyping where a normal probe would be too weak or too long. | [Eurogentec MGB probes](https://www.eurogentec.com/en/probes) |

## Fluorescent proteins and light-producing enzymes (reporters, not qPCR dyes)

These are genetically encoded: cells make them after transfection or
transduction. They report gene expression in living cells, but they are
not added to a qPCR mix.

| Name | Excitation / emission | Function | Link |
| --- | --- | --- | --- |
| **EGFP** (enhanced green fluorescent protein) | 488 / 507 | Engineered jellyfish (*Aequorea victoria*) protein; the standard green reporter/fusion tag in cell biology (see also pEGFP-N1 in the [plasmids atlas](https://github.com/Hyperion-biotech/plasmids)). | [Fluorescent protein properties table](https://pmc.ncbi.nlm.nih.gov/articles/PMC9674635/table/Tab1/) |
| **mCherry** | 587 / 610 | Monomeric red fluorescent protein derived from *Discosoma* DsRed; pairs with EGFP for two-colour imaging because their spectra are well separated. | [Fluorescent protein properties table](https://pmc.ncbi.nlm.nih.gov/articles/PMC9674635/table/Tab1/) |
| **Firefly luciferase** | no excitation; emits ~560 | Enzyme that oxidises D-luciferin and produces light (bioluminescence) without any excitation light, so background is near zero. Reporter for promoter activity and cell viability; sensitivity far exceeds fluorescence, but it needs substrate addition and a luminometer, so it is an endpoint assay, not real-time qPCR. | [Reporter mRNAs and luciferases](https://www.pmrnamed.ca/services-4) |

## Designing a multiplex panel

1. Assign the most important/lowest-copy target to **FAM** (brightest,
   least background).
2. Add **HEX or VIC** (not both) for the second target or internal control.
3. Add **Texas Red or ROX** third — unless ROX is your passive reference.
4. Add **Cy5** fourth for the far-red channel.
5. Pair each reporter with a quencher whose absorption covers its
   emission: BHQ-1 for FAM/HEX/VIC, BHQ-2 for TAMRA/ROX/Texas Red/Cy5.
6. Calibrate the cycler with pure dye standards so spectral overlap
   (bleed-through) between channels is corrected.

*Educational reference. Exact spectra, channel assignments and ROX
reference use depend on the instrument and master mix — check the cycler
manual and dye datasheets before designing an assay.*
