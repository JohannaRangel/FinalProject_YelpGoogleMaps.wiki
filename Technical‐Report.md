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
During the first sprint, our focus will be on the initial project setup. This process will encompass various crucial activities to establish a solid foundation:

In Local Computers:
* Development Environment Configuration.
* Installation and Configuration of Key Tools and Technologies.
* Preliminary Data Collection and Exploratory Analysis.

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

[:arrow_up: **GO TO INDEX**](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/wiki/Technical%E2%80%90Report#index) 

***

# Sprint 2: Data Ingest & Process

In this stage of the project, we will focus on constructing the infrastructure that will underpin our data analysis, using pipelines to execute the ETL process. Our objective is to implement a robust architecture that ensures batch and incremental data loads, leveraging cloud services tools GCP. To achieve this, it will be crucial to employ these technologies to maximize their capacity and efficiency.

Additionally, a dashboard will be created to validate data and the connection with the Data Warehouse (DW). A simplified version of the final dashboard will be delivered in a template, incorporating some of the preliminary visualizations.

Regarding the Machine Learning products, models will be implemented in the cloud, and test versions with reduced datasets will be created and it is planned for the next sprint to deploy them with streamlit.

On Cloud:
* Development Environment Configuration and System Architecture.
* Detailed Exploratory Analysis
* Development of Machine Learning Models, Training and Model Adjustment, Testing and Performance Evaluation.

## Architecture and Pipeline in Google Cloud Platform

The selected cloud platform for developing our project was Google Cloud Platform (GCP), and we made this choice based on the following reasons:

* **Previous Experience and Knowledge:**
We opted for Google Cloud Platform (GCP) due to our familiarity and previous experience with it, gained through free workshops received during the Henry Bootcamp by some of its alumni. This initial exposure provided us with valuable insights into the effectiveness and versatility of the platform.

* **Market Demand:**
The decision to choose this platform not only aligns with our current needs but also strategically positions us to meet the demands of the job market, where expertise in GCP is highly valued.

* **Integration with Google Tools:**
The seamless integration of GCP with other Google tools, such as Looker, was a decisive factor. This capability enables us to create interactive dashboards that update in real-time, enhancing agility and facilitating data-driven decision-making.

* **Ease of Use and Broad Functionality:**
GCP stood out for its intuitive interface and extensive range of features. Ease of use translates to a smoother learning curve for our team, while the breadth of functionality provides the flexibility needed to address various aspects of our project.

* **Free Tier with No Time Limit:**
The GCP free tier option, without time restrictions, provides us with a development environment without initial financial concerns. This allows us to explore and develop our project effectively, without the pressure of significant costs in the initial stages.

<p align="center">
  <img src="https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/assets/GCP.drawio.png" width="800" alt="platform">
</p>

[:arrow_up: **GO TO INDEX**](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/wiki/Technical%E2%80%90Report#index)

***
# Sprint 3: Data Analysis and Machine Learning

In the third sprint, which marks the culmination of the project, the presentation of the final results will take place. This sprint will focus on the following key activities:

Presentation of Final Results:
A comprehensive presentation of the final results obtained during the project will be conducted, highlighting the most significant findings and conclusions derived from the data analysis and the use of machine learning models.

Detailed Demonstration of Machine Learning Models:
A detailed demonstration of the machine learning models developed during the previous sprints will be carried out. This will include explanations of the methodology, training, and performance of the models.

Project Analysis and Conclusions:
Detailed analyses and conclusions obtained throughout the project will be presented and discussed. This may include identified trends, relevant patterns, and any valuable insights derived from data exploration and the application of machine learning models.

Comprehensive Review with the Client:
A thorough review with the client will be conducted to ensure alignment of the results obtained with the initial objectives of the project. During this review, potential final adjustments will be discussed, and any client questions or concerns will be addressed.

Final Adjustments and Project Closure:
Final adjustments will be made based on client feedback and any aspects identified during the final presentation. The project will be formally closed, and the obtained results will be delivered to the client.

This sprint represents the final phase of the project, where the results obtained will be comprehensively presented, and client satisfaction will be ensured before the formal closure of the project.

<br /> 

[:arrow_up: **GO TO INDEX**](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/wiki/Technical%E2%80%90Report#index) 

***












