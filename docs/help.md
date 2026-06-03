taf-pfam-scan 1.6-r1

TAFFISH tool app for the official PfamScan 1.6 pfam_scan.pl script. The
default upstream command is pfam_scan.pl.

Upstream source:
  This app packages the official Pfam FTP Tools tarball, PfamScan.tar.gz.
  The tarball is not versioned in its URL, so the app pins its SHA-256 checksum
  and verifies the script/ChangeLog version as 1.6. It does not package the
  third-party aziele/pfam_scan Python reimplementation.

Database note:
  Pfam data are not bundled. Provide a compatible Pfam data directory with:
    Pfam-A.hmm
    Pfam-A.hmm.h3f
    Pfam-A.hmm.h3i
    Pfam-A.hmm.h3m
    Pfam-A.hmm.h3p
    Pfam-A.hmm.dat

  The -as option also requires:
    active_site.dat

  Official data are available from:
    https://ftp.ebi.ac.uk/pub/databases/Pfam/current_release/

  Typical setup:
    mkdir -p pfamdb
    curl -L -o Pfam-A.hmm.gz https://ftp.ebi.ac.uk/pub/databases/Pfam/current_release/Pfam-A.hmm.gz
    curl -L -o Pfam-A.hmm.dat.gz https://ftp.ebi.ac.uk/pub/databases/Pfam/current_release/Pfam-A.hmm.dat.gz
    curl -L -o active_site.dat.gz https://ftp.ebi.ac.uk/pub/databases/Pfam/current_release/active_site.dat.gz
    gunzip -c Pfam-A.hmm.gz > pfamdb/Pfam-A.hmm
    gunzip -c Pfam-A.hmm.dat.gz > pfamdb/Pfam-A.hmm.dat
    gunzip -c active_site.dat.gz > pfamdb/active_site.dat
    taf-pfam-scan hmmpress "$PWD/pfamdb/Pfam-A.hmm"

Usage:
  taf-pfam-scan -fasta proteins.faa -dir pfamdb [pfam_scan.pl options...]
  taf-pfam-scan helper-command [helper options...]
  taf-pfam-scan --help
  taf-pfam-scan --version

Wrapper options:
  --help       Show this TAFFISH help text.
  --version    Show the TAFFISH package version.
  --compile    Print generated shell instead of running it.
  --           Pass following option-leading arguments to pfam_scan.pl.

Default upstream command: pfam_scan.pl

Upstream help and helper commands:
  taf-pfam-scan -- -h
  taf-pfam-scan pfam_scan.pl -h
  taf-pfam-scan hmmscan -h
  taf-pfam-scan hmmpress -h
  taf-pfam-scan translate -h

Run a protein-domain scan:
  taf-pfam-scan \
    -fasta proteins.faa \
    -dir "$PWD/pfamdb" \
    -cpu 8 \
    -outfile proteins.pfam.txt

Write JSON:
  taf-pfam-scan \
    -fasta proteins.faa \
    -dir "$PWD/pfamdb" \
    -cpu 8 \
    -json pretty \
    > proteins.pfam.json

Predict active-site residues:
  taf-pfam-scan \
    -fasta proteins.faa \
    -dir "$PWD/pfamdb" \
    -cpu 8 \
    -as \
    -outfile proteins.pfam.active_sites.txt

Translate DNA before scanning:
  taf-pfam-scan \
    -fasta transcripts.fa \
    -dir "$PWD/pfamdb" \
    -cpu 8 \
    -translate all \
    -outfile transcripts.pfam.txt

Command mode:
  The first non-option argument is treated as a command inside the same app
  environment. Use that form for helper commands such as hmmscan, hmmpress, or
  translate. For option-leading arguments to the default pfam_scan.pl command,
  use --.

Inputs:
  The main upstream path expects FASTA protein sequences. With -translate, the
  upstream script treats input as DNA and calls the HMMER 2.3.2 translate
  helper before scanning. Sequence names must be unique and non-empty.

Outputs:
  Default output is the classic pfam_scan.pl text table with header comments.
  Important columns include sequence id, alignment coordinates, envelope
  coordinates, Pfam accession, Pfam name, type, HMM coordinates, bit score,
  E-value, significance, clan, and optional predicted active-site residues.
  JSON output is available with -json or -json pretty.

Packaged runtime:
  Official PfamScan 1.6 pfam_scan.pl and Pfam Perl modules, Perl, BioPerl,
  Moose, IPC::Run, JSON, HMMER 3.4 tools for scanning and pressing HMMs, and
  HMMER 2.3.2 translate for the upstream -translate option.

Platform:
  Native linux/amd64 and linux/arm64 container builds are declared.

Boundaries:
  This is a tool app, not a TAFFISH flow. It does not download Pfam data during
  normal runs, bundle the production Pfam database, translate gene predictions
  into proteins except through upstream -translate, run InterProScan, or manage
  project-level provenance. For reproducible projects, record the Pfam release,
  download date, and checksums of Pfam-A.hmm.gz, Pfam-A.hmm.dat.gz, and
  active_site.dat.gz.

License and citation:
  TAFFISH packaging files are Apache-2.0. Upstream PfamScan is GPL-2.0-or-later.
  Pfam data are CC0; HMMER 3.4 is BSD-3-Clause; HMMER 2.3.2 keeps its own GPL
  license. Cite Pfam and, when using active-site annotations, the Pfam active
  site protocol/paper as appropriate.
