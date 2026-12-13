# Dataset Documentation

## 1. Training and Validation Data — GTZAN

The GTZAN Genre Collection contains 1,000 audio recordings across ten musical genres. This project uses five genres: Classical, Hip-Hop, Jazz, Pop, and Rock, with approximately 500 recordings before duplicate removal.

The data was divided into training and validation sets using a stratified 80/20 split.

- [GTZAN Dataset Card](https://huggingface.co/datasets/marsyas/gtzan)
- [Dataset Documentation](https://www.tensorflow.org/datasets/catalog/gtzan)
- [Dataset Download](https://drive.google.com/file/d/1--YG-rlgjF5hB9n8Fvb4F2SIjrm8DGsk/view)

## 2. Independent Test Dataset

The test dataset consists of 50 independently collected and manually categorized songs.

The test data was collected independently of GTZAN and was not used for model training or hyperparameter tuning.

The `test_manifest.csv` file contains the audio file paths and ground truth genre labels.

## 3. Reference

Tzanetakis, G., & Cook, P. (2002). Musical genre classification of audio signals. IEEE Transactions on Speech and Audio Processing, 10(5), 293–302.

https://doi.org/10.1109/TSA.2002.800560