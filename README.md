Epileptic Seizure Detection Using ResNet-GRU-SE Attention

Project Overview

This project focuses on detecting epileptic seizures using EEG (Electroencephalogram) signals and deep learning techniques.

The aim is to classify EEG signals into seizure (ictal) and non-seizure (interictal) categories.

Dataset

* Dataset: CHB-MIT Scalp EEG Database
* Data type: EEG signals
* Format: EDF files

The dataset is not included in this repository. Please obtain it from its original source and configure the correct dataset path before running the notebook.

Technologies Used

* Python
* Jupyter Notebook
* NumPy
* SciPy
* TensorFlow / Keras
* Scikit-learn
* Matplotlib
* PyEDFlib

Methodology

1. Load EEG signals from EDF files.
2. Apply Butterworth bandpass filtering.
3. Normalize the EEG signals.
4. Divide signals into windows.
5. Prepare seizure and non-seizure labels.
6. Train deep learning models.
7. Evaluate model performance using classification metrics and a confusion matrix.

Models

The project explores deep learning architectures including:

* CNN
* ResNet
* GRU
* ResNet-GRU-SE Attention

Project Files

* EEG_Detection.ipynb – Python implementation and experiments.
* Final_Year_Project_Report.pdf – Detailed project documentation.

How to Run

1. Download or clone this repository.
2. Install the required Python libraries.
3. Download the CHB-MIT dataset separately.
4. Update the dataset path in the notebook.
5. Open the notebook in Jupyter or Google Colab.
6. Run the cells in sequence.

