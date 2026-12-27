# UAE Property Listings Analysis

## Goal
To study prices, listings and estimated rental yield of UAE properties listed for sale.

## Tools
- Python
- pandas
- NumPy
- matplotlib
- Jupyter Notebook in VS Code

## Data
- 41,381 listings and 22 columns
- 41,363 listings after cleaning
- Posting dates: December 2021 to April 2024

## Data cleaning
- Kept a copy of the original data
- Marked zeros as missing values in six columns (rent, year built, parking, floors, building area, elevators)
- Removed 16 listings with no price
- Removed 2 listings with an unconfirmed city name (Al Napoca)
- Converted the posting date to date format

## Business questions
1. Which city has the most properties for sale?
2. Which areas in Dubai have the most listings?
3. Which property type is listed the most?
4. What is the median price in each city?
5. Which Dubai areas are the most and least costly?
6. How does price change with the number of bedrooms?
7. Are furnished apartments priced higher than unfurnished ones?
8. How do Ready and Off-Plan prices differ?
9. How did the number of listings change by month?
10. Which areas give a better rental yield?

## Key findings
- Dubai has about 70% of all listings.
- Apartments are the most listed property type, about 70%.
- Apartments with more bedrooms generally have a higher median price.
- Furnished apartments have a median price about 3% higher than unfurnished ones.
- Ready and Off-Plan apartments have almost the same median price.
- Among Dubai areas with 100+ apartment listings, Bluewaters Island has the highest median price (about AED 5.9 million) and International City the lowest (about AED 490,000).
- Jumeirah Village Circle (JVC) has the highest estimated gross rental yield (about 9.1%) among Dubai areas with 100+ apartment listings that have rent data.

## Limitations
- The data shows asking prices, not final sale prices.
- About half of the listings have no rent information.
- Rental yield is an estimate. It does not include service charges or empty months.
- Recent months have many more listings, so this is not proof of market growth.

## How to run
1. Install the libraries: `python -m pip install pandas numpy matplotlib ipykernel`
2. Put the data file `UAE property.csv` in the same folder as the notebook.
3. Open `uae_property_analysis.ipynb` and click **Run All**.
