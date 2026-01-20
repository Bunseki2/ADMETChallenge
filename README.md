# ADMETChallenge

This repository contains an optimized solution for the OpenADMET ExpansionRx Challenge. Building upon the baseline ExpansionRx Tutorial, this implementation introduces structural fingerprints and automated hyperparameter tuning to significantly improve ADMET property predictions.

Description ：[OpenADMET](https://huggingface.co/spaces/openadmet/OpenADMET-ExpansionRx-Challenge

Tutorial baseline: based on the [tutorial](https://github.com/OpenADMET/ExpansionRx-Challenge-Tutorial/blob/main/expansion_tutorial.ipynb)

Enhanced Model(mMrganfingerprint radius=2, dim=2048) and optimized using Optuna trained with xgboost. 

Performance improved comparing to the results of the original tutorial training with lgbm which used only RDkit Descriptors.

<img width="784" height="61" alt="image" src="https://github.com/user-attachments/assets/dce4ce45-17c9-4f77-ae3c-ef28844387aa" />

<img width="895" height="103" alt="image" src="https://github.com/user-attachments/assets/2f5d0c8b-19bc-4b34-aeee-c55df7aca8dd" />




