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

Research Paper & Conference Presentation

Paper Title: An EEG-Based Framework for Detecting Epileptic Seizures Using ResNet-GRU with Squeeze and Excitation Attention

Presented By: Nomula Tapasvi

Conference: 4th International Conference on Inventive Computing and Informatics (ICICI 2026)

Conference Dates: 10–12 June 2026

Venue: S.E.A. College of Engineering and Technology, Bengaluru, Karnataka, India

Achievement: Presented research paper at an international conference (ICICI 2026).

Certificate: Conference Presentation Certificate included in this repository.

My Role

Role: Team Lead – Final Year Major Project

Contributed to project coordination, implementation, research documentation, and conference paper presentation.
6. Open the notebook in Jupyter or Google Colab.
7. Run the cells in sequence.

