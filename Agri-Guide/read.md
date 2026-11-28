# Agri-Guide (زرعی رہنما)

A mobile-first, hardware-free precision irrigation and soil-guidance prototype built for Pakistani farmers (Capital Youth Expo 2026 — Track 4: Smart Agriculture & Climate / Track 5: Urdu & Regional Tech).

## Features
- **Zero-Hardware Field Analysis:** Uses smartphone GPS or map coordinates plus crop selection to compute Watering Need Likelihood (`0–100%`) and recommended depth (`Hold`, `Light`, `Standard`, `Deep`).
- **10 Pakistani Crops:** Wheat, Rice, Cotton, Sugarcane, Maize, Potato, Onion, Tomato, Chilli, and Citrus.
- **Live Soil & 7-Day Weather Telemetry:** Displays root-zone soil moisture, soil temperature, soil texture, soil pH, and a 7-day forecast with Max Temp, precipitation, and $ET_0$ evapotranspiration.
- **Bilingual English & Urdu (`EN / اردو`):** Full right-to-left (`dir="rtl"`) Urdu support and Pakistani cultural design.
- **No-Login Local History:** Stores the last 5 checks locally on the device.

## Mobile App (APK) & Deployment Link
- **Android APK Download:** `[PASTE YOUR GOOGLE DRIVE APK LINK HERE]`

## External APIs & Libraries Disclosed (Mandatory)
- **Open-Meteo API:** Live hourly soil moisture (`3–9cm`, `9–27cm`), soil temperature, precipitation, and 7-day $ET_0$ evapotranspiration forecasts.
- **ISRIC SoilGrids v2.0 API:** Soil texture (`clay`, `sand`, `silt`) and `phh2o` properties, paired with a regional Pakistani soil fallback dataset for high availability.
- **Google Gemini API:** Optional advisory chat endpoint (`/api/chat`).
- **Leaflet.js & Esri / OpenStreetMap Tiles:** Interactive satellite and street map selection.
- **Backend & Frontend Stack:** Python, FastAPI, Uvicorn, HTTPX, Pydantic, HTML5, CSS3, Vanilla JavaScript.

## Local Setup & Run Instructions
1. **Backend (FastAPI on Port 8000):**
   ```bash
   cd backend
   pip install -r requirements.txt
   cp .env.example .env
   uvicorn main:app --host 0.0.0.0 --port 8000 --reload
2. **Frontend (Port 5500):**
   ```bash
   cd frontend
   python -m http.server 5500

## Teammates 

- Muhammad Ehsan Afzal
- Affan Javaid
- Mahnoor Irfan
- Ishmal Malik
