Final LLM Assessment: Employee Sentiment Analysis
This repository contains a solution for the Final LLM Assessment practical task. The project analyzes a dataset of employee emails to identify sentiment, rank employees, predict sentiment trends, and identify potential flight risks.

Project Structure
assessment_project.py: A Python script containing the complete data analysis pipeline. It performs sentiment analysis, EDA, data visualization, employee ranking, flight risk identification, and linear regression modeling.

README.md: This file, which provides a guide to setting up and using the project.

.env.example: An example environment file (if applicable for a project).

test(in).csv: The dataset file used for the analysis.

Setup Instructions
Clone the repository:

git clone <your_github_repo_link>
cd final-llm-assessment

Create a virtual environment (optional but recommended):

python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`

Install the required libraries:

pip install pandas textblob scikit-learn matplotlib seaborn

You may also need to download the Natural Language Toolkit (NLTK) package for TextBlob to work correctly.

# In a Python console or a separate script
import nltk
nltk.download('punkt')
nltk.download('vader_lexicon')

Usage Instructions
Place the test(in).csv dataset file in the same directory as the assessment_project.py script.

Run the script from your terminal:

python assessment_project.py

The script will print various insights and generate several data visualizations (plots) that will be saved to your working directory.

Methodology
1. Sentiment Labeling
The TextBlob library was used to compute a sentiment polarity score for each email body.

A custom function was applied to label each score as 'Positive', 'Negative', or 'Neutral' based on defined thresholds.

2. EDA and Data Visualizations
The script prints key statistics about the data, such as shape and missing values.

A bar chart visualizes the overall distribution of sentiment labels.

3. Monthly Sentiment Scoring
Email dates were converted to a 'Year-Month' format.

The average sentiment score was calculated for each month to track sentiment trends over time.

4. Employee Ranking
Employees were ranked based on the average sentiment score of their emails.

This provides a quick way to identify employees who consistently express more positive or negative sentiments.

5. Flight Risk Identification
A simple heuristic model was used to identify potential flight risks. Employees with a low average sentiment score and a high volume of communication were flagged. These thresholds can be adjusted as needed.

6. Linear Regression Model
A linear regression model was built on the monthly average sentiment scores.

The model predicts future sentiment trends, which can be used for proactive HR planning.

This project is a strong starting point for more in-depth HR analytics and can be expanded with more sophisticated models and features.
