Common workflows are described here.

## Data Handling

### `brefito download-data`

Downloads the files specified in a sample

```
Inputs: data.csv
Outputs: references, illumina-reads, and one directory per long-read type
         (nanopore-reads, nanopore-sup-reads, pacbio-hifi-reads, ...)
Options: --config data_csv=<path> (Default is data.csv)
         --resources connections=<int>
```

The `connections` resource controls how many simultaneous download jobs will be used. By default it is 1. Be careful to not make it too high and overload your system!

### `brefito merge-reads`

Merges the raw reads corresponding to each sample into one file per type of read.

```
Inputs: data.csv
Outputs: merged-reads
Options: <same options as download-data>
         --config breseq_options="<breseq_options>"
```

### `brefito merge-trimmed-reads`

Merges the trimmed reads corresponding to each sample into one file per type of read.

```
Inputs: data.csv
Outputs: merged-reads-trimmed
Options: <same options as download-data>
         --config breseq_options="<breseq_options>"
```

## Predicting Mutations by Mapping Reads to a Reference

### `brefito predict-mutations-breseq`

Runs `breseq` using the reference files and trimmed read files.

```
Inputs: data.csv
Outputs: breseq-references/data, breseq-references/html, breseq-references/gd 
Options: <same options as download-data>
         --config BRESEQ_OPTIONS="<breseq_options>"
            Options that get passed to breseq
         --config BRESEQ_THREADS=<int>
            Override the default number of threads for each breseq job.
```

### `brefito predict-mutations-minimap2-breseq`

