
# 1. Analysis on Hospital ranking parameters
## Retrieving the dataset from the source data.medicare.com

1. Downloaded the latest(2019) Hospital General Information.csv from data.medicare.gov

2. Uploaded the dataset on to the S3 bucket in the folder (/gt-data-analytics-2020/MedicareDataAnalysis/HospitalData)

3. On main.py, Import the required modules for establishing connection with AWS S3 bucket along with config file containing awskey and secret key. Created a class DataLoader and method LoadFile() that can download a file from S3 bucket and create a file handle object.

4. Using the DataLoader.LoadFile() method imported(inherited) from main.py, created an object

       hospitalgeneraldata=DataLoader.LoadFile(FileHospitalGeneralData)

## Cleaning of the dataset
1. Considering the parameters used to measure the Hospital overall rating, extracted the following columns into another dataset

       1. Effectiveness of care national compare
       2. Timeliness of care national compare
       3. Efficient use of medical imaging national compare
       4. Patient experience national compare
       5. Readmission national compare

2. The columns in the consolidated dataset had "Not Available" values and the rows containing these values were deleted. 

3. Column names were shortened to exclude the string "national compare" which is redundant among all columns

## Hospital Overall Ratings dataset 

1. Created another dataframe extracting the column "Hospital Overall Rating" from the file object. 

2. Cleaned the dataset to exclude "Not available" values 

3. Extracted the count of number of hospitals under each Rank category using seriesRatings.str.count() 

4. Created a Ranking_df with the counts of each rank.

5. Extracted the count of number of hospitals scored for each of the five measure parameter under the below categories:

       1. Above the national average
       2. Below the national average
       3. Same as the national average

6. Create a 5x3 dataframe (Count_summary_df) with the count values under each category for all five parameters.

## Plotting the summarized data

1. Pie Plots displaying the summarized information on hospital ranking parameters

      [Pie Charts Percentage Image](https://github.com/ishanku/MedicareDataAnalysisProject/blob/Roopa-branch/output/Pie-Charts-Percentage.png) 

2. Stacked bar plots displaying the number of hospitals categorized as above, below and same as national average.
       
      [Measures National Compare](https://github.com/ishanku/MedicareDataAnalysisProject/blob/Roopa-branch/output/Measures-National-Compare.png)
       
3. Bar plot displaying under the number of hospitals ranked overall.
   
      [Hospital Overall Ranking](https://github.com/ishanku/MedicareDataAnalysisProject/blob/Roopa-branch/output/Hospital-Overall-Ranking.png)

# 2. Analysis on Hospital rating from 2016 to 2019

 ## Retrieving the dataset from the source data.medicare.com
    
   i. Downloaded the Hospital General Information.csv from data.medicare.gov archives of 2016, 2017, 2018 and 2019
   
   ii. Uploaded the datasets on to the S3 bucket in the folder (/gt-data-analytics-2020/MedicareDataAnalysis/HospitalData)
   
   iii. On main.py, Import the required modules for establishing connection with AWS S3 bucket along with config file containing awskey and secret key. Created a class DataLoader and method LoadFile() that can download a file from S3 bucket and create a file handle object.
   
   iv. Using the DataLoader.LoadFile() method imported(inherited) from main.py, created an object
   
           hg2019_df=DataLoader.LoadFile(FileHospitalGeneralData)
           hg2018_df=DataLoader.LoadFile(FileHG_2018)
           hg2017_df=DataLoader.LoadFile(FileHG_2017)
           hg2016_df=DataLoader.LoadFile(FileHG_2016)
           
   v. Considering the parameters used to measure the Hospital overall rating, extracted the following columns into another dataset
           
           1. Effectiveness of care national compare
           2. Timeliness of care national compare
           3. Efficient use of medical imaging national compare
           4. Patient experience national compare
           5. Readmission national compare
    
   ## Cleaning of the datasets:
   1. The columns in the consolidated dataset had "Not Available" values and the rows containing these values were deleted.
   2. Column names were shortened to exclude the string "national compare" which is redundant among all columns
       
   ## Hospital Overall Ratings datasets:
   1. Created dataframes extracting the column "Hospital Overall Rating" from each file object. 
   2. Cleaned the dataset to exclude "Not available" values
   3. Extracted the count of number of hospitals under each Rank category using seriesRatings.str.count()
   4. Created a Ranking_df with the counts of each rank for each year.
    
   - Extracted the count of number of hospitals scored for each of the five measure parameter under the below categories:
           
           1. Above the national average
           2. Below the national average
           3. Same as the national average
      
   ## Plotting the summarized data
   - Line graph displaying the trend in number of hospitals in each rank from 2016 to 2019
   
        [2016-2019 Hospitals Rating trends](https://github.com/ishanku/MedicareDataAnalysisProject/blob/master/output/2016-2019hospitalRatings.png) 
  
   - Stacked bar plots displaying the number of hospitals rated for their Effectiveness of care, Timeliness of care, Efficient use of medical imaging, Patient Experience and Readmission
           
       [Effectiveness of care](https://github.com/ishanku/MedicareDataAnalysisProject/blob/master/output/Effectiveness-of-care.png)
       
       [Timeliness of care](https://github.com/ishanku/MedicareDataAnalysisProject/blob/master/output/Timeliness-of-care.png)
       
       [Efficient use of Medical imaging](https://github.com/ishanku/MedicareDataAnalysisProject/blob/master/output/Efficient-use-of-medical-imaging.png)
       
       [Patient Experience](https://github.com/ishanku/MedicareDataAnalysisProject/blob/master/output/Patient-experience.png)
   
        [Readmission](https://github.com/ishanku/MedicareDataAnalysisProject/blob/master/output/Readmission.png)