# Version arguments
# ARG variables only persist during build time
ARG FASTQC_VERSION="0.11.9"
ARG MULTIQC_VERSION="1.25.2"

FROM mambaorg/micromamba:2.5.0-ubuntu22.04 AS app

ARG FASTQC_VERSION
ARG MULTIQC_VERSION

# Example: setting an environment variable or running a command with it
RUN echo "Successfully pulled FastQC version: ${FASTQC_VERSION} and MultiQC version: ${MULTIQC_VERSION}"

# Switch to root only when necessary for system-level labels/setup
USER root
WORKDIR /

LABEL base.image="mambaorg/micromamba:2.5.0-ubuntu22.04"
LABEL dockerfile.version="1"
LABEL software="MultiQC"
LABEL software.version="${MULTIQC_VERSION}"
LABEL description="MultiQC aggregates results from bioinformatics analyses across many samples into a single report."
LABEL website="https://multiqc.info/"
LABEL license="https://github.com/MultiQC/MultiQC/blob/main/LICENSE"
LABEL maintainer="Your Name"
LABEL maintainer.email=""

# Set the environment path using DOUBLE quotes and proper spacing
ENV PATH="/opt/conda/envs/multiqc/bin:${PATH}" \
    LC_ALL=C.UTF-8

# Switch back to the default mamba user to safely install packages
USER $MAMBA_USER

# Install FastQC and MultiQC in the same environment using micromamba
RUN micromamba create -n multiqc -y -c bioconda -c conda-forge fastqc=${FASTQC_VERSION} multiqc=${MULTIQC_VERSION} && \
    micromamba clean -a -y

# Switch to root to modify system directory permissions
USER root

# Set the working directory to /data
WORKDIR /data

# make directory editable
RUN chmod -R a+rwX /opt/conda/envs/multiqc && \
    chown -R $MAMBA_USER:$MAMBA_USER /data

# default command to run when container starts
CMD ["multiqc", "--help"]

# Devcontainer target used for Codespaces interactive sessions.
FROM app AS dev

CMD ["/bin/bash"]

# new base for testing
FROM app AS test

# Switch to root for apt-get installations
USER root

# install dependencies; cleanup apt garbage
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    procps \
    wget \
    && rm -rf /var/lib/apt/lists/*

# Switch back to mamba user for running user-level tests and downloads
USER $MAMBA_USER

# Download raw data files from GitHub, generate FastQC outputs, then aggregate with MultiQC
RUN mkdir -p data && \
    wget -qO data/HG004_R1.fastq.gz "https://raw.githubusercontent.com/kbrown3687524/FastQC_MultiQC_Tutorial/main/data/HG004_R1.fastq.gz" && \
    wget -qO data/HG004_R2.fastq.gz "https://raw.githubusercontent.com/kbrown3687524/FastQC_MultiQC_Tutorial/main/data/HG004_R2.fastq.gz" && \
    fastqc data/HG004_R1.fastq.gz -o data && \
    fastqc data/HG004_R2.fastq.gz -o data && \
    multiqc data -o data && \
    ls -l data

RUN test -f data/HG004_R1_fastqc.html && \
    test -f data/HG004_R2_fastqc.html && \
    test -f data/multiqc_report.html && \
    echo "Success! Your HG004 reports were generated."

# list installed packages and versions for testing purposes
RUN micromamba list -n multiqc