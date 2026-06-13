# 🤖 Multi-Agent Supply Chain Optimization System

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![React](https://img.shields.io/badge/React-18.2.0-61dafb.svg)
![FastAPI](https://img.shields.io/badge/FastAPI-0.104.1-009688.svg)
![Gemini AI](https://img.shields.io/badge/Gemini%20AI-Integrated-orange.svg)
![RL](https://img.shields.io/badge/RL-DQN-important.svg)

> An intelligent multi-agent system for supply chain optimization featuring Demand Forecasting, Inventory Management, Route Optimization, Cost Simulation, and Reinforcement Learning with Gemini AI integration.

## 🎯 Key Features

### Core Agents
- **📊 Demand Forecast Agent** - Predicts future demand using statistical methods + Gemini AI enhancement
- **📦 Inventory Agent** - Optimizes stock levels with reorder point and safety stock calculations
- **🚚 Route Optimization Agent** - Minimizes transportation costs using heuristic algorithms
- **💰 Cost Simulation Agent** - Simulates various cost scenarios for better decision making

### Advanced Capabilities
- **🧠 Reinforcement Learning** - DQN agent for dynamic reorder decision making (CPU-friendly)
- **🎲 Monte Carlo Simulation** - Scenario planning with 100+ simulation runs
- **🤖 Gemini AI Integration** - LLM-powered demand insights and natural language queries
- **📡 Real-time Updates** - WebSocket connections for live metrics

### Tech Stack
**Backend:**
- FastAPI (Python)
- SQLAlchemy ORM
- SQLite/PostgreSQL
- Gemini AI API
- PyTorch (CPU version)
- Gymnasium for RL

**Frontend:**
- React 18
- Tailwind CSS
- Chart.js & Recharts
- Socket.io-client
- Axios

## 🏗️ Architecture
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env and add your GEMINI_API_KEY
python run.py

cd frontend
npm install
npm start