# 🌍 ClimaCare AI – Climate-Health Advisory System

An intelligent climate-health advisory platform that connects environmental conditions with public health insights to help communities understand and respond to climate-related health risks.

## 📌 About the Project

**ClimaCare AI** is a web-based climate-health monitoring and advisory system designed to provide environmental insights, personalized health risk assessments, ward-level risk monitoring, and AI-assisted health recommendations.

The platform combines live environmental information, rule-based risk assessment, backend analytics, and interactive dashboards to support better climate-health awareness and decision-making.

## ✨ Key Features

### 1. Personalized Health Risk Assessment
- Evaluates health risks using age, occupation, and existing health conditions.
- Considers environmental parameters such as AQI, temperature, and UV index.
- Generates a personalized risk score and risk category.

### 2. Ward-Level Risk Monitoring
- Displays environmental and health-risk information across different wards.
- Shows temperature, PM2.5 levels, population information, and risk scores.
- Identifies areas that may require attention.

### 3. Hospital Burden Prediction
- Provides hospital facility information.
- Supports monitoring of potential healthcare burden associated with environmental conditions.

### 4. AI Health Assistant
- Provides an interactive health-advisory interface.
- Helps users understand environmental health risks and precautions.

### 5. Citizen Health Reports
- Allows citizens to submit health and environmental reports.
- Supports community-level reporting and awareness.

### 6. Live Weather and AQI Monitoring
- Integrates environmental information through external APIs.
- Displays weather conditions and air-quality information.

## 🛠️ Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Build Tool | Vite |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| API Communication | REST APIs |
| Frontend Hosting | Vercel |
| Backend Hosting | Render |
| Version Control | Git and GitHub |

## 🏗️ System Architecture

```text
          User
           |
           v
    React + Vite Frontend
        (Vercel)
           |
           | REST API Requests
           v
       FastAPI Backend
         (Render)
           |
           v
       PostgreSQL
           |
           v
    Environmental Data
       & Analytics
```

## 📂 Project Repositories

- **Frontend Repository:** https://github.com/Prit802-coder/climate-health-advisory
- **Backend Repository:** https://github.com/Prit802-coder/climate-health-backend

## 🚀 Live Deployment

- **Frontend:** [Add your Vercel deployment URL here]
- **Backend API:** https://climate-health-backend-3.onrender.com
- **API Documentation:** https://climate-health-backend-3.onrender.com/docs

## ⚙️ Local Installation and Setup

### Prerequisites

- Node.js and npm
- Python 3.10+
- PostgreSQL (for database setup)
- Git

### 1. Clone the Frontend Repository

```bash
git clone https://github.com/Prit802-coder/climate-health-advisory.git
```

### 2. Navigate to the Project

```bash
cd climate-health-advisory
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the frontend root directory:

```env
VITE_FLASK_API_URL=http://localhost:8000/api
```

Replace the URL with your actual backend API address if it runs on a different port.

### 5. Start the Development Server

```bash
npm run dev
```

Open the local URL displayed in your terminal.

## 🔗 Backend Configuration

The backend is maintained in a separate repository.

Clone it using:

```bash
git clone https://github.com/Prit802-coder/climate-health-backend.git
```

Follow the backend repository's setup instructions to configure Python dependencies, database credentials, and environment variables.

The frontend communicates with the backend through the `VITE_FLASK_API_URL` environment variable.

## 🌐 Deployment

- **Frontend:** Deployed using Vercel.
- **Backend:** Deployed using Render.
- **Database:** PostgreSQL hosted through Render.

The production frontend connects to the backend through the configured API base URL.

## 🧠 Implementation Note

The current implementation combines rule-based health risk assessment, environmental data integration, backend analytics, and AI-assisted recommendations.

It does not claim to use a custom machine learning model trained from scratch.

## 🔐 Security Notes

- Store API keys and database credentials in environment variables.
- Never commit `.env` files or private credentials to GitHub.
- Configure production environment variables through the hosting provider.
- Avoid exposing sensitive user information in public repositories.

## 🎯 Project Objectives

- Improve awareness of climate-related health risks.
- Support environmental health monitoring at the ward level.
- Provide personalized health-risk insights.
- Encourage citizen participation through health reporting.
- Support better public-health preparedness through data-driven insights.

## 👩‍💻 Developed By

**Project:** ClimaCare AI – Climate-Health Advisory System

**Frontend Repository:** Prit802-coder

---

*Building smarter climate-health awareness through technology and data.* 🌱
