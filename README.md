# Single-cell and spatial analysis

Two notebooks from a research internship in systems pharmacology and bioinformatics, 2022. Both deal with the same problem: single-cell measurements give thousands of genes per cell and far more cells than a method can cluster directly, so the data has to be reduced to something interpretable without losing what separates one cell type from another.

## Spatial biology analysis

Finding cell populations and mapping them back onto the tissue they came from.

Built on Scanpy, using the public 10x Genomics Visium human lymph node sample, which the notebook downloads itself:

1. Quality-control metrics, then filter spots by total counts and genes by how many spots they appear in
2. Normalize, log-transform, and keep the 2,000 most variable genes
3. PCA, neighbour graph, UMAP, Leiden clustering
4. Draw the clusters over the tissue image, and rank the marker genes that define a cluster

This one runs as written: install Scanpy, then run the notebook.

## Autoencoder for gene analysis

Compressing expression data far enough to cluster in, with a neural network instead of PCA.

A PyTorch autoencoder adapted from the CiteAutoencoder model, on CITE-seq data of 30,672 cells:

1. Encode each cell down to 20 dimensions and train for 50 epochs on reconstruction loss, holding back a tenth of the cells to watch for overfitting
2. Run UMAP on the 20-dimensional codes
3. Colour the result by the cell type labels in the metadata, to see whether the groups the model found line up with known types

This one does not run as written: the expression matrix and its metadata are read from local paths and are not in this repository, and it imports helper modules for the dataset and training loop that are not included either. The code is here to show the approach.

## Limits

Neither notebook benchmarks its result. The clusters are inspected by eye against known markers and labels, which is the usual first step but is not a measurement: a comparison against PCA on the same cells, or a score against the metadata labels, would say whether the autoencoder earns its extra complexity.
