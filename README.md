# Predicting Protein Temperature Adaptation from Amino Acid Composition

DS 3000 Final Project by Mihira Chandrakar and Qasim Pasha

## Overview
Microbes live everywhere from near-freezing oceans to hot springs. This project asks whether a protein’s amino acid composition can reveal the temperature its microbe prefers.

We answer two questions.
1. Can we predict a protein’s temperature class (cold, moderate, or hot) from its amino acid composition alone?
2. Which amino acid features matter most for telling those classes apart?

## Data
Proteins are downloaded from [UniProt](https://www.uniprot.org/) for six well-studied bacteria, two per temperature class. After cleaning, the dataset has 1,785 proteins with 26 features each, including the share of each of the 20 amino acids, the charged, polar, and hydrophobic fractions, IVYWREL, CvP bias, and protein length.

## Models
- **k-nearest neighbors**, coded by hand in NumPy
- **Random forest**, built with scikit-learn

Both models are tested on three microbes they never saw during training.

## Results
Both models reached about 60% accuracy, roughly double random guessing. They identified heat-adapted proteins well but often confused moderate proteins with cold ones. The most important features were glutamine, IVYWREL, the polar fraction, glutamate, and CvP bias.

## How to Run
1. Open `DS3000_Final_Mihira_Chandrakar_Qasim_Pasha.ipynb`.
2. Run all cells. The notebook downloads the data from UniProt and saves it as `protein_data.csv`.

## Files
- `DS3000_Final_Mihira_Chandrakar_Qasim_Pasha.ipynb` is the final notebook with all code and results.
- `protein_data.csv` is the cleaned dataset.
- `DS3000_Phase2_...` and `DS3000_ProjectProposal1_...` are our earlier project phases.
