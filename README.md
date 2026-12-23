# Week 1: Find and Clean the Data

## Project Overview
This project demonstrates how to find, inspect, clean, and prepare a real-world dataset for analysis.

## Dataset
**Netflix Movies and TV Shows** dataset from Kaggle:
https://www.kaggle.com/datasets/shivamb/netflix-shows

The original dataset contains 8,807 rows and 12 columns. It includes information such as title, content type, director, cast, country, date added, release year, rating, duration, listed genres, and description.

## Cleaning Work
- Checked the dataset for exact duplicate rows; none were found.
- Trimmed leading and trailing whitespace in text fields.
- Standardized empty or missing values in selected text columns using `Not Available`.
- Standardized `date_added` to `YYYY-MM-DD` where dates were present.
- Standardized content type labels as `Movie` and `TV Show`.
- Kept `release_year` numeric and preserved duration units (minutes/seasons).

## Files in This Repository
- `netflix_titles.csv` — original dataset.
- `netflix_titles_cleaned.csv` — cleaned dataset.
- `Week_1_Report_With_Google_Sheets_Link.docx` — assignment report.
- `netflix_before_cleaning.png` — screenshot before cleaning.
- `netflix_after_cleaning.png` — screenshot after cleaning.

## Tools Used
- Microsoft Excel / Google Sheets
- GitHub

## Learning Outcome
This task provided practical experience in inspecting tabular data, handling missing values, standardizing text and dates, and preparing a dataset for further analysis.
