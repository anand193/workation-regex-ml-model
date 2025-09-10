# workation-regex-ml-model
"Workation Price Prediction using Regex-based feature engineering and ML models (Random Forest, XGBoost)"

📌 Project Overview

This project focuses on predicting the per person price of travel packages using the Workation Price Prediction Challenge dataset. The dataset contains rich information about travel itineraries, destinations, hotels, flights, and package details.

The main objective was to analyze the dataset, extract useful features, and build predictive models to estimate the tour package price.

📂 Dataset Description

The dataset contains the following key columns:

Uniq Id – Unique identifier per row

Package Name – Tour package name

Package Type – Category/type of tour

Destination – Travel destination

Itinerary – Complete itinerary details

Places Covered – Places included in itinerary

Travel Date – Date of travel

Hotel Details – Hotel stay information

Start City – Starting location of journey

Airline & Flight Stops – Flight details

Meals – Inflight meals/services

Sightseeing Places Covered – Details of sightseeing itinerary

Cancellation Rules – Policy for cancellations

Per Person Price (Target) – Price per person for the package

⚙️ Approach & Methodology
🔹 Data Cleaning & Feature Engineering

Used Regex to extract meaningful information from complex text columns.

Created new features such as:

Destination Count

Airline Count

Total Nights

Sightseeing Places Count

Average Hotel Ratings

Day, Month, Year (from travel date)

🔹 Exploratory Data Analysis (EDA)

Identified trends in destinations, airlines, hotels, and pricing.

Analyzed impact of travel month, hotel ratings, and sightseeing on pricing.

🔹 Predictive Modeling

Implemented Random Forest Regressor and XGBoost Regressor.

Evaluated performance using metrics such as:

RMSE (Root Mean Squared Error)

🚀 Technologies Used

Python (pandas, numpy, regex, scikit-learn, xgboost, matplotlib, seaborn)

Jupyter Notebook for experimentation and EDA

📈 Results & Insights

Feature engineering significantly improved model performance.

Random Forest outperformed XGBoost  in predictive accuracy.

Hotel ratings, number of destinations, and sightseeing places were strong predictors of package price.

📌 Key Learnings

Importance of text parsing & regex in extracting hidden insights.

How feature engineering boosts model performance.

Practical application of ensemble learning methods in real-world datasets.


🏆 Future Work

Deploy the best-performing model with Streamlit/Flask for interactive prediction.

👨‍💻 Author

Anand Mehto – Aspiring Data Scientist | Passionate about Data, ML & Business Analyticsng methods in real-world datasets.
