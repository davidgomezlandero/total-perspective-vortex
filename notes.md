# Notes
## Goal
Create a brain computer interface based on electroencephalographic data (EEG data) with the help of machine learning algorithms. I have to infer what he or she is thinking about or doing - (motion) A or B in a t0 to tn timeframe.

## Goals
- Process EEG datas (parsing and filtering)
- Implement a dimensionality reduction algorithm
- Use the pipeline object from scikit-learn
- Classify a data stream in "real time"

## Instructions

- Code in Python as it provides MNE, a library specialized in EEG data processing and, scikit-learn, a library specialized in machine learning

- The algorithm of reduction and further transform filtered data before classification will have to be integrated with sklearn, I CAN USE SKLEARN TOOLS FOR CLASSIFICATION AND SCORE VALIDATION

## MANDATORY PART

Write a python program implementing the three phases of data proccessing:

### Prepocessing, parsing and formating

Parse and explore EEG data with MNE from https://physionet.org/content/eegmmidb/1.0.0/ .

Write a script to visualize raw data then filter it to keep only useful frequency bands, and visualize again after this preprocessing. 

Here is where i will decide which features i will extract from the signal to feed them to my algorithm.

An example is to use the power of the signal by frequency and by channel to the pipelines's input.

Most of the algorithms linked to filtering and obtaining the signal's specter use fourier transform or wavelet transform(cf. bonus)

### Treatment pipeline

Then the processing pipeline has to be setup:
- Dimensionality reduction algorithm (ie: PCA, ICA, CSP, CSSP...).
- Classification algorithm, there is plenty of choice among those avialable in sklearn, to output the decision of what data chunk correspond to what kind of motion.
- "Playback" reading on the file to simulate a data stream.

ADVISE: First test the program architecture with sklearn and MNE algorithms ,before implementing my own algorithm(PCA).

The progrma will have to contain A SCRIPT FOR TRAINING AND A SCRIPT FOR PREDICTION. The script predicting output will have to do it on a stream of data, and before a delay of 2s, after the data chunk was sent to the processing pipeline.

I have to use the pipelien object from sklearn (use baseEstimator and transformerMixin classes of sklearn)

### Implementation

The aim is to implement the dimensionality reduction algorithm. This means to express the data with the most meaningful features, by determining a projection matrix.

This matrix will project the data on a new set of axises that will express the most
"important" variations. It is called a change of basis, and it is a transformation composed
of rotations, translations and scaling operations.
As such the PCA considers your dataset and determine new basis components, sorted by
how much those axises account for variations in the data.

On another hand, the csp or common spatial patterns, analyses the data depending on the output classes and try to maximize the variations between them.

PCA is a more general algorithm, but CSP is more used in EEG BCIs. Lets take the formal expression of an EEG signal:

FORMULAS FROM SUBJECT OF CSP...Summarising it -> The objective will be to find transformation matrix W such that: W.t * X = X(csp) where X(csp) correspond to the transformed data by the CSP algorithm(or X(pca))

### Train, validation and test

- I have to use cross_val_score on the whole processing pipeline, to evaluate your classification.
- You must choose how to split your data set between (Do not overfit, with different splits each time).
- You must have 60% mean accuracy on all subjects used in your Test Data (corresponding to the six types of experiments runs and on never-learned data).
- You can train / predict on the subject and the task of your choice.

## Bonus

- Improve processing by working on signal specter variation (ie: use wavelets transform)

- Implement your own classifier or any other step of the pipeline

- Work on other datasets