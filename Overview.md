_brefito_ is a wrapper to make running several related Snakemake pipelines easier!

## Usage

```
usage: brefito <workflow> [sample1 sample2, ...]
```

If you run _brefito_ with no options or the `--help` option, it will display all of the valid `<workflows>` options. Additional information on how to use specific workflows is in later sections of the manual.

Providing any `sample` parameters will restrict running the workflow to just those samples.

_brefito_ has several options that are pass-throughs to Snakemake.

```
  --config CONFIG
  --resources RESOURCES
  --rerun-incomplete
  --unlock
  --keep-going
  --dry-run
  --notemp
```

These can allow you to globally change certain resources or configuration variables specific to certain workflow. They can also allow you to resume and control execution after failed/interrupted runs. They are explained in the (Snakemake documentation)[https://snakemake.readthedocs.io/en/stable/].

## Specifying Input Data Using a CSV file

Each line in the input file specifies a sample and a reference or read file or program option associated with that sample.

By default _brefito_ looks for and uses the file `data.csv` in the current directory, but you can ask it to use a different CSV settings file adding this to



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

Currently, you can use the `*` wildcard name for sample when you want a file to be associated with all samples, BUT this must be at the end of the file. (It only gets applied to samples it already knows about when it reads that line.)

### Type

The value in the `type` column tells _brefito_ how to interpret the `setting` column.

Valid values for `type are:

| Type  | Description |
| ------------- | ------------- |
| `reference` | reference sequence file in FASTA, GBK, or GFF3 format |
| `illumina` or `illumina-SE`  | Gzipped FASTQ of single-end (unpaired) Illumina reads   |
| `illumina-R1` or `illumina-R2`  | Gzipped FASTQ of read 1 or read 2, respectively, for paired-end Illumina reads. You must have both an R1 and R2 entry, if using these types. |
| `illumina-paired` or `illumina-PE`  |  Two gzipped FASTQ of read 1 and read 2, respectively. You must use `{1|2}` in the filename where the file with read 1 has "1" and the file with read 2 has "2" where this occurs. |
| `nanopore`  | Gzipped FASTQ of Oxford nanopore long sequencing reads |

### Settings

File locations settings are treated in different ways depending on their prefixes:

| Prefix/Path  | Second Header |
| ------------- | ------------- |
| `ftp://<url>`  | Downloaded using wget. Can only be used when anonymous login allowed.  |
| `http://<url>`  | Downloaded using wget   |
| `https://<url>`  | Downloaded using wget   |
| `lftp@<bookmark>://<path>` | Downloaded using lftp. This option can be used to download files from a private server if you set up a bookmark that has access. |
| `relative/path`  | Local symlink created to file |
| `/absolute/path` | Local symlink created to file |

See the `examples` directory of the repository for `data.csv` files you can use for testing and as templates.