Aligns long reads to the reference with minimap2, using the preset for their [long-read type](Overview#long-read-types), and then runs `breseq` on those alignments. For PacBio CLR reads this usually maps reads better than letting `breseq` align them itself in `predict-mutations-breseq`.

```
Inputs: data.csv
Outputs: minimap2-breseq-references/data, minimap2-breseq-references/html, minimap2-breseq-references/gd
Options: <same options as predict-mutations-breseq>
         --config NO_DEFAULT_BRESEQ_OPTIONS=<bool>
            Don't pass the default options to breseq. These are
            "-x --require-match-fraction 0.0" for nanopore and
            nanopore-fast reads and "--require-match-fraction 0.0"
            for nanopore-hac, nanopore-sup and PacBio reads.
```

### `brefito tabulate-ssrs-breseq`

Runs `breseq` using the reference files and trimmed read files. Then runs `breseq CL-TABULATE` on the aligned reads to create a CSV file that counts how many reads have different numbers of bases in each mononucleotide repeat with at least a certain minimum length in the reference file.

```
Inputs: data.csv
Outputs: breseq-references/ssrs
Options: <same options as download-data>
         --config ssr_minimum_length=<int>
            Minimum length (--minimum-length) parameter passed to `breseq CL-TABULATE`
         --config ssr_strict_mode=<bool>
            Pass the `--strict` parameter to `breseq CL-TABULATE`.
```

### `brefito compare-mutations-breseq`

Runs `predict-mutations-breseq` and then generates HTML compare tables to summarize similarities and differences between samples. Different compare table files are created for each set of samples that were compared against different reference sequences.

```
Inputs: data.csv
Outputs: breseq-references/compare[_#].html, breseq-references/html, breseq-references/gd 
Options: <same options as predict-mutations-breseq>
```

### `brefito coverage-plots-breseq`

Runs `breseq BAM2COV` to create coverage plots tiling the reference genome.

```
inputs: breseq-references/data
Outputs: breseq-references/cov
Options: <same options as predict-mutations-breseq>
```

### `brefito mutate-genomes-gdtools`

Uses `gdtools` from _breseq_ to apply the GenomeDiff files in `genome_diff` to generate updated reference genomes that include those mutations. One GenomeDiff file is expected per sample with the `*.gd` file ending. These could be copied from a `breseq-*/gd` directory and then manually edited to curate the mutations they describe.

Note: Currently, this only works for the reference file in gff3 format. It will fail if you provide it with a gbk or fasta format reference file.

```
Inputs: data.csv, genome-diffs/*.gd
Outputs: mutants
Options: --config OUTPUT_FORMAT=<string>
         Choose between FASTA, GBK, or GFF3
```

You can use `predict-mutations-breseq-mutants` after this command to re-run _breseq_ using the input reads against the hypothesized mutant genome sequences. If their lists of mutations are correct and complete the output should now show no mutations predicted.

## Evaluating Assemblies

### `brefito align-reads`

Generates files that can be loaded in IGV to view sequences (FASTA/FAI), reads (BAM/BAI) and annotations (GFF). Runs minimap2 for long reads, with the preset for their [long-read type](Overview#long-read-types), and bowtie2 for Illumina reads to map them to the provided reference. Long-read BAM files are named after the read type, e.g. `nanopore_reads.<reads>.bam`, `nanopore_sup_reads.<reads>.bam` or `pacbio_hifi_reads.<reads>.bam`.

```
Inputs: data.csv
Outputs: aligned-reads-references/data
Options: <same options as download-data>
```

### `brefito check-soft-clipping`

Analyzes and plots soft-clipped reads after mapping.

```
Inputs: aligned-reads-references/data
Outputs: aligned-reads-references/soft-clipping
Options: <same options as download-data>
```

### `brefito annotate-genomes`

Combines annotations of genes from `prokka` with annotations of IS elements from `isescan` into a final Genbank file for each sample.

```
Inputs: data.csv, references
Outputs: annotated-references
Options: <same options as download-data>
```
### `brefito generate-phylogenetic-trees`

Uses `gdtools PHYLOGENY` command to generate phylogenetic trees for samples based on the mutations called by `breseq`. Note that this workflow will throw an error if more than one reference file is specified, or if no reference is specified. Trees only make sense if mutations in samples have been called against the same reference.

```
Inputs: data.csv, references
Outputs: breseq-references/trees
```

## Assembling genomes

These workflows assemble the long reads of each sample into `assemblies/<sample>.fasta`. They use the reads after trimming and filtering, which are controlled by these options:

```
Options: --config NANOPORE_TRIMMING=<none|porechop|porechop-ABI>
            Trim adapters from nanopore reads (default: none). PacBio reads are never trimmed.
         --config NANOPORE_FILTERING=<bool>
            Filter long reads with filtlong (default: true). Applies to every long-read type.
         --config FILTLONG_OPTIONS="<options>"
            Options passed to filtlong (default: "--min_length 1000 --keep_percent 90",
            or "--min_length 1000" for pacbio-hifi reads). Can be set per sample in data.csv.
```

### `brefito assemble-flye`

Assembles each sample's long reads with flye. flye is told the [long-read type](Overview#long-read-types) of the reads: `--nano-raw`, `--nano-hq`, `--pacbio-raw` or `--pacbio-hifi`.

```
Inputs: data.csv
Outputs: assemblies/{sample}.fasta, assemblies/{sample}.gfa (assembly graph)
Options: --config FLYE_OPTIONS="<options>"
            Replaces the default flye options, so it must include the read-type option,
            e.g. FLYE_OPTIONS="--meta --nano-hq". Can be set per sample in data.csv.
```

### `brefito autocycler-assemble`

Use autocycler to generate a consensus assembly for each sample with long reads. Each sample's reads are subsampled into 4 read sets, and each set is assembled with canu, flye, miniasm, NECAT, metaMDBG and raven. autocycler is told the [long-read type](Overview#long-read-types) of the reads. NECAT is used only for nanopore reads, and metaMDBG only for `nanopore-hac`, `nanopore-sup` and `pacbio-hifi` reads.

```
Inputs: data.csv
Outputs: assemblies/{sample}.fasta
Options: --config genome_size=<int>
         Required. Estimated genome size in bp (eg: 4600000). Can also be set
         per sample with a '<sample>,genome_size,<int>' row in data.csv.
```

autocycler and all of the assemblers it runs are installed automatically in a conda environment the first time the workflow runs. You don't need to install them yourself.

## Polishing assemblies

These workflows correct errors in the assemblies in `assemblies/` (`*.fasta`), using the reads of the sample with the same name. Every assembly in `assemblies/` is polished, so each one needs a sample with the right kind of reads. Move assemblies you don't want polished out of the directory first. Each run polishes every assembly once and keeps the earlier versions:

- Before the first polishing run, the starting assembly is saved as `assemblies/<sample>.fasta.1.original`.
- Each run writes its result to the next numbered file, named after the tool, e.g. `assemblies/<sample>.fasta.2.medaka`, then `assemblies/<sample>.fasta.3.polypolish`.
- `assemblies/<sample>.fasta` is replaced by the newest version, so you can run polishing workflows one after another, or run the same one again.

### `brefito polish-medaka`

Polishes with the sample's long reads using medaka. Works only with nanopore reads (`nanopore`, `nanopore-fast`, `nanopore-hac` or `nanopore-sup`), and stops with an error if any sample has PacBio reads. Uses the filtered long reads, so the trimming and filtering options under [Assembling genomes](#assembling-genomes) apply.

```
Inputs: data.csv, assemblies/*.fasta
Outputs: assemblies/{sample}.fasta (polished), assemblies/{sample}.fasta.<n>.medaka
Options: --config MEDAKA_MODEL=<model>
            medaka model to use. The default depends on the read type: r941_min_sup_g507
            for nanopore and nanopore-fast reads, r1041_e82_400bps_hac_v4.3.0 for
            nanopore-hac reads, r1041_e82_400bps_sup_v4.3.0 for nanopore-sup reads. Set it
            to match the flow cell and basecaller model of your reads. Can be set per
            sample in data.csv.
```

### `brefito polish-polypolish`

Polishes with the sample's paired-end Illumina reads using polypolish, after aligning them with bwa.

```
Inputs: data.csv, assemblies/*.fasta
Outputs: assemblies/{sample}.fasta (polished), assemblies/{sample}.fasta.<n>.polypolish
Options: <same options as download-data>
```

### `brefito polish-breseq`

Polishes with the sample's Illumina reads (paired-end or single-end) by running `breseq` against the assembly and then applying the differences it predicts with `gdtools APPLY`. The `breseq` output for each sample is kept in `breseq-polish/html/<sample>` so you can review the corrections.

```
Inputs: data.csv, assemblies/*.fasta
Outputs: assemblies/{sample}.fasta (polished), assemblies/{sample}.fasta.<n>.breseq,
         breseq-polish/html, breseq-polish/gd
Options: --config BRESEQ_OPTIONS="<breseq_options>"
         --config BRESEQ_THREADS=<int>
```



