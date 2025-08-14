Forest Cover Type Classification – Gradio App

This project provides an interactive web interface for predicting forest cover types using the UCI Forest Cover Type dataset and an XGBoost classifier.
Users can upload a CSV file with environmental and cartographic features, and the app will return predicted cover types in a table format.

📌 Project Overview

Dataset: UCI Forest Cover Type

Model: XGBoost Classifier

Interface: Gradio

Prediction Type: Multi-class classification (7 possible forest cover types)

Input Format:

54 numeric features (no header)

OR 54 features + 1 target column (target will be ignored during prediction)

🗂 Directory Structure
.
├── best_xgb_model.pkl       # Trained XGBoost model
├── label_encoder.pkl        # LabelEncoder used during training
├── app.py                   # Main Gradio application
├── covtype_sample.csv       # Sample CSV for testing
├── README.md                # Project documentation
└── requirements.txt         # Python dependencies

⚙️ Installation

1️⃣ Clone the repository

git clone https://github.com/your-username/forest-cover-classification.git
cd forest-cover-classification


2️⃣ Install dependencies

pip install -r requirements.txt


3️⃣ Ensure model files are present

best_xgb_model.pkl → your trained XGBoost model

label_encoder.pkl → your fitted LabelEncoder

🚀 Running the App
python app.py


Gradio will display a local URL and a shareable public link.
Open the link in your browser to use the app.

📤 Using the App

Upload a CSV file in one of these formats:

54 features only

54 features + target column (target will be dropped automatically)

The app will output predicted forest cover types in a table.

Sample command to create a CSV from UCI dataset:

import pandas as pd
url = "https://archive.ics.uci.edu/ml/machine-learning-databases/covtype/covtype.data.gz"
df = pd.read_csv(url, header=None)
df.to_csv("covtype_sample.csv", index=False)

📊 Example Prediction
Prediction
Spruce/Fir
Lodgepole Pine
Ponderosa Pine
🛠 Requirements

Python 3.8+

XGBoost

Gradio

Pandas

Numpy

scikit-learn

Install all with:

pip install -r requirements.txt

📜 License

This project is licensed under the MIT License – you are free to use, modify, and distribute it.

🙌 Acknowledgements

UCI Machine Learning Repository for the dataset

Gradio for providing an easy-to-use UI for ML models

XGBoost for high-performance gradient boosting
