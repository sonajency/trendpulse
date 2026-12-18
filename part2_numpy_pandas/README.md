# TrendPulse - Part 2: NumPy and Pandas

## Objective
Analyze YouTube trending video data from the US, UK and India using NumPy and Pandas.

## Topics
- NumPy arrays and vectorized operations
- Engagement score and normalization
- Reshaping and broadcasting
- Data cleaning and filtering
- Missing values and duplicates
- Category and country analysis
- GroupBy, aggregation and merging
- Trending video lifespan

## Installation
pip install -r requirements.txt

## How to Run
Open trendpulse_part2.ipynb in Jupyter Notebook.
Keep the CSV files inside the data folder.
Run all cells in order.

[Back to Project Overview](../README.md)
## Engagement Score
- Views: 30%
- Likes: 40%
- Comments: 30%

Likes receive a higher weight to emphasize audience approval. Views represent reach and comments represent interaction.

## Results
- Original records: 46,230
- Cleaned records: 46,000
- Top 10% engagement records: 4,600
- Records lost during category merge: 0
## Data Cleaning
The dataset was reduced from 46,230 to 46,000 records after cleaning.
