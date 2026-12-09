# Photo to Plate

Algorithmic Machine Learning, Fall 2026

Photo to Plate recognizes 20 Food-101 dish categories and connects confirmed dishes to a Food.com recipe catalog. The project compares CLIP and ResNet-50 features, evaluates robustness to blur and low light, and studies confidence-aware decisions.

## Notebooks

1. [Food.com recipe data preparation](notebooks/1-Foodcom_Recipe_Data_Preparation.ipynb)
2. [Food-101 data exploration](notebooks/2-Food_101_Data_Exploration.ipynb)
3. [Modeling, robustness, and Random Forest](notebooks/3-Food101_Modeling_Robustness_and_Random_Forest_.ipynb)
4. [Confidence-aware decisions](notebooks/4-Food_101%E2%80%94Confidence_Aware_Decisions.ipynb)
5. [Recipe recommendation](notebooks/5-Food%20Photo%20to%20Recipe%20-%20Recommendation_.ipynb)
6. [Photo to Plate demo](notebooks/6-Food%20Photo%20to%20Recipe%20-%20Demo_.ipynb)

## Data and run setup

Run the notebooks in Google Colab and mount Drive. Check the input paths in each notebook. The modeling notebook expects the teammate's split CSVs and feature arrays in `MyDrive/Food101_Project/Modelling and Robustness/data`. The Random Forest section uses `food101_split.csv` and the verified CLIP and ResNet bundles in `MyDrive/Food101_Project`. The data and trained model artifacts are stored separately. The demo walkthrough and screenshots are in the final report. The demo expects `recipe_catalog_clean.csv` and `clip_calibrated_svm.joblib` in the Drive location set in its notebook.

- [Food-101](https://data.vision.ee.ethz.ch/cvl/datasets_extra/food-101/)
- [Food.com Recipes and Interactions](https://www.kaggle.com/datasets/shuyangli94/food-com-recipes-and-user-interactions)

## Deliverables

- [Final report](docs/Photo_to_Plate_Final_Report.docx)
- [Presentation](docs/Photo_to_Plate.pptx)
