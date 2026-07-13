# InternshipProject1

# Data Cleaning with Pandas

## Overview

This project demonstrates a basic **data cleaning workflow** using Python and Pandas. The script loads an e-commerce dataset, identifies and handles missing values, removes duplicate records, standardizes date formats, cleans text fields, validates unique order IDs, and exports the cleaned dataset.

## Dataset

**Input File:**
- `Dataset for Data Analytics - Sheet1.csv`

**Output File:**
- `Cleaned_Dataset.csv`

## Features

- Load CSV dataset using Pandas
- Check dataset shape and preview data
- Detect missing values
- Fill missing values:
  - Categorical columns → Most frequent value (Mode)
  - Numerical columns → Median
- Remove duplicate rows
- Convert dates to a standard `YYYY-MM-DD` format
- Remove invalid dates
- Clean text columns by removing extra whitespace
- Verify duplicate `OrderID` values
- Export cleaned dataset to a new CSV file

## Technologies Used

- Python 3
- Pandas

## Project Structure

```
.
├── Dataset for Data Analytics - Sheet1.csv
├── Cleaned_Dataset.csv
├── data_cleaning.py
└── README.md
```

## Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/data-cleaning-project.git
```

2. Navigate to the project folder:

```bash
cd data-cleaning-project
```

3. Install the required package:

```bash
pip install pandas
```

## Usage

Run the script:

```bash
python data_cleaning.py
```

The script will:

1. Load the dataset
2. Display dataset information
3. Clean the data
4. Save the cleaned dataset as:

```
Cleaned_Dataset.csv
```

## Data Cleaning Steps

### 1. Load Dataset

Reads the CSV file into a Pandas DataFrame.

### 2. Missing Value Handling

- Detects missing values in all columns.
- Categorical columns are filled with the most common value (Mode).
- Numerical columns are filled using the Median.

### 3. Duplicate Removal

- Checks for duplicate rows.
- Removes duplicates if any exist.

### 4. Date Standardization

- Converts the `Date` column to datetime format.
- Removes invalid dates.
- Formats dates as:

```
YYYY-MM-DD
```

### 5. Text Cleaning

Removes leading and trailing spaces from text columns, including:

- CustomerID
- Product
- ShippingAddress
- PaymentMethod
- OrderStatus
- TrackingNumber
- CouponCode
- ReferralSource

### 6. Data Validation

Verifies that:

- No missing values remain.
- No duplicate rows exist.
- Every `OrderID` is unique.

### 7. Export

The cleaned dataset is saved as:

```
Cleaned_Dataset.csv
```

## Example Output

```
Dataset Shape: (1200, 14)

Missing Values:
CouponCode    309

Duplicate Rows Before: 0
Duplicate Rows After: 0

Invalid Dates: 0

Final Dataset Shape: (1200, 14)

Missing Values After Cleaning:
0 in all columns

Duplicate Rows: 0
Duplicate Order IDs: 0

Cleaning completed successfully!
Cleaned dataset saved as 'Cleaned_Dataset.csv'
```

## Requirements

- Python 3.x
- pandas

Install dependencies with:

```bash
pip install pandas
```

## Author

Created as part of a **Data Analytics** coursework project using Python and Pandas.
