# Group 11 - Anime Recommendation System

Our final project topic is Anime Recommendation System based on predicted user's review. Our codes contains data pre-processing, several models testing in different scenarios, and final expected product that generates anime recommendation based on user's preference by inputting user ID.

## Requirements

best run with:
* python 3.8~
* jupyter notebook
* google colab (free)

Our code utilizes some python dependencies in Requirement.txt
Use the package manager [pip](https://pip.pypa.io/en/stable/) to install all the requirements.

```bash
pip install -r Requirements.txt
```

## Dataset download

It is necessary to download the dataset on [Kaggle - Anime Recommendation Database 2020](https://www.kaggle.com/datasets/hernan4444/anime-recommendation-database-2020). Alternatively, you can also run this command:

```bash
kaggle datasets download -d hernan4444/anime-recommendation-database-2020
```

## How to run the pre-processing code

1. open dataPreprocessing.ipynb
2. specify the path for dataset and output subfolder in the code
3. optionally, you can specify year range to filter out the data
4. optionally, you can specify which features to be selected for training
5. Run all cells

## How to run scenario 1 code

Make sure you already run the pre-processing code
1. open scenario1_modelTest.ipynb
2. specify the path for dataset and subfolder (should be same with pre-processing code) in the code
3. Run all cells

## How to run scenario 2 code

Make sure you already run the pre-processing code
1. open scenario2_modelTest.ipynb
2. specify the path for dataset and subfolder (should be same with pre-processing code) in the code
3. Specify the path to save the model in the code
4. Run all cells

## How to run scenario 3 code

Make sure you already run the pre-processing code and scenario 2 code
1. open scenario3.ipynb
2. specify the path for dataset and subfolder (should be same with pre-processing code) in the code
3. Specify the path to load the model in the code
4. Optionally, you can specify the user id to predict, but it is more convenient to set it to None and the code will select a random user to predict.
4. Run all cells
