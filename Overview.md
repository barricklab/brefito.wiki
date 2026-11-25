_brefito_ is a wrapper to make running several related Snakemake pipelines easier!

## Usage

```
usage: brefito <workflow> [sample1 sample2, ...]
```

If you run _brefito_ with no options or the `--help` option, it will display all of the valid `<workflows>` options. Additional information on how to use specific workflows is in later sections of the manual.

Providing any `sample` parameters will restrict running the workflow to just those samples.

_brefito_ has several options that are pass-throughs to Snakemake.

```
  --config NAME=VALUE
  --resources NAME=VALUE
  --rerun-incomplete
  --unlock
  --keep-going
  --dry-run
  --notemp
```

These can allow you to globally change certain resources or configuration variables specific to certain workflow. They can also allow you to resume and control execution after failed/interrupted runs. They are explained in the [Snakemake documentation](https://snakemake.readthedocs.io).

## Specifying Input Data Using a CSV file

Each line in the input file specifies a sample and a reference or read file or program option associated with that sample.

By default _brefito_ looks for and uses the file `data.csv` in the current directory, but you can ask it to use a different CSV settings file by adding `-d <file>` (or `--data <file>`) to your command.

Here's an example of a `data.csv` file:
```
sample,type,setting
Ara-1_50000gen_11331,reference,https://raw.githubusercontent.com/barricklab/LTEE/7da91974eafac0c5a8f903ae57275795d4395af2/reference/REL606.gbk
Ara-1_50000gen_11331,illumina-R1,ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR259/007/SRR2591047/SRR2591047_1.fastq.gz
Ara-1_50000gen_11331,illumina-R2,ftp://ftp.sra.ebi.ac.uk/vol1/fastq/SRR259/007/SRR2591047/SRR2591047_2.fastq.gz
```

Now, let's dig in on what goes in each column.

### Sample

This is just the name of the sample associated with the specified input files and/or options. You will typically have multiple lines for each sample to specify all of its settings.

A sample name containing `*`, `?` or `[...]` is a wildcard pattern (shell-style, not a regular expression). The row then applies to every sample matching the pattern that is named exactly somewhere in the file, on lines before or after it. For example, `*` applies a row to all samples and `REL*` to every sample whose name starts with `REL`. _brefito_ warns you about a pattern that matches no samples.

### Type

The value in the `type` column tells _brefito_ how to interpret the `setting` column.

Valid values for `type` are:

| Type  | Description |
| ------------- | ------------- |
| `reference` | Location of reference sequence file. |
| `illumina` or `illumina-SE`  | Location of a file with single-end (unpaired) Illumina reads.   |
| `illumina-R1` or `illumina-R2`  | Location of a file with read 1 or read 2, respectively, for a set of paired-end Illumina reads. You must have both an R1 and R2 entry for a sample, if using these types. |
| `illumina-paired` or `illumina-PE`  |  Locations of two files with read 1 and read 2, respectively. You must use `{1\|2}` in the filename where the file with read 1 has "1" and the file with read 2 has "2" where this occurs unless downloading an SRA run using sra-tools. |
| `nanopore-sup`  | Location of a file with Oxford Nanopore reads basecalled with a Dorado super-accuracy (sup) model: R10.4.1 flow cells, Q20+, under about 5% error. |
| `nanopore-hac`  | Location of a file with Oxford Nanopore reads basecalled with a Dorado high-accuracy (hac) model on R10.4.1 flow cells. `nanopore-hq` means the same thing. |
| `nanopore-fast`  | Location of a file with noisier Oxford Nanopore reads: basecalled with a Dorado (or Guppy) fast model, or older reads such as those from R9.4.1 flow cells. `nanopore-raw` means the same thing. |
| `nanopore`  | Location of a file with Oxford Nanopore reads of unstated accuracy. Treated like `nanopore-fast`. |
| `pacbio-hifi`  | Location of a file with PacBio HiFi (CCS) reads. |
| `pacbio-clr`  | Location of a file with PacBio continuous long reads (CLR) from RS II or Sequel instruments. |
| `pacbio`  | Location of a file with PacBio reads of unstated kind. Treated like `pacbio-clr`. |
| _any option name_ | Sets that workflow option for this sample, for example `BRESEQ_OPTIONS`. See [Per-sample options](#per-sample-options) below. |

### Long-read types

Choose the most specific long-read type that describes your reads. Assemblers and aligners need to be told what kind of long reads they have, and _brefito_ passes each tool the right option for the type you give. If you use plain `nanopore` or `pacbio`, _brefito_ assumes the noisier kind of read. Those settings still work on accurate reads, if not as well, but settings meant for accurate reads can give poor results on noisy ones. So if you have modern R10.4.1 data, label it `nanopore-hac` or `nanopore-sup`, after the Dorado basecaller model (hac or sup) that called the reads.

The nanopore types follow Dorado's names for its basecaller models: fast, hac and sup. The older names `nanopore-raw` (for `nanopore-fast`) and `nanopore-hq` (for `nanopore-hac`) still work in `data.csv` and mean exactly the same as the new names. So does `ont` in place of `nanopore` in any of these names: `ont`, `ont-fast`, `ont-hac`, `ont-sup`, `ont-raw` and `ont-hq`. Reads given another name are stored and processed under the `nanopore-` name, e.g. in `nanopore-hac-reads/`.

A sample can have long reads of only one type. If you sequenced the same strain on two platforms or flow cell types, give each set of reads its own sample name.

| | `nanopore`, `nanopore-fast` | `nanopore-hac` | `nanopore-sup` | `pacbio`, `pacbio-clr` | `pacbio-hifi` |
|---|---|---|---|---|---|
| minimap2 preset (`align-reads`, `predict-mutations-minimap2-breseq`) | `map-ont` | `lr:hq` | `lr:hq` | `map-pb` | `map-hifi` |
| flye (`assemble-flye`, `trycycler-assemble`) | `--nano-raw` | `--nano-hq` | `--nano-hq` | `--pacbio-raw` | `--pacbio-hifi` |
| canu | `-nanopore` | `-nanopore` | `-nanopore` | `-pacbio` | `-pacbio-hifi` |
| `autocycler-assemble` read type | `ont_r9` | `ont_r10` | `ont_r10` | `pacbio_clr` | `pacbio_hifi` |
| metaMDBG used by `autocycler-assemble` | no | yes | yes | no | yes |
| NECAT used by `autocycler-assemble`, `trycycler-assemble` | yes | yes | yes | no | no |
| Adapter trimming with porechop (`NANOPORE_TRIMMING`) | yes | yes | yes | no | no |
| breseq `-x` (nanopore mode) | yes | no | no | no | no |
| Default medaka model (`polish-medaka`) | `r941_min_sup_g507` | `r1041_e82_400bps_hac_v4.3.0` | `r1041_e82_400bps_sup_v4.3.0` | not allowed | not allowed |

`polish-medaka` only works with nanopore reads. Use Illumina reads to polish assemblies of PacBio samples (`polish-polypolish` or `polish-breseq`). If the default medaka model doesn't match the flow cell and basecaller model of your reads, set `MEDAKA_MODEL`, either for a sample in `data.csv` or for all samples with `--config MEDAKA_MODEL=<model>`. For example, R9.4.1 reads basecalled with a sup model are accurate enough for `nanopore-sup` but need an R9.4.1 model. Run `medaka tools list_models` in the medaka environment to see the choices.

Each long-read type is kept in its own directories, named after the type: `nanopore-sup-reads/`, `nanopore-sup-reads-trimmed/`, `nanopore-sup-reads-filtered/`, and so on. Changing the type of an existing sample's reads therefore reruns the steps that use them.

### Settings

File locations settings are treated in different ways depending on their prefixes:

| Prefix/Path  | Second Header |
| ------------- | ------------- |
| `http://<url>`  | Downloaded using wget   |
| `https://<url>`  | Downloaded using wget   |
| `sra://SRRXXXXXX` | Downloaded from the NCBI SRA using sra-tools. An accession number to a **run** must be provided: `SRR…` (NCBI SRA), `ERR…` (ENA) or `DRR…` (DDBJ), since the SRA serves all three. Ex: SRR2588645 | 
| `ncbi-genome://GCAXXXXXX` | Downloaded from NCBI GenBank using ncbi-datasets-cli. An accession number to a *genome* database record must be provided. Ex: GCA_004006375.1 | 
| `ncbi-nt://XXXXXXXXX` | Downloaded from NCBI GenBank using esearch. An accession number to a *nucleotide* database record must be provided.  Ex: CP050855.1 | 
| `ftp://<url>`  | Downloaded using wget. Can only be used when anonymous login allowed.  |
| `lftp@<bookmark>://<path>` | Downloaded using lftp. This option can be used to download files from a private server if you set up a bookmark that has access. |
| `rclone@<bookmark>://<path>` | Downloaded using rclone. This option can be used to download files from a private server if you set up a bookmark that has access. |
| `relative/path`  | Local symlink created to file |
| `/absolute/path` | Local symlink created to file |

See the `examples` directory of the repository for `data.csv` files you can use for testing and as templates.

For the common use case in which you already have all of the input files downloaded to your machine, you can put them in an `input` directory with your main `run` directory and then specify the relative paths as `input/reference.gbff`, `input/sample1.fastq.gz` etc. in the `data.csv` file located in your `run` directory.

### File names and types

**Read files** must be in gzipped FASTQ format and have filenames of the form `*.fastq.gz`. 

**Reference files** can be in FASTA (`*.fasta`, `*.fna`, `*.fa` filenames), GenBank (`*.genbank`, `*.gbk`, `*.gb` filenames), or GFF3 (`*.gff`, `*.gff3` filenames) format. Workflows that require FASTA files will generally automatically convert from the other formats.

### Per-sample options

Any option you could give with `--config NAME=VALUE` can also be set for individual samples in `data.csv`. Put the option name in the `type` column (upper or lower case) and its value in the `setting` column:

```
sample,type,setting
*,BRESEQ_OPTIONS,--brief-html-output
REL1166A,BRESEQ_OPTIONS,--polymorphism-mode
REL*,BRESEQ_OPTIONS_ADD,--junction-only
REL1166A,NO_DEFAULT_BRESEQ_OPTIONS,
```

The value for each sample is worked out like this:

1. Start from the workflow's default.
2. A row for the option replaces the default. A row naming the sample exactly wins over a wildcard row like `*`. Among rows of the same kind, the later row wins.
3. Every matching row for `<NAME>_ADD` (here `BRESEQ_OPTIONS_ADD`) is added after that, in file order.
4. `--config NAME=VALUE` on the command line replaces all of the above for every sample. _brefito_ prints a warning listing the samples whose `data.csv` setting it overrode.
5. `--config-add NAME=VALUE` (the same as `--config NAME_ADD=VALUE`) puts the value in front of the result instead of replacing it.

For on/off options such as `NO_DEFAULT_BRESEQ_OPTIONS`, an empty setting means on, and `0`, `false`, `no` or `off` means off.

Some options must have the same value for every sample, because they choose which steps run or name output files. Examples are `NANOPORE_TRIMMING`, `NANOPORE_FILTERING`, `ILLUMINA_TRIMMING` and thread counts. _brefito_ accepts a per-sample `data.csv` value for these only if all samples it applies to agree, and stops with an error otherwise.

## Running without a data.csv file

If there is no `data.csv`, _brefito_ looks for input files in these directories of the current directory. Each file belongs to the sample named by its file name without the extension, so `nanopore-sup-reads/strain1.fastq.gz` and `references/strain1.gbk` both belong to sample `strain1`.

- `nanopore-reads/`, `nanopore-fast-reads/`, `nanopore-hac-reads/`, `nanopore-sup-reads/`, `pacbio-reads/`, `pacbio-clr-reads/`, `pacbio-hifi-reads/`: long reads (`*.fastq.gz`), with the type given by the directory name (see [Long-read types](#long-read-types)). Use the new type names here: _brefito_ stops with an error if it finds reads in a directory named for a synonym, such as `nanopore-hq-reads/` or `ont-sup-reads/`, and asks you to rename the directory.
- `illumina-reads/`: paired-end (`<sample>.R1.fastq.gz` and `<sample>.R2.fastq.gz`) or single-end (`<sample>.fastq.gz`) Illumina reads
- `assemblies/`: assemblies (`*.fasta`, `*.fna`, `*.fa`)
- `references/`: reference files (`*.fasta`, `*.fna`, `*.fa`, `*.genbank`, `*.gbk`, `*.gb`, `*.gff`, `*.gff3`)

## Using a different directory of reference sequences

Many workflows that operate, by default, on the reference sequences in the `references` directory can be used on a different directory of reference files. The main cases when this is useful is when re-running analyses on `assemblies` or `mutants` generated by other workflows to check them for accuracy.

In this case you can use the normal command with another dash and the desired directory of reference files appended. For example: `predict-mutations-breseq-assemblies` or `predict-mutations-breseq-mutants`, `coverage-plots-breseq-assemblies` or `coverage-plots-breseq-mutants`, `align-reads-assemblies`, `check-soft-clipping-assemblies`, etc.

These commands will also work on input directories other than `assemblies` or `mutants`, just replace the same part of the command with your input folder name.

For example, you can "chain" execution of `annotate-genomes-assemblies` and `predict-mutations-breseq-annotated-assemblies` to use annotated assemblies as the reference sequences for running _breseq_.
