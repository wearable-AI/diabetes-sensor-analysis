# Glucose & Nutrition Analysis Project
This project investigates how *food inatake* affects glucose levels by analysing data from multiple sources:
- Continuous glucose monitoring
- Physiological signals from wearables (like heartrtae, accelerometer, eda, ..)
- Insulin dosage information
- self-reported data
The goal is to better understand short-term and long-term glucose responses to different foods and behaviours

## Project Objectives
- Analyze the relation between food intake and glucose fluction
- Preprocessing and synchronize multi-modal signals (CGM + wearable + insulin)
- Build statistical and machine learning models to predict glucose trend

## Dataset
In this project we used the T1D-UOM dataset that is publickly available.
Dataset : T1D-UOM  (Zenodo doi:10.5281/zenodo.17361905)
Paper   : A Longitudinal Multimodal Dataset of Type 1 Diabetes
          Scientific Data, vol. 12, art. 1379 (2025)

## Methods and tools
Pipeline Stages
---------------
 1. Load       - read per-subject CSV files for all six modalities
 2. Clean      - handle missing values, outliers, duplicate timestamps
 3. Align      - resample every modality to a unified 5-min grid
 4. Window     - meal-centred sliding windows 
 5. Features   - lag features + rolling-window statistics per modality
 6. Baseline Model  - XGBoost model (Feature Selection and Grid search)
    
## Current Status
Early development - Core structure and notebooks coming soon.

## To-Do
- [ ] Add preprocessing notebook
- [ ] Add model training notebook for post-meal glucose rise
- [ ] Uploading initial pipeline code
- [ ] Deploy lightweight versions for wearable or mobile application
