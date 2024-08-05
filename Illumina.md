# Illumina

## BaseSpace and the `bs` command-line interface

The browser-based interface is useful for small-scale projects, but the
command-line interface is more efficient for large-scale projects.
Check out [examples](https://developer.basespace.illumina.com/docs/content/documentation/cli/cli-examples).

Install on macOS using Homebrew:

```sh
brew tap basespace/basespace && brew install bs-cli
```

After installation, authenticate with your BaseSpace credentials:

```sh
bs authenticate
```

Finally, run 'bs whoami' to verify that you are authenticated:

```text
+----------------+----------------------------------------------------+
| Name           | Ryan Najac                                         |
| Id             | ########                                           |
| Email          | rdn2108@cumc.columbia.edu                          |
| DateCreated    | 2021-07-13 15:29:51 +0000 UTC                      |
| DateLastActive | 2024-06-03 18:59:47 +0000 UTC                      |
| Host           | https://api.basespace.illumina.com                 |
| Scopes         | READ GLOBAL, CREATE GLOBAL, BROWSE GLOBAL,         |
|                | CREATE PROJECTS, CREATE RUNS, START APPLICATIONS,  |
|                | MOVETOTRASH GLOBAL, WRITE GLOBAL                   |
+----------------+----------------------------------------------------+
```

## Demultiplexing Illumina sequencing data

Illumina instruments will demultiplex the data for you if you provide a valid
sample sheet prior to sequencing. For more information on how to create a sample
sheet, consult the [Illumina Support](https://support.illumina.com/) page.

Skip ahead to the [Quality Control](#quality-control) section if the
FASTQ files are already demultiplexed and ready for analysis, or keep reading
for instructions on how to demultiplex the data yourself.

Illumina hosts `.rpm` files for CentOS/RedHat Linux distros and the
source code (which must be compiled) for other distros.

Download bcl2fastq2 Conversion Software v2.20 Installer (Linux rpm) from
[Illumina](https://support.illumina.com/sequencing/sequencing_software/bcl2fastq-conversion-software.html).

The AWS EC2 instance used for this project is based on Ubuntu, so we will
have to convert the `.rpm` file to a `.deb` file using the `alien` package,
as per this [post](https://www.biostars.org/p/266897/).

```sh
sudo alien -i bcl2fastq2-v2.20.0.422-Linux-x86_64.rpm
```

The following command is the default `bcl2fastq` command for demultiplexing
on the Nextseq, but with the `--no-lane-splitting` option added to combine
the reads from all four lanes into a single FASTQ file:

```sh
bcl2fastq --no-lane-splitting \
    --ignore-missing-bcls \
    --ignore-missing-filter \
    --ignore-missing-positions \
    --ignore-missing-controls \
    --auto-set-to-zero-barcode-mismatches \
    --find-adapters-with-sliding-window \
    --adapter-stringency 0.9 \
    --mask-short-adapter-reads 35 \
    --minimum-trimmed-read-length 35 \
    -R "$run_folder" \
    -o "$output_folder" \
    --sample-sheet "$sample_sheet" \
```

> [!WARNING]
> As of 2024-08-05, `bcl2fastq` is no longer supported; use `bclconvert` instead.\
> You can install `bclconvert` using the same methods as described above.

Read the docs:

- [bcl2fastq](https://support.illumina.com/content/dam/illumina-support/documents/documentation/software_documentation/bcl2fastq/bcl2fastq_letterbooklet_15038058brpmi.pdf)
- [bclconvert](https://support-docs.illumina.com/SW/BCL_Convert_v4.0/Content/SW/BCLConvert/BCLConvert.htm)
