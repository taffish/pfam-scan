FROM debian:12-slim AS hmmer3_builder

ARG HMMER_VERSION=3.4
ARG HMMER_SOURCE_SHA256=ca70d94fd0cf271bd7063423aabb116d42de533117343a9b27a65c17ff06fbf3

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=5 update && \
        apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
          build-essential \
          ca-certificates \
          curl; then \
        break; \
      fi; \
      if [ "$attempt" = 5 ]; then exit 1; fi; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/hmmer3

RUN set -eux; \
    curl --http1.1 -fSL --retry 5 --retry-delay 5 --retry-all-errors \
      "http://eddylab.org/software/hmmer/hmmer-${HMMER_VERSION}.tar.gz" \
      -o hmmer.tar.gz; \
    echo "${HMMER_SOURCE_SHA256}  hmmer.tar.gz" | sha256sum -c -; \
    tar -xzf hmmer.tar.gz; \
    cd "hmmer-${HMMER_VERSION}"; \
    ./configure --prefix=/opt/hmmer; \
    make -j"$(nproc)"; \
    make install; \
    make -C easel install; \
    install -d /opt/hmmer/share/doc/hmmer /opt/hmmer/share/licenses/hmmer; \
    cp -a README.md INSTALL LICENSE RELEASE-3.4.md Userguide.pdf tutorial /opt/hmmer/share/doc/hmmer/; \
    cp -a LICENSE /opt/hmmer/share/licenses/hmmer/LICENSE; \
    /opt/hmmer/bin/hmmscan -h 2>&1 | grep -F "# HMMER ${HMMER_VERSION}" >/dev/null; \
    /opt/hmmer/bin/hmmalign -h 2>&1 | grep -F "# HMMER ${HMMER_VERSION}" >/dev/null; \
    /opt/hmmer/bin/hmmpress -h 2>&1 | grep -F "# HMMER ${HMMER_VERSION}" >/dev/null

FROM debian:12-slim AS hmmer2_builder

ARG HMMER2_VERSION=2.3.2
ARG HMMER2_SOURCE_SHA256=d20e1779fcdff34ab4e986ea74a6c4ac5c5f01da2993b14e92c94d2f076828b4

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=5 update && \
        apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
          autotools-dev \
          build-essential \
          ca-certificates \
          curl; then \
        break; \
      fi; \
      if [ "$attempt" = 5 ]; then exit 1; fi; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/hmmer2

RUN set -eux; \
    curl --http1.1 -fSL --retry 5 --retry-delay 5 --retry-all-errors \
      "http://eddylab.org/software/hmmer/hmmer-${HMMER2_VERSION}.tar.gz" \
      -o hmmer2.tar.gz; \
    echo "${HMMER2_SOURCE_SHA256}  hmmer2.tar.gz" | sha256sum -c -; \
    tar -xzf hmmer2.tar.gz; \
    cd "hmmer-${HMMER2_VERSION}"; \
    cp /usr/share/misc/config.guess /usr/share/misc/config.sub .; \
    cp /usr/share/misc/config.guess /usr/share/misc/config.sub squid/; \
    ./configure --build="$(dpkg-architecture -qDEB_BUILD_GNU_TYPE)" --prefix=/opt/hmmer2; \
    make -j"$(nproc)" || make; \
    install -d /opt/hmmer2/bin /opt/hmmer2/share/doc/hmmer2 /opt/hmmer2/share/licenses/hmmer2; \
    install -m 0755 squid/translate /opt/hmmer2/bin/translate; \
    cp -a 00README NOTES /opt/hmmer2/share/doc/hmmer2/; \
    cp -a LICENSE /opt/hmmer2/share/licenses/hmmer2/LICENSE; \
    /opt/hmmer2/bin/translate -h 2>&1 | grep -F "translate" >/dev/null

FROM debian:12-slim

ARG PFAM_SCAN_VERSION=1.6
ARG PFAM_SCAN_SHA256=365c96bc150d5057349c3016d62667c58cb33afcfb6329457ae16ab5aae4f401

LABEL maintainer="taffish@163.com"

