# Sprint 1: Project Launch

## Industry Selection

We conducted a preliminary analysis of the data in the review datasets from both Google and Yelp. As a result, we generated the CSV files [G_industry_frequency.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/G_industry_frequency.csv) and [Y_industry_frequency.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/Y_industry_frequency.csv), through which we observed the _frequency by category_. This process led us to select the **"Beauty"** industry.

## Category Selection

After choosing the industry, our focus shifted to selecting _all categories related to the Beauty industry_, resulting in the creation of this files: [Y_beauty_categories.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/Y_beauty_categories.csv) and [G_beauty_categories.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/G_beauty_categories.csv).

## Company and Review Filtering

After filtering categories related to the Beauty industry, we selected the _top 100 companies_ with the highest number of reviews on each platform, resulting in the creation of the files [Y_top_100_reviews.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/Y_top_100_reviews.csv) and [G_top_100_reviews.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/G_top_100_reviews.csv). Finally, we merged this data and obtained the review _frequency by business names_ on both platforms, resulting in a _top 25_ list [(top_25_merge.csv)](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/top_25_merge.csv) of potential candidates for our project.

## Target Audience

After obtaining the top 25 list of potential clients, we turned to the web to gather public information about the 15 businesses with the most reviews. After verifying websites, social media, financial information, and other data, we decided to select **Ulta Beauty** as the company to offer our data consulting services.

<p align="center">
  <img src="https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/assets/target_audience.png" width="400" alt="target">
</p>

By having Ulta Beauty selected, the "business and reviews" data was joined to consolidate the data in a single file and have an overview only with the columns that in principle we would be left to work with, see files: [Y_ulta_beauty.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/Y_ulta_beauty.csv), [G_ulta_beauty.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/G_ulta_beauty.csv). While the file [estados-abreviaturas.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/estados-abreviaturas.csv), we use it to normalize the names of the states.

# Sprint 2: Data Ingest & Process

