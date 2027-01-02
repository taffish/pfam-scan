# PfamScan

PfamScan searches protein sequences against a user-supplied Pfam library and reports matching domains.

PfamScan is developed by the [PfamScan project](https://pfam-docs.readthedocs.io/en/latest/ftp-site.html). [TAFFISH](https://taffish.com) maintains this package and its container images.

> If you find TAFFISH useful in your research, please [cite our paper](https://doi.org/10.1093/bioinformatics/btag825).

**TAFFISH Tool** · `pfam-scan` · `1.6-r1`

📖 **Documentation** — Find installation instructions and package help on [TAFFISH Hub](https://taffish.github.io/en/apps/pfam-scan/1.6-r1/).\
📦 **Container images** — Available on [Docker Hub](https://hub.docker.com/r/taffish/pfam-scan) and [GHCR](https://github.com/taffish/pfam-scan/pkgs/container/pfam-scan).

**[Installation](#installation) · [Data and Databases](#data-and-databases) · [Quick Start](#quick-start) · [Usage](#usage) · [Inputs and Outputs](#inputs-and-outputs) · [Technical Details](#technical-details) · [Citation](#license-and-citation)**

## What's Included

PfamScan 1.6 provides the official Perl script `pfam_scan.pl` for protein domain searches. The launcher also accepts HMMER 3.4 utilities such as `hmmscan` and `hmmpress`, plus HMMER 2.3.2 `translate`. Supply the Pfam library, indexes and metadata separately. Active-site reports also require `active_site.dat`.

## Installation

New to TAFFISH? [Install TAFFISH](https://github.com/taffish/taffish-docs/blob/main/en/quick-start.en.md#install-taffish) and prepare a supported container backend first.

Container platforms: `linux/amd64`, `linux/arm64`.

```sh
taf update
taf install pfam-scan 1.6-r1
```

## Data and Databases

<details>
<summary>Database Boundary</summary>

This app intentionally does not bundle the production Pfam database. Pfam-A
HMMs, metadata, pressed HMM indexes, and active-site data are scientific
database resources that should be managed as external project data.

For a normal Pfam-A scan, provide a directory containing:

- `Pfam-A.hmm`
- `Pfam-A.hmm.h3f`
- `Pfam-A.hmm.h3i`
- `Pfam-A.hmm.h3m`
- `Pfam-A.hmm.h3p`
- `Pfam-A.hmm.dat`

For `-as`, also provide:

- `active_site.dat`

Official current-release Pfam data are available from:

- <https://ftp.ebi.ac.uk/pub/databases/Pfam/current_release/>

One typical setup is:

```sh
mkdir -p pfamdb
curl -L -o Pfam-A.hmm.gz https://ftp.ebi.ac.uk/pub/databases/Pfam/current_release/Pfam-A.hmm.gz
curl -L -o Pfam-A.hmm.dat.gz https://ftp.ebi.ac.uk/pub/databases/Pfam/current_release/Pfam-A.hmm.dat.gz
curl -L -o active_site.dat.gz https://ftp.ebi.ac.uk/pub/databases/Pfam/current_release/active_site.dat.gz
gunzip -c Pfam-A.hmm.gz > pfamdb/Pfam-A.hmm
gunzip -c Pfam-A.hmm.dat.gz > pfamdb/Pfam-A.hmm.dat
gunzip -c active_site.dat.gz > pfamdb/active_site.dat
taf-pfam-scan hmmpress "$PWD/pfamdb/Pfam-A.hmm"
```

For reproducible projects, record the Pfam release, download date, and
checksums of the downloaded database files.

</details>

## Quick Start

Use uniquely named protein sequences in `proteins.faa` and a prepared `pfamdb/` containing `Pfam-A.hmm`, its pressed indexes and `Pfam-A.hmm.dat`.

```sh
taf-pfam-scan-v1.6-r1  -fasta proteins.faa  -dir "$PWD/pfamdb"  -cpu 8  -outfile proteins.pfam.txt
```

Inspect the tabular matches and header comments in `proteins.pfam.txt`.

## Usage

### Upstream Choice

This app packages the official Pfam FTP Tools tarball:

- <https://ftp.ebi.ac.uk/pub/databases/Pfam/Tools/>
- <https://ftp.ebi.ac.uk/pub/databases/Pfam/Tools/PfamScan.tar.gz>

The official Pfam documentation states that the FTP `Tools` directory contains
the code for running `pfam_scan.pl`, and that `PfamScan.tar.gz` is the HMMER3
compatible tool package. The tarball URL itself is not versioned, but the
included `pfam_scan.pl` and `ChangeLog` identify the current script version as
`1.6`. The Dockerfile pins the tarball SHA-256 checksum:

```text
365c96bc150d5057349c3016d62667c58cb33afcfb6329457ae16ab5aae4f401
```

The GitHub repository `aziele/pfam_scan` is a third-party Python
reimplementation and is not the upstream source used by this app.

Show TAFFISH app help:

```sh
taf-pfam-scan --help
```

Show the TAFFISH package version:

```sh
taf-pfam-scan --version
```

Show upstream help:

```sh
taf-pfam-scan -- -h
taf-pfam-scan pfam_scan.pl -h
```

Run a protein-domain scan:

```sh
taf-pfam-scan \
  -fasta proteins.faa \
  -dir "$PWD/pfamdb" \
  -cpu 8 \
  -outfile proteins.pfam.txt
```

Write JSON:

```sh
taf-pfam-scan \
  -fasta proteins.faa \
  -dir "$PWD/pfamdb" \
  -cpu 8 \
  -json pretty \
  > proteins.pfam.json
```

Predict active-site residues:

```sh
taf-pfam-scan \
  -fasta proteins.faa \
  -dir "$PWD/pfamdb" \
  -cpu 8 \
  -as \
  -outfile proteins.pfam.active_sites.txt
```

Translate DNA before scanning:

```sh
taf-pfam-scan \
  -fasta transcripts.fa \
  -dir "$PWD/pfamdb" \
  -cpu 8 \
  -translate all \
  -outfile transcripts.pfam.txt
```

Because command mode is enabled, helper commands in the same image are called
by naming the command explicitly:

```sh
taf-pfam-scan hmmscan -h
taf-pfam-scan hmmpress -h
taf-pfam-scan translate -h
taf-pfam-scan perl -MBio::Seq -e 'print "BioPerl ok\n"'
```

For option-leading arguments sent to the default upstream command
`pfam_scan.pl`, use the TAFFISH `--` separator:

```sh
taf-pfam-scan -- -h
```

### TAFFISH help

```sh
taf-pfam-scan-v1.6-r1 --help
```

See [this release on TAFFISH Hub](https://taffish.github.io/en/apps/pfam-scan/1.6-r1/) for the original help and, where available, structured guides, parameters and command previews.

## Inputs and Outputs

### Inputs

The main upstream path expects FASTA protein sequences. With `-translate`, the
upstream script treats input as DNA and calls the HMMER 2.3.2 `translate`
helper before scanning.

Each FASTA sequence must have a unique non-empty name. `pfam_scan.pl` uses the
text between `>` and the first whitespace character as the sequence name.

### Outputs

Default output is the classic `pfam_scan.pl` text table with header comments.
Important columns include:

- sequence id
- alignment start and end
- envelope start and end
- Pfam accession and name
- Pfam entry type
- HMM start, end, and length
- bit score and E-value
- significance flag
- clan
- optional predicted active-site residues
- optional strand and nucleotide coordinates when `-translate` is used

JSON output is available with `-json` or `-json pretty`.

## Technical Details

Release: [v1.6-r1](https://github.com/taffish/pfam-scan/tree/v1.6-r1) · [Package manifest](https://github.com/taffish/pfam-scan/blob/6f1d9689a2f9e109c89aee9609067d397cdcb00e/taffish.toml) · Image: `ghcr.io/taffish/pfam-scan:1.6-r1`

<details>
<summary>Package overview</summary>

TAFFISH wrapper for the official PfamScan 1.6 `pfam_scan.pl` script, a Perl
tool for scanning FASTA sequences against Pfam profile HMM libraries with
HMMER.

Package identity:

- name: `pfam-scan`
- command: `taf-pfam-scan`
- version: `1.6-r1`
- kind: `tool`
- image: `ghcr.io/taffish/pfam-scan:1.6-r1`
- upstream: official Pfam FTP Tools `PfamScan.tar.gz`
- default upstream command: `pfam_scan.pl`
- runtime version: `pfam_scan.pl` script variable and ChangeLog version `1.6`
- app license: Apache-2.0
- upstream license: GPL-2.0-or-later

</details>

<details>
<summary>Installation notes and alternatives</summary>

Install from the public TAFFISH Hub index:

```sh
taf update
taf install pfam-scan
```

Install the exact release:

```sh
taf install pfam-scan 1.6-r1
```

To test a local source checkout instead:

```sh
taf install --from .
```

</details>

<details>
<summary>What Is Packaged</summary>

The container installs:

- official PfamScan 1.6 `pfam_scan.pl` and bundled Pfam Perl modules
- Perl, BioPerl, Moose, IPC::Run, and JSON
- source-built HMMER 3.4 commands, including `hmmscan`, `hmmalign`,
  `hmmbuild`, `hmmpress`, and `hmmstat`
- source-built HMMER 2.3.2 `translate`, used by upstream `-translate`
- shell utilities for common database setup: `gzip`, `gunzip`, `tar`, `awk`,
  `sed`, `grep`, and `sh`

The image includes a tiny synthetic test fixture under
`/opt/pfam_scan/test-fixtures`. It is only for container smoke tests and must
not be used as a scientific Pfam database.

</details>

<details>
<summary>Boundaries</summary>

This is a tool app, not a TAFFISH flow. It does not:

- download Pfam data during normal runs
- bundle the production Pfam database
- run gene prediction or ORF calling beyond upstream `-translate`
- run InterProScan or other annotation suites
- manage project-level provenance

Use `interproscan` when you need multi-database protein annotation. Use
`hmmer` directly when you need generic HMMER workflows rather than PfamScan's
Pfam metadata, threshold, clan-overlap, active-site, and output handling.

</details>

<details>
<summary>Platform</summary>

Native `linux/amd64` and `linux/arm64` container builds are declared. The app
uses source-built HMMER binaries and Perl modules available on Debian 12.

</details>

<details>
<summary>Validation</summary>

The app smoke tests verify:

- `pfam_scan.pl` source version `1.6`
- upstream help text
- Perl module loading for PfamScan, BioPerl, IPC::Run, and JSON
- HMMER 3.4 scanner and HMM helper commands
- HMMER 2.3.2 `translate`
- a minimal pressed Pfam-style HMM database scan
- text output, JSON output, active-site output, and `-translate all`

</details>

## License and Citation

TAFFISH packaging: `Apache-2.0`.

Upstream license information: GPL-2.0-or-later.

TAFFISH packaging files in this repository are Apache-2.0 licensed. Upstream
PfamScan is GPL-2.0-or-later. Pfam data are CC0. HMMER 3.4 is BSD-3-Clause.
HMMER 2.3.2 keeps its own GPL license.

For Pfam, cite:

- Paysan-Lafosse et al. 2024, Nucleic Acids Research,
  doi: `10.1093/nar/gkae997`, PMID: `39540428`

For active-site annotation workflows, also cite the relevant Pfam active-site
protocol/paper when appropriate:

- Coggill and Finn 2008, Current Protocols in Bioinformatics,
  doi: `10.1002/0471250953.bi0205s23`

### Citing TAFFISH

Han K et al. [TAFFISH: shell-native command-level reproducibility for bioinformatics](https://doi.org/10.1093/bioinformatics/btag825). *Bioinformatics*. 2026;42(12):btag825.
