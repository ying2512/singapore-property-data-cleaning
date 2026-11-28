# Singapore Property Transactions: Data Quality & Wrangling Pipeline

A Python data-cleaning pipeline that audits, cleans and merges Singapore property transaction data into one analysis-ready dataset. Every cleaning decision is explained in the notebook so the work can be reviewed and reproduced.

> Coursework project: ST1502 Data Visualisation (CA1), Diploma in Applied AI & Analytics, Singapore Polytechnic. Individual work.

## Data

| File | Description |
|---|---|
| `SalesTransactions.csv` | ~517K property sale transactions (main table) |
| `Subzones.csv` | Subzone and planning-area names |
| `PropertySpatialMetricAssets.csv` | Distances and travel times to MRT, schools, CBD and airport |
| `PrivatePropertiesAmenities.csv` | Amenities available at each private property |
| `PointOfInterests.csv` | Points of interest (loaded for exploration, not merged) |

The raw data was provided by Singapore Polytechnic for coursework and is not included in this repository.

## Pipeline steps

1. **Data quality check**: inspected data types and summary statistics, quantified missing values per column (up to 70.6% in `PropertyNumberOfFloors`), and checked for duplicate rows.
2. **Cleaning**
   - Converted `TransactionDate` from text to datetime
   - Mapped coded values to readable labels
   - Filled missing numeric values with the median (robust to outliers)
   - Removed 3 duplicate rows and 2,006 price outliers (IQR method on `TransactedPricePerSqFt`)
   - Filled missing amenity values with 0 and converted travel times from seconds to minutes
3. **Merge**: left-joined subzones, spatial metrics and amenities onto the sales table.
4. **Verification and export**: final dataset of **516,010 rows × 49 columns**.

## Results

| Stage | Rows |
|---|---:|
| Raw sales transactions | 517,591 |
| After removing duplicates | 517,588 |
| Final cleaned and merged dataset | 516,010 |

## Dashboards

The cleaned dataset was used to build Tableau dashboards on pricing drivers, accessibility and value for money.

![Dashboard 1](dashboard1.png)
![Dashboard 2](dashboard2.png)

## How to run

1. Install the requirements: `pip install pandas numpy jupyter`
2. Put the raw CSV files in a folder named `data/` next to the notebook
3. Open `CA1_Data_Wrangling.ipynb` and run all cells from top to bottom
4. The cleaned dataset is saved as `cleaned_dataset.csv`

## Tools

Python (pandas, NumPy), Jupyter Notebook, Tableau
