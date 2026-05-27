# README — Protein Pocket Detection via Morphological Imaging

This project explores whether simple image-processing morphology can identify biologically meaningful protein surface pockets from 2D protein projections. Using PDB structural data, proteins are converted into grayscale depth maps through PCA alignment and rasterization. Morphological operations such as grayscale closing, hole filling, and segmentation are then applied to detect candidate active-site pockets.

The pipeline extracts quantitative descriptors including pocket count, area, depth, eccentricity, solidity, and boundary distance. Statistical comparisons are performed between enzyme and non-enzyme proteins to evaluate whether morphology-derived features can distinguish functional active sites.

Techniques used include:

* Protein structure parsing (PDB)
* PCA-based spatial alignment
* Image rasterization and depth mapping
* Morphological image processing
* Connected-component segmentation
* Statistical analysis and visualization

Tools & Libraries:
Python, NumPy, Pandas, SciPy, scikit-image, scikit-learn, Matplotlib, PIL

This project demonstrates how explainable image-processing methods can be applied to computational biology and bioimaging for structural protein analysis. 
