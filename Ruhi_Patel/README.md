# Telling Culex restuans and Culex pipiens Apart Using the COI Gene
Ruhi Patel, MATH 215 Fall 2026

## Files
- `Patel.ipynb`: the full project notebook (Steps 1–13)
- `restuans_coi_clean.fasta`, `pipiens_coi_sample.fasta`: cleaned COI sequences used in the analysis
- `diagnostic_sites.csv`: table of the 42 diagnostic sites
- `*.png`: figures (sites along the gene, colored grid, phylogenetic tree)
- Presentation slides and final write-up (PDF)

## How to run
1. Install the packages: `pip install biopython pandas matplotlib`
2. Open `Patel.ipynb` in Jupyter and run the cells top to bottom.
3. Steps 1–4 download sequences from NCBI, so they need an internet connection. Put your email in `Entrez.email` (NCBI requires it).
4. The cleaned FASTA files are already included, so you can skip the download steps and start from the step that loads the FASTA files.
5. Random seeds are set, so results (the 100 pipiens, the train/test split, and the tree) are the same every run.

All data files are small (under 100 MB).
