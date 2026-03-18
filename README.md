# 🧬 Human Genome Codon Analyzer

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)

This project is a Computational Biology tool designed to parse massive DNA sequence files in FASTA format (specifically the human genome CDS - GRCh37). It calculates and reports the top 5 most frequently used codons and their corresponding amino acids.

## 🧠 Technical Highlights

### 1. Memory-Efficient FASTA Parsing
Genomic FASTA files can be extremely large. Instead of loading the entire file into RAM, this script uses a **buffered line-by-line reading approach**. It extracts and processes sequences gene by gene (separated by the `>` character) and clears the buffer `gen_lines = []`, ensuring a minimal memory footprint during execution.

### 2. Edge Case Handling
A common pitfall in FASTA parsing is missing the very last sequence because the file ends without a final `>` delimiter. This script explicitly handles the final buffer dump to guarantee 100% data processing accuracy.

### 3. High-Performance Counting
Utilizes Python's highly optimized `collections.Counter` combined with a constant-time $O(1)$ Hash Map (Dictionary) for codon-to-amino-acid lookups, ensuring the algorithm runs efficiently relative to the sequence length.

## 📥 Dataset & Usage

The required `Homo_sapiens.GRCh37.cds.all.fa` dataset is too large to be hosted directly on GitHub. 

1. **[Download the Dataset Here](https://drive.google.com/file/d/1CK6-nhM6pbW3K0Q4btAA2STrip81FMzt/view?usp=drive_link)**
2. Place the downloaded `.fa` file in the same root directory as the Jupyter Notebook.
3. Open `Codon_Count.ipynb` and run all cells to perform the genome analysis. 
