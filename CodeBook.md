# CodeBook

## Dataset
FinalData.txt - Tidy dataset from the Human Activity Recognition Using Smartphones Dataset.

## Dimensions
180 rows, 68 columns.
180 = 30 subjects x 6 activities.

## Variables

- `subject` - Person ID, 1 to 30
- `activity` - Activity name: WALKING, WALKING_UPSTAIRS, WALKING_DOWNSTAIRS, SITTING, STANDING, LAYING

## Measurements (66 columns)
All other columns are the average of each measurement, grouped by subject and activity.

They come from accelerometer and gyroscope signals:

- `tBodyAcc-mean()-X`, `tBodyAcc-mean()-Y`, `tBodyAcc-mean()-Z` - Body acceleration, mean
- `tBodyAcc-std()-X`, `tBodyAcc-std()-Y`, `tBodyAcc-std()-Z` - Body acceleration, standard deviation
- `tGravityAcc-mean()` / `tGravityAcc-std()` - Gravity acceleration
- `tBodyAccJerk-mean()` / `tBodyAccJerk-std()` - Body acceleration jerk
- `tBodyGyro-mean()` / `tBodyGyro-std()` - Body gyroscope
- `tBodyGyroJerk-mean()` / `tBodyGyroJerk-std()` - Body gyroscope jerk
- `tBodyAccMag-mean()` / `tBodyAccMag-std()` - Body acceleration magnitude
- `tGravityAccMag-mean()` / `tGravityAccMag-std()` - Gravity acceleration magnitude
- `tBodyAccJerkMag-mean()` / `tBodyAccJerkMag-std()` - Body acceleration jerk magnitude
- `tBodyGyroMag-mean()` / `tBodyGyroMag-std()` - Body gyroscope magnitude
- `tBodyGyroJerkMag-mean()` / `tBodyGyroJerkMag-std()` - Body gyroscope jerk magnitude
- `fBodyAcc-mean()` / `fBodyAcc-std()` - Frequency domain body acceleration
- `fBodyAccJerk-mean()` / `fBodyAccJerk-std()` - Frequency domain body acceleration jerk
- `fBodyGyro-mean()` / `fBodyGyro-std()` - Frequency domain body gyroscope
- `fBodyAccMag-mean()` / `fBodyAccMag-std()` - Frequency domain body acceleration magnitude
- `fBodyAccJerkMag-mean()` / `fBodyAccJerkMag-std()` - Frequency domain body acceleration jerk magnitude
- `fBodyGyroMag-mean()` / `fBodyGyroMag-std()` - Frequency domain body gyroscope magnitude
- `fBodyGyroJerkMag-mean()` / `fBodyGyroJerkMag-std()` - Frequency domain body gyroscope jerk magnitude

Each `mean()` column is a mean value, each `std()` column is a standard deviation.
Prefix `t` = time domain, `f` = frequency domain.

## How it was created
run_analysis.R merges train/test data, keeps only mean/std measurements,
replaces activity numbers with names, and averages each variable by subject and activity.
