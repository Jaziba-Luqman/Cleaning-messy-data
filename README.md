# Cleaning Messy Data

This is my first data analytics project. I made it while learning Course 4 of the Google Data Analytics Professional Certificate, Process Data from Dirty to Clean.

The notebook uses a small customer list built inside the notebook, so it runs without any download. The data starts messy on purpose.

In this project I

1. Checked the data first
2. Fixed inconsistent names and city spellings
3. Cleaned amounts stored as text into numbers
4. Removed a duplicate that was hidden by the messy amount formatting, then rechecked for duplicates after cleaning
5. Filled missing values carefully, using a known age where one existed and the median where it did not
6. Fixed dates into one format
7. Validated the clean result: shape, missing values, duplicates and data types

The final clean data has 8 rows, no missing values and no duplicates. Karachi has 4 orders, Lahore has 3 orders and Islamabad has 1 order. The total amount is 7,595, which includes Hina Shah's median-filled amount of 965, so it is not purely a sum of observed amounts.

The same notebook is live on Kaggle at https://www.kaggle.com/code/jazibaluqman/cleaning-messy-data-my-first-kaggle-notebook
