## Structural and Sequence Analysis of Pseudomonas aeruginosa β-Lactamase
# Author: Bhawna Devi
## Project Overview
This project focuses on visualizing the 3D structure of the AmpC β-lactamase protein (PDB ID: 4GZB) and analyzing its amino acid composition. Using Python libraries like Biopython and py3Dmol, key residues are highlighted to explore structure-function relationships. This can provide insights useful for drug design or inhibitor development.

## Objectives
- Visualize the 3D structure of AmpC β-lactamase.
- Highlight key residues (e.g., GLY 75 in chain A) in the protein structure.
- Analyze and plot the amino acid composition of the protein.
- Provide a foundation for understanding structure-function relationships for drug design.

## Methods
1. **PDB Retrieval:** The protein structure was downloaded from the Protein Data Bank.
2. **Parsing Structure:** Biopython's `PDBParser` was used to read and parse the structure.
3. **Visualization:** py3Dmol was used to render the 3D structure, apply cartoon representations, and highlight key residues.
4. **Amino Acid Analysis:** Amino acid composition was calculated and visualized using Python plotting libraries.

## Key Residues Highlighted
- **GLY 75 in Chain A** – highlighted to demonstrate residue-specific visualization.

## Results
- Interactive 3D visualization of AmpC β-lactamase.
- Cartoon representation of secondary structure.
- Amino acid composition plot showing the distribution of residues.

## Conclusion
The project demonstrates the utility of Python-based tools for protein structure visualization and residue analysis. Highlighting key residues provides insights into potential functional sites, which can be valuable for future drug design studies.

## Next Steps
- Extend the analysis to identify active or binding sites in the protein.
- Compare the structure with mutant variants to study functional differences.
- Integrate molecular docking simulations once AutoDock Vina becomes available.
- Add interactive plots for multiple residues and chains.

## Requirements
- Python 3.x
- Biopython
- py3Dmol
- matplotlib
- pandas
