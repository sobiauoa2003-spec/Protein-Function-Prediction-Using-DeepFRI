# Protein Molecular Function Prediction Using DeepFRI

## Project Overview

This project uses **DeepFRI**, a deep learning-based protein function prediction tool, to predict the molecular functions of proteins from their three-dimensional (3D) structures.

DeepFRI uses a Graph Convolutional Network (GCN) to analyze protein structural information and predict Gene Ontology (GO) functional annotations. This project focuses specifically on the **Molecular Function (MF)** category using a protein structure file in PDB format as input.

The predicted GO Molecular Function terms provide insights into potential protein activities and molecular roles.

## Project Objectives

- Predict protein molecular functions using DeepFRI.
- Analyze protein 3D structural information.
- Identify potential Gene Ontology (GO) Molecular Function terms.
- Explore the relationship between protein structure and biological function.
- Support computational protein characterization through deep learning.

## Methodology

1. **Input Protein Structure:** Provide a protein structure file in PDB format.
2. **Structure Processing:** Process the protein structural information for DeepFRI analysis.
3. **Model Application:** Apply the DeepFRI Graph Convolutional Network.
4. **Functional Prediction:** Select the Molecular Function (MF) prediction category.
5. **GO Annotation:** Obtain predicted GO Molecular Function terms with associated confidence scores.
6. **Result Analysis:** Examine the predicted functional annotations to understand potential protein activities.

## Input

| Parameter | Description |
|---|---|
| Input Type | Protein structure |
| File Format | PDB (.pdb) |
| Prediction Category | Molecular Function (MF) |
| Prediction Tool | DeepFRI |
| Model | Graph Convolutional Network (GCN) |

## Output

The expected prediction results include:

- Predicted GO Molecular Function terms.
- GO identifiers associated with predicted functions.
- Confidence scores for predicted functional annotations.
- Functional information for protein characterization.

*Actual output files and prediction values should be added to this section after running the analysis.*

## About DeepFRI

DeepFRI is a deep learning framework for protein function prediction. It combines protein sequence information with structural contact-map information using a Graph Convolutional Network.

It supports predictions across four major functional categories:

- **Molecular Function (MF):** Describes the molecular activities performed by proteins.
- **Biological Process (BP):** Describes biological processes involving proteins.
- **Cellular Component (CC):** Describes the cellular locations where proteins function.
- **Enzyme Commission (EC):** Provides enzyme classification and functional information.

This project specifically investigates the Molecular Function category.

## Applications

- Protein function annotation
- Structural bioinformatics
- Molecular function characterization
- Gene Ontology analysis
- Computational biology
- Protein structure-function studies

## Tools and Technologies

- **DeepFRI:** Protein function prediction
- **Graph Convolutional Network:** Deep learning model
- **AlphaFold / PDB:** Protein structure information
- **Gene Ontology:** Functional annotation framework
- **Python:** Computational analysis

## Repository Structure

```text
Protein-Function-Prediction-Using-DeepFRI/
│
├── input/
│   └── protein_structure.pdb
│
├── output/
│   └── molecular_function_predictions.csv
│
└── README.md
```

*The folder structure above is a suggested organization. Adjust it to match your actual uploaded project files.*

## Disclaimer

The predicted molecular functions are computational predictions and should not be considered experimentally validated annotations. Further biological and experimental validation may be necessary.

## Author

**Sobia**

**Field:** Biotechnology and Genetic Engineering
