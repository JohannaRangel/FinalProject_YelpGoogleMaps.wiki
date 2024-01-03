# Sprint 1: Data Ingest & Process

## Industry Selection

We conducted a preliminary analysis of the data in the review datasets from both Google and Yelp. As a result, we generated the CSV files [G_industry_frequency.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/G_industry_frequency.csv) and [Y_industry_frequency.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/Y_industry_frequency.csv), through which we observed the frequency by category. This process led us to select the **"Beauty"** industry.

## Category Selection
After choosing the industry, our focus shifted to selecting all categories related to the Beauty industry, resulting in the creation of this files: [Y_beauty_categories.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/Y_beauty_categories.csv) and [G_beauty_categories.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/G_beauty_categories.csv).

## Company and Review Filtering

After filtering categories related to the Beauty industry, we selected the top 100 companies with the highest number of reviews on each platform, resulting in the creation of the files [top_100_reviews_yelp.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/top_100_reviews_yelp.csv) and [top_100_reviews_google.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/top_100_reviews_google.csv). Finally, we merged this data and obtained the review frequency by business names on both platforms, resulting in a top 25 list [(top_25_merge.csv)](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/top_25_merge.csv) of potential candidates for our project.