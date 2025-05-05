with conda environment
1. conda env create -f file/to/path/this_is_name.yaml (only need to run this once) 
2. conda activate this_is_name
3. conda deactivate (to leave the environment

testing a single snakemake file 
snakemake --cores 8 --use-conda --configfile config/config.yaml results/some_target.txt