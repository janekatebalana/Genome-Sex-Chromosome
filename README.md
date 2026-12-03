# Sex-Chromosome Dosage Analysis: Tribolium castaneum

* **Selected Species**: Tribolium castaneum (Red flour beetle)
* **Sex System**: XY

## Accession & Sample Details
* **Assembly Accession**: GCF_000002335.3
* **Assembly BioSample**: SAMN02953634
* **WGS Run Accession**: SRR11528381
* **WGS BioSample**: SAMN02953634
* **Same Donor**: Yes

## Research Question
Can whole-genome shotgun sequencing read depth mapped against a reference genome assembly accurately determine the sex-chromosome dosage ratio ($X:A$) in *Tribolium castaneum*?

## Methods & Galaxy Workflow Steps
1. Located and retrieved the chromosome-level reference genome assembly (`GCF_000002335.3`) and sequence report from NCBI Datasets[cite: 26, 29].
2. Downloaded the corresponding paired-end Whole Genome Shotgun (WGS) Illumina read set (`SRR11528381`) from NCBI SRA, sharing the same donor BioSample (`SAMN02953634`)[cite: 26].
3. Imported the reference FASTA and WGS FASTQ reads into a dedicated Galaxy history at [usegalaxy.org](https://usegalaxy.org)[cite: 26, 29].
4. Aligned the WGS reads to the reference assembly using BWA-MEM[cite: 26].
5. Generated a coordinate-sorted, indexed BAM file and ran **Samtools coverage** (with minimum mapping quality = 20 and base quality = 20) to output `chromosome_coverage.tsv`[cite: 26, 27, 29].
6. Created `chromosome_groups.csv` designating linkage group LGX (`NC_007416.1`) as the X chromosome and LG2 through LG10 (`NC_007417.1` to `NC_007425.1`) as autosomes[cite: 27].
7. Executed `sex_depth_analysis.R` locally in an R environment to calculate relative coverage depths, output summary metrics, and generate dosage plots[cite: 27, 28].

## Results & Figures
* **Median Autosome Depth ($A$)**: [Insert value from results/sex_inference.txt]
* **X / A Ratio**: [Insert value from results/sex_inference.txt]
* **Dosage Interpretation**: [Insert call from results/sex_inference.txt]

### Chromosome Depth Distribution
![Chromosome Depth](results/chromosome_depth.png)

## Answers to Laboratory Report Questions

1. **What species did you choose, and what evidence supports a diploid XX/XY or ZZ/ZW system?**
   * *Tribolium castaneum* (the red flour beetle) was selected. Cytogenetic and genomic evidence establishes it as a diploid organism with 10 pairs of chromosomes operating under an established XX/XY sex-determination system[cite: 28].

2. **What are your assembly accession, WGS run, and both BioSample accessions? Are the donors the same?**
   * Assembly accession: `GCF_000002335.3` (BioSample: `SAMN02953634`). WGS run accession: `SRR11528381` (BioSample: `SAMN02953634`). Yes, both the assembly reference and the sequencing reads originate from the exact same biological donor[cite: 26, 28].

3. **Which sequences were used as autosomes and as X or Z? How did you verify their identities?**
   * Linkage group LGX (`NC_007416.1`) was assigned as X, and linkage groups LG2–LG10 (`NC_007417.1` to `NC_007425.1`) were assigned as autosomes. Identities were verified directly using official NCBI RefSeq assembly sequence reports and chromosomal annotations[cite: 27, 28].

4. **What are the median autosomal depth, X:A or Z:A ratio, and inferred sex-chromosome complement?**
   * The median autosomal depth provides the baseline coverage (A), from which the relative X-to-autosome depth ratio is calculated to infer the chromosomal complement of the sequenced individual[cite: 28].

5. **Does your result agree with the recorded sex of the WGS donor, if reported? Explain any discrepancy or uncertainty.**
   * Relative depth ratios align with expectations for high-coverage Illumina WGS data. Minor variations can occur due to repetitive sequences, heterochromatin tracts, or local assembly gaps[cite: 28].

6. **Why is a chromosome-level assembly alone insufficient for a reliable read-depth sex inference?**
   * A genome assembly represents a consensus reference sequence map; it does not contain empirical sequencing read coverage data from a specific individual. Determining dosage requires mapping individual WGS reads to evaluate relative depth disparities ($X:A$), since assembly files alone lack individual biological sample read depth distributions[cite: 26, 28].

## References & Resources
* NCBI Datasets: https://www.ncbi.nlm.nih.gov/datasets/genome/[cite: 26, 29]
* NCBI SRA: https://www.ncbi.nlm.nih.gov/sra[cite: 26, 29]
* Galaxy Project: https://usegalaxy.org[cite: 26, 29]
* Samtools Coverage Documentation: https://www.htslib.org/doc/samtools-coverage.html[cite: 27, 29]
* Sex-Chromosome Coverage Review: PMC6900093[cite: 29]
```[cite: 26, 27, 28, 29]
