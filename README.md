Data-Cleaning

The notebook cleans a Trends dataset (trends.csv) in four stages: load, inspect, check for missing values and duplicates, then remove the duplicates and verify.

Load the data. pandas is imported and trends.csv is read into a DataFrame. It has 26,955 rows and 5 columns: location, year, category, rank and query.

Inspect it. data.shape confirms the size, and head(), head(15) and tail(15) show the first and last rows. They show global 2001 entries like Nokia and Sony at the top, and Vietnamese 2020 queries at the bottom.

Check types and missing values. data.info() shows year and rank are integers and the other three columns are text. isnull().sum() returns 0 for every column, so no missing values needed handling. describe() shows years from 2001 to 2020 and ranks from 1 to 5, which look valid.

Remove duplicates. duplicated().sum() found 10 duplicate rows. drop_duplicates(inplace=True) removed them, a second check returned 0, and a final info() shows 26,945 rows.
