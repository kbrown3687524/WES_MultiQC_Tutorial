# Step 3: Run FastQC and MultiQC

Run FastQC on each dataset, then aggregate results with MultiQC:

```bash
fastqc data/HG004_R1.fastq.gz -o output/fastqc
fastqc data/HG004_R2.fastq.gz -o output/fastqc
multiqc output/fastqc -o output/multiqc
```

Expected outputs:
- `output/fastqc/HG004_R1_fastqc.html`
- `output/fastqc/HG004_R2_fastqc.html`
- `output/multiqc/multiqc_report.html`

Open `output/multiqc/multiqc_report.html` to review the combined quality summary.
