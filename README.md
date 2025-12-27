# Ramen Ratings Analysis 🍜

This project analyzes ramen product reviews to understand brand popularity, country representation, product styles, and common characteristics of highly rated ramen.

## Objectives
- Identify the most reviewed ramen brands
- Determine which countries produce the most ramen products
- Analyze the popularity of different ramen styles (Pack, Cup, Bowl, etc.)
- Explore common words used in top-rated ramen varieties using a word cloud

## Dataset
- File: `data/ramen-ratings.csv`
- Rows: 2,580
- Columns: 7

Key columns include:
- Brand
- Variety
- Style
- Country
- Stars

## Data Cleaning
- Removed the `Top Ten` column (not needed for analysis)
- Converted `Stars` from object to numeric
- Filled missing values in `Style` with `"Pack"` after verification

## Analysis & Visualizations
- Bar charts for top reviewed brands and countries
- Distribution of ramen styles
- Word cloud generated from the top 100 highest-rated ramen varieties

## Project Structure
