# AEROVISION-AI 🌍
### AI-Powered Hyperlocal Air Quality Monitoring and Pollution Intelligence

**AEROVISION-AI** is a team-based hackathon project focused on making hyperlocal air-quality information easier to access, visualize and understand.

The platform combines pollution datasets, geographical visualization, weather information and an experimental machine-learning prediction component into an interactive dashboard focused on Bengaluru.

## 🚀 Project Overview

Air pollution is a significant urban challenge. However, understanding pollution patterns across different locations can be difficult when information is presented only through raw datasets.

AEROVISION-AI addresses this challenge through a centralized dashboard that allows users to explore pollution information using interactive maps, analytical charts and monitoring features.

The project explores how data analytics and machine learning can support better understanding of urban air-quality patterns.

## ✨ Key Features

- **Air Quality Dashboard:** Displays pollution-related information through an organized interface.
- **Interactive Pollution Map:** Visualizes geographical pollution information.
- **Pollution Analytics:** Presents pollution measurements and trends using charts.
- **Experimental ML Prediction:** Includes a machine-learning component for PM2.5 prediction.
- **Weather Integration:** Displays weather information alongside pollution data.
- **Bus Monitoring Simulation:** Uses simulated bus sensor data to explore mobile pollution monitoring.
- **Pollution Hotspots:** Provides geographical representations of identified pollution hotspots.

## 🛠️ Technology Stack

**Frontend**
- React.js
- Vite
- JavaScript
- React Leaflet
- Leaflet
- Recharts
- CSS

**Backend**
- Python
- Flask
- Flask-CORS
- REST API

**Machine Learning and Data Processing**
- Scikit-learn
- Pandas
- NumPy
- Joblib

**Deployment and Development**
- GitHub
- Render
- VS Code

## 🏗️ Project Structure

```text
AEROVISION-AI/
│
├── backend/
│   ├── app.py
│   ├── aerovision_pm25_model.pkl
│   ├── data/
│   ├── services/
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── Analytics.jsx
│   │   ├── PollutionMap.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
├── data/
├── final_data/
├── notebooks/
├── .gitignore
└── README.md
```

## 💻 Running the Project Locally

### 1. Clone the repository

```bash
git clone https://github.com/dalmiadennis-bot/AeroVision-AI.git
cd AeroVision-AI
```

### 2. Set up the backend

```bash
cd backend
pip install -r requirements.txt
python app.py
```

### 3. Set up the frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL provided by Vite in your browser.

**Note:** The frontend must be configured to communicate with the running backend API.

## 🌐 Live Demo

[Explore the AEROVISION-AI Dashboard](https://aerovision-final-2026.onrender.com/)

## 📊 Data and Prediction

The project uses pollution datasets containing parameters such as:

- PM2.5
- PM10
- NO2
- Traffic intensity
- Geographical coordinates
- Weather-related measurements

The project includes simulated bus sensor records and an experimental machine-learning component for PM2.5 prediction.

The prediction component is intended for project demonstration and exploration, not as a validated environmental forecasting system.

## 👥 Team Members

- Shreya Saju
- Dalmia Dennis Kalapurekal
- Niranjan Menon
- Niveditha S.

Developed collaboratively as a team hackathon project.

## 🔮 Future Improvements

- Improve machine-learning prediction performance.
- Integrate additional real-world pollution sensor sources.
- Expand geographical monitoring coverage.
- Improve pollution forecasting capabilities.
- Introduce more detailed air-quality insights and alerts.

## 🎯 Project Goal

To make hyperlocal air-quality information more accessible through interactive visualization, data analytics and machine-learning exploration.

**AEROVISION-AI — Understanding air quality through data and AI.**
