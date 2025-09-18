# Class 1 Survey Data Analysis

## Project Description
This repository contains my HW5 submission for Advanced Data Analysis. 
It includes the Class 1 survey dataset and a fully annotated R Markdown file that imports, cleans, and summarizes the data.
The purpose is to practice real-world data analysis and documentation in R.

## Files Included
- `class1_survey.csv`: Cleaned version of the Class 1 survey dataset
- `analysis_code.Rmd`: R script used to summarize and visualize the data
- `README.md`: This file

## What the Code Does
-Imports the survey dataset directly from the course GitHub link

-Renames the first 27 variables to shorter, descriptive names

-Determines the number of rows (observations) and columns (variables)

-Displays and counts variable types (factor, numeric, character, etc.)

-Cleans birthday (bday) and birth month (bmonth) values into numeric form

-Creates a new variable bseason (Winter, Spring, Summer, Fall)

-Generates tables of months × seasons and totals by season

-Answers the question: Which season is the most common birth season among classmates?

-Saves a cleaned dataset (class1_survey_clean.csv)
##Dataset Description
Name: Class 1 Survey (Fall 2025)

Source: Provided via course GitHub repository

Variables used: bday, bmonth, plus preference/demographic questions

Cleaning steps: Converted mixed text/number month/day entries into numeric; restricted days to 1–31 and months to 1–12; unusual values set to NA

## How to Run the Code
1. Download or clone this repository to your computer
2. Open `analysis_code.Rmd` in RStudio
3. Make sure your working directory is set to the folder where the files are saved
4. Run the script

## Author
- Name: Sridharan Gopalsamy Ramaswamy
- Course: Advanced Data Analysis  
- Date: Septemeber 2025
