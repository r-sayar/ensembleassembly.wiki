MultiQC has been added to the pipeline to summarize results from trimming and QC steps.

### Output
- Report: `results/qc/multiqc_report.html`

### ✅ What to Check in MultiQC
- [ ] Was trimming successful?
- [ ] Are adapters properly removed?
- [ ] Is the per base sequence quality good?
- [ ] Are read lengths as expected?
- [ ] Are there any warnings or errors?

### Still needed:
- bowtie2 report in MultiQC