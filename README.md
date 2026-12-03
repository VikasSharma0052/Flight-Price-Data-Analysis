# Flight Price Data Analysis – Python

## Project Overview

This project focuses on exploring and preparing flight price data using Python. The dataset contains information about different airlines, source and destination cities, journey dates, departure and arrival times, flight duration, number of stops, and ticket prices.

The main purpose of this project was to understand the dataset, clean the available data, and prepare it for further analysis by extracting useful information from existing columns.

## Dataset Information

- **Dataset:** Flight Price Dataset
- **File:** `flight_price.xlsx`
- **Total Records:** 10,683
- **Total Columns:** 11
- **Target Column:** Price

The dataset contains flight details such as Airline, Date of Journey, Source, Destination, Route, Departure Time, Arrival Time, Duration, Total Stops, Additional Information, and Price.

## Tools & Technologies

- Python
- Jupyter Notebook
- Pandas – Data cleaning and manipulation
- NumPy – Numerical operations

## Data Cleaning & Preparation

I started by checking the dataset structure, column information, and statistical summary to understand the available data.

The following steps were performed:

- Checked the dataset using `head()`, `info()`, and `describe()`.
- Identified missing values in the Route and Total Stops columns.
- Extracted Date, Month, and Year from the journey date.
- Extracted hours and minutes from arrival and departure times.
- Converted the extracted date and time components into numerical data types.
- Removed the original columns after extracting the required information.
- Worked on converting Total Stops into numerical values.

## Key Observations

- The dataset contains flight information from multiple airlines and different routes.
- The average flight price in the original dataset was approximately 9,087.
- Flight prices varied considerably, with the minimum recorded price being 1,759 and the maximum being 79,512.
- The dataset includes different flight durations and numbers of stops.

## Conclusion

Through this project, I worked on preparing flight price data for further analysis using Python. I practiced handling date and time columns, extracting useful features, checking data quality, and performing data transformations using Pandas.

This project helped me gain practical experience in working with real-world datasets and preparing raw data for analysis.
