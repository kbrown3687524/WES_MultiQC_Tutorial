# WES MultiQC Tutorial

This repository contains a practical tutorial for whole-exome sequencing (WES) quality control reporting with MultiQC.

It uses FastQC outputs as input and then aggregates all quality reports into one MultiQC summary.

## What You Will Learn

1. How to set up a working environment for FastQC and MultiQC.
2. How to run FastQC on paired FASTQ files.
3. How to generate a single MultiQC report from multiple FastQC outputs.

## Requirements

- Linux, macOS, or Windows with WSL.
- FASTQ or FASTQ.GZ files to inspect.
- A terminal with Conda or Docker installed.

## Recommended Setup

### Option 1: Conda Setup (Standard)
Install FastQC and MultiQC with Conda:

```bash
conda create -n wes-multiqc-env -c bioconda -c conda-forge fastqc multiqc -y
conda activate wes-multiqc-env

fastqc --version
multiqc --version
```
```