# Performance–Security Trade-off: Lightweight BLE Intrusion Detection for Wearable Health Devices

This repository contains the source code and experimental materials used for my MSc Dissertation in Computing.

The project investigates the trade-off between detection performance and computational cost when using lightweight deep learning models for Bluetooth Low Energy (BLE) intrusion detection in wearable health devices.

## Project Overview
Wearable health devices rely heavily on BLE for data communication but are limited in processing power, memory, and battery life. This project evaluates two lightweight deep learning models — a 1D Convolutional Neural Network (CNN) and a Long Short-Term Memory (LSTM) network — to understand how design choices affect security effectiveness and resource usage.

## Dataset
The experiments use the publicly available **BlueTack Bluetooth intrusion detection dataset** from IEEE DataPort.  
The dataset contains labelled BLE traffic records representing normal and attack behaviour.

Dataset source: https://ieee-dataport.org/documents/bluetack

## Methodology
- Data preprocessing and exploratory analysis
- Feature importance analysis using mutual information
- Training and evaluation of 1D-CNN and LSTM models
- Performance evaluation using accuracy, precision, recall, F1-score, and confusion matrices
- Trade-off analysis using model size and inference time
- Robustness testing through noise injection, training-size variation, batch-load testing, threshold sensitivity, and feature masking

## Code Structure
- `notebooks/` – Google Colab notebooks used for experiments
- `figures/` – Generated figures used in the dissertation
- `tables/` – Output tables and evaluation results
- `models/` – Saved trained models (if included)

## How to Run
1. Open the main notebook in Google Colab.
2. Upload the dataset or link it from Google Drive.
3. Run the notebook cells from top to bottom.

## Ethics Statement
This project does not involve human participants or personal data. All experiments are conducted using an anonymised, publicly available dataset.