ENV DEBIAN_FRONTEND=noninteractive
ENV PFAM_SCAN_HOME=/opt/pfam_scan
ENV PERL5LIB=/opt/pfam_scan
ENV PATH=/opt/hmmer/bin:/opt/hmmer2/bin:/usr/local/bin:/usr/bin:/bin

RUN set -eux; \
    for attempt in 1 2 3 4 5; do \
      if apt-get -o Acquire::Retries=5 update && \
        apt-get -o Acquire::Retries=5 install -y --no-install-recommends \
          ca-certificates \
          curl \
          gawk \
          gzip \
          grep \
          libbio-perl-perl \
          libipc-run-perl \
          libjson-perl \
          libmoose-perl \
          perl \
          sed \
          tar; then \
        break; \
      fi; \
      if [ "$attempt" = 5 ]; then exit 1; fi; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=hmmer3_builder /opt/hmmer /opt/hmmer
COPY --from=hmmer2_builder /opt/hmmer2 /opt/hmmer2

WORKDIR /tmp/build

RUN set -eux; \
    curl --http1.1 -fSL --retry 5 --retry-delay 5 --retry-all-errors \
      "https://ftp.ebi.ac.uk/pub/databases/Pfam/Tools/PfamScan.tar.gz" \
      -o PfamScan.tar.gz; \
    echo "${PFAM_SCAN_SHA256}  PfamScan.tar.gz" | sha256sum -c -; \
    mkdir source; \
    tar -xzf PfamScan.tar.gz -C source --strip-components=1; \
    install -d \
      "${PFAM_SCAN_HOME}" \
      /usr/local/share/doc/pfam-scan \
      /usr/local/share/licenses/pfam-scan; \
    cp -a source/pfam_scan.pl source/Bio "${PFAM_SCAN_HOME}/"; \
    cp -a source/README source/ChangeLog /usr/local/share/doc/pfam-scan/; \
    cp -a source/pfam_scan.pl /usr/local/share/licenses/pfam-scan/pfam_scan.pl; \
    chmod 0755 "${PFAM_SCAN_HOME}/pfam_scan.pl"; \
    ln -s "${PFAM_SCAN_HOME}/pfam_scan.pl" /usr/local/bin/pfam_scan.pl; \
    grep -F 'my $VERSION = "1.6"' "${PFAM_SCAN_HOME}/pfam_scan.pl" >/dev/null; \
    rm -rf /tmp/build

RUN set -eux; \
    command -v pfam_scan.pl; \
    command -v perl; \
    command -v hmmscan; \
    command -v hmmalign; \
    command -v hmmpress; \
    command -v translate; \
    pfam_scan.pl -h 2>&1 | grep -F "pfam_scan.pl: search a FASTA file against a library of Pfam HMMs" >/dev/null; \
    hmmscan -h 2>&1 | grep -F "# HMMER 3.4" >/dev/null; \
    hmmalign -h 2>&1 | grep -F "# HMMER 3.4" >/dev/null; \
    translate -h 2>&1 | grep -F "translate" >/dev/null; \
    perl -I"${PFAM_SCAN_HOME}" -MBio::Pfam::Scan::PfamScan -MBio::Seq::RichSeq -MIPC::Run -MJSON -e 'print "ok\n"' | grep -Fx "ok" >/dev/null

