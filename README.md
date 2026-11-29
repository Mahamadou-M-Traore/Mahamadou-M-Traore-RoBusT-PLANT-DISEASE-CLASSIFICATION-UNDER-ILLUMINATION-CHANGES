# PlantVillage Checkpoint 2 – MobileNetV3-Small + Brightness Augmentation

**Project:** Robust Plant Disease Classification under Illumination Changes  
**Team:** Ahmed Mahmoud Bahgat Mohamed Abdelmoula ; Mahamadou Massaman Traore   
**Course:** LCEN360 Neural Network (Deep Learning) – Fall 2026

This notebook continues from Checkpoint 1.  
We keep the same cleaned data and the same frozen train / validation / test splits.  

In this checkpoint we:
1. Add a short Exploratory Data Analysis (EDA)
2. Train two MobileNetV3-Small models that are identical except for one thing:
   - **E1** = no brightness augmentation (baseline)
   - **E2** = with brightness augmentation (range 0.65 – 1.35)
3. Compare them on the clean test set and under different brightness levels
4. Show learning curves, confusion matrices, and a simple inference demo

## Code and data

The same two checkpoints and the three manifest files (`manifest_train_v2.csv`, `manifest_val_v2.csv`, `manifest_test_v2.csv`) are available in our public GitHub repository:  
https://github.com/Mahamadou-M-Traore/Mahamadou-M-Traore-RoBusT-PLANT-DISEASE-CLASSIFICATION-UNDER-ILLUMINATION-CHANGES

The image data are not stored there (see Section 4.5 of the paper). The notebook downloads them from the source.

## Training time

- **E1:** about 3 min
- **E2:** about 4 min

This is for 5 epochs. It is about 36 s per epoch for E1 and about 48 s per epoch for E2, on average.

**Before running:** Runtime → Change runtime type → T4 GPU (if available), then Runtime → Run all.
