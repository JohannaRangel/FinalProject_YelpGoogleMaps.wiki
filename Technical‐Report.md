This report provides a detailed overview of the technical steps undertaken, ranging from defining the architecture to implementation. It outlines the challenges overcome and presents key technical results, with a perspective towards the planned next technical steps.

## Project Context and Challenge

In a simulated work environment, our challenge lies in effective collaboration, individual autonomy, and the development of data products in response to the requirements of the Product Owner. Team coordination and decision-making are essential to overcome obstacles and meet milestones.

## Technical Objectives

* Formulate a project proposal based on the analysis of the theme and available data.
* Coordinate effectively to leverage individual strengths and achieve synergy in the development of data products.
* Complete critical tasks to progress according to the plan in all stages of the project.
* Produce tangible and intangible deliverables reflecting progress and the achievement of specific objectives throughout the development.

## Index
[Sprint 1: Project Launch](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/wiki/Technical%E2%80%90Report#sprint-1-project-launch)<br /> 
[Sprint 2: Data Ingest & Process](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/wiki/Technical%E2%80%90Report#sprint-2-data-ingest--process)
<br /> 
***

# Sprint 1: Project Launch

## Industry Selection

We conducted a preliminary analysis of the data in the review datasets from both Google and Yelp. As a result, we generated the CSV files [G_industry_frequency.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/G_industry_frequency.csv) and [Y_industry_frequency.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/Y_industry_frequency.csv), through which we observed the _frequency by category_. This process led us to select the **"Beauty"** industry.

## Category Selection

After choosing the industry, our focus shifted to selecting _all categories related to the Beauty industry_, resulting in the creation of this files: [Y_beauty_categories.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/Y_beauty_categories.csv) and [G_beauty_categories.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/G_beauty_categories.csv).

## Company and Review Filtering

After filtering categories related to the Beauty industry, we selected the _top 100 companies_ with the highest number of reviews on each platform, resulting in the creation of the files [Y_top_100_reviews.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/Y_top_100_reviews.csv) and [G_top_100_reviews.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/G_top_100_reviews.csv). Finally, we merged this data and obtained the review _frequency by business names_ on both platforms, resulting in a _top 25_ list [(top_25_merge.csv)](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/top_25_merge.csv) of potential candidates for our project.

## Target Audience

After obtaining the top 25 list of potential clients, we turned to the web to gather public information about the 15 businesses with the most reviews. After verifying websites, social media, financial information, and other data, we decided to select **Ulta Beauty** as the company to offer our data consulting services.

By having Ulta Beauty selected, the "business and reviews" data was joined to consolidate the data in a single file and have an overview only with the columns that in principle we would be left to work with, see files: [Y_ulta_beauty.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/Y_ulta_beauty.csv), [G_ulta_beauty.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/G_ulta_beauty.csv). While the file [estados-abreviaturas.csv](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/datasets/csv/estados-abreviaturas.csv), we use it to normalize the names of the states.<br />
<br /> 

[:arrow_up: **GO TO INDEX**](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/wiki/Technical%E2%80%90Report/_edit#index) 

***

# Sprint 2: Data Ingest & Process

In this stage of the project, we will focus on constructing the infrastructure that will underpin our data analysis, using pipelines to execute the ETL process. Our objective is to implement a robust architecture that ensures batch and incremental data loads, leveraging cloud services tools GCP. To achieve this, it will be crucial to employ these technologies to maximize their capacity and efficiency.

Additionally, a dashboard will be created to validate data and the connection with the Data Warehouse (DW). A simplified version of the final dashboard will be delivered in a template, incorporating some of the preliminary visualizations.

Regarding the Machine Learning products, models will be implemented in the cloud, and test versions with reduced datasets will be created and it is planned for the next sprint to deploy them with streamlit.<br /> 

<p align="center">
  <img src="https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/assets/GCP.drawio.png" width="800" alt="platform">
</p>

[:arrow_up: **GO TO INDEX**](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/wiki/Technical%E2%80%90Report/_edit#index)

***