RUN set -eux; \
    install -d "${PFAM_SCAN_HOME}/test-fixtures/pfamdb"; \
    printf '%s\n' \
      '# STOCKHOLM 1.0' \
      '#=GF ID PFAMSMOKE' \
      '#=GF AC PF99999.1' \
      '#=GF DE TAFFISH smoke domain' \
      '#=GF TP Domain' \
      '#=GF GA 1.0 1.0;' \
      '#=GF ML 26' \
      'seed1 MKTAYIAKQRQISFVKSHFSRQDILD' \
      'seed2 MKTAYIAKQRQISFVKSHFSRQDILD' \
      '//' \
      > /tmp/pfam-smoke.sto; \
    hmmbuild "${PFAM_SCAN_HOME}/test-fixtures/pfamdb/Pfam-A.hmm" /tmp/pfam-smoke.sto >/tmp/hmmbuild.log 2>&1; \
    grep -F "GA" "${PFAM_SCAN_HOME}/test-fixtures/pfamdb/Pfam-A.hmm" >/dev/null; \
    hmmpress "${PFAM_SCAN_HOME}/test-fixtures/pfamdb/Pfam-A.hmm" >/tmp/hmmpress.log 2>&1; \
    printf '%s\n' \
      '#=GF ID PFAMSMOKE' \
      '#=GF AC PF99999.1' \
      '#=GF DE TAFFISH smoke domain' \
      '#=GF TP Domain' \
      '#=GF GA 1.0; 1.0;' \
      '#=GF ML 26' \
      '#=GF CL CL9999' \
      '//' \
      > "${PFAM_SCAN_HOME}/test-fixtures/pfamdb/Pfam-A.hmm.dat"; \
    printf '%s\n' \
      'ID PFAMSMOKE' \
      'seed1 M1' \
      '//' \
      > "${PFAM_SCAN_HOME}/test-fixtures/pfamdb/active_site.dat"; \
    printf '%s\n' \
      '>smoke_gene' \
      'MKTAYIAKQRQISFVKSHFSRQDILD' \
      > "${PFAM_SCAN_HOME}/test-fixtures/query.fa"; \
    printf '%s\n' \
      '>smoke_dna' \
      'ATGAAAACAGCATACATAGCAAAACAGAGACAAATTTCTTTTGTAAAATCACACTTCTCAAGACAAGATATTCTGGAT' \
      > "${PFAM_SCAN_HOME}/test-fixtures/query_dna.fa"; \
    rm -f /tmp/pfam-smoke.sto /tmp/hmmbuild.log /tmp/hmmpress.log

RUN set -eux; \
    mkdir -p /tmp/pfam-scan-check; \
    pfam_scan.pl \
      -fasta "${PFAM_SCAN_HOME}/test-fixtures/query.fa" \
      -dir "${PFAM_SCAN_HOME}/test-fixtures/pfamdb" \
      -cpu 1 \
      -outfile /tmp/pfam-scan-check/result.txt \
      >/tmp/pfam-scan-check/run.log 2>&1; \
    test -s /tmp/pfam-scan-check/result.txt; \
    grep -F "pfam_scan.pl" /tmp/pfam-scan-check/result.txt >/dev/null; \
    grep -F "smoke_gene" /tmp/pfam-scan-check/result.txt >/dev/null; \
    grep -F "PF99999.1" /tmp/pfam-scan-check/result.txt >/dev/null; \
    pfam_scan.pl \
      -fasta "${PFAM_SCAN_HOME}/test-fixtures/query.fa" \
      -dir "${PFAM_SCAN_HOME}/test-fixtures/pfamdb" \
      -cpu 1 \
      -json pretty \
      >/tmp/pfam-scan-check/result.json 2>/tmp/pfam-scan-check/json.log; \
    test -s /tmp/pfam-scan-check/result.json; \
    grep -F "smoke_gene" /tmp/pfam-scan-check/result.json >/dev/null; \
    pfam_scan.pl \
      -fasta "${PFAM_SCAN_HOME}/test-fixtures/query.fa" \
      -dir "${PFAM_SCAN_HOME}/test-fixtures/pfamdb" \
      -cpu 1 \
      -as \
      -outfile /tmp/pfam-scan-check/as.txt \
      >/tmp/pfam-scan-check/as.log 2>&1; \
    test -s /tmp/pfam-scan-check/as.txt; \
    grep -F "PF99999.1" /tmp/pfam-scan-check/as.txt >/dev/null; \
    cp "${PFAM_SCAN_HOME}/test-fixtures/query_dna.fa" /tmp/pfam-scan-check/query_dna.fa; \
    pfam_scan.pl \
      -fasta /tmp/pfam-scan-check/query_dna.fa \
      -dir "${PFAM_SCAN_HOME}/test-fixtures/pfamdb" \
      -cpu 1 \
      -translate all \
      -outfile /tmp/pfam-scan-check/translate.txt \
      >/tmp/pfam-scan-check/translate.log 2>&1; \
    test -s /tmp/pfam-scan-check/query_dna.fa.translated; \
    grep -F "translate DNA sequence: all" /tmp/pfam-scan-check/translate.txt >/dev/null; \
    rm -rf /tmp/pfam-scan-check

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=pfam-scan
