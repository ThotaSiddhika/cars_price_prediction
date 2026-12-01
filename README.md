# 🚗 Car Price Prediction

### From Car Details to Estimated Price — A Machine Learning Approach

Every used car has a different value depending on its age, brand, condition, fuel type, transmission, and usage. But how can we estimate a fair selling price from all these details?

That's what I explored in this project.

I built a machine learning-based car price prediction application using Cars24 vehicle data. The project combines data analysis, feature engineering, and XGBoost regression to estimate used car prices. I also created an interactive Streamlit interface to make the prediction process simple for users.

## 🌐 Try It Yourself

**Live Application:** https://cars24-price-predictor.streamlit.app/


## 🔍 Explore the Application

Users can provide different vehicle details to get an estimated car price.

- **Car Selection:** Choose a car company and its available model.
- **Vehicle Details:** Enter the manufacturing year, body type, fuel type, and transmission.
- **Ownership & Usage:** Select the number of previous owners and enter kilometers driven.
- **Location:** Choose the city associated with the vehicle.
- **Price Estimation:** Get an estimated selling price based on the selected details.

The application also handles supported car model details dynamically, making the experience more convenient.

## 🧩 Behind the Prediction

I worked on the project through the following stages:

**Data Exploration & Preparation**
- Analyzed the Cars24 dataset to understand vehicle attributes and price patterns.
- Cleaned the data and handled categorical and numerical features.
- Created additional features, including car age and kilometers driven per year.

**Model Building**
- Prepared the dataset for regression modeling.
- Applied feature encoding to convert categorical information into numerical values.
- Trained an XGBoost regression model.
- Tuned model parameters to improve prediction performance.
- Saved the trained model and required feature information for application use.

**Application Development**
- Built the interface using Streamlit.
- Designed interactive dropdowns for selecting car details.
- Connected the trained model to the application.
- Displayed the estimated price based on user inputs.

## 📈 How Well Did the Model Perform?

The final XGBoost model achieved an **R² score of 92.28%**.

This indicates that the model explained approximately 92.28% of the variance in the target values on the evaluation data.

## 📂 Project Files

```text
cars_price_prediction/
│
├── Cars24_Final_Deploy.ipynb
├── cars24_data.csv
├── xgb_model.pkl
├── model_columns.pkl
├── km_threshold .pkl
├── app.py
└── requirements.txt
```

## ▶️ Get It Running on Your Machine

**1. Clone the repository**

```bash
git clone https://github.com/ThotaSiddhika/cars_price_prediction.git
```

**2. Navigate to the project directory**

```bash
cd cars_price_prediction
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Launch the application**

```bash
streamlit run app.py
```

## 🛠️ Tools & Technologies

- **Language:** Python
- **Data Processing:** Pandas, NumPy
- **Machine Learning:** Scikit-learn, XGBoost
- **Visualization:** Matplotlib, Seaborn
- **Model Persistence:** Joblib
- **Application:** Streamlit
- **Notebook:** Jupyter Notebook

## 🎯 My Takeaway

This project helped me understand how machine learning can be applied to a practical pricing problem. From exploring vehicle data and creating useful features to training a regression model and integrating it into a web application, I gained experience in building a complete data science project from experimentation to deployment.
