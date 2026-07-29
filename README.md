# Spotify 2023 Most Popular Songs Analysis
## Project Overview
This project explores the characteristics of the most popular songs on Spotify using the Spotify Most Streamed Songs 2023 dataset from Kaggle.  

The goal of this project was not only to build an interactive Power BI dashboard but also to perform a complete data analysis workflow—from data cleaning and transformation to identifying patterns and drawing data-driven conclusions.  

Dataset: https://www.kaggle.com/datasets/nelgiriyewithana/top-spotify-songs-2023  

## Business Questions
This analysis was designed to answer the following questions:
- Which songs and artists have the highest number of streams?
- Is there a relationship between danceability and song popularity?
- Does a song's energy level affect its streaming performance?
- Are solo songs or collaborations more popular among listeners?
- Are the most streamed songs equally represented across major streaming platforms?

## Tools Used
Microsoft Excel
- Data cleaning
- Pivot Tables
Power BI
- Data transformation (Power Query)
- DAX
- Data visualization

## Data Preparation
Before building the dashboard, the dataset was prepared and cleaned.  

<img width="1857" height="625" alt="Снимок экрана 2026-07-29 143954" src="https://github.com/user-attachments/assets/ffae4df4-9e5b-489f-8b03-b59f72235d8c" />


The main preprocessing steps included:
- Importing the dataset into Excel and resolving import issues.
- Checking for duplicate records.
- Removing unnecessary spaces (TRIM).
- Reviewing the dataset for inconsistent or incorrect values.
- Creating Pivot Tables to prepare aggregated data for visualization.

<img width="511" height="263" alt="Снимок экрана 2026-07-29 144132" src="https://github.com/user-attachments/assets/2ec60af3-a675-4caa-b9f0-f1b5f3765c22" />

- Performing additional transformations in Power Query during dashboard development.

## Data Transformation
Several additional transformations were required to improve the analysis.

### Custom Columns

Created custom columns for:
- Danceability Groups  

<img width="1142" height="691" alt="Снимок экрана 2026-07-29 144836" src="https://github.com/user-attachments/assets/98b7823c-bc6b-4e90-9be8-be305a36bdb7" />

- Energy Groups    

<img width="1145" height="682" alt="Снимок экрана 2026-07-29 144956" src="https://github.com/user-attachments/assets/112170cb-100d-4987-9cb7-8a9beaba35bd" />

Grouping continuous values into bins made it easier to identify trends in streaming performance.

Another column was created to classify songs into:
- Solo
- Collaboration

``` =ЕСЛИ(C:C=1;"Solo";(ЕСЛИ(C:C>=2;"Collaboration"))) ```

## Data Issues
During development, a formatting issue was identified in the Deezer playlist column.

Values such as 1,800 were incorrectly interpreted by Power BI as 1.8, resulting in inaccurate visualizations. After correcting the number format, the dashboard displayed the data correctly.

## Dashboard

<img width="1302" height="728" alt="Снимок экрана 2026-07-29 125331" src="https://github.com/user-attachments/assets/58861927-09d8-44c4-8b0a-6c5bc9f4a405" />

## Key Findings
### Most Popular Songs & Artists
Blinding Lights, Shape of You, and Someone You Loved are the most streamed songs in the dataset. Among the top artists are both solo performers and collaborations, showing that joint projects between well-known artists can achieve exceptional streaming success.

### Danceability vs. Streams
Songs with a danceability level between 70% and 80% receive the highest number of streams. This suggests that listeners tend to favor songs that are highly danceable, although extremely high danceability does not necessarily lead to greater popularity.

### Energy vs. Streams
The most successful songs generally have a moderately high energy level (60–80%). Songs with either very low or very high energy tend to receive fewer streams.

### Solo vs. Collaboration
Solo songs outperform collaborations both in total streams and median streams (334M vs. 237M), indicating that a typical solo track is more popular among listeners. However, many of the highest-streamed artists are collaborations, suggesting that joint releases by famous artists frequently become global hits.

### Cross-Platform Presence
The most popular songs appear across all major streaming platforms, but Spotify contains significantly more playlist placements than Apple Music or Deezer. This highlights Spotify's dominant role in promoting today's biggest music hits.

## Skills Demonstrated
- Data Cleaning
- Data Validation
- Data Transformation
- Power Query
- Excel Pivot Tables
- DAX
- Data Visualization
- Dashboard Design
- Exploratory Data Analysis (EDA)
- Data Storytelling
