# 🌦️ Weather Forecasting DS

📊 **Dual-Role Project: Data Scientist + Backend Developer**

A complete weather intelligence project using the **Global Weather Repository** dataset.  
This project includes data cleaning, exploratory data analysis, machine learning temperature forecasting, and a backend REST API built with Node.js and Express.

---

## 🌍 Live Links

- 🚀 **Live Demo Website:** [global-forecast-glow.lovable.app](https://global-forecast-glow.lovable.app)
- 💻 **GitHub Repository:** [weather-forecasting-ds](https://github.com/engineertobe-byte/weather-forecasting-ds)
- 📂 **Dataset Source:** [Global Weather Repository — Kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository)

---

## 🎯 Project Overview

This project demonstrates two roles:

✅ **Data Scientist**
- Load and clean real-world weather data
- Perform exploratory data analysis
- Generate weather visualizations
- Train a machine learning model
- Evaluate predictions using MAE and RMSE

✅ **Backend Developer**
- Build a REST API with Express.js
- Expose weather summary endpoints
- Create prediction endpoints
- Store prediction requests with MongoDB or local JSON fallback

---

## 🛠️ Tech Stack

### Data Science
- 🐍 Python
- 📦 pandas, numpy
- 📊 matplotlib, seaborn
- 🤖 scikit-learn
- 📓 Jupyter Notebook

### Backend
- 🟢 Node.js
- ⚡ Express.js
- 🍃 MongoDB / Mongoose
- 📁 Local JSON fallback storage

---

## 📁 Project Structure

```text
weather-forecasting-ds/
├── data/
│   └── Global Weather Repository.csv
├── notebooks/
│   └── weather_analysis.ipynb
├── server/
│   ├── package.json
│   ├── .env.example
│   ├── README.md
│   └── src/
│       ├── server.js
│       ├── models/
│       │   └── Prediction.js
│       ├── routes/
│       │   ├── predictions.js
│       │   └── weather.js
│       └── services/
│           ├── database.js
│           ├── localStore.js
│           └── weatherData.js
├── src/
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 📊 Data Science Workflow

The notebook includes:

1. 📥 Import libraries
2. 📂 Load the CSV dataset
3. 🧹 Clean missing values and duplicates
4. 📊 Explore data with visualizations
5. 🔥 Build a correlation heatmap
6. 🌍 Analyze average temperature by country
7. 🤖 Train a Linear Regression model
8. 📏 Evaluate with MAE and RMSE
9. 📌 Display feature importance

---

## 🚀 Run the Data Science Notebook

Install Python dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open and run:

```text
notebooks/weather_analysis.ipynb
```

---

## 📈 Visualizations Included

- 🌡️ Temperature distribution
- 💧 Humidity vs temperature scatter plot
- 📦 Temperature boxplot
- 🔥 Correlation heatmap
- 🌍 Average temperature by country
- 🎯 Actual vs predicted temperature
- 📊 Feature importance chart

---

## 🤖 Machine Learning Model

The model uses:

```python
LinearRegression()
```

from `scikit-learn`.

The notebook predicts:

```text
next_temperature
```

when timestamp data is available.

---

## 📏 Model Performance

Update these values after running the notebook:

```text
MAE: [X] °C
RMSE: [Y] °C
```

---

## ⚙️ Run the Backend API

Go to the backend folder:

```bash
cd server
```

Install backend dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The API will run on:

```text
http://localhost:5000
```

---

## 🔌 API Endpoints

### Health Check

```http
GET /api/health
```

Example:

```bash
curl http://localhost:5000/api/health
```

### Weather Summary

```http
GET /api/weather/summary
```

Example:

```bash
curl http://localhost:5000/api/weather/summary
```

### Top Countries by Temperature

```http
GET /api/weather/top-countries?limit=10
```

Example:

```bash
curl "http://localhost:5000/api/weather/top-countries?limit=10"
```

### Create Prediction

```http
POST /api/predictions
```

Example:

```bash
curl -X POST http://localhost:5000/api/predictions \
  -H "Content-Type: application/json" \
  -d '{
    "country": "Morocco",
    "locationName": "Casablanca",
    "humidity": 62,
    "windKph": 14,
    "pressureMb": 1015,
    "cloud": 30,
    "uvIndex": 6,
    "currentTemperature": 24
  }'
```

### Get Predictions

```http
GET /api/predictions
```

Example:

```bash
curl http://localhost:5000/api/predictions
```

---

## 🍃 MongoDB Configuration

The backend works with MongoDB if available.

Create a `.env` file inside `server/`:

```env
PORT=5000
MONGODB_URI=mongodb://127.0.0.1:27017/weather_intelligence
CSV_PATH=../data/Global Weather Repository.csv
```

If MongoDB is not available, the backend automatically uses local JSON fallback storage.

---

## 📦 Requirements

Python dependencies:

```txt
pandas==2.2.2
numpy==1.26.4
matplotlib==3.9.0
seaborn==0.13.2
scikit-learn==1.5.0
jupyter==1.0.0
```

Backend dependencies are listed in:

```text
server/package.json
```

---

## ✅ Submission Checklist

- ✅ Frontend live demo created
- ✅ Dataset included
- ✅ Jupyter notebook included
- ✅ Data cleaning completed
- ✅ EDA visualizations included
- ✅ Machine learning model included
- ✅ Backend API included
- ✅ MongoDB model included
- ✅ README completed
- ⬜ Notebook executed with final MAE/RMSE
- ⬜ Demo video recorded
- ⬜ Final GitHub repository submitted

---

## 📚 Data Source

Dataset: **Global Weather Repository**

Source: [Kaggle — Global Weather Repository](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository)

---

## ⬇️ Download

<a href="https://github.com/engineertobe-byte/weather-forecasting-ds/archive/refs/heads/main.zip">
  <img src="https://img.shields.io/badge/Download-Project%20ZIP-blue?style=for-the-badge" alt="Download Project ZIP">
</a>

---

## 👩‍💻 Author

**Boutaina El Hourri**

- GitHub: [engineertobe-byte](https://github.com/engineertobe-byte)
- Live Demo: [global-forecast-glow.lovable.app](https://global-forecast-glow.lovable.app)
