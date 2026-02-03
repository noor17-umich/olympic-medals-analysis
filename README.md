# Olympic Medals Data Analysis

## Overview

This repository contains a Jupyter Notebook that analyzes Olympic medal data. The analysis is performed using Python, with the **pandas** library for data manipulation. The dataset used contains information about Olympic medals, including:
- Gender of the athletes
- Event name
- Location (city)
- Year of the event
- Medal type (Gold, Silver, Bronze)
- Athlete's name
- Nationality
- Result

## Steps Performed

The following questions were answered during the analysis:

### (a) Dataset Size:
- The number of rows (2394) and columns (8) were determined using the `.shape` function.

### (b) Data Types:
- The data types for all columns in the dataset were displayed using the `.dtypes` function, revealing the types of each column.

### (c) Unique Cities:
- The number of unique cities where the Olympics were held was calculated using the `.unique()` function on the `Location` column.

### (d) Medals Won by Rio:
- The total number of medals won by the Rio team was calculated using the `df[df['LOCATION'] == 'Rio']` filter.

### (e) Total Medals by Nationality:
- The total number of medals won by each nationality was calculated using the `.groupby()` function to group the data by nationality and count the medals.

## Setup

### Requirements:
- Python 3.x
- pandas

### Installation:
1. Clone this repository to your local machine:

    ```bash
    git clone https://github.com/your-username/olympic-medals-analysis.git
    ```

2. Install the necessary dependencies:

    ```bash
    pip install pandas
    ```

3. Open the Jupyter notebook to view the analysis:

    ```bash
    jupyter notebook analysis.ipynb
    ```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
