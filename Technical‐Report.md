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
[Sprint 2: Data Ingest & Process](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/wiki/Technical%E2%80%90Report#sprint-2-data-ingest--process)<br /> 
[Sprint 3: Data Analysis and Machine Learning](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/wiki/Technical%E2%80%90Report#sprint-3-data-analysis-and-machine-learning)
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

The cloud platform selected to develop our project was Google Cloud Platform (GCP), and we made this choice for the following reasons:

* **Slight familiarity with some services:** During the Henry Bootcamp some graduates kindly taught free GCP workshops based on their capstone project experiences. This initial exposure provided us with valuable information about the effectiveness and versatility of the platform.

* **Market Demand:** The decision to choose this platform not only aligns with our current needs but also strategically positions us to meet the demands of the labor market, where GCP experience is highly valued.

* **Ease of use and extensive functionality:** GCP stood out for its intuitive interface and wide range of functions. The ease of use means a smoother learning curve for our team, while the breadth of functionality provides the flexibility to address various aspects of our project.

* **Free Tier:** Google Cloud Platform offers free tier services and products ($300 in free credits). This allows us to explore and develop our project effectively, without the pressure of significant costs in the initial stages.

<p align="center">
  <img src="https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/assets/GCP.png" width="800" alt="platform">
</p>

[:arrow_up: **GO TO INDEX**](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/wiki/Technical%E2%80%90Report#index)

***
# Sprint 3: Data Analysis and Machine Learning

In the third sprint, which marks the culmination of the project, the final results will be presented. Technically, the sprint will focus on the following key activities:

## Building and Training Machine Learning Models
<details>
 
  **<summary>Sentiment Analysis Model for Ulta Beauty</summary>**  
<div id='id0' /> 
In this project, we have employed a pretrained transformer-based model from the Hugging Face model hub. Below, I detail key aspects regarding the choice and application of this model:

### 1. Choice of Pretrained Model:
   - **Transformers and Hugging Face:** Transformer-based models have demonstrated excellent results in natural language processing tasks, such as sentiment analysis. Hugging Face provides a robust and diverse library of pretrained models, making it easy to select one that suits our specific needs.

### 2. Model Used:
   - **Transformer Model for Sentiment Analysis:** A pretrained model specialized in sentiment analysis was selected. These models learn contextual representations of words and sequences, better capturing the complexity of expressions in the text.

### 3. Libraries and Tools:
   - **Data Processing Libraries:** Pandas played a crucial role in efficiently handling data, allowing the loading and merging of Yelp and Google datasets.
   - **Transformers and Torch:** The transformers library facilitated obtaining and loading the pretrained model. Integration with PyTorch (torch) enabled deep learning operations, ensuring effective application of the model.

### 4. Workflow:
   - **Data Loading and Preprocessing:** An initial phase of data loading and preprocessing was implemented to ensure the validity of text reviews before applying the model.
   - **Application of Sentiment Analysis Model:** The pretrained model was used to assess the sentiment of each review, assigning corresponding labels.
   - **Results Storage:** The dataset was updated with generated sentiment labels and saved to a new table in BigQuery.

### 5. Performance and Future Improvements:
   - **Performance Evaluation:** We did not conduct the model evaluation ourselves as it is a pretrained model; however, as part of our research, we analyzed the published metrics, which are shared below. For more details, please refer to the following link: [Hugging Face](https://huggingface.co/Kaludi/Reviews-Sentiment-Analysis).

_**Training Procedure**_
- Learning Rate: 1e-5
- Batch Size: 32
- Warmup: 600
- Max Sequence Length: 128
- Number of Training Epochs: 10.0

_**Validation Metrics**_
- Loss: 0.159
- Accuracy: 0.952
- Precision: 0.965
- Recall: 0.938
- AUC: 0.988
- F1: 0.951
* **Possible Improvements:** Areas for possible improvements were identified, such as fine-tuning the model in the specific context of Ulta Beauty and considering advanced techniques for handling imbalances in sentiment classes.

### Conclusion: 
The implemented sentiment analysis model provides a solid foundation for understanding user perceptions of Ulta Beauty. Its selection, combined with a structured workflow, represents a crucial step towards extracting meaningful information from reviews. The ability to enhance and adapt the model supports future iterations to ensure its continued effectiveness in sentiment analysis in this specific domain.
<p align="center">
  <img src="https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/assets/app_sentimiento.png" width="400" alt="platform">
</p>
<br />

[Up](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/wiki/Technical%E2%80%90Report#1-choice-of-pretrained-model)

</details>


<details>
 
  **<summary>Topic Detection Model for Beauty Reviews</summary>**  
<div id='id1' /> 
As machine learning engineers, the implementation of a topic detection model for beauty reviews is a crucial component in the analysis and understanding of textual data. Below, we provide a detailed analysis of the model used and critical aspects of its implementation:

### 1. Model Selection: Latent Dirichlet Allocation (LDA)
   - **Reasons for Selection:** We opted for the Latent Dirichlet Allocation (LDA) model due to its effectiveness in identifying latent topics in extensive and diverse textual datasets, such as beauty reviews. LDA is particularly suitable for revealing underlying patterns in unlabeled data.

### 2. Tools and Libraries:
   - **Scikit-Learn and NLTK:** We utilized Scikit-Learn to implement text vectorization with CountVectorizer and the application of LDA. NLTK was employed for stopwords removal and tokenization.
   - **Streamlit:** Integrated to create an interactive user interface, enabling dynamic filtering and visualization of results.
   - **Matplotlib and Seaborn:** Used for generating bar plots that visualize the model results.

### 3. Text Preprocessing:
   - **Lemmatization and Stopwords Removal:** A comprehensive preprocessing of the text was performed, including lemmatization and removal of stopwords. This ensures a more consistent and meaningful representation of words in the corpus.

### 4. Workflow:
   - **Data Loading and Filtering:** The beauty reviews dataset is loaded, and interactive options are provided to filter data based on specific criteria (e.g., year, city, etc.).
   - **Vectorization with CountVectorizer:** Processed reviews are converted into a term-document matrix using CountVectorizer.
   - **Application of LDA:** LDA is applied to identify topics in reviews, assigning keywords to each topic.
   - **Visualization with WordClouds and Bar Plots:** Word clouds are generated to visualize the most frequent words in each topic. Additionally, bar plots highlight the key words and their weights in each identified topic.

### 5. Interpretation and Enhancements:
   - **Results Interpretation:** A detailed interpretation of results is provided, focusing on keywords and the distribution of topics.
   - **Possible Enhancements:** Areas for possible improvements are identified, such as exploring more advanced models, adjusting model parameters, and applying additional techniques for analysis refinement.

### 6. Continuous Integration and Future Applications:
   - **Deployment with Streamlit:** The integration of Streamlit enables interactive deployment, facilitating continuous exploration of results.
   - **Dynamic Analysis:** Continuous integration of the model is encouraged to analyze new reviews and maintain an updated understanding of evolving topics.

### Conclusion:
The implementation of the topic detection model using LDA provides a valuable tool to explore and understand discussions in beauty reviews. The combination of natural language processing techniques, attractive visualizations, and interactive tools contributes to a thorough and accessible analysis. This approach effectively supports the extraction of meaningful information, offering a detailed perspective on predominant topics in reviews and paving the way for future iterations and improvements in text analysis.

<p align="center">
  <img src="https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/assets/app_topic.png" width="600" alt="platform">
</p>

<br />

[Up](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/wiki/Technical%E2%80%90Report#1-model-selection-latent-dirichlet-allocation-lda)
</details>


<details>
 
  **<summary>Development of a Dashboard with Key Performance Indicators</summary>**  
<div id='id2' /> 
In this project, our team used Power BI as the main tool for data visualization and analysis. We established a import direct connection with Google BigQuery for the efficient import of relevant datasets.

The DAX (Data Analysis Expressions) measures in Power BI played a crucial role in creating custom calculations and metrics. These measures allowed us to perform more advanced and tailored analyses on the imported data, offering significant flexibility in presenting key information.

We designed the import process from Google BigQuery to optimize efficiency and speed, ensuring real-time data updates on the dashboard. This ensures that decisions are based on up-to-date and accurate information.

The creation of the dashboard focused on providing an intuitive visual interface for end-users. We utilized various graphical visualizations, such as charts and maps, to effectively represent insights derived from the data.

Furthermore, we implemented specific Key Performance Indicators (KPIs) to measure performance and the achievement of key objectives. These indicators provide a quick and clear overview of the current status, enabling users to assess performance effectively.

In summary, the collaborative efforts of our team using Power BI, DAX measures, and the direct connection with Google BigQuery facilitated the creation of an interactive and efficient dashboard. We delivered a powerful tool to users for making informed decisions based on real-time data.

<br />

<p align="center">
  <img src="https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/blob/main/assets/app_dashboard.png" width="800" alt="platform">
</p>
</details>

<br /> 

[:arrow_up: **GO TO INDEX**](https://github.com/JohannaRangel/FinalProject_YelpGoogleMaps/wiki/Technical%E2%80%90Report#index) 

***












