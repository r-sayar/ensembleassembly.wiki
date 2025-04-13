MultiQC has been added to the pipeline to summarize results from trimming and QC steps.

### Output
- Report: `results/qc/multiqc_report.html`

### ✅ What to Check in MultiQC
- [ ] Was trimming successful?
- [ ] Are adapters properly removed?
- [ ] Is the per base sequence quality good?
- [ ] Are read lengths as expected?
- [ ] Are there any warnings or errors?

![image](https://github.com/user-attachments/assets/509bce40-c568-4eed-a5bf-f9b7ae923f40)


### Still needed:
- bowtie2 report in MultiQC

***


### comment:
- FastQC detected **Nextera Transposase Sequence** adapters in sample3.  
- we should maybe use `NexteraPE-PE.fa` instead of `TruSeq3-PE.fa` in the Trimmomatic `ILLUMINACLIP` step.
![image](https://github.com/user-attachments/assets/9a700b71-2364-4fee-91f0-39c822143853)

![image](https://github.com/user-attachments/assets/a719522e-6165-4287-acdc-35e072e59315)

