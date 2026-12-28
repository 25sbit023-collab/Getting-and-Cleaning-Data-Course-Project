# Getting and Cleaning Data - Course Project

This repository contains the course project for Getting and Cleaning Data.

## Files

- `run_analysis.R` - R script that cleans and tidies the Human Activity Recognition dataset
- `FinalData.txt` - Tidy dataset created by run_analysis.R
- `CodeBook.md` - Describes the variables in FinalData.txt

## What the script does

1. Merges the training and test sets into one dataset
2. Extracts only the measurements on the mean and standard deviation
3. Uses descriptive activity names (WALKING, SITTING, etc.)
4. Labels the dataset with descriptive variable names
5. Creates a second, tidy dataset with the average of each variable for each activity and each subject

## How to run

1. Download the UCI HAR Dataset and unzip it in your working directory
2. Run `run_analysis.R` in R / RStudio
3. It will create `FinalData.txt`

## Output

`FinalData.txt` has 180 rows (30 subjects x 6 activities) and 68 columns:
subject, activity, and 66 averaged measurements.